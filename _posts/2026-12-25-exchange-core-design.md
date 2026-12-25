---
layout: page
title: Exchange Core 撮合引擎框架设计
subtitle: Exchange Core 撮合引擎框架设计
date: 2026-12-25 10:00:01
author: 0xTTEPX
catalog: true
category: Cex
categories:
    - Cex
tags:
    - Exchange Core
    - Disruptor
---

# 引言

Exchange Core 是一个用 Java 编写的高性能撮合引擎内核，常被当作「交易所核心」的参考实现。它并不试图覆盖完整交易所的全部能力（充值提现、清算结算、行情分发、网关接入在该项目的 TODO 中仍未完成），而是把注意力集中在一件事上：**在单机上以确定性的顺序，把一条命令从入口一路推进到「订单簿状态 + 用户资金状态」同时正确的结果**。

为了做到这一点，它采用了几个非常典型的取舍：

- 用 **LMAX Disruptor + RingBuffer** 承接多生产者并发提交的命令，把并发压力收敛成一条按序列号消费的事件流；
- **Matching Engine 按 Symbol 分片、Risk Engine 按 UID 分片**，两个维度正交，使撮合与账户各自单线程、无锁；
- 把风控拆成 **R1（撮合前预留）和 R2（撮合后结算）两阶段**，用 `eventsGroup` 分组边界把两阶段串成流水线；
- 用 **Journal（命令日志）+ Snapshot（状态快照）** 支撑崩溃恢复，恢复时通过重放命令重建内存状态。

本文按照「框架角色 → 处理链路 → 下单生命周期 → 持久化恢复」的顺序，给出这套引擎的整体设计。详细的逐方法源码分析放在 [框架分析](https://github.com/Donaldhan/exchange-core/tree/master/design) 目录，本文末尾给出索引。

# 目录

* [Exchange Core 框架设计](#exchange-core-框架设计)
* [命令处理链路](#命令处理链路)
* [下单生命周期](#下单生命周期)
* [其它命令的处理差异](#其它命令的处理差异)
* [状态持久化与恢复](#状态持久化与恢复)
* [总结](#总结)
* [附](#附)

# Exchange Core 框架设计

## 总体分层

```text
┌──────────────────────────────────────────────────────────────┐
│ 接入层（项目外）：REST / FIX / WebSocket / 网关 / 限流 / 幂等   │
└───────────────────────────┬──────────────────────────────────┘
                            │ ApiCommand
┌───────────────────────────▼──────────────────────────────────┐
│ ExchangeApi：命令翻译 + 发布 + Future 回填                     │
└───────────────────────────┬──────────────────────────────────┘
                            │ publishEvent（ProducerType.MULTI）
┌───────────────────────────▼──────────────────────────────────┐
│ RingBuffer<OrderCommand>（容量 = ringBufferSize）              │
└───────────────────────────┬──────────────────────────────────┘
                            │ 按 sequence 消费
┌───────────────────────────▼──────────────────────────────────┐
│ G  GroupingProcessor     分组、eventsGroup、清理事件引用         │
├───────────────────┬──────────────────────────────────────────┤
│ JH Journal        │ R1 RiskEngine.preProcessCommand           │
│ writeToJournal    │ （UID 分片，撮合前预留）                    │
│                   ├──────────────► ME MatchingEngineRouter     │
│                   │                （Symbol 分片，撮合）        │
│                   │                     ├──► R2 handlerRiskRelease（撮合后结算）
│                   │                     └──► ResultsHandler + api.processResult
└───────────────────┴──────────────────────────────────────────┘
                            │
┌───────────────────────────▼──────────────────────────────────┐
│ 持久化：DiskSerializationProcessor（Journal 文件 + Snapshot）  │
└──────────────────────────────────────────────────────────────┘
```

图中 R2 与 ResultsHandler 是 ME 下游的两个**并列分支**，这一点在后面的「完成语义」中会展开。

## 核心角色

| 角色 | 类型 | 职责 | 源码入口 |
| --- | --- | --- | --- |
| `ExchangeApi` | 命令生产者 | 把 `ApiCommand` 翻译为 `OrderCommand` 并发布；维护 `seq → Future` 映射，在结果阶段回填 | [ExchangeApi.java](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/ExchangeApi.java#L64-L75) |
| `GroupingProcessor` | 流水线首段 | 分配 `eventsGroup`，按 `msgsInGroupLimit` / `maxGroupDurationNs` 切批，清理上行残留的 `matcherEvent/marketData` | [GroupingProcessor.java](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/processors/GroupingProcessor.java#L145-L218) |
| `Journal Handler` | 旁路分支 | 仅记录 `isMutate()` 的命令，不等待风控与撮合 | [DiskSerializationProcessor.java](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/processors/journaling/DiskSerializationProcessor.java#L241-L241) |
| `RiskEngine` (R1) | 风控主阶段 | 用户/品种校验、现货资金预留、合约保证金校验与 pending 累加、用户与余额管理 | [RiskEngine.java](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/processors/RiskEngine.java#L232-L232) |
| `MatchingEngineRouter` | 撮合阶段 | 按 Symbol 分片路由到订单簿，产出 `MatcherTradeEvent` 链与 L2 行情 | [MatchingEngineRouter.java](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/processors/MatchingEngineRouter.java#L171-L253) |
| `IOrderBook` 实现 | 撮合内核 | 价格优先/时间优先撮合；`Naive` 与 `Direct` 两套实现 | [OrderBookNaiveImpl.java](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/orderbook/OrderBookNaiveImpl.java#L85-L219)、[IOrderBook.java](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/orderbook/IOrderBook.java#L176-L210) |
| `RiskEngine` (R2) | 风控从阶段 | 消费撮合事件完成资产转移、持仓更新、手续费统计、预留释放 | [RiskEngine.java](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/processors/RiskEngine.java#L558-L800) |
| `ResultsHandler` | 结果阶段 | 调用外部 `resultsConsumer`，并 `api.processResult` 完成 Future | [ResultsHandler.java](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/processors/ResultsHandler.java)、[ExchangeCore.java](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/ExchangeCore.java#L200-L208) |
| `DiskSerializationProcessor` | 持久化 | Journal 写入/重放、Snapshot 存取、主日志元信息 | [DiskSerializationProcessor.java](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/processors/journaling/DiskSerializationProcessor.java#L241-L649) |

## 两个正交的分片维度

```text
                       OrderCommand
                            │
        ┌───────────────────┴────────────────────┐
        │ RiskEngine：uid & shardMask == shardId │
        │ 同一用户的所有命令固定落到同一 RE 分片    │
        └───────────────────┬────────────────────┘
                            │
        ┌───────────────────┴────────────────────┐
        │ ME：symbol & shardMask == shardId      │
        │ 同一订单簿的所有命令固定落到同一 ME 分片  │
        └────────────────────────────────────────┘
```

- `RiskEngine.uidForThisHandler(uid)`：`shardMask == 0 || (uid & shardMask) == shardId`。
- `MatchingEngineRouter.symbolForThisHandler(symbol)`：判断方式相同，只是输入换成 `symbol`。见 [MatchingEngineRouter.java](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/processors/MatchingEngineRouter.java#L233-L235)。

这个设计带来两个直接结论：

1. **单个订单簿永远只被一个线程修改**，因此订单簿内部不需要任何锁，价格优先/时间优先的确定性得以保证。
2. **单个热点 Symbol 的吞吐上限 = 单线程上限**，增加 ME 分片只能扩展不同 Symbol 之间的并行度，不能拆分同一个订单簿（详见 [当前存在的问题](file:///System/Volumes/Data/resource/github/exchange-core/design/框架分析/当前存在的问题.md#L516-L557)）。

## 配置体系

所有组件由 `ExchangeConfiguration` 聚合，`ExchangeCore` 构造函数读取后装配流水线：

| 配置类 | 作用 | 关键项 |
| --- | --- | --- |
| `OrdersProcessingConfiguration` | 业务规则 | `riskProcessingMode`（含 `NO_RISK_PROCESSING`）、`marginTradingMode`、自成交保护 |
| `PerformanceConfiguration` | 性能与拓扑 | `ringBufferSize`、`matchingEnginesNum`、`riskEnginesNum`、`msgsInGroupLimit`、`maxGroupDurationNs`、`waitStrategy`、`threadFactory`、`orderBookFactory`、`l2RefreshDepth` |
| `InitialStateConfiguration` | 启动/恢复方式 | `cleanStart`、`cleanStartJournaling`、`fromSnapshotOnly`、`lastKnownStateFromJournal` |
| `SerializationConfiguration` | 持久化实现 | `DISK_JOURNALING` / `DISK_SNAPSHOT_ONLY` |
| `ReportsQueriesConfiguration` | 查询注册 | `STATE_HASH`、`SINGLE_USER_REPORT`、`TOTAL_CURRENCY_BALANCE` |
| `LoggingConfiguration` | 诊断日志 | `LOGGING_MATCHING_DEBUG`、`LOGGING_RISK_DEBUG` 等 |

`PerformanceConfiguration` 提供三种预设：`baseBuilder()`（16K RingBuffer、1 ME/1 RE、`OrderBookNaiveImpl`、`BLOCKING`）、`latencyPerformanceBuilder()`（2K、`BUSY_SPIN`、`OrderBookDirectImpl`）、`throughputPerformanceBuilder()`（64K、4 ME/2 RE）。低延迟与高吞吐是两个不同的优化方向，不能靠「把参数全部调大」同时获得。

# 命令处理链路

## Disruptor 依赖图

`ExchangeCore` 构造函数建立的依赖关系（[ExchangeCore.java](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/ExchangeCore.java#L167-L211)）：

```text
                     ┌───────────────────────────┐
                     │  JH  writeToJournal       │
                     └─────────────┬─────────────┘
                                   │
┌──────────────────┐               │
│ G GroupingProcessor              │
└────────┬─────────┘               │
         │                         │
         ▼                         │
┌──────────────────┐               │
│ R1 preProcessCommand             │
└────────┬─────────┘               │
         ▼                         │
┌──────────────────┐               │
│ ME processOrder  │               │
└────────┬─────────┘               │
         ├─────────────────────────┤
         ▼                         ▼
┌──────────────────┐      ┌────────────────────┐
│ R2 handlerRiskRelease    │ ResultsHandler     │
└──────────────────┘      └────────────────────┘
```

需要强调三点：

1. **JH 与 R1 并行**，日志写入不等待风控与撮合。
2. **ME 依赖全部 R1 分片**（`disruptor.after(procR1)`），保证订单撮合前所属用户的资金已预留。
3. **ResultsHandler 显式依赖 ME + JH，但不依赖 R2**，这是后文「完成语义」的关键。

## Group 机制：R1 与 R2 的协同

`GroupingProcessor` 是整条链路的节拍器。它为每条命令写入 `eventsGroup`，并在满足「消息数达到 `msgsInGroupLimit`」或「时长超过 `maxGroupDurationNs`」时切换分组。`eventsGroup` 在 GroupingProcessor 中的赋值为 `cmd.eventsGroup = groupCounter`，见 [GroupingProcessor.java](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/processors/GroupingProcessor.java#L171-L171)。

R1（`TwoStepMasterProcessor`）处理命令时检测分组变化：

```java
if (cmd.eventsGroup != currentSequenceGroup) {
    publishProgressAndTriggerSlaveProcessor(nextSequence);
    currentSequenceGroup = cmd.eventsGroup;
}
```

`publishProgressAndTriggerSlaveProcessor` 做两件事（[TwoStepMasterProcessor.java](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/processors/TwoStepMasterProcessor.java#L159-L170)）：

1. `sequence.set(nextSequence - 1)`：发布 R1 进度，让 ME 继续处理前一个分组；
2. `slaveProcessor.handlingCycle(nextSequence)`：**在 R1 线程内同步调用** 对应的 R2，处理到分组边界为止。

R2（`TwoStepSlaveProcessor`）在自己的 `handlingCycle` 里自旋等待 ME 推进到边界，再逐条执行 `handlerRiskRelease`，见 [TwoStepSlaveProcessor.java](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/processors/TwoStepSlaveProcessor.java#L87-L114)。

由此形成分组级流水线：

```text
R1:  CMD1 CMD2 CMD3 | 边界 → 触发 R2 → 返回
ME:  CMD1 CMD2 CMD3 CMD4 CMD5 ...
R2:  等待 ME 到 CMD3 → 结算 CMD1..CMD3 → 返回 → R1 继续 CMD4
```

ME 可以在 R2 结算前一个分组时继续处理下一个分组中已通过 R1 的命令，这是吞吐的来源；而 R1 在每个分组边界都会等待 R2 追平，这是正确性的保障。

## 完成语义：Future 完成 ≠ R2 完成

`ExchangeApi` 的回填路径是：

```text
submitCommandAsync → promises.put(seq, future::complete)
                  → RingBuffer
                  → ... → ResultsHandler
                  → resultsHandler.onEvent(cmd, seq, eob)
                  → api.processResult(seq, cmd)  // 完成 Future
```

由于 ResultsHandler 不依赖 R2，**Future 完成只代表命令已到达 E 阶段**，不代表 R2 的余额/持仓/手续费变更已经完成。实际工程中需要区分五个不同的「完成」：

| 状态 | 含义 |
| --- | --- |
| R1 完成 | 资金已预留、保证金已校验 |
| ME 完成 | 订单簿已变化、事件链已生成 |
| R2 完成 | 账户余额、持仓、手续费已结算 |
| Journal Durable | 命令已按刷盘策略落盘 |
| API Confirmed | 对外约定的确认条件满足 |

不过由于报告查询（`processReport`）本身也是命令、要经过 R1，而 R1 在分组边界会等待 R2，因此「先下单、后查余额」这种测试写法仍然是确定性的。这一点在测试用例中有实际体现。

# 下单生命周期

一笔限价单在引擎内经历 R1 → ME → R2 三个阶段。

## R1：撮合前风控与资金预留

入口 `RiskEngine.preProcessCommand`（[RiskEngine.java](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/processors/RiskEngine.java#L232-L260)）按命令类型分发，`PLACE_ORDER` 走 `placeOrderRiskCheck`（[L358-L389](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/processors/RiskEngine.java#L358-L389)）：

1. 取 `UserProfile`，不存在返回 `AUTH_INVALID_USER`；
2. 取 `CoreSymbolSpecification`，不存在返回 `INVALID_SYMBOL`；
3. `NO_RISK_PROCESSING` 模式直接放行；
4. 按 `spec.type` 进入现货或合约分支；
5. 任何非 `VALID_FOR_MATCHING_ENGINE` 的结果都统一映射为 `RISK_NSF`（因此外部看到的失败码会丢失细分原因）。

### 现货：直接扣减余额

`placeExchangeOrder`（[L430-L556](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/processors/RiskEngine.java#L430-L556)）的核心是「先扣减、再判断、失败回滚」：

| 方向 | 预留币种 | 预留金额 |
| --- | --- | --- |
| BID | `quoteCurrency` | `size × (reserveBidPrice × quoteScaleK + takerFee)` |
| ASK | `baseCurrency` | `size × baseScaleK` |

约束条件：

- BID 必须满足 `reserveBidPrice >= price`，否则 `RISK_INVALID_RESERVE_BID_PRICE`；`FOK_BUDGET / IOC_BUDGET` 要求 `reserveBidPrice == price`。
- ASK 必须满足 `price × quoteScaleK >= takerFee`，否则 `RISK_ASK_PRICE_LOWER_THAN_FEE`。
- 开启保证金交易时，同币种期货仓位的 `(未实现盈亏 − 所需保证金)` 会计入可用资金。

预留不是「冻结明细」，而是**直接减少 `UserProfile.accounts` 中的余额**。这保证了同一用户后续订单无法重复使用同一笔资金——这正是风控必须先于撮合的原因。

### 合约：pending 数量 + 保证金

`placeOrder` 的合约分支（[L391-L428](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/processors/RiskEngine.java#L391-L428)）不扣余额，而是：

1. `marginTradingMode` 未开启 → `RISK_MARGIN_TRADING_DISABLED`；
2. 取或创建 `SymbolPositionRecord`；
3. `canPlaceMarginOrder` 校验新增保证金需求；
4. 通过后 `position.pendingHold(action, size)` 累加待成交数量。

保证金需求来自 `SymbolPositionRecord.calculateRequiredMarginForOrder`：

```text
signedPosition   = openVolume × direction.multiplier
riskBuySize      = pendingBuySize + signedPosition
riskSellSize     = pendingSellSize - signedPosition
currentMargin    = max(marginBuy × riskBuySize, marginSell × riskSellSize)
newMargin        = max(在对应方向加上本单后的两个值)
若 newMargin <= currentMargin → 不增加敞口，直接放行
```

通过条件为 `newRequiredMargin <= 账户余额 + 同币种其他仓位的可用保证金`。这套模型能识别平仓、对冲（不额外占用保证金），但并不等价于全仓/逐仓/组合保证金等完整制度。

## ME：撮合

`MatchingEngineRouter.processOrder` 先做 Symbol 分片判断，再进入 `processMatchingCommand`（[L253-L272](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/processors/MatchingEngineRouter.java#L253-L272)）：

1. `orderBooks.get(cmd.symbol)`，不存在返回 `MATCHING_INVALID_ORDER_BOOK_ID`；
2. `IOrderBook.processCommand(orderBook, cmd)`；
3. 若配置要求或命令带 `serviceFlags`，生成 L2 快照写入 `cmd.marketData`。

`IOrderBook.processCommand` 是 R1 与撮合之间的安全边界（[IOrderBook.java](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/orderbook/IOrderBook.java#L176-L210)）：

```java
if (cmd.resultCode == CommandResultCode.VALID_FOR_MATCHING_ENGINE) {
    orderBook.newOrder(cmd);
    return CommandResultCode.SUCCESS;
} else {
    return cmd.resultCode;   // 订单簿保持不变
}
```

订单类型分发与行为：

| 类型 | 行为 | 源码 |
| --- | --- | --- |
| `GTC` | 尽量撮合，剩余挂入订单簿 | `newOrderPlaceGtc` |
| `IOC` | 尽量撮合，剩余生成 `REJECT` | `newOrderMatchIoc` |
| `FOK_BUDGET` | 先按预算检查全簿流动性，满足才撮合，否则整笔拒绝 | `newOrderMatchFokBudget` |
| 其他 | `attachRejectEvent(cmd, cmd.size)` | `newOrder` |

两套订单簿实现的差异：

| 维度 | `OrderBookNaiveImpl` | `OrderBookDirectImpl` |
| --- | --- | --- |
| 价格索引 | `TreeMap`（bid 反序） | `LongAdaptiveRadixTreeMap` |
| 订单索引 | `UuidObjectHashtable` | `LongAdaptiveRadixTreeMap` |
| 同价订单 | `OrdersBucketNaive` | 双向链表 + `Bucket` |
| 最优价 | 从有序结构取 | `bestBidOrder` / `bestAskOrder` 直接引用 |
| 对象管理 | 普通对象 | `ObjectsPool` 复用 |

两者在价格优先、时间优先、改价上限校验等业务语义上保持一致，只是热路径的数据结构与查找方式不同。详细对照见 [OrderBookDirectImpl和OrderBookNaiveImpl的区别](file:///System/Volumes/Data/resource/github/exchange-core/design/框架分析/orderbook/OrderBookDirectImpl和OrderBookNaiveImpl的区别.md)。

撮合的产物是一条 `MatcherTradeEvent` 链：

```text
OrderCommand.matcherEvent
   └── TRADE(maker A) → TRADE(maker B) → ... → REJECT(未成交部分)
```

**ME 只修改订单簿并生成事件，不修改任何用户资金或持仓**；这是理解整套模型最重要的一句话。

## R2：撮合后结算

`handlerRiskRelease`（[RiskEngine.java](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/processors/RiskEngine.java#L558-L622)）先做快速跳过：没有 `marketData` 且没有撮合事件（或只有 `BINARY_EVENT`）时直接返回。然后按现货/合约分别处理：

| 场景 | 处理 | 源码 |
| --- | --- | --- |
| 现货 taker 买 | 返还 `(bidderHoldPrice − 成交价)` 差额，增加基础币，给 maker 结算计价币并扣 maker 费 | `handleMatcherEventsExchangeBuy` |
| 现货 taker 卖 | 增加计价币净收入（扣 taker 费），给 maker 增加基础币并返还价差 | `handleMatcherEventsExchangeSell` |
| 现货 REJECT/REDUCE | 按方向归还基础币或计价币预留 | `handleMatcherRejectReduceEventExchange` |
| 合约 TRADE | `updatePositionForMarginTrade`：先释放 pending，再平反向仓，剩余开新仓；按 `sizeOpen` 收费 | `handleMatcherEventMargin` |
| 合约 REJECT/REDUCE | `pendingRelease`，持仓为空则删除记录并归还对象池 | 同上 |
| L2 行情 | 更新 `LastPriceCache` 的最优买卖价，供后续保证金估值 | `handlerRiskRelease` 尾部 |

几个容易忽略的点：

1. **GTC 全挂单、无成交时 R2 不做任何事**，但 R1 的预留仍然有效——不能因为 R2 没事件就认为资金没冻结。
2. **maker 的手续费率修正发生在 R2**：R1 按 taker 费率多冻结的部分，在成交时按 `(takerFee − makerFee)` 退还。
3. **合约手续费按 `sizeOpen` 计算**，平仓部分不收费，这与「按成交额收费」的直觉不同。
4. R2 对 maker 使用 `getUserProfileOrAddSuspended`，用于处理「用户档案已不存在但仍有在途成交」的极端情况。

## 一笔现货 GTC 买单的完整时序

```text
ExchangeApi          G        R1              ME               R2            Results
    │                │        │               │                │               │
    ├─ publish ─────►│        │               │                │               │
    │                ├─ 分组 ─►│               │                │               │
    │                │        ├─ 扣余额/预留 ─►│                │               │
    │                │        │               ├─ 撮合/挂单 ────►│               │
    │                │        │               │                ├─ 结算/释放 ───►│
    │                │        │               ├────────────────┼──────────────►│ processResult
    │◄───────────────┴────────┴───────────────┴────────────────┴───────────────┤ future.complete
```

# 其它命令的处理差异

| 命令 | R1 风控 | ME 行为 | R2 行为 |
| --- | --- | --- | --- |
| `PLACE_ORDER` | 现货扣余额 / 合约 pending | 撮合、挂单或拒绝 | 结算成交、释放拒绝部分 |
| `MOVE_ORDER` | **跳过**（`preProcessCommand` 直接返回） | 校验 `newPrice <= reserveBidPrice`（现货 BID），移出原价档后重新撮合，剩余插入新价档 | 与下单一致 |
| `REDUCE_ORDER` | 跳过 | 减量，减到 0 则移除订单 | 释放减少部分的预留 |
| `CANCEL_ORDER` | 跳过 | 移除订单 | 释放全部预留 |
| `ORDER_BOOK_REQUEST` | 无 | 写 `cmd.marketData` | 无事件，通常跳过 |
| `ADD_USER` / `BALANCE_ADJUSTMENT` | 建档案 / 调余额并记 `adjustments` | 无 | 无 |
| `SUSPEND_USER` / `RESUME_USER` | 状态切换（要求无仓位与资产） | 无 | 无 |
| `ADD_SYMBOLS`（二进制） | 注册品种 | 创建订单簿 | 无 |
| `PERSIST_STATE_*` | 触发风控快照 | 触发撮合快照 | 无 |
| `RESET` | 清空用户/品种/费用/调整/暂停 | 清空订单簿 | 无 |
| 查询类（`BINARY_DATA_QUERY`） | 汇总本分片结果 | 汇总本分片活跃订单 | 无 |

关键差异：**改单、减单、撤单都不做资金预检**。改单只受 `reserveBidPrice` 上限约束，因为 R1 预留的资金本来就是按上限冻结的；释放则统一在 R2 完成。

# 状态持久化与恢复

## 两套机制的分工

| 机制 | 记录内容 | 作用 |
| --- | --- | --- |
| Journal | 可变更命令（`cmdType.isMutate()`） | 崩溃后按序重放，重建状态 |
| Snapshot | 某序列点上的模块内存状态 | 缩短恢复时间，避免从头重放 |

Journal 记录的是**需要重新执行的命令**，不是「已经成功的业务结果」。命令进入 Journal 不等于风控通过、撮合成功或资金结算完成。

## 写入

`DiskSerializationProcessor.writeToJournal`（[L241-L241](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/processors/journaling/DiskSerializationProcessor.java#L241-L241)）：

1. 若 `dSeq + baseSeq <= enableJournalAfterSeq`，跳过（避免重放期间的历史命令被二次记录）；
2. `SHUTDOWN_SIGNAL` → `flushBufferSync` 后返回；
3. 非 `isMutate()` 命令（查询类）直接跳过；
4. 其余命令序列化进缓冲区，按批次、文件大小等条件触发刷盘与文件滚动。

## 快照

`ApiPersistState` 会被拆成两条命令：`PERSIST_STATE_MATCHING` 与 `PERSIST_STATE_RISK`，见 [ExchangeApi.java](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/ExchangeApi.java#L388-L412)。

- 撮合快照：`MatchingEngineRouter.writeMarshallable` 写 `shardId/shardMask`、二进制命令处理器、订单簿 `IntHashMap`，见 [MatchingEngineRouter.java](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/processors/MatchingEngineRouter.java#L274-L282)。
- 风控快照：`RiskEngine.writeMarshallable` 写用户档案、品种、`lastPriceCache`、`fees`、`adjustments`、`suspends`，见 [RiskEngine.java](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/processors/RiskEngine.java#L800-L812)。
- 两者都会向主日志追加一行元信息（时间戳、seq、snapshotId、type、instanceId）。

`PERSIST_STATE_RISK` 在 Journal Handler 中还有特殊处理：注册快照元信息、更新 Journal 基础 Snapshot ID、强制刷出缓冲区、切换到新的 Journal 文件序列。

## 恢复

`startup()` 的顺序（[ExchangeCore.java](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/ExchangeCore.java#L221-L229)）：

```text
disruptor.start()
  → serializationProcessor.replayJournalFullAndThenEnableJouraling(initStateCfg, api)
```

`replayJournalFullAndThenEnableJouraling`（[L636-L645](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/processors/journaling/DiskSerializationProcessor.java#L636-L645)）分两步：

1. **replayJournalFull**：`journalTimestampNs == 0` 则直接返回 `baseSeq`；否则先 `api.groupingControl(0, 0)` 关闭分组，再从磁盘读取命令，**通过 `ExchangeApi` 重新发布到 RingBuffer**，让 R1/ME/R2 正常执行，从而重建内存状态。
2. **enableJournaling**：以重放得到的最后序列号为阈值，发布 `GROUPING_CONTROL(1, 0)` 重新开启分组，之后的新命令才开始进入 Journal。

这里的设计要点是：**恢复复用正常处理链路，而不是直接反序列化出订单簿和账户对象**。优点是逻辑单一、状态一致；代价是恢复速度受命令处理速度约束。

## 已知边界

- 快照文件部分写入、主日志元信息写入失败、进程崩溃后的残留文件，都需要额外处理；当前实现并不等同于具备生产级快照事务语义。
- Journal 的 `Sequence Gap` 目前只记录 WARN，不会立即终止恢复。
- 期权不支持，期货杠杆依赖简化的保证金模型。
- 更完整的分析见 [Snapshot和Journal存在的问题及生产级改造方案](file:///System/Volumes/Data/resource/github/exchange-core/design/框架分析/Snapshot和Journal存在的问题及生产级改造方案.md)。

# 总结

Exchange Core 的价值集中在「撮合内核」这一层，它的设计可以浓缩为四个判断：

1. **并发收敛**：所有命令经 RingBuffer 序列化，下游按 sequence 消费；分片只发生在两个正交维度（Symbol / UID），因此订单簿与账户都能保持单线程无锁。
2. **两阶段风控**：R1 负责「让订单获得资金使用权」，R2 负责「把预留转换为实际结算」。二者由 `eventsGroup` 分组边界串联，既保证正确性，又允许 ME 跨分组流水。
3. **事件驱动撮合**：ME 只产出 `MatcherTradeEvent`，资金与持仓完全由 R2 消费事件驱动。这使撮合内核与账务逻辑解耦，也让「事件是否被完整消费」成为资金一致性的关键前提。
4. **命令式持久化**：Journal 记录命令、Snapshot 记录状态，恢复时重放命令。简单、确定，但需要额外机制来保证刷盘时机、快照原子性与恢复边界。

它的局限同样清晰：**这是一个撮合内核，不是完整交易所**。接入网关、限流与幂等、清算结算与 Ledger、行情分发、历史查询、主备高可用、强平与 ADL 都需要在外围建设。尤其要注意「API Future 完成」不等于「R2 结算完成、Journal 已落盘」，这直接决定了对外承诺的交易完成语义。

如果要把这套内核用于真实资金场景，优先级大致是：先定义业务级完成屏障，再补资金正确性（清算/Ledger/对账），然后补 API 可靠性与过载治理，最后才是交易产品规则与高可用运维。

# 附

## 源码阅读入口

### 启动与装配

| 入口 | 说明 |
| --- | --- |
| [ExchangeCore#ExchangeCore](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/ExchangeCore.java#L77-L215) | 创建 Disruptor、API、SharedPool、ME/RE，组装流水线 |
| [ExchangeCore#startup](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/ExchangeCore.java#L221-L232) | 启动线程并触发 Journal 重放 |
| [ExchangeCore#shutdown](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/ExchangeCore.java) | 发布 `SHUTDOWN_SIGNAL` 并关闭 Disruptor |
| [ExchangeApi](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/ExchangeApi.java#L59-L235) | 命令翻译、发布、`promises` 与 `processResult` |

### 命令处理

| 入口 | 说明 |
| --- | --- |
| [GroupingProcessor](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/processors/GroupingProcessor.java#L140-L225) | 分组、`eventsGroup`、`GROUPING_CONTROL` |
| [TwoStepMasterProcessor](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/processors/TwoStepMasterProcessor.java#L159-L175) | R1 分组边界与同步触发 R2 |
| [TwoStepSlaveProcessor](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/processors/TwoStepSlaveProcessor.java#L87-L120) | R2 处理周期与进度发布 |
| [ResultsHandler](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/processors/ResultsHandler.java) | 外部回调与 `processResult` |

### 风控

| 入口 | 说明 |
| --- | --- |
| [RiskEngine#preProcessCommand](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/processors/RiskEngine.java#L232-L357) | 按命令类型分发 |
| [RiskEngine#placeOrderRiskCheck](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/processors/RiskEngine.java#L358-L389) | 用户/品种校验与失败码归一 |
| [RiskEngine#placeExchangeOrder](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/processors/RiskEngine.java#L430-L556) | 现货预留 |
| [RiskEngine#placeOrder](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/processors/RiskEngine.java#L391-L428) | 合约保证金与 pending |
| [RiskEngine#handlerRiskRelease](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/processors/RiskEngine.java#L558-L800) | R2 结算入口 |
| [SymbolPositionRecord](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/common/SymbolPositionRecord.java) | 持仓、保证金、平仓盈亏 |

### 撮合

| 入口 | 说明 |
| --- | --- |
| [MatchingEngineRouter#processOrder](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/processors/MatchingEngineRouter.java#L171-L232) | Symbol 分片与命令路由 |
| [MatchingEngineRouter#processMatchingCommand](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/processors/MatchingEngineRouter.java#L253-L272) | 订单簿调用与 L2 生成 |
| [IOrderBook#processCommand](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/orderbook/IOrderBook.java#L176-L210) | R1 与撮合之间的边界 |
| [OrderBookNaiveImpl#newOrder](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/orderbook/OrderBookNaiveImpl.java#L85-L103) | 订单类型分发 |
| [OrderBookNaiveImpl#tryMatchInstantly](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/orderbook/OrderBookNaiveImpl.java#L219-L288) | 撮合热路径 |
| [OrderBookNaiveImpl#moveOrder](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/orderbook/OrderBookNaiveImpl.java#L378-L430) | 改单与价格上限校验 |
| [OrderBookDirectImpl](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/orderbook/OrderBookDirectImpl.java) | RadixTree + 链表实现 |

### 持久化

| 入口 | 说明 |
| --- | --- |
| [DiskSerializationProcessor#writeToJournal](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/processors/journaling/DiskSerializationProcessor.java#L241-L241) | 日志写入与刷盘 |
| [DiskSerializationProcessor#replayJournalFull](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/processors/journaling/DiskSerializationProcessor.java#L407-L407) | 历史命令重放 |
| [DiskSerializationProcessor#enableJournaling](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/processors/journaling/DiskSerializationProcessor.java#L384-L384) | 恢复后开启日志 |
| [ISerializationProcessor](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/processors/journaling/ISerializationProcessor.java#L76-L130) | 持久化接口与模块类型 |

## 配套分析文档

| 主题 | 文档 |
| --- | --- |
| 配置体系 | [配置](file:///System/Volumes/Data/resource/github/exchange-core/design/框架分析/配置.md) |
| 引擎构造 | [ExchangeCore构造](file:///System/Volumes/Data/resource/github/exchange-core/design/框架分析/ExchangeCore构造.md) |
| 处理器链路 | [核心处理器链路](file:///System/Volumes/Data/resource/github/exchange-core/design/框架分析/核心处理器链路.md) |
| 下单风控 | [下单的风控预处理](file:///System/Volumes/Data/resource/github/exchange-core/design/框架分析/下单的风控预处理.md) |
| 资金预留 | [下单资金预留处理](file:///System/Volumes/Data/resource/github/exchange-core/design/框架分析/下单资金预留处理.md) |
| 合约保证金 | [下单的合约保证金风控](file:///System/Volumes/Data/resource/github/exchange-core/design/框架分析/下单的合约保证金风控.md) |
| FOK 预算 | [下单FOK场景预留金额处理](file:///System/Volumes/Data/resource/github/exchange-core/design/框架分析/下单FOK场景预留金额处理.md) |
| 订单簿对照 | [OrderBookDirectImpl和OrderBookNaiveImpl的区别](file:///System/Volumes/Data/resource/github/exchange-core/design/框架分析/orderbook/OrderBookDirectImpl和OrderBookNaiveImpl的区别.md) |
| 日志落盘 | [日志落盘](file:///System/Volumes/Data/resource/github/exchange-core/design/框架分析/日志落盘.md) |
| 历史重放 | [历史日志重放](file:///System/Volumes/Data/resource/github/exchange-core/design/框架分析/历史日志重放.md) |
| 快照 | [快照持久化](file:///System/Volumes/Data/resource/github/exchange-core/design/框架分析/快照持久化.md) |
| 生产化改造 | [Snapshot和Journal存在的问题及生产级改造方案](file:///System/Volumes/Data/resource/github/exchange-core/design/框架分析/Snapshot和Journal存在的问题及生产级改造方案.md)、[当前存在的问题](file:///System/Volumes/Data/resource/github/exchange-core/design/框架分析/当前存在的问题.md) |
| 用户与查询 | [用户操作解析](file:///System/Volumes/Data/resource/github/exchange-core/design/框架分析/用户操作解析.md)、[查询用户资产订单仓位报告](file:///System/Volumes/Data/resource/github/exchange-core/design/框架分析/查询用户资产订单仓位报告.md) |
| 七阶段撮合流程 | [核心撮合流程](file:///System/Volumes/Data/resource/github/exchange-core/design/框架分析/核心撮合流程/ORDER_MATCHING_FLOW_ZH.md) |
| 示例与测试 | [撮合实例参考](file:///System/Volumes/Data/resource/github/exchange-core/design/demo/撮合实例参考.md) |