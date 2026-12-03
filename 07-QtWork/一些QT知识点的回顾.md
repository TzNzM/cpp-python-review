# 1.QWidget的继承调用
//NoWheelSpinBox
//       ↓ 继承
//   QSpinBox
//       ↓ 继承
//    QWidget

//我要创建 NoWheelSpinBox
//        ↓
//先构造它的父类 QSpinBox
//        ↓
//调用 QSpinBox(pParent)
//        ↓
//再执行 NoWheelSpinBox 构造函数体
//        ↓
//{
//}
NoWheelSpinBox::NoWheelSpinBox(QWidget *pParent)
    : QSpinBox(pParent)
{

}
# 2.Connect函数的调用
//connect(发送信号的对象, 信号, 接收信号的对象, 槽函数);
//& 用来取得“成员函数的地址”，更准确说是成员函数指针
connect(pBrowseFileButton,&QPushButton::clicked,this,&MainWidget::OnBrowseFileClicked);
## QOverload 函数的用法
它的作用是：告诉 connect，连接 valueChanged 信号中“参数为 int”的那个版本。

你使用的 Qt 5.14.2 中，有两个同名信号：
void valueChanged(int);
void valueChanged(const QString &);
它们名字相同、参数不同，这叫函数重载。因此只写：
&QSpinBox::valueChanged
编译器无法确定你想选哪一个。

写成：
QOverload<int>::of(&QSpinBox::valueChanged)
就明确选择了：
void valueChanged(int);

## 跨线程使用的案例
**可以。子线程发出信号，主线程可以执行对应的槽函数。** 这也是 Qt 中后台任务更新界面的常见方式。

关键在于：**接收对象属于哪个线程，以及使用什么连接方式。**

例如，你的 Worker 在后台线程，MainWidget 在主线程：

```cpp
connect(pWorker, &ReliableSenderWorker::SignalSendProgress,
        this, &MainWidget::OnSendProgressChanged);
```

后台线程发送进度：

```cpp
emit SignalSendProgress(10, 100);
```

主线程执行槽函数并更新界面：

```cpp
void MainWidget::OnSendProgressChanged(int completed, int total)
{
    m_pSendProgressBar->setMaximum(total);
    m_pSendProgressBar->setValue(completed);
}
```

这里的过程是：

```text
后台线程 emit 信号
        ↓
把槽调用及参数放入主线程的事件队列
        ↓
主线程事件循环处理这个事件
        ↓
主线程执行槽函数，更新 UI
```

**不同连接方式决定槽在哪里执行：**

| 连接方式 | 执行方式 |
|---|---|
| `Qt::AutoConnection`，默认 | 发出信号的当前线程与接收对象所属线程相同，就直接调用；不同就排队调用 |
| `Qt::DirectConnection` | 立即在发出信号的当前线程中执行槽 |
| `Qt::QueuedConnection` | 排队，由接收对象所属线程的事件循环执行槽 |

因此，跨线程更新界面时，也可以明确指定：

```cpp
connect(pWorker, &ReliableSenderWorker::SignalSendProgress,
        this, &MainWidget::OnSendProgressChanged,
        Qt::QueuedConnection);
```

此处 `this` 是主线程中的 MainWidget，所以槽会在主线程执行。**不要使用 `DirectConnection` 让后台线程执行操作 UI 的槽。**

还有两点要注意：

- 接收线程必须有正在运行的事件循环。主线程如果被耗时操作或 `wait()` 卡住，排队的槽就暂时无法执行。
- 信号槽连接可以安排跨线程调用，但普通函数调用不会自动切换线程：

  ```cpp
  pWorker->SomeFunction(); // 在调用这行代码的线程中执行
  ```

对于你的项目，就是 **Worker 在后台处理文件发送，通过信号把日志、进度和结果交给主线程显示**。

## 信号槽机制的底层实现方式
Qt 信号槽的底层主要由**元对象系统、moc 生成的代码、连接记录和事件队列**共同实现。我核对了你本机 Qt 5.14.2 的源码，可以按“一次信号如何到达槽函数”来理解。

**1. 编译时，moc 为类生成额外代码**

你在类中写：

```cpp
class ReliableSenderWorker : public QObject
{
    Q_OBJECT

signals:
    void SignalSendProgress(int completed, int total);
};
```

`Q_OBJECT` 配合 Qt 的元对象编译器 `moc`，生成：

- 类名、信号和槽等元信息。
- 信号函数的实现。
- 根据方法编号调用成员函数的辅助代码。

所以信号通常只需要声明，函数实现由 moc 生成。

你项目里就有实际生成的 [moc_mainwidget.cpp](</D:/Qt test/MyServer/build-upload-check/debug/moc_mainwidget.cpp:107>)，里面可以看到类似：

```cpp
switch (_id)
{
    // ……
    case 6:
        _t->OnSendProgressChanged(/* 从参数数组中取出两个 int */);
        break;
}
```

这是元对象系统调用槽的一种路径。新式成员函数指针连接还可以通过 Qt 保存的可调用对象直接调用目标函数。

**2. `connect()` 保存连接关系**

例如：

```cpp
connect(pWorker, &ReliableSenderWorker::SignalSendProgress,
        pMainWidget, &MainWidget::OnSendProgressChanged);
```

Qt 会建立一条连接记录，保存：

```text
发送对象：pWorker
信号标识：SignalSendProgress
接收对象：pMainWidget
调用目标：OnSendProgressChanged
连接方式：AutoConnection
```

这些记录按发送对象及信号组织起来。一个信号可以对应多个连接，因此发出一次信号，可以触发多个槽。

**`connect()` 做的是登记，槽不会在连接时执行。**

**3. `emit` 实际上是在调用信号函数**

当你写：

```cpp
emit SignalSendProgress(10, 100);
```

`emit` 在通常配置下是一个空宏，主要让代码更易读。因此实际执行的是：

```cpp
SignalSendProgress(10, 100);
```

这个由 moc 生成的信号函数，会把参数交给：

```cpp
QMetaObject::activate(...);
```

Qt 随后查找该信号的连接列表，逐条决定怎样调用接收方。这个分发过程可以在 [qobject.cpp](</D:/Qt/5.14.2/Src/qtbase/src/corelib/kernel/qobject.cpp:3750>) 中看到。

**4. 直接连接：当前线程直接调用槽**

对于 `DirectConnection`，Qt 找到目标后，直接执行槽函数：

```text
调用信号函数
     ↓
遍历连接记录
     ↓
执行槽函数
     ↓
槽返回
     ↓
信号函数返回
```

因此槽执行期间，发出信号的代码要等待它返回。这条路径不需要把调用放进事件队列。

**5. 排队连接：把“调用槽”变成一个事件**

对于 `QueuedConnection`，Qt 会：

1. 创建 `QMetaCallEvent`。
2. 保存调用目标，并复制需要传递的参数。
3. 调用 `QCoreApplication::postEvent()`，将事件投递给接收对象。
4. 由接收对象所属线程的事件循环处理事件。
5. 在该线程中执行槽函数。

对应的 [queued_activate() 实现](</D:/Qt/5.14.2/Src/qtbase/src/corelib/kernel/qobject.cpp:3689>) 中，可以看到参数复制和事件投递。

你项目的跨线程进度通知就是：

```text
后台线程
  emit SignalSendProgress(10, 100)
             ↓
  创建事件，保存参数 10、100
             ↓
  投递到主线程的事件队列
             ↓
主线程事件循环取出事件
             ↓
  执行 OnSendProgressChanged(10, 100)
```

所以**跨线程通信的关键，是事件投递和接收线程的事件循环**。后台线程不必等待 UI 槽执行完毕，就可以继续工作。

即使信号参数写成：

```cpp
const QString &strMessage
```

普通排队连接仍会保存一份 `QString` 参数副本，供稍后使用。但如果参数是指针，复制的只是指针值，所指对象的生命周期仍需要你管理。

**6. 默认的 `AutoConnection` 怎样选择？**

Qt 在**每次发出信号时**比较：

```text
当前发出信号的线程
          与
接收对象所属的线程
```

- 相同：直接调用。
- 不同：排队调用。

这里比较的是实际执行 `emit` 的线程，不能只看发送对象的线程归属。

这些机制解释了你前面问的两个现象：主线程可以处理后台线程的信号；但如果主线程被阻塞，事件队列里的槽调用就暂时得不到执行。

## 信号转信号
可以，Qt 支持把一个信号连接到另一个信号，这通常用于转发通知。

你的代码：
connect(
    pWorker, &ReliableReceiverWorker::SignalLogMessage,
    this, &ReliableTransferManager::SignalLogMessage);
含义是：Worker 发出日志信号时，Manager 随之发出自己的日志信号，并传递相同的参数。

例如 Worker 执行：
emit SignalLogMessage(QStringLiteral("接收连接已断开。"));
消息就会沿着这条链传递：
Worker 的日志信号
    → Manager 的日志信号
        → 连接 Manager 日志信号的界面槽函数
这样，界面只需要连接 Manager，不必逐个连接动态创建的 Worker：
connect(
    pManager, &ReliableTransferManager::SignalLogMessage,
    this, &MainWidget::OnLogMessage);
而且，信号转发也遵循线程连接规则：这里 Worker 在接收线程，Manager 在主线程，默认的 Qt::AutoConnection 通常会采用队列方式，等主线程处理事件时再发出 Manager 的日志信号。

## “保护指针”的用法
`pGuard` 是一个**观察 `pThread` 是否还存在的指针**，变量名表示“保护指针”。

```cpp
const QPointer<QThread> pGuard(pThread);
```

拆开来看：

- `QPointer<QThread>`：指向 `QThread` 对象的 Qt 弱引用指针。
- `pGuard(pThread)`：让它观察 `pThread` 指向的那个对象。
- 当那个 `QThread` 对象被删除时，`pGuard` **自动变为空**。

普通指针不会这样：

```cpp
QThread *pThread = new QThread;

QPointer<QThread> pGuard(pThread);

delete pThread;

//pThread 仍保存原来的地址，已经是悬空指针。
//pGuard 已自动变为空。
```

所以后面的回调可以安全地判断：

```cpp
if (pGuard.isNull())
{
    return; //对象已经被其他清理流程删除了。
}
```

在你的代码中，`StopListening()` 可能已经删除了线程对象，而主线程稍后才处理排队的 `finished` 回调。`pGuard` 就用于让这个回调发现对象已经不存在，避免再次访问它。

注意：**它观察的是 `QThread` 对象是否被删除，不是后台线程是否停止。** 线程运行结束，但 `QThread` 对象还没删除时，`pGuard` 仍然非空。

这里的 `const` 只是限制你主动修改这个指针变量，不影响对象删除后 Qt 自动将它置空。

### 为啥不直接判断pThread呢？
因为 **`delete pThread` 不会自动把 `pThread` 变成 `nullptr`**。

例如：

```cpp
QThread *pThread = new QThread;

delete pThread;

if (pThread != nullptr)
{
    //仍然会进入！它还保存着原来的地址，
    //但该地址上的对象已经被删除了。
}
```

所以，判断普通指针非空，只能说明“保存的地址不是零”，**不能证明对象还活着**。

你可能会想到删除后手动置空：

```cpp
delete pThread;
pThread = nullptr;
```

但你的 lambda 捕获的是指针的**副本**：

```cpp
[this, pThread]()
{
    //这里保存的是另一个指针变量。
}
```

外面的指针被置空，不会改变 lambda 中保存的地址。

`QPointer` 则会跟踪 QObject 的销毁：

```cpp
[this, pGuard]()
{
    if (pGuard.isNull())
    {
        return;
    }
}
```

即使捕获的是 `QPointer` 的副本，它也能在目标对象被删除后自动变为空，因此适合这里延后执行的回调。

## 一条连接对应一个 Worker 和一个接收线程
Manager 所在线程
    ├─ ReliableTcpServer：接受连接
    └─ QThread 对象：管理后台线程

接收线程
    └─ ReliableReceiverWorker
        └─ QTcpSocket：在 AcceptConnection() 中创建
QThread 对象本身仍属于 Manager 所在线程；Worker 经过 moveToThread() 后，其线程归属才是接收线程。

线程名称中的编号只是连接编号，不是 laneIndex。具体属于哪个数据通道，要收到 Metadata 后才知道。
## 为什么用 lambda 调用 AcceptConnection()？
QThread::started 不携带连接描述符，所以通过：
[pWorker, nSocketDescriptor]()
保存 Worker 指针和描述符的副本。以 pWorker 作为连接的上下文对象，确保这里的接管操作在接收线程执行。

## 为什么分别清理 Worker 和 QThread
Worker 负责 socket 和会话关联，在线程结束时通过 deleteLater() 清理。

QThread 对象负责管理线程，需要回到 Manager 所在线程，从列表移除后再释放。两者是不同对象，各自有清理步骤。

## 分片报告的问题
**如果 A 自己接收了 100 个，B 自己接收了 101 个，那总数确实是 201 个。** 你这个理解没错。

我前面的表述容易让人误会。这里的区别是：**两个 Worker 报告的都是整个文件的总进度，而不是各自接收了多少。**

同一个文件的两个 Worker，共用同一个 Session：

```text
Worker A ─┐
          ├→ 同一个 Session → m_nReceivedPacketCount
Worker B ─┘                   整个文件已接收的分片数
```

举个具体例子：

| 时刻 | A 实际接收数量 | B 实际接收数量 | Session 中的总数 |
|---|---:|---:|---:|
| 最初 | 60 | 39 | 99 |
| A 又收到一个分片 | 61 | 39 | 100 |
| B 又收到一个分片 | 61 | 40 | 101 |

此时：

- A 发出进度通知：**“整个文件已经收到 100 个分片。”**
- B 发出进度通知：**“整个文件已经收到 101 个分片。”**

这是同一个总数在两个时刻的快照，所以不能相加。

如果 B 的通知先被主线程处理，A 的通知后被处理，就会出现：

```text
界面先显示：101
随后收到旧通知：100
```

因此 Manager 使用 `qMax()` 保留 `101`，避免进度倒退。

**真正的累计操作已经在 Session 接收新分片时完成了；Manager 只是转发累计结果，不再累加一次。**

这里最关键的是：Worker 报告的是整个共享会话的已接收数量，不是自己这个通道的数量，所以不能把不同 Worker 的数字相加。

例如两个接收线程先后取得了共享进度：
线程 A：已接收 100 个分片
线程 B：已接收 101 个分片
但它们发送通知的时间可能交错，主线程可能先处理 101，再处理 100。如果直接转发，界面进度就会倒退。因此用：
nLatestCompletedCount =
    qMax(nLatestCompletedCount, nCompletedPacketCount);
始终保留最大的完成数量。

而 m_setCompletedSessions 有两个用途：避免重复的完成请求让界面多次收到“完成”；忽略完成之后才到达的旧进度通知。

这两个 lambda 都以 this 为上下文，正常情况下会在 Manager 所在线程执行，因此这些进度记录也统一由 Manager 所在线程访问。

# 3. QSHaredPointer
`QSharedPointer<T>` 是 Qt 提供的**共享智能指针**：多个地方可以共同持有同一个对象，最后一个持有者释放它时，对象会自动销毁。

你可以先理解为：**帮你管理对象生命周期，避免到处手动判断什么时候 `delete`。**

**1．创建一个共享指针**

你目前的代码：

```cpp
QSharedPointer<QAtomicInt> m_pStopFlag;
```

这里只声明了指针，尚未创建 `QAtomicInt` 对象，默认是空的。

创建对象：

```cpp
m_pStopFlag = QSharedPointer<QAtomicInt>(
    new QAtomicInt(0));
```

也可以在定义时直接创建：

```cpp
QSharedPointer<QAtomicInt> pStopFlag(
    new QAtomicInt(0));
```

此时：

```text
pStopFlag ──→ 一个值为 0 的 QAtomicInt 对象
```

**2．复制指针，共享同一个对象**

```cpp
QSharedPointer<QAtomicInt> pAnotherFlag = pStopFlag;
```

这一步**没有复制 `QAtomicInt` 对象**，只是多了一个共同持有者：

```text
pStopFlag    ──┐
               ├──→ 同一个 QAtomicInt 对象
pAnotherFlag ──┘
```

通过任意一个指针修改，另一个都能访问到同一个对象：

```cpp
pAnotherFlag->storeRelease(1);

const int nValue = pStopFlag->loadAcquire();
//nValue 为 1，因为访问的是同一个原子整数。
```

`->` 的用法与普通指针一样：

```cpp
pStopFlag->storeRelease(1);
```

表示调用它所指对象的成员函数。

**3．它什么时候自动删除对象？**

靠的是**引用计数**，可以理解为“当前还有几个共享指针持有这个对象”。

```cpp
QSharedPointer<QAtomicInt> pFirst(new QAtomicInt(0));
//持有者数量：1

{
    QSharedPointer<QAtomicInt> pSecond = pFirst;
    //持有者数量：2

} //pSecond 离开作用域，持有者数量变回 1。
  //对象还在，因为 pFirst 仍然持有它。

pFirst.clear();
//最后一个持有者释放对象，自动删除 QAtomicInt。
//pFirst 自身变为空指针。
```

所以，**一个共享指针销毁，不代表对象马上销毁；最后一个共享指针释放时才销毁。**

常见操作：

| 写法 | 作用 |
|---|---|
| `pPointer->SomeFunction()` | 调用所指对象的方法 |
| `pPointer.isNull()` | 判断是否为空 |
| `pPointer.clear()` | 放弃自己对对象的持有 |
| `pPointer.data()` | 取得普通指针；不会转移所有权 |

**4．为什么我们的 Store 和 Session 要用它？**

因为停止标记需要被多个对象共同持有：

```text
Store.m_pStopFlag     ──┐
Session A.m_pStopFlag ──┼──→ 同一个停止标记
Session B.m_pStopFlag ──┘
```

构造 Session 时：

```cpp
ReliableReceiveSession::ReliableReceiveSession(
    const SReliableFileMetadata &stMetadata,
    const QString &strOutputDirectory,
    const QSharedPointer<QAtomicInt> &pStopFlag)
    : m_pStopFlag(pStopFlag)
{
    //……
}
```

关键就是：

```cpp
m_pStopFlag(pStopFlag)
```

它复制共享指针，让这个 Session 也成为停止标记的持有者。

即使 Store 先释放了自己的那份指针，只要 Session 仍然持有，停止标记就不会提前销毁。

同理：

```cpp
QSharedPointer<ReliableReceiveSession> m_pSession;
```

让多个连接共同持有同一个文件会话。某个连接断开并释放指针，其他连接仍然可以继续使用这个 Session。

**最后记住两个注意点：**

- 对象交给 `QSharedPointer` 管理后，不要再手动 `delete pPointer.data()`。
- 共享的是生命周期，**不会自动保护对象内部的数据**。Session 的位图和计数仍然需要互斥锁；停止标记能安全跨线程读写，是因为它本身是 `QAtomicInt`。

# 4. expilict修饰词的作用

`explicit` 用来**阻止构造函数被用于隐式类型转换**，要求你明确地构造对象。

例如：

```cpp
class Number
{
public:
    Number(int nValue)
    {
    }
};
```

没有 `explicit` 时，这样也能写：

```cpp
Number oNumber = 10;
```

编译器会通过 `Number(int)`，把整数 `10` 隐式转换成一个 `Number` 对象。

加上后：

```cpp
explicit Number(int nValue)
{
}
```

就必须明确构造：

```cpp
Number oNumber(10);    //可以
Number oNumber{10};    //可以

Number oNumber = 10;   //报错，不允许隐式转换
```

你现在的代码：

```cpp
explicit ReliableTcpServer(QObject *pParent = nullptr);
```

表示：**不能把一个 `QObject*` 隐式转换成 `ReliableTcpServer` 对象。** 正常创建对象不受影响：

```cpp
ReliableTcpServer oServer;       //可以，使用默认参数 nullptr
ReliableTcpServer oServer(this); //可以，明确传入父对象

auto pServer = new ReliableTcpServer(this); //也可以
```

所以这里加 `explicit`，主要是在表达接口意图：**传入父对象指针是在创建服务器对象，不应该被当成普通的自动类型转换。**

# 5. 模型和视图

```cpp
// 创建模型和视图，通过 setModel 建立关联。
PagedTableModel* pModel = new PagedTableModel(this);
QTableView* pTable = new QTableView(this);
pTable->setModel(pModel);
```

这三行代码分别完成了数据模型的创建、界面视图的创建，以及二者之间的关联。

要理解为什么 Qt 要将模型和视图分开，最好先理解不分开会产生什么问题。

## **一、什么是模型和视图？**

![模型与视图关系](图片素材/Qt模型视图-01-模型与视图关系.svg)

### **1. Model（模型）**

模型负责管理数据，以及定义外部如何访问和修改数据。

例如，你的 `PagedTableModel` 通常会继承 `QAbstractTableModel`：

```cpp
class PagedTableModel : public QAbstractTableModel
{
    // ...
};
```

它主要负责回答以下问题：

- 当前有多少行数据？
- 当前有多少列数据？
- 第 i 行、第 j 列的数据是什么？
- 数据如何修改？
- 如何加载下一页数据？
- 数据发生变化后，如何通知外部？

模型不需要关心这些数据最终是以表格、列表还是其他形式显示出来的。

### **2. View（视图）**

`QTableView` 是 Qt 提供的表格视图组件，主要负责界面展示和用户交互，例如绘制表格、调整列宽、滚动页面、选择单元格等。具体的单元格绘制和编辑通常由 Delegate（委托）协助完成。

**QTableView 不负责维护实际的业务数据，而是通过模型提供的接口获取数据。**

## **二、如果模型和视图不分开，会怎么样？**

Qt 中有一个非常典型的对比，就是 `QTableWidget` 和 `QTableView`。

### **方式一：使用 QTableWidget**

```cpp
QTableWidget* pTable = new QTableWidget(this);

pTable->setRowCount(2);
pTable->setColumnCount(3);

pTable->setItem(0, 0, new QTableWidgetItem("张三"));
pTable->setItem(0, 1, new QTableWidgetItem("22"));
pTable->setItem(0, 2, new QTableWidgetItem("95"));

pTable->setItem(1, 0, new QTableWidgetItem("李四"));
pTable->setItem(1, 1, new QTableWidgetItem("23"));
pTable->setItem(1, 2, new QTableWidgetItem("90"));
```

这种写法非常直观，直接向表格控件中填充数据。

不过，假设你的业务层本身已经存在一个数据结构：

```cpp
struct Student
{
    QString name;
    int age;
    int score;
};

QVector<Student> students;
```

那么你就需要将 `students` 中的数据逐个转换成 `QTableWidgetItem`，再放入表格中。

![业务数据与表格数据同步](图片素材/Qt模型视图-02-业务数据与表格数据同步.svg)

业务数据和表格内部数据可能各自保存一份，需要额外维护同步关系。

例如，当张三的成绩从 95 变成 100 时：

```cpp
students[0].score = 100;

// 还需要同步修改界面
pTable->item(0, 2)->setText("100");
```

如果忘记执行第二行，业务数据和界面显示的数据就不一致了。

严格来说，`QTableWidget` 内部也使用了 Model/View 架构，只不过 Qt 将内部模型封装起来了，向开发者提供的是基于 Item 的操作接口。

### **方式二：使用 QTableView + Model**

采用模型和视图分离的方式后，可以直接让模型管理 `students`。

```cpp
class StudentModel : public QAbstractTableModel
{
private:
    QVector<Student> students;

public:
    int rowCount(const QModelIndex& parent = QModelIndex())
        const override
    {
        return parent.isValid() ? 0 : students.size();
    }

    int columnCount(const QModelIndex& parent = QModelIndex())
        const override
    {
        return parent.isValid() ? 0 : 3;
    }

    QVariant data(const QModelIndex& index,
                  int role = Qt::DisplayRole) const override
    {
        if (!index.isValid() || role != Qt::DisplayRole)
            return QVariant();

        const Student& student = students[index.row()];

        switch (index.column())
        {
            case 0: return student.name;
            case 1: return student.age;
            case 2: return student.score;
        }

        return QVariant();
    }
};
```

这样，`QTableView` 就可以直接通过 `data()` 接口访问模型中的数据，而不需要你为每一个单元格创建一个 `QTableWidgetItem`。

## **三、setModel() 之后，Qt 内部是怎么工作的？**

```cpp
pTable->setModel(pModel);
```

这行代码并不是将模型中的所有数据复制到视图中，而是**建立视图与模型之间的数据访问关系和变更通知机制**。

当 `QTableView` 需要绘制界面时，其工作过程大致如下：

![视图请求模型数据](图片素材/Qt模型视图-03-视图请求模型数据.svg)

示意：视图主动向模型请求数据，实际调用顺序和次数由 Qt 决定。

由于 `QAbstractTableModel` 定义了统一的虚函数接口，所以 `QTableView` 根本不需要知道你的 `PagedTableModel` 内部是如何实现的。

你的数据可以来自：

- QVector 或 std::vector
- 本地文件
- SQLite 数据库
- 网络服务器
- 分页缓存

只要模型正确实现了相应的接口，`QTableView` 就能够正常工作。

这里实际上也体现了 C++ 中的**多态、接口抽象和面向接口编程**。

## **四、模型和视图分离的核心好处**

### **1. 降低数据层与界面层之间的耦合**

假设你最开始使用 `QVector` 存储数据：

```cpp
QVector<Student> students;
```

后来由于数据量太大，需要改成 SQLite 数据库。

你只需要修改 Model 内部的数据获取逻辑，View 层的代码仍然是：

```cpp
pTable->setModel(pModel);
```

反过来，如果你想改变界面的展示方式，也不需要修改底层的数据管理逻辑。

两者可以相对独立地开发、维护和测试。

### **2. 同一个模型可以对应多个视图**

这是 Qt Model/View 架构非常重要的一个优势。

```cpp
PagedTableModel* pModel = new PagedTableModel(this);

QTableView* pTable1 = new QTableView(this);
QTableView* pTable2 = new QTableView(this);
QListView* pList = new QListView(this);

pTable1->setModel(pModel);
pTable2->setModel(pModel);
pList->setModel(pModel);
```

QTableView 1

表格展示

QTableView 2

另一表格

QListView

列表展示

![多视图共享模型箭头](图片素材/Qt模型视图-04-多视图共享模型箭头.svg)

**PagedTableModel**

统一管理数据

三个视图共用同一个模型，不需要分别维护三份业务数据。其中 `QListView` 可以通过 `setModelColumn()` 指定显示模型中的哪一列。

### **3. 通过信号槽机制实现界面自动更新**

这是 Qt 模型和视图分离后非常实用的一个功能。

假设在 Model 中定义一个修改成绩的函数：

```cpp
void StudentModel::updateScore(int row, int score)
{
    students[row].score = score;

    QModelIndex idx = index(row, 2);

    emit dataChanged(idx, idx, {Qt::DisplayRole});
}
```

这里的 `dataChanged()` 是 `QAbstractItemModel` 提供的信号。

当模型发出这个信号后，所有关联的视图都会收到通知，并重新获取相应的数据。

你不需要手动调用每一个表格的更新函数。

交互演示：修改 Model 中的数据

**StudentModel**

**95**

0 分

100 分

emit dataChanged()

QTableView 1

| 姓名 | 成绩 |
| --- | --- |
| 张三 | 95 |
| 李四 | 90 |

QTableView 2

| 姓名 | 成绩 |
| --- | --- |
| 张三 | 95 |
| 李四 | 90 |

重置数据

拖动滑块修改模型中的成绩，两个视图会同步更新。

当然，Qt 并不能自动感知 `QVector` 内部的数据变化，仍然需要 Model 正确发出相应的通知。

常见的通知接口有：

| 接口 | 作用 |
| --- | --- |
| `dataChanged()` | 通知已有数据发生修改 |
| `beginInsertRows()` / `endInsertRows()` | 通知插入行 |
| `beginRemoveRows()` / `endRemoveRows()` | 通知删除行 |
| `beginResetModel()` / `endResetModel()` | 通知模型整体重置 |
| `headerDataChanged()` | 通知表头数据变化 |

### **4. 降低大规模数据展示的开销**

这应该是你当前代码中使用 `PagedTableModel` 最值得关注的地方。

假设现在有 100 万行数据，每行有 10 列。

使用 `QTableWidget` 完整填充数据时，可能需要创建 1000 万个 `QTableWidgetItem` 对象，产生较大的内存占用和初始化开销。

而使用 `QTableView + QAbstractTableModel` 时，视图通常按需请求当前展示区域所需要的数据，不需要为所有单元格提前创建独立的 Item 对象。

假设总数据量为 100 万行

**QTableWidget**

![全量Item示意](图片素材/Qt模型视图-05-全量Item示意.svg)

完整填充时，为全部单元格创建 Item 对象。

**QTableView**

![按需访问示意](图片素材/Qt模型视图-06-按需访问示意.svg)

按需访问模型数据，重点处理当前可见区域。

当前可见区域（示意）

需要注意的是，`QTableView` 的按需展示并不意味着 Model 会自动分页加载数据。真正的分页、延迟加载、缓存管理，仍然需要你在 Model 中实现。

### **5. 方便实现排序、过滤等扩展功能**

Qt 还提供了 `QSortFilterProxyModel`，可以在 Model 和 View 之间插入一个代理模型。

```cpp
QSortFilterProxyModel* pProxy =
    new QSortFilterProxyModel(this);

pProxy->setSourceModel(pModel);

pTable->setModel(pProxy);

pTable->setSortingEnabled(true);
```

**QTableView**

负责展示

**QSortFilterProxyModel**

负责排序、过滤和索引映射

**PagedTableModel**

负责原始数据管理

这样就可以在不改变原始数据排列顺序的情况下，实现界面上的排序和过滤。

不过，如果 Model 只加载了当前页的数据，代理模型默认也只能对当前暴露的数据进行排序和过滤，而不是对数据库中的全部数据进行操作。


## **五、总结**

你可以从三个层面理解 Qt 的这种设计：

- **软件架构层面：** 职责分离、降低耦合，提高代码的可维护性和可扩展性。
- **C++ 语言层面：** 利用抽象基类、虚函数和多态，实现统一的数据访问接口。
- **Qt 框架层面：** 利用 Model/View/Delegate 架构和信号槽机制，实现数据按需访问、界面同步更新以及数据复用。

最核心的一句话是：

**Model 决定有什么数据，以及如何获取和管理数据；View 决定如何展示数据。二者通过 Qt 定义的标准接口进行通信，而不需要了解对方的具体实现。**
# 6. QSignalBlocker
//QSignalBlocker 是 Qt 提供的一个辅助类，用来临时屏蔽某个对象发出的信号，离开作用域后自动恢复原来的状态。
QSignalBlocker oBlock(m_pPositionBar);

我们这里这样用：
{
    QSignalBlocker oBlock(m_pPositionBar);

    m_pPositionBar->setValue(nPosition);
}
执行顺序是：
1. 创建 oBlock：立即屏蔽 m_pPositionBar 的信号。
2. 执行 setValue()：定位条数值和显示正常变化，但不会发出 valueChanged。
3. 离开 {}：`oBlock` 自动析构，恢复定位条原先的信号屏蔽状态。

# 7. 匿名命名空间
这种写法叫**匿名命名空间**，主要用来放置当前 `.cpp` 文件内部使用的辅助代码。

```cpp
namespace
{
    QString Quote(const QString &strName)
    {
        // ...
    }
}
```

可以记住这几个重点：

**1. 控制名字的作用范围**

这里的 `Quote()` 具有内部链接，不会成为供其他 `.cpp` 直接链接调用的接口。其他 `.cpp` 也可以定义自己的同名 `Quote()`，彼此不会冲突。

**2. 当前文件中可以直接调用**

不需要对象，也不需要写命名空间前缀：

```cpp
QString strSql = QStringLiteral("SELECT COUNT(*) FROM %1")
                    .arg(Quote(strTableName));
```

`namespace` 不是函数，这段定义不会自动执行；真正调用 `Quote()` 时，函数体才运行。

**3. 适合放文件内部的辅助函数和常量**

例如：

```cpp
namespace
{
    constexpr int kMaxColumns = 512;

    // 其他仅供本文件使用的辅助函数……
}
```

通常放在 `.cpp` 的头文件引用之后、各个成员函数实现之前。

**4. 它不属于 `LargeFileStore` 类**

`Quote()` 是普通的非成员函数：

- 没有 `this`。
- 不能直接访问 `LargeFileStore` 的私有成员。
- 需要的数据通过参数传入。

**5. 与具名命名空间的区别**

| 写法 | 主要用途 |
|---|---|
| `namespace SqlUtils { ... }` | 为相关代码分组，通常通过 `SqlUtils::函数名` 访问 |
| `namespace { ... }` | 隐藏当前文件内部的实现细节，本文件中直接调用 |

在这里，`Quote()` 只负责处理传入的名称，其他文件不需要知道它，因此放在匿名命名空间中合适。
