# 调试案例：遍历哈希表时增删 key 的风险与安全写法

整理日期：2026-11-10

本文整理本次交流中的问题：为什么不建议在 for 循环中增删哈希表的 key？如果业务确实需要，怎样安全删除或插入？重点补充 C++ unordered_map 插入、rehash 与 reserve 的细节。

## 1. 问题起因：遍历状态与容器结构同时发生变化

循环不是每次都从头重新寻找下一个元素。迭代器会保存“当前在哪里，以及如何前进”的状态。增删元素可能破坏这个状态，也可能改变本轮实际处理的元素集合。

需要先纠正原文中的两个说法：

- 扩缩容通常改变的是桶位置，而不是 key 的哈希值。例如用 hash(key) % bucket_count 定位，桶数量改变后，同一个哈希值可能映射到另一个桶。
- 不扩缩容也可能有问题。删除当前元素就可能使当前迭代器失效；并不是所有哈希表删除时都会缩容。

“遍历就是扫描底层 table 数组”也只是某些实现的简化模型。具体实现可能还使用节点链、独立的遍历结构等，不能据此推断所有语言的遍历行为。

| 操作 | 可能的风险 |
| --- | --- |
| 删除当前项 | 当前迭代器指向已不存在的元素 |
| 插入触发 rehash | 迭代器失效，桶组织与遍历顺序改变 |
| 插入未触发 rehash | 迭代器可能有效，但新增元素是否在本轮被访问仍需要明确 |
| 删除尚未访问的项 | 本次实际处理的元素集合改变 |

C++ 使用失效迭代器可能产生未定义行为；Python 遍历字典视图时增删条目可能抛 RuntimeError，或不能遍历全部条目。

因此，应分别考虑两个问题：迭代器是否仍然有效，以及本轮究竟应该处理哪些元素。

## 2. C++：安全删除当前元素

对于 std::unordered_map，erase 只使被删除元素的迭代器和引用失效。可以用 erase 返回的下一个迭代器继续遍历：

```cpp
for (auto it = m.begin(); it != m.end(); ) {
    if (it->second < 0) {
        it = m.erase(it);
    } else {
        ++it;
    }
}
```

删除分支已经拿到下一个位置，不再额外递增；未删除时才执行 ++it。

下面这种写法有风险：

```cpp
// 错误示例：删除当前项后，循环仍会递增已经失效的 it。
for (auto it = m.begin(); it != m.end(); ++it) {
    if (it->second < 0) {
        m.erase(it);
    }
}
```

普通范围 for 也隐藏着迭代器递增操作，因此不能直接在其中删除当前项后继续循环。

## 3. C++：遍历时插入为什么更复杂

以下示例使用标准 std::unordered_map，不代表其他 flat hash map 或第三方容器也有相同保证。C++ 示例默认已包含所需的 unordered_map、vector、utility、cstddef 等头文件。

### 3.1 插入为什么可能触发 rehash

unordered_map 有三个相关量：

```text
size()            元素数量 N
bucket_count()    桶数量 B
max_load_factor() 最大负载因子 z

load_factor() = N / B
```

元素过多时，需要增加桶并重新组织元素，也就是 rehash。标准给出了插入不使迭代器失效的保证条件：

```text
N + n <= z × B
```

其中 n 是此次实际新增的元素数量。向 unordered_map 插入重复 key，未新增元素时，n 为 0。

例如有 8 个桶，最大负载因子为 1.0，已经有 8 个元素，再插入一个新 key 就不再满足上述条件。不能假设原迭代器仍然有效；通常实现会增加桶数并 rehash。不要依赖某次运行中碰巧观察到的行为。

### 3.2 范围 for 也会持有迭代器

```cpp
// 风险示例：插入可能 rehash。
for (const auto& entry : m) {
    m.emplace(entry.first + 100, entry.second);
}
```

可以把范围 for 简化理解为：

```cpp
auto it = m.begin();
auto last = m.end();
for (; it != last; ++it) {
    const auto& entry = *it;
    // 循环体
}
```

如果循环体中的插入触发 rehash，后面的 ++it 或迭代器比较就不能再依赖原有有效性。

即使把 entry 改成按值复制，也只是复制了当前元素，不能保护循环内部保存的迭代器。

### 3.3 迭代器失效，不代表元素引用也失效

标准 unordered_map 的 rehash 不会使已有元素的指针和引用失效，但会使迭代器失效。

```text
元素引用：我引用的是哪一个元素。
迭代器：我当前在哪个遍历位置，怎样继续前进。
```

所以，插入后还能读取 entry.second，并不能证明后续循环安全。元素还在，但循环的遍历状态可能已经失效。

删除该元素则是另一回事：指向被删除元素的指针和引用也会失效。

### 3.4 reserve 应该怎样计算、何时调用

reserve 的参数是希望能够容纳的元素总数，不是“额外增加多少个元素”，也不是桶数量。

```cpp
const std::size_t max_new = 100;
m.reserve(m.size() + max_new);

// reserve 之后再获取迭代器。
auto it = m.begin();
```

假设原有 200 项，最多新增 100 项，应该准备总量 300，而不是只调用 reserve(100)。

reserve 按当前最大负载因子准备足够的桶，效果相当于按照 ceil(目标元素数 / max_load_factor()) 请求 rehash；实现可以分配更多桶。

要用它保证后续插入的迭代器有效性，需要同时满足：

1. 在取得本轮要使用的迭代器之前调用 reserve；调用本身可能重建桶结构，不要继续使用调用前保存的迭代器。
2. 迭代期间实际元素总数不超过准备的上限。
3. 不在中途降低 max_load_factor，破坏容量计算的前提。
4. 不在循环中显式调用 rehash、reserve 等可能使迭代器失效的操作，也不删除当前迭代器指向的项。

如果需要自定义最大负载因子，先设置它，再 reserve，再获取迭代器。

### 3.5 reserve 只解决有效性，不提供遍历快照

即使确保没有 rehash，也不能把 unordered_map 的遍历当作“循环开始时所有元素的固定名单”。

假设开始只有 A、B、C 三项，在访问 B 时插入 X。X 可能接入尚未走过的遍历路径，也可能接入已经走过的部分。不能依赖它必定被访问，或必定不会被访问。

这里不是说所有行为都成了未定义行为：在满足迭代器有效性条件时，继续遍历可以是合法的；缺少的是“新增项是否参与本轮”的可移植保证。

下面的例子限制最多进行三次插入尝试，也预留了三项容量，展示如何控制迭代器风险：

```cpp
std::unordered_map<int, int> m{{1, 10}, {2, 20}, {3, 30}};

const std::size_t max_new = 3;
m.reserve(m.size() + max_new);

std::size_t attempts = 0;
for (auto it = m.begin();
     it != m.end() && attempts < max_new;
     ++it) {
    const int new_key = it->first + 100;
    const int new_value = it->second;
    m.emplace(new_key, new_value);
    ++attempts;
}
```

这个例子保证新增项不超过三项，但不保证三次处理的就是原来的 1、2、3。它不是“给每个原始 key 添加一个对应副本”的正确通用方案。

如果业务要求处理完所有原始元素，又希望插入的新项也不断参与处理，新增数量甚至可能突破最初估计，最终再次触发 rehash。应把待处理任务显式放入队列，并单独控制去重与结束条件。

### 3.6 需求一：只根据原有项生成新项——延迟插入

这是更容易维护的写法。先读取原 map 并生成待插入数据，结束遍历后再统一插入。

```cpp
std::unordered_map<int, int> m{{1, 10}, {2, 20}, {3, 30}};
std::vector<std::pair<int, int>> pending;

for (const auto& [key, value] : m) {
    pending.emplace_back(key + 100, value);
}

for (const auto& [key, value] : pending) {
    m.emplace(key, value);
}
```

这个具体例子会生成 101、102、103 三项。本轮生成依据只来自原 map。

第二轮即使发生 rehash，也不会影响 pending 的遍历。reserve 可作为性能优化，但不再是正确性的前提。

如果生成的 key 已存在，emplace 保留旧值；若业务要求覆盖，应选择 insert_or_assign（C++17）等对应接口。冲突策略应明确。

### 3.7 需求二：必须立即插入，但只遍历原 key——复制 key

```cpp
std::unordered_map<int, int> m{{1, 10}, {2, 20}, {3, 30}};
std::vector<int> keys;
keys.reserve(m.size());

for (const auto& [key, value] : m) {
    keys.push_back(key);
}

for (int key : keys) {
    const int value = m.at(key);
    m.emplace(key + 100, value);
}
```

第二轮的迭代器属于 keys，修改 m 不会破坏 keys 的遍历。m 即使 rehash，也不影响这条遍历路径。

复制 key 不是复制 value：如果前面的操作修改了原 key 对应的 value，后续读取的是修改后的值。需要固定原始值时，可以复制键值对，或使用上一节的延迟插入。

若循环还可能删除其他原始 key，读取前用 find 检查是否仍存在，不能直接假定 at 一定成功。

### 3.8 m[key] 也可能偷偷插入

```cpp
int value = m[unknown_key];
```

在标准 unordered_map 中，如果 unknown_key 不存在，operator[] 会创建该项，int 的初始值为 0。它看似读取，实际上可能改变 size 并触发 rehash。

只想查询时：

```cpp
auto found = m.find(key);
if (found != m.end()) {
    // 使用 found->second；该查询本身不会插入。
}
```

确定 key 必须存在时也可以使用 at(key)，不存在会抛 out_of_range，不会自动插入。

如果只是修改当前已有元素的 value，可以直接通过当前引用更新：

```cpp
for (auto& [key, value] : m) {
    value += 1;
}
```

这里没有新增或删除 key。也不要通过其他别名或回调在循环体中间接执行结构修改。

## 4. Python：快照、延迟修改与重建

### 4.1 复制 key，再修改原字典

```python
d = {"a": 10, "b": -2, "c": -3}

for k in list(d):
    if d[k] < 0:
        del d[k]
```

循环遍历独立列表，原字典的结构变化不影响列表。新增 key 也不会加入该列表。

d.keys() 是动态视图，不是快照。如果还会删除其他 key，后续快照中的 key 可能已不存在，需要先检查 k in d。

### 4.2 先收集，再统一增删

```python
to_delete = [k for k, v in d.items() if v < 0]

for k in to_delete:
    del d[k]
```

插入同理：先生成待添加的键值对，原字典遍历结束后再 update。

### 4.3 只需要过滤结果时重建字典

```python
d = {k: v for k, v in d.items() if v >= 0}
```

右侧读取旧字典，完成后才把变量 d 绑定到新字典。注意这是新对象；其他变量若仍引用旧字典，不会自动得到过滤结果。

### 4.4 只修改已有 value

```python
for k in d:
    d[k] += 1
```

在普通 dict 中，只更新已有 key 的值，不增删条目，可以这样处理。不要在循环中顺便创建或删除 key。

## 5. 如何选择

| 业务需求 | 建议写法 |
| --- | --- |
| C++ 删除符合条件的当前项 | it = m.erase(it)，未删除时再 ++it |
| 根据原始键值生成新项 | 先收集到独立容器，遍历完再插入 |
| 必须立即修改原容器，但只访问原 key | 先复制 key，遍历 key 列表 |
| 要固定原始 key 和 value | 复制键值对，或在修改前完成计算 |
| 新增项也要继续处理 | 用显式工作队列，设计去重和终止条件 |
| 已知插入上限，仅需保持 C++ 迭代器有效 | 循环前 reserve 总容量，并遵守上限及失效规则 |
| 只更新已有 value | 直接通过当前引用或已有 key 修改 |

“任何数据结构都不能边遍历边修改”过于绝对。是否安全取决于容器的迭代器规则，以及是否使用它支持的修改方式。

本文示例以单线程或已有适当同步为前提；快照和 reserve 都不是并发读写的同步机制。示例依据文档整理，未在具体工程中编译运行。

## 6. 参考资料

- [C++ 标准草案：无序关联容器、rehash、reserve 及迭代器失效规则](https://eel.is/c++draft/unord.req.general)
- [C++ 标准草案：范围 for 的展开机制](https://eel.is/c++draft/stmt.ranged)
- [C++ 标准草案：unordered_map 的 operator[] 与 at](https://eel.is/c++draft/unord.map.elem)
- [Python 官方文档：字典视图及遍历时修改](https://docs.python.org/3/library/stdtypes.html#dictionary-view-objects)
