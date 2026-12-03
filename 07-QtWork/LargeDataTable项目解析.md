# ToDoList
## 把这个项目的后端打包成一个.dll，然后再另一个项目里面去使用他
# 项目概览

更新至 2026-11-29：当前为小 SQLite 只读阶段。基础分页界面已具备，存储层 OpenFile / OpenTable / ReadPage / Close 已写好；窗口仍显示假数据，真实数据库界面接入尚未写入。整体按功能与难度粗估约 25%，不是代码行数比例；尚未完成复现工程的真实数据库运行验收。下一步接打开文件、选表和真实读页。

# 各个文件的作用

# `LargeFileStore.h/.cpp`

## QVariant的用法
`QVariant` 是 Qt 提供的**通用值类型**：它可以保存字符串、整数、小数等不同类型的值，并记住当前保存的类型。

一个 `QVariant` 同一时刻保存一个值；重新赋值时，可以换成另一种类型。

普通容器要求元素类型统一，例如：

```cpp
QVector<int> vecValues;  // 每个元素都是 int
```

但一条表格记录可能是“姓名、年龄、分数”，分别是字符串、整数、小数。因此我们使用：

```cpp
QVector<QVariant> vecValues;

vecValues.append(QStringLiteral("张三")); // 保存字符串
vecValues.append(20);                     // 保存整数
vecValues.append(95.5);                   // 保存小数
```

容器里每个元素的类型仍然统一为 `QVariant`，只是**各个 QVariant 内部保存的值类型可以不同**。这里的 `20` 仍然是整数，没有被统一转成字符串。

读取时，可以转换为需要的类型：

```cpp
QString strName = vecValues[0].toString();
int nAge = vecValues[1].toInt();
double dScore = vecValues[2].toDouble();
```

另外，区分这两种写法：

- `#include <QVariant>`：引入 `QVariant` 的头文件。
- `QVector<QVariant>`：指定这个容器的元素类型是 `QVariant`。

所以，`m_vecValues` 就是用一组 `QVariant`，按列顺序保存一行中不同类型的字段值。

### 标准库中有两个相近的工具，都是 C++17 引入的。
| 工具 | 支持哪些类型 |
| --- | --- |
| `std::variant<int, double, std::string>` | 只能保存事先列出的类型之一 |
| `std::any` | 不用事先列出类型，可以保存满足要求的可复制类型 |


例如：
```cpp
std::variant<int, double, std::string> value = 20;
value = std::string("张三");

std::any other = 20;
other = std::string("李四");
```

## 视图的更新顺序
```text
beginResetModel()       准备重置
        ↓
m_stPage = stPage       替换数据
        ↓
endResetModel()         重置完成
```

```cpp
void PagedTableModel::SetPage(const STablePage &stPage)
{
    // 通知视图：模型即将整体重置,作用是让依赖旧数据的对象，有机会在旧数据还有效时，完成必要的清理或记录。
    beginResetModel();

    // 将新页面保存到模型中。
    m_stPage = stPage;

    // 通知视图：重置完成，可以重新获取数据。作用是让依赖数据的对象知道：新数据已经就绪，可以按新状态重新工作。
    endResetModel();
}
```

## 一些细节点
### 注意下标是从0开始的
```cpp
     // 防止行号或列号超出当前页面范围。
    if(oIndex.row() >= rowCount() || oIndex.column() >= columnCount())
    {//注意这里的oIndex的下标是从0开始的。
        return QVariant();
    }
```
### 表中横向和纵向的区别
看这张表，假设当前页从第 101 条记录开始：

|  | 姓名 | 年龄 | 分数 |
|---|---|---|---|
| 101 | 张三 | 20 | 95 |
| 102 | 李四 | 22 | 88 |
| 103 | 王五 | 21 | 90 |

**横向表头 `Qt::Horizontal`**：顶部的“姓名、年龄、分数”，从左到右排成一横排，用来说明每一列是什么。

```cpp
headerData(0, Qt::Horizontal);  // 第一个列标题：“姓名”
headerData(1, Qt::Horizontal);  // 第二个列标题：“年龄”
```

**纵向表头 `Qt::Vertical`**：左侧的“101、102、103”，从上到下排成一竖列，用来标识每一行。

```cpp
headerData(0, Qt::Vertical);    // 第一行的行号：“101”
headerData(1, Qt::Vertical);    // 第二行的行号：“102”
```

因此，同样传入 `nSection = 0`：

- 方向是横向，就问：**第一列叫什么？**
- 方向是纵向，就问：**第一行的行号是多少？**

## 数据库的调用写法
### 调用流程及相应代码函数（包括部分注意事项）

本节对应 `LargeFileStore.h/.cpp` 的数据库操作；`PagedTableModel` 负责展示返回的页面，不直接执行 SQL。

```text
OpenFile(文件路径) → 获取用户表名列表
OpenTable(表名)    → 获取列名和总记录数
ReadPage(起点, 条数) → 查询一批记录，返回 STablePage
Close()           → 释放连接并清空当前表状态
```

**连接和关闭：** `QSQLITE` 是 SQLite 驱动名，`QUuid` 生成 Qt 连接管理使用的唯一名称，`setDatabaseName()` 才指定文件路径。先检查文件存在，避免路径错误时创建空数据库。`QSQLITE_BUSY_TIMEOUT=1500` 设置数据库忙碌时的等待时间，单位为毫秒。

```cpp
QSqlQuery oQuery(m_oSourceDatabase); // 指定数据库句柄。
```

不要传 `m_strSourceConnection`：接受字符串的构造函数会将它当作 SQL 语句。关闭时先让查询对象退出作用域，再 `close()`、将成员句柄置为 `QSqlDatabase()`，最后 `removeDatabase(连接名)`。仅 close 不等于移除了所有句柄；关闭后还要清空表名、列名和记录总数。

**表结构与计数：**

| 查询 | 每一行代表什么 | 当前取值 |
| --- | --- | --- |
| `sqlite_master` 中查询 `name` | 一张用户表 | `value(0)` 取表名；排除 `sqlite_` 开头的内部表 |
| `PRAGMA table_xinfo(表名)` | 一个字段的结构说明 | `value(1)` 取字段名；还有类型、非空、默认值、主键顺序、隐藏标记等信息 |
| `SELECT COUNT(*) FROM 表名` | 一条计数结果 | 先 next，再 `value(0).toLongLong()` 取总数 |

`OpenTable()` 先用局部变量收集结果，所有查询成功后再更新成员，避免只切换了一半状态。

**查询的执行顺序：** 下例只展示调用关系，实际代码仍需保留错误检查。

```cpp
oQuery.setForwardOnly(true);
oQuery.prepare(strSql); // SQL 含 LIMIT ? OFFSET ?。
oQuery.addBindValue(qBound(1, nRowCount, kMaxPageRows)); // 第一个 ?：LIMIT。
oQuery.addBindValue(stPage.m_nFirstRecord);            // 第二个 ?：OFFSET。
oQuery.exec();
```

- `prepare()` 准备 SQL，`exec()` 执行；`exec(SQL)` 则可以直接准备并执行一条语句。参数按问号从左到右绑定，不是手动拼进 SQL 字符串。
- `LIMIT 5 OFFSET 20`：跳过当前顺序下前 20 条，再取最多 5 条。它需要 `ORDER BY` 明确顺序，深 OFFSET 仍可能很慢，后面要换成磁盘索引定位。
- `setForwardOnly(true)` 在 prepare/exec 前设置，允许驱动减少为后退访问保留的缓存；不决定排序，也不影响界面的上一页，因为每次翻页都会执行新查询。
- `while (oQuery.next())` 成功取得一行才进入循环；`value(nColumn)` 取当前行的指定列，返回 QVariant，可直接保存以保留原类型。
- `prepare()`、`exec()` 返回 false 表示失败；`lastError().isValid()` 为 true 表示有错误，注意不要把条件取反。
- `kMaxPageRows` 是单页行数上限，存储读取和界面最大值共用；假数据总量的 1000 是不同含义。

**名字与参数分开处理：** 表名、列名使用 `Quote()` 引用，内部双引号加倍后再包外层双引号；字段值、条数和偏移使用参数绑定。C++ 源码中的 `"` 表示一个双引号，实际字符串不含反斜杠。`Quote()` 放在 .cpp 的匿名命名空间内，作为本文件辅助函数。

**异常处理：** 存储层 `throw QString` 中止当前操作；内部 `catch (...) { Close(); throw; }` 只清理并重新抛出，不是最终错误处理。调用入口必须捕获。参考成品由 `MainWidget::RunTask()` 在任务线程捕获，再排队通知界面；当前复现尚未实现 RunTask，后续接入同步窗口入口时也要同时接好 catch。

### 为什么要用三个名字来找rowID

普通 rowid 表有内部 64 位行标识，通常可通过 `_rowid_`、`rowid`、`oid` 三个名字访问同一个值。若真实字段也使用某个名字，它会遮蔽该别名，所以先用列名列表排除同名项（忽略大小写）。[SQLite 说明](https://www.sqlite.org/rowidtable.html)

```text
依次尝试三个名称 → 跳过被真实字段占用的名称
    → SELECT 候选名 FROM 表名 LIMIT 0
    → 执行成功：保存名称并 break
循环结束仍未找到 → 报告当前表结构不受支持
```

- `LIMIT 0` 不返回业务记录，只探测语句能否执行；exec 成功不表示查到了记录。
- 整个候选循环结束后，再判断 `strRowId.isEmpty()`；真正的读页 SQL 也要放在循环外，否则 break 会把读页代码一起跳过。
- rowid 不等于全局记录序号，也不保证连续；例如排序后的 rowid 为 3、6、9，第一条记录的零基序号仍是 0。
- 当前复现只支持可访问隐藏 rowid 的普通表，尚未支持 WITHOUT ROWID / 复合主键回退，也未实现大文件磁盘索引与页内存预算。

面试表述要区分设计约定和已实现能力。只有生成端确实遵守显式主键规范、读取端也已按它实现时，才能说：

> 数据生成端和读取端约定了显式主键，读取端按这个约定校验和定位。

按当前代码，更准确的表述是“面向受支持的普通 SQLite 表，探测可用 rowid 来确定顺序；不符合支持范围就明确提示”。


# `PagedTableModel.h/.cpp`


# `MainWidget.h/.cpp`

## 1. 当前职责与数据流

当前负责假数据的分页展示、导航、窗口缩放及控件状态同步，尚未接入真实 XML/SQLite。

```text
按钮 / 定位条 / 记录号输入 → 更新 m_nFirstRecord → LoadPage()
    → 计算容量、生成当前页 → SetPage() → AdjustRowHeights()
    → 更新按钮、定位条和输入框
```

| 变量 | 含义 |
| --- | --- |
| `m_nFirstRecord` | 当前页起点，零基序号；用户看到的记录号要加 1 |
| `m_nTotalRecords` | 全部记录数量，不是当前页行数 |
| `m_nPageRowCount` | 当前页目标容量，由窗口高度和控件上限共同决定 |
| `m_pModel->rowCount()` | 当前页实际行数，末页可能少于容量 |
| `LastStart()` / `nLast` | 最后一条记录的零基序号，即 `max(0, 总数 - 1)` |

## 2. 容量、翻页与空页

```text
视口容量 = max(1, 视口高度 / 默认行高)
目标容量 = min(视口容量, 用户设置的行数上限)
```

- `viewport()` 是实际绘制单元格的区域，已扣除表头、边框和滚动条。设置“每页最多 1000 行”不代表一定加载 1000 行。
- `VisibleRows()` 返回计算结果；`LoadPage()` 必须执行 `m_nPageRowCount = VisibleRows()`，否则函数写好也不会生效。
- 容量不变时：上一页按目标容量回退，下一页按实际行数前进。末页只有 3 行时，上一页仍按整页容量回退。
- `qBound(下限, 当前值, 上限)` 将起点夹在合法范围；空数据时位置统一为 0，但不代表记录存在。
- 空页仍要执行 `SetPage()` 清除旧内容，并更新按钮，不能直接提前返回。

```cpp
m_pPreviousButton->setEnabled(nRows > 0 && m_nFirstRecord > 0);
m_pNextButton->setEnabled(nRows > 0 && nRows < nRemaining);
// nRemaining = m_nTotalRecords - m_nFirstRecord，包含当前页。
```

目前同步加载、只由按钮触发时，首尾判断集中在按钮状态更新处；后续异步读取还需要单独检查忙碌状态。

## 3. 布局和滚动条

- `QVBoxLayout(this)` 安装为窗口的顶层布局；子 `QHBoxLayout` 通过 `addLayout()` 交给主布局管理，不再传 `this` 争用顶层布局。
- `addWidget(m_pTable, 1)` 中的 1 是伸缩权重，让表格占用多余横向空间；定位条默认权重 0，通常保持窄宽度。
- `addStretch()` 是弹性空白，放在按钮后面可让按钮靠左。
- 左侧 `verticalHeader()` 的区段对应行，控制行高；顶部 `horizontalHeader()` 控制列宽。
- 隐藏表格自带纵向滚动条：它只能滚动模型中的当前页；右侧独立 `m_pPositionBar` 才负责全文件定位。
- 横向滚动条始终占位，避免出现/消失时改变视口高度；横向表头的 `setStretchLastSection(true)` 让最后一列填满右侧。

## 4. 缩放与底部白边

- 默认行高为 36，`QHeaderView::Fixed` 禁止用户拖动调整行高，程序仍能用 `setRowHeight()` 设置各行高度。
- `setWordWrap(false)` 保持单行文本。
- 视口尺寸变化时重新启动 160 ms 单次定时器，停止连续缩放后才加载；首次加载也延后到布局完成后。
- 手动改变行数上限回到第一页；窗口缩放保留当前起点，此后的页容量按新尺寸计算。
- 整数除法会留下不足一行的余量。`AdjustRowHeights()` 仅在实际行数等于视口容量时分摊余量(把余量分给前面几行，每行加一个像素)；短页和用户限制较少行时保持默认行高。
- 例如高度 550、15 行：10 行为 37 像素，5 行为 36 像素，合计 550。`nExtraPixels` 是余下需要逐个分配的像素总数，不是每行都要补这么多。
- `setRowHeight()` 不改变 `defaultSectionSize()`，所以基准仍是 36，不会每次调用都累积变高。
- 必须在 `SetPage()` 后调用 `AdjustRowHeights()`，只定义函数不会自动执行。

## 5. 信号槽、事件与过滤器

- `QOverload<int>::of(&QSpinBox::valueChanged)` 选择参数为 `int` 的同名信号；用于消除重载歧义，不是在设置数值。
- `viewport()->installEventFilter(this)` 让当前窗口观察视口事件，不会自动观察所有子控件。
- `eventFilter(pObject, pEvent)` 中前者是事件接收对象，后者是事件；我们只在视口收到 `Resize` 时启动定时器。返回 true 表示拦截，false 表示放行。
- 信号槽不依赖事件过滤器：直接连接立即调用槽；队列连接把调用封装成 `QMetaCallEvent`，由接收线程的事件循环和 `QObject::event()` 分发。过滤器只是可选环节。

程序同步定位条时使用 `QSignalBlocker`，避免 `setValue()` 再触发 `valueChanged → LoadPage()`：

```cpp
{
    QSignalBlocker oBlock(m_pPositionBar);
    m_pPositionBar->setValue(nPosition); // 数值照常变化，但暂不发信号。
} // 析构时恢复原先的信号屏蔽状态，不一定是无条件解除屏蔽。
```

这是 RAII：利用局部对象的构造和析构管理状态，不是禁用控件或阻塞线程。

## 6. 全文件定位与几个易错点

```text
条的位置 → 记录序号：位置 × nLast / kPositionSteps
记录序号 → 条的位置：序号 × kPositionSteps / nLast（nLast > 0 时）
```

- `kPositionSteps = 1000000` 是定位刻度数，不是总记录数。匿名命名空间组织本 .cpp 内部实现；`constexpr` 定义编译期常量，`k` 只是命名习惯。
- 比例运算先使用 `long double`，避免整数除法提前截断，最后再转成整数；输入框用 `toLongLong(&bOk)` 校验，显示记录号减 1 得到内部序号。
- `setTracking(false)` 使滑块拖动时暂不改变 value，释放后再定位读取。
- `pageStep` 按“当前行数 / 总记录数”设置页操作步长，并近似影响滑块大小；Qt 还会结合滚动范围计算实际滑块尺寸。
- `singleStep` 按“刻度数 / nLast”换算记录间距：N 条记录只有 N−1 个相邻间隔。当前向上取整再加一个刻度，补偿同步位置向下取整的损失；比例定位不承诺每次恰好一条，精确跳转用输入框。
- `qMax(1, ...)` 在分母处防止除零；在步长处只保证至少一个刻度，不能单靠它保证移动一条记录。
- 成员已在头文件声明时，构造函数应写 `m_pModel = new ...`；再写 `PagedTableModel *m_pModel = ...` 会创建同名局部变量，遮蔽成员。

# `main.cpp`

# 工程配置与资源文件
