# 调试案例：Windows DLL 中的异步日志在程序退出时丢失或卡死

整理日期：2026-11-10

本文根据一次技术交流整理，说明问题起因、修复思路，以及 Linux、MinGW 和静态库下的区别。示例用于解释机制，不是对实际工程的复现报告。

## 1. 问题背景

日志库 dlog 以 Windows DLL 形式提供服务，使用一个 LogManager 单例管理日志队列和后台 Worker 线程。

正常运行时：

```text
业务线程调用日志接口
    → 日志进入内存队列
    → Worker 从队列取出日志
    → 写入文件
```

这是异步日志：日志接口返回通常只说明日志已经入队，并不代表已经写入文件。

设计上，LogManager 的析构函数调用 stop()：停止接收或协调停止生产日志，通知 Worker 处理剩余队列，刷新必要的输出缓冲，等待 Worker 正常退出。

原来的 GetInstance() 定义在 DLL 的 .cpp 中：

```cpp
// 原方案：位于 dlog DLL 的 .cpp 中
LogManager& LogManager::GetInstance()
{
    static LogManager manager;
    return manager;
}
```

这个局部静态对象由 DLL 管理其生命周期。问题表现为：程序运行期间日志正常，退出时尾部日志可能丢失，某些情况下退出卡住。

## 2. 起因：负责收尾的对象执行得太晚

本例的关键不是 static 对象不会析构，而是析构时，它依赖的 Worker 可能已经被系统终止。

在 MSVC 的常规 DLL/CRT 启动与退出机制中，DLL 的静态对象析构和在该 DLL 中登记的 atexit 回调，会在 DLL 退出处理阶段执行。

从 main() 返回等正常退出路径，大致顺序如下：

```text
main() 返回
    → EXE 执行自己的 CRT 收尾、静态对象析构和退出回调
    → 进入 Windows ExitProcess
    → 系统终止除调用线程外的其他线程，包括日志 Worker
    → 向 DLL 发送 DLL_PROCESS_DETACH
    → DLL 的 CRT 执行收尾
    → LogManager 析构，调用 stop()
```

此时再请求 Worker 排空队列，已经太晚了。

需要区分：Worker 是进程中的线程，并不是“DLL 独有的线程”；Windows 终止的是进程中的其他线程，而 DLL 的收尾通知发生在这之后。

可能产生两类结果：

- **尾部日志丢失**：Worker 被终止时，内存队列中仍有未处理的日志。
- **退出死锁**：Worker 被终止时持有某个锁，后续 stop()、刷新或其他 DLL 收尾代码又尝试获取该锁。

即使 join() 返回，也不能证明队列已经排空。线程结束与业务工作完成是两件事。

依据：[Microsoft：ExitProcess](https://learn.microsoft.com/en-us/windows/win32/api/processthreadsapi/nf-processthreadsapi-exitprocess)、[Microsoft：DLL 与 CRT 的运行库行为](https://learn.microsoft.com/en-us/cpp/build/run-time-library-behavior)。

## 3. 为什么在 DLL 中增加 atexit 回调仍不够

如果仍然在 DLL 内注册 atexit 回调，再从回调调用 stop()，并没有把收尾提前到 EXE 的正常退出阶段。

MSVC 的 DLL atexit 回调会在 DLL 收到 DLL_PROCESS_DETACH 后执行。因此，在本例中只是换了一种收尾入口，没有解决“Worker 已先被终止”的时序问题。

依据：[Microsoft：atexit 的 DLL 特定行为](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/atexit)。

## 4. 本次解决办法：把实例的生命周期交给 EXE

针对“业务代码在 EXE 中通过 GetInstance() 获取日志管理器”的用法，调整如下：

1. 将 GetInstance() 的定义和局部静态对象放到头文件。
2. 取消 LogManager 的类级 dllexport/dllimport。
3. GetInstance() 本身不再标记为从 DLL 导入或导出。
4. 对需要跨 DLL 调用的方法逐个保留导入导出标记，析构函数也保留。
5. 如果构造函数仍定义在 DLL 的 .cpp 中，也需要导出，供 EXE 创建实例时调用。

示意代码：

```cpp
// LogManager.h
// DLOG_API 在构建 DLL 时为 dllexport，在使用 DLL 时为 dllimport。
class LogManager
{
public:
    // 定义在类体内，隐式 inline；此方法不使用 DLOG_API。
    static LogManager& GetInstance()
    {
        static LogManager manager;
        return manager;
    }

    DLOG_API ~LogManager();
    DLOG_API void stop();

    LogManager(const LogManager&) = delete;
    LogManager& operator=(const LogManager&) = delete;

private:
    DLOG_API LogManager(); // 假设实现仍位于 DLL 中
};
```

```cpp
// LogManager.cpp，仍编译进 DLL
LogManager::~LogManager()
{
    stop();
}
```

如果将定义写在类体外但仍放在头文件，需要显式使用 inline，避免多个翻译单元产生重复定义。

对于 EXE 内的这个实例，预期退出顺序变为：

```text
main() 返回
    → EXE 的 CRT 调用 LogManager 析构
    → stop() 通知仍然存活的 Worker 排空队列
    → 等待 Worker 正常退出
    → EXE 收尾继续
    → 进入 ExitProcess
    → DLL 收尾
```

析构函数的机器代码可以继续位于 DLL 中。决定何时调用析构的关键，是实例的析构登记归哪个模块管理，而不是析构函数的代码存放在哪里。

## 5. 为什么不能只把 GetInstance() 搬到头文件

在 MSVC 下，如果整个类仍带有 dllexport/dllimport，GetInstance() 也会受到类级声明影响。

MSVC 的导入内联函数，即使在调用处展开，其局部静态数据也会与 DLL 共享同一个身份。因此，“函数写进头文件”不自动等于“静态对象由 EXE 管理”。

本次调整必须同时处理函数定义位置和导入导出声明，确保 EXE 使用的是本模块的实例及析构登记。

依据：[Microsoft：带 dllexport/dllimport 的内联函数](https://learn.microsoft.com/en-us/cpp/cpp/defining-inline-cpp-functions-with-dllexport-and-dllimport)。

## 6. Linux 下会不会发生

在常见 GCC/glibc 的 Linux 环境中，正常退出通常没有本例这条“先终止其他线程，再执行共享库析构”的问题链。

```text
main() 返回
    → 执行退出回调、静态对象析构和共享库收尾
    → LogManager 可以通知仍在运行的 Worker，并等待其结束
    → 最后通过 exit_group 结束进程中的剩余线程
```

glibc 的 exit() 先执行退出处理，最后调用 _exit()；Linux 下该 _exit() 实现使用 exit_group。因此，LogManager 定义在 .so 的 .cpp 中，并不意味着它必然在其他线程被终止之后才析构。

这不代表 Linux 上异步日志一定安全：静态对象析构依赖顺序错误、收尾期间继续提交日志、未排空队列，或者 dlclose() 时线程仍在执行库中代码，都可能产生其他问题。

也不能把 Windows 的头文件方案直接当成 Linux 的模块隔离方案；ELF 符号绑定、可见性和工具链配置会影响跨模块实例是否共享。

依据：[glibc：exit.c](https://github.com/bminor/glibc/blob/master/stdlib/exit.c)、[glibc：Linux _exit.c](https://github.com/bminor/glibc/blob/master/sysdeps/unix/sysv/linux/_exit.c)。

## 7. MinGW 下会不会发生

MinGW 生成的 Windows 程序仍然遵循 Windows 的进程退出机制，不能因为换了编译器就避开 ExitProcess 的顺序。

MinGW-w64 的 DLL 启动代码也在 DLL_PROCESS_DETACH 阶段执行退出回调和全局析构。因此，如果 LogManager 仍在该阶段才停止 Worker，就存在同样的风险。

但修复细节不能完全照搬 MSVC：GCC 对内联函数的 dllimport 处理与 MSVC 有区别。实际实例归属需要结合编译器版本、符号导出和链接配置确认。

依据：[MinGW-w64：crtdll.c](https://github.com/mingw-w64/mingw-w64/blob/master/mingw-w64-crt/crt/crtdll.c)、[GCC：Microsoft Windows Attributes](https://gcc.gnu.org/onlinedocs/gcc/Microsoft-Windows-Attributes.html)。

## 8. 静态库会不会发生

静态库是供链接器使用的目标文件集合，没有独立的运行时卸载阶段。关键是日志实现最终链接到了哪里。

| 构建方式 | 对本例的影响 |
| --- | --- |
| 日志静态库直接链接进 Windows EXE | Manager 随 EXE 收尾，通常可以在 ExitProcess 前停止 Worker |
| 日志静态库链接进某个 Windows DLL | Manager 随该 DLL 收尾，原来的风险仍可能存在 |
| 日志代码位于 MinGW 构建的 Windows DLL | 仍受 Windows 退出顺序影响 |
| 日志代码位于 Linux .so，正常退出且使用常见 glibc 路径 | 通常没有本例这条退出顺序问题链 |

Windows 下还应区分两种 .lib：真正的静态库包含实现；DLL 的导入库用于链接 DLL 接口。项目链接了 .lib，并不证明实现已经进入 EXE。

另外，静态链接日志库与静态链接 CRT 是两个维度。仅把 MSVC 的 /MD 改成 /MT，不能让 DLL 的退出通知提前发生。

依据：[Microsoft：创建与使用静态库](https://learn.microsoft.com/en-us/cpp/build/walkthrough-creating-and-using-a-static-library-cpp)。

## 9. 修复的边界与验证重点

头文件方案有一个重要代价：多个 Windows DLL 都使用这个未导出的 GetInstance() 时，可能各自创建实例。原本的“进程级单例”可能变成“模块级单例”；DLL 内的实例也仍需考虑自身收尾时机。

因此，不能只看 EXE 能否正常退出，还要确认：

- EXE 和各 DLL 是否实际拿到同一个 Manager；可以比较返回地址。
- 析构及 stop() 是否在 Worker 仍然存活时执行。
- stop() 是否完成排空、必要的输出刷新和等待，而不只是设置停止标志。
- 停止过程中是否仍有业务线程提交日志，或其他静态对象在日志系统销毁后继续记录日志。
- DLL 是否可能在 Manager 析构前被提前卸载。

可用连续编号日志反复执行“写入后立即正常退出”，检查文件尾部编号和总数，并观察析构、Worker 完成与 DLL 退出的先后顺序。

这里的“写入文件”也不等同于断电后数据一定持久化；是否需要 FlushFileBuffers 或 fsync 是另一个需求。

如果需要跨模块、跨平台地明确控制时序，可以由主程序在工作线程停止产生日志后、退出运行库收尾前调用 shutdown()/stop()，析构再做幂等兜底。这样需要业务侧配合，不是本次“仅调用 GetInstance()、自动析构”的原方案。

本方案依赖正常退出路径；直接调用 ExitProcess、_Exit、强制结束进程或崩溃，都不能依赖同样的 EXE 自动析构流程保证日志完整。

## 10. 本次交流结论

问题的本质是：异步任务的收尾必须发生在它依赖的后台线程仍能工作的阶段。

本案例通过改变静态实例及其析构登记的模块归属，把 EXE 使用的 LogManager 的清理提前到 EXE 的 CRT 收尾阶段，避免等到 Windows 已经终止 Worker 后再尝试排空队列。

以上结论依据平台文档和运行库源码整理，尚未针对实际 dlog 工程做编译、运行或退出压力测试。
