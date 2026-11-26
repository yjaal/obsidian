```toc
```


## 基本概念

Kafka 与其他 MQ 之间的区别就是，RabbitMQ（高级餐厅）支持复杂路由规则但吞吐有限；RocketMQ（大型餐馆）擅长处理复杂订单，支持事务消息、延迟消息，但架构复杂。而 kafka 不只是餐厅，而是食品供应链。

![](./img/002.png)


这里找了一张老版本的架构图，不过对于理解不影响。

可以看到一个 Topic 消息会分布在多个 Broker，这个 Broker 可以理解为一个物理节点。而一个 Broker 上面会存在多个逻辑分片，一个 Topic 会有多个分片，partition 会有多个副本，分布在不同的 broker 上面。

### Partition


#### Partition 是什么？

一个 **Topic（主题）** 在逻辑上是一个消息类别，但物理上它会被拆分成多个 **Partition**。
- 每个 Partition 是一个**有序的、不可变的、追加写的日志文件**（Commit Log）。
- 每条消息进入 Partition 时会被分配一个**单调递增的 Offset（偏移量）**。
- **Partition 内部有序，但 Partition 之间无序**。


#### 为什么需要 Partition？

1. 水平扩展（突破单机瓶颈）
- 一个 Partition 只能存在于一个 Broker 上。
- 如果 Topic 只有一个 Partition，那它只能落在一台机器上，磁盘、网络、CPU 都会成为瓶颈。
- 拆成多个 Partition 后，可以分散到多台 Broker，实现**存储和吞吐的水平扩展**。

2. 并行消费（提高消费能力）
- 在**同一个消费者组**内，**一个 Partition 同一时刻只能被一个消费者消费**。
- 所以 Partition 数决定了**消费者组内最大并行度**。
- 如果有 6 个 Partition，消费者组最多可以有 6 个消费者同时消费；多出来的消费者会空闲。
    

> **注意**：Partition 数不是越多越好。过多会导致：
> - Broker 元数据膨胀
> - 文件句柄增多
> - Leader 选举变慢
> - 端到端延迟增加

3. 顺序性保证
- Kafka 只保证**单个 Partition 内有序**。
- 如果业务要求某类消息严格有序，就把它们路由到同一个 Partition（比如用相同 Key）。

#### Partition 与消费者组的关系
- **同一消费者组内**：一个 Partition 只能被一个消费者消费。
- **不同消费者组之间**：互不影响，各自维护自己的 Offset。
- **Rebalance**：当消费者数量变化或 Partition 数变化时，会触发分区重新分配。



## 服务发现

Kafka 使用 KRaft 替换 zk。

Kafka 早期依赖 ZooKeeper [管理元数据](https://zhida.zhihu.com/search?content_id=262866110&content_type=Article&match_order=1&q=%E7%AE%A1%E7%90%86%E5%85%83%E6%95%B0%E6%8D%AE&zd_token=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJ6aGlkYV9zZXJ2ZXIiLCJleHAiOjE3ODkxOTkyODAsInEiOiLnrqHnkIblhYPmlbDmja4iLCJ6aGlkYV9zb3VyY2UiOiJlbnRpdHkiLCJjb250ZW50X2lkIjoyNjI4NjYxMTAsImNvbnRlbnRfdHlwZSI6IkFydGljbGUiLCJtYXRjaF9vcmRlciI6MSwiemRfdG9rZW4iOm51bGx9.TNlrgcQJiEMhReZQ7g7FwF5UBVHL3illlm42pyjOQaQ&zhida_source=entity)，但这带来了根本性问题：

|问题|ZooKeeper 限制|Kafka 需求|
|---|---|---|
|数据模型|ZNode 树状结构|分区元数据扁平化|
|读写比例|读多写少|写频繁(分区变动)|
|数据规模|小规模元数据(<100 万节点)|大规模分区元数据(百万+)|
|一致性模型|强一致性|最终一致性即可|

**实际痛点**：

- ZooKeeper 的 ZNode 数量限制导致大规模集群问题
- ZooKeeper 的写性能瓶颈(约 1 万/秒)限制 Kafka 扩展
- 双系统运维复杂度翻倍，故障排查困难


## 数据写入

写入时可以指定分片，或者不指定分片。

指定分片时直接写入，若不指定，则根据传入的 key 来决定使用哪个分片，路由策略时
`hash(key) % 分片数量`。**每个 Partition 都有自己的 Leader 和 Follower**，而且 Leader 会尽量分散到不同 Broker，避免单点压力。在写入时只能选择 leader 分片。

注意：生产者会**定期向 Broker 拉取元数据**（Metadata），缓存在本地。元数据包含：

- 每个 Topic 有哪些 Partition
- 每个 Partition 的 Leader 在哪个 Broker
- 每个 Partition 有哪些 Replica、ISR 是谁

## 如何防重

Kafka 无法在业务层面“绝对防止”重复，它提供的是机制来**降低重复概率**，并在特定条件下实现精确一次语义。工程上的标准做法是：**生产端尽量收敛重复源头，消费端必须做幂等兜底**。

### 什么情况下会出现重复消息

重复消息主要来自两个环节：生产端重试和消费端位移提交时机。

**生产端：网络抖动或超时导致的重试**  
生产者发送消息后，如果 Broker 实际已写入成功，但确认（ACK）因网络问题丢失，生产者会判定发送失败并重试，Broker 就会收到同一条消息的两次写入。此外，Kafka 早期版本（0.11 之前）还存在一个已知缺陷：消息实际发送成功，但被客户端错误地判定为超时并重新入队，导致重复发送。即使开启了幂等性，在极端场景下（如投递超时与序列号重置的时序问题）仍可能出现重复，这是 Kafka 已知的边界情况。

**消费端：位移提交与处理不同步**  
这是更常见的重复来源。如果消费者处理完消息但**尚未提交位移**时崩溃或重启，Kafka 会认为该消息未被消费，重新投递给新实例。在使用线程池并发消费时，如果处理耗时过长触发了 **Rebalance**，已经拉取到本地但尚未提交位移的消息会被重新分配给其他消费者，造成跨实例的重复消费。

### 如何应对：分层防御

**生产端：开启幂等性**  
设置 `enable.idempotence=true`（Kafka 0.11+）。Kafka 会为每个生产者分配 PID，并为每条消息分配单调递增的序列号，Broker 据此拒绝同一生产者会话内的重复写入。注意幂等性只保证**单个生产者会话内**不重复，生产者重启或手动重复发送相同内容的消息，仍会被视为新消息。

**消费端：幂等兜底（最可靠的一层）**  
无论 Kafka 机制多完善，业务层幂等是唯一能覆盖所有重复场景的方案。具体做法：为每条消息赋予全局唯一的业务 ID（如订单号、UUID），消费者处理前先检查该 ID 是否已被处理过。可以用 **Redis 的 `SETNX` ** 或**数据库唯一索引**来实现：已存在则直接跳过，不存在则执行业务并记录 ID。对于写库操作，使用 `INSERT ... ON DUPLICATE KEY UPDATE` 或基于唯一键的 upsert，也能天然抵御重复写入。

**事务机制（仅限特定场景）**  
Kafka 0.11+ 的事务 API 可以将“消费位移提交”与“下游写入”绑定为原子操作，实现端到端的 Exactly-Once。但它的前提是**下游操作也在 Kafka 事务范围内**（如写入另一个 Kafka Topic）。如果下游是外部 API 或独立数据库，事务无法覆盖，仍需依赖业务幂等。

**配置调优（减少非必要重复）**  
关闭自动提交，改为**处理完成后手动提交位移**，避免“未处理先提交”导致的丢失或“处理完未提交”导致的重复。对于消费耗时较长的场景，适当调大 `max.poll.interval.ms`，降低因处理超时触发 Rebalance 的概率。

## 如何保证消息不丢失

要保证 Kafka 消息在 MQ 层不丢失，需要生产端、Broker 端和消费端三方协同配置。Kafka 官方的核心保证是：**只要至少有一个同步副本（ISR）存活，已提交的消息就不会丢失**。围绕这个前提，各环节的配置要点如下。

### 生产端：确保消息被可靠地“提交”

生产端的核心是让消息被足够多的副本确认后才认为发送成功。

- **设置 `acks=all` **：这是最关键的配置。它要求消息被当前所有同步副本（ISR）接收后才向生产者确认，而非仅写入 Leader 就返回。
    
- **配合 `min.insync.replicas` **：单靠 `acks=all` 在 ISR 收缩到只剩 Leader 时仍可能丢消息。需要在 Topic 级别设置 `min.insync.replicas`（例如 2），确保至少有两个副本确认写入，否则拒绝写入。典型组合是副本数 3、`min.insync.replicas=2`。
    
- **开启幂等性**：设置 `enable.idempotence=true`，防止因网络重试导致 Broker 端写入重复消息，这间接有助于维护消息序列的准确性，但主要目的不是防丢失。

### Broker 端：守住“已提交消息不丢”的底线

Broker 端的核心是**禁止非同步副本成为 Leader**。

- **关闭 `unclean.leader.election.enable` **：Kafka 默认已关闭。如果开启，当 ISR 全部失效时，一个数据落后的非同步副本可能被选为 Leader，导致已提交但未同步到该副本的消息永久丢失。关闭它意味着优先保证一致性，宁可暂时不可用也不丢已提交消息。

### 消费端：避免“处理前已提交位移”

消费端的丢失通常不是 Kafka 本身丢消息，而是**位移提交时机错误**，导致消息未被业务处理就被认为已消费。

- **关闭自动提交**：设置 `enable.auto.commit=false`。自动提交可能在消息拉取后、业务处理完成前就提交位移，一旦处理失败或进程崩溃，该消息不会再被投递。
    
- **“处理成功后手动提交”**：在业务逻辑**完全执行成功**后，再调用 `commitSync()` 或 `commitAsync()` 提交位移。如果处理失败，则不提交，让消费者在下次拉取时重新获取该消息，实现至少一次（at-least-once）语义。

















