
```toc
```


## 锁机制

### synchronized 与 ReentrantLock 区别

**实现层面**
- **synchronized**：JVM 层面的关键字，通过对象头 Mark Word 和 Monitor 实现。
- **ReentrantLock**：JDK 层面的 API，基于 AQS（`AbstractQueuedSynchronizer`）实现。

**锁的释放**
- **synchronized**：自动释放。代码块执行完毕或抛出异常时，JVM 会自动退出 Monitor 并释放锁。
- **ReentrantLock**：**必须手动释放**。需要在 `finally` 块中调用 `unlock()`，否则可能导致死锁。

**公平性**
- **synchronized**：仅支持**非公平锁**，无法指定。
- **ReentrantLock**：支持**公平锁**与**非公平锁**，可通过构造函数 `new ReentrantLock(true)` 指定。

**功能灵活性**
- **synchronized**：功能单一，仅能实现基础的互斥同步。
- **ReentrantLock**：提供高级功能。支持**可中断获取锁**（`lockInterruptibly`）、**尝试非阻塞获取**（`tryLock`）、**超时获取**以及**多条件变量**（`newCondition`）。

**锁状态查询**
- **synchronized**：无法在代码中主动判断锁是否已被占用。
- **ReentrantLock**：可以通过 `isLocked()`、`isHeldByCurrentThread()` 等方法查询锁状态。

**修饰范围**
- **synchronized**：可修饰**方法**（实例/静态）和**代码块**。
- **ReentrantLock**：仅能用于**代码块**（因为是对象操作）。

**性能说明**

在 JDK 1.5 时期，`synchronized` 性能远低于 `ReentrantLock`。但从 JDK 1.6 开始，`synchronized` 引入了偏向锁、轻量级锁等优化，两者性能已非常接近，甚至在部分场景下 `synchronized` 更优。因此，**不应再单纯因为性能原因而盲目选择 `ReentrantLock` **。



### AQS 原理、CAS 机制、JUC 并发工具

**CAS 是底层的原子操作原语**，**AQS 是基于 CAS 实现的一套同步器框架**，而 **JUC 工具则是基于 AQS 等基础构建的、开箱即用的并发组件库**。

CAS（`Compare and Swap`）是一种无锁的原子操作技术，其核心思想是“比较并替换”。CAS 虽然高效，但存在两个主要局限：
- **ABA 问题**：如果变量值从 A 变为 B 又变回 A，CAS 检查时会误以为它从未被修改过。解决方案是引入版本号，例如使用 `AtomicStampedReference`。
- **自旋开销**：如果 CAS 长时间失败，线程会一直循环重试（自旋），消耗 CPU 资源。


AQS（`AbstractQueuedSynchronizer`）是一个用于构建锁和同步器的抽象框架。`ReentrantLock`、`Semaphore`、`CountDownLatch` 等 JUC 工具的内部核心都依赖于它。

它的核心原理可以概括为“一个状态，一个队列”：
- **一个状态（state）**：AQS 内部维护了一个 `volatile int` 类型的成员变量 `state`，用来表示同步状态。例如在 `ReentrantLock` 中，`state=0` 表示锁空闲，`state>0` 表示锁被占用（数值代表重入次数）。
- **一个队列（FIFO）**：当线程尝试获取资源（即修改 `state`）失败时，AQS 会将该线程封装成一个节点（Node），放入一个 FIFO 的线程等待队列中，并通过 `LockSupport.park()` 将其阻塞。当持有资源的线程释放时，会唤醒队列头部的后继节点去竞争资源。

AQS 定义了**独占**（如 `ReentrantLock`）和**共享**（如 `CountDownLatch`）两种资源访问模式，子类只需实现 `tryAcquire` / `tryRelease` 等少数几个方法，即可定义自己的同步逻辑。


JUC（`java.util.concurrent`）是 Java 5 引入的并发工具包，提供了一系列标准化的并发组件，极大简化了多线程编程。主要可分为以下几类：

- **线程池与执行器**：以 `Executor` 框架为核心，`ThreadPoolExecutor` 提供了可配置的线程池实现，`Executors` 工具类则提供了常见的工厂方法。
- **同步器**：辅助线程间协作的工具，包括：
    - `CountDownLatch`：让一个或多个线程等待其他线程完成一组操作。
    - `CyclicBarrier`：让一组线程互相等待至某个屏障点，可循环使用。
    - `Semaphore`：计数信号量，用于控制同时访问某个资源的线程数量。
- **并发集合**：专为多线程环境设计的容器，如 `ConcurrentHashMap`、`CopyOnWriteArrayList` 以及各种 `BlockingQueue` 实现，它们在保证线程安全的同时，通常比 `synchronized` 包装的集合具有更好的并发性能。
- **原子类**：位于 `java.util.concurrent.atomic` 包下，如 `AtomicInteger`，它们基于 CAS 实现，提供了无锁的线程安全操作。



## 线程池

**核心避坑：不要用 Executors**

`Executors` 提供的便捷工厂方法在生产环境存在隐患：

- ** `newFixedThreadPool` / `newSingleThreadExecutor` **：使用无界 `LinkedBlockingQueue`。任务堆积时队列无限增长，`maximumPoolSize` 形同虚设，最终引发 OOM 。
- ** `newCachedThreadPool` **：最大线程数为 `Integer.MAX_VALUE`，高并发下可能创建海量线程导致系统崩溃 。

应直接使用 `ThreadPoolExecutor` 构造方法，明确指定**有界队列**（如 `ArrayBlockingQueue`）和**拒绝策略**。


`Hippo4j` 是目前 Java 生态中关注度较高的动态可观测线程池框架。它主要解决的就是你之前提到的那些工程痛点：参数不好评估、线上运行状态看不见、出问题只能重启改代码。

它的核心能力包括：
- **动态调参**：应用运行时，直接修改核心线程数、最大线程数、队列容量甚至拒绝策略，实时生效，不需要重启服务。
- **监控与报警**：内置了活跃度、队列容量水位、拒绝策略触发等维度的报警。支持接入 Prometheus、InfluxDB 等，也可以通过钉钉、飞书、企业微信等渠道发出通知。
- **上下文传递**：解决原生线程池丢失 MDC、TraceId 等 ThreadLocal 上下文的问题，方便链路追踪。
- **优雅关闭**：项目关闭时，能尽量等待线程池里的存量任务执行完，减少任务丢失。

## ThreadLocal

### 基本原理

**每个线程内部维护一张独立的映射表，以 ThreadLocal 对象为键、以线程私有的值为条目，从而实现变量在不同线程之间的隔离。** 它解决的是“同一个变量在不同线程中需要各自独立副本”的问题，而不是用来解决多线程共享数据的同步问题。

每个 `Thread` 对象内部都有一个 `ThreadLocalMap` 类型的成员变量 `threadLocals`。这个 Map 的 Key 是 `ThreadLocal` 对象本身（弱引用），Value 是当前线程设置的值（强引用）。

这个设计是为了在 `ThreadLocal` 对象本身不再被外部强引用时，能够被 GC 回收，避免 Key 泄漏。但这也埋下了 Value 泄漏的隐患——Key 被回收后 Entry 的 Key 变成 `null`，而 Value 仍被 Entry 强引用着，如果线程一直存活（比如线程池中的核心线程），这个 Value 就无法被回收，形成“Key 已死、Value 滞留”的 stale entry。

### 使用场景

ThreadLocal 的典型场景都围绕“线程私有上下文”展开：

**1. 隐式传递上下文信息。** 最典型的是 Spring 的 `RequestContextHolder`，把当前 HTTP 请求的 `HttpServletRequest` 绑定到处理该请求的线程上，这样在 Service 层任何位置都能拿到请求信息，而不需要一层层传参。日志框架的 MDC（Mapped Diagnostic Context）也是同理，把 traceId 放进 ThreadLocal，日志输出时自动带上。

**2. 线程不安全的工具类做线程隔离。** 比如 `SimpleDateFormat` 不是线程安全的，可以为每个线程各自持有一个实例，避免加锁。数据库连接、Session 管理等场景也常用这种方式让每个线程持有独立资源。

**3. 替代方法传参。** 在调用链很深、但只有末端少数环节需要某个参数时，用 ThreadLocal 可以避免污染整条方法签名。

需要强调的是，ThreadLocal **不解决共享变量的并发问题**。如果多个线程需要读写同一个值并保持同步，应该用锁或原子类，而不是 ThreadLocal。

### 优点

- **线程隔离彻底**：每个线程操作自己的副本，无锁、无竞争，读写效率高。
- **隐式传递方便**：在同一个线程的执行路径上，任何位置都能通过 `get()` 拿到上下文，减少参数传递的侵入性。
- **实现轻量**：底层就是线程内部的一张 Map，使用成本低。

### 缺点与风险

**1. 内存泄漏风险。** 这是最需要警惕的问题。如前所述，Key 是弱引用而 Value 是强引用，如果线程池中的线程长期存活，且 `ThreadLocal` 对象本身被回收，对应的 Value 就会一直挂在 `ThreadLocalMap` 里无法释放。虽然 `get()`、`set()`、`remove()` 在操作时会顺带清理部分 stale entry，但清理并不彻底、也不及时。**规范做法是在 `finally` 块中显式调用 `remove()` ** ，尤其是在线程池环境下。

**2. 数据污染（串数据）。** 线程池的线程是复用的，如果上一个任务设置了 ThreadLocal 值却没有清理，下一个任务复用该线程时可能读到残留的旧值。这比内存泄漏更隐蔽，往往表现为业务逻辑莫名其妙地串了数据。同样靠 `finally` 中 `remove()` 来规避。

**3. 父子线程传递困难。** 普通 ThreadLocal 的值不会自动传递给子线程。需要跨线程传递时，要用 `InheritableThreadLocal`，但它在使用线程池时同样失效（线程是复用的，不会重新创建子线程），此时应改用阿里开源的 `TransmittableThreadLocal`（TTL）等方案。

**4. 滥用导致隐式依赖。** ThreadLocal 把上下文藏在了调用链之外，过度使用会让代码的依赖关系变得不直观，调试和测试时难以追踪值的来源。它适合传递“横切关注点”类的信息，不适合承载核心业务状态。

## 网络模型

**BIO（同步阻塞）、NIO（同步非阻塞，基于多路复用）和 AIO（异步非阻塞）**。它们代表了处理高并发连接的不同思路。

## NIO 网络机制

核心可以概括为：**用“通道 + 缓冲区”替代传统流，用“Selector 多路复用”实现单线程管理大量连接**。它面向的是非阻塞、事件驱动的网络编程模型，也是 Netty 等高性能框架的底层基础。

### 三大核心组件

**Channel（通道）** 是双向的，既能读也能写，替代了传统 IO 中单向的 `InputStream` / `OutputStream`。网络场景下主要使用 `SocketChannel`（客户端/服务端连接）和 `ServerSocketChannel`（监听新连接）。通道本身可以工作在阻塞或非阻塞模式，NIO 的价值主要体现在非阻塞模式。

**Buffer（缓冲区）** 是数据读写的载体。所有数据都必须先读入 Buffer 或从 Buffer 写出，不能直接操作通道。核心方法是 `flip()`（写模式切读模式）和 `clear()` / `compact()`（读模式切写模式），理解这几个状态切换是正确使用 NIO 的前提。

**Selector（选择器）** 是多路复用的关键。一个 Selector 可以注册多个 Channel，每个 Channel 注册时指定感兴趣的事件类型：`OP_ACCEPT`（接受连接）、`OP_READ`（可读）、`OP_WRITE`（可写）、`OP_CONNECT`（连接完成）。单个线程调用 `selector.select()` 阻塞等待，一旦有通道就绪就返回，然后遍历就绪事件逐个处理。这样**一个线程就能管理成千上万个连接**，而不是像传统 BIO 那样一个连接一个线程。

### 服务端的基本工作流程

典型的 NIO 服务端流程是：创建 `ServerSocketChannel` 并绑定端口，设为非阻塞模式，注册到 Selector 上监听 `OP_ACCEPT`。进入事件循环后，`select()` 返回就绪集合，如果是 `OP_ACCEPT`，就调用 `accept()` 拿到新的 `SocketChannel`，将其设为非阻塞并注册 `OP_READ`。如果是 `OP_READ`，就从通道读数据到 Buffer 并处理业务。写回数据时，如果一次写不完，需要把剩余数据暂存，等通道可写（`OP_WRITE`）时继续写——这是非阻塞写必须处理的细节。

### 需要留意的几个点

**非阻塞不等于高效**。NIO 的收益在于用少量线程支撑大量连接，减少线程上下文切换。但如果连接数很少，或者业务逻辑本身是 CPU 密集的，NIO 的复杂度反而得不偿失。

** `OP_WRITE` 要谨慎注册**。大多数时候通道都是可写的，如果一直注册 `OP_WRITE`，`select()` 会频繁立即返回，造成空转。正确做法是只在“确实有数据没写完”时才临时注册，写完就取消。

**空轮询问题**。JDK 早期版本中，Selector 在某些情况下会无事件却立即返回，导致 CPU 空转。Netty 对此有专门的规避逻辑（统计空轮询次数并重建 Selector），这也是直接使用原生 NIO 需要自己处理的坑之一。

**半包与粘包**。NIO 只负责传输字节，不保证消息边界。TCP 是字节流协议，一次 `read` 可能只读到半个消息，也可能读到多个消息拼在一起。应用层必须自己设计长度字段或分隔符来切分消息，Netty 的各类 `Decoder` 就是在解决这个问题。














