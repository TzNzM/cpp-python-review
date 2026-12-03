1、map 和 unordered_map 的底层结构及平均查找复杂度分别是什么？
map 通常基于平衡二叉搜索树，元素按 key 有序，查找、插入、删除通常为 O(log n)。

unordered_map 基于哈希表，元素无序，平均查找、插入、删除为 O(1)，
哈希冲突严重时最坏可能退化为 O(n)。
平均查找复杂度都是O（1）
2、m[key] 访问不存在的 key 会发生什么？
如果 key 不存在，operator[] 会创建这个 key，
并将 value 初始化为 mapped_type 的默认值，然后返回该 value 的引用。
3、find()、count()、at() 在访问不存在 key 时有什么区别？
find(key):
    找到 -> 返回指向元素的迭代器
    找不到 -> 返回 end()
    不会创建新 key

count(key):
    找到 -> 1
    找不到 -> 0
    不会创建新 key

at(key):
    找到 -> 返回 value 的引用
    找不到 -> 抛出 std::out_of_range
    不会创建新 key
4、insert() 插入重复 key 时会怎样？
插入新 key -> 插入成功
插入已存在的 key -> 插入失败，原来的 value 保持不变
5、为什么 map 的键不能通过迭代器修改？
map 的元素类型类似于：

std::pair<const Key, T>

key 被设计为 const，不能通过迭代器修改。
因为 map 依赖 key 维护有序结构；如果 key 被随意修改，
元素可能出现在错误的位置，破坏树的排序性质。

unordered_map 也不能直接修改 key，因为修改 key 后可能需要重新计算哈希值，
并且元素可能应该被放到另一个桶中，从而破坏哈希表结构。


1. 三种写法的区别
假设 map.keys() 返回的是一个包含字符串的容器。
写法	是否拷贝元素	能否修改元素	性能
auto key	是	可以修改副本	可能有拷贝开销
auto& key	否	可以修改原元素	通常更高效
const auto& key	否	不可以通过引用修改	通常更高效且安全

第一种：auto key
for (auto key : keys) {
    cout << key << " ";
}


每次循环都会将容器中的元素拷贝一份，赋值给 key。

例如：
vector<string> keys = {"a", "b", "c"};

for (auto key : keys) {
    key = "hello";
}


执行结束后：
keys = {"a", "b", "c"};


因为修改的是副本，不会影响原容器。
第二种：auto& key
for (auto& key : keys) {
    key = "hello";
}


这里的 key 是原元素的引用，不会发生元素拷贝。

执行结束后：
keys = {"hello", "hello", "hello"};


因为你直接修改了原容器中的元素。
第三种：const auto& key
for (const auto& key : keys) {
    cout << key << " ";
}


这种写法：
- auto：自动推导元素类型。
- &：通过引用访问元素，避免拷贝。
- const：禁止通过该引用修改元素。
例如：
for (const auto& key : keys) {
    key = "hello"; // 编译错误！
}


2. 为什么一般推荐 const auto&？
假设你有一个很大的字符串：
vector<string> data = {
    "This is a very long string...",
    "Another very long string..."
};


使用 auto：
for (auto str : data) {
    cout << str;
}


每次循环都需要构造一个新的 string 对象，可能涉及内存分配和字符复制。

使用 const auto&：
for (const auto& str : data) {
    cout << str;
}


不需要复制字符串，直接读取原对象。

因此，当你只需要读取元素、不需要修改时，const auto& 通常是更好的选择。

4. 最后给你一个实用的记忆方法
- auto：我要一个自己的副本。
- auto&：我要直接操作原对象。
- const auto&：我要读取原对象，但不修改它。