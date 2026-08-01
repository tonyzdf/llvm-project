# LLVM Loop Unroll 实现分析

## 目录

1. [tryToUnrollLoop 完整解析](#trytounrollloop-完整解析)
   - [函数概览](#函数概览)
   - [阶段 1：前置检查](#阶段-1前置检查)
   - [阶段 2：收集偏好与代价估计](#阶段-2收集偏好与代价估计)
   - [阶段 3：Trip Count 分析](#阶段-3trip-count-分析)
   - [阶段 4：computeUnrollCount 策略决策核心](#阶段-4computeunrollcount策略决策核心)
   - [阶段 5：执行展开或剥离](#阶段-5执行展开或剥离)
   - [决策优先级总结](#决策优先级总结)
   - [调用关系图](#调用关系图)
2. [UnrollLoop 实现细节完整解析](#unrollloop-实现细节完整解析)
   - [函数签名与返回值](#函数签名与返回值)
   - [一、前置安全检查](#一前置安全检查)
   - [二、ExitInfo 构建与退出分析](#二exitinfo-构建与退出分析)
   - [三、完全展开判定与运行时展开](#三完全展开判定与运行时展开)
   - [四、SCEV 失效](#四scev-失效)
   - [五、核心展开循环](#五核心展开循环)
   - [六、Latch 链重连](#六latch-链重连)
   - [七、分支折叠](#七分支折叠)
   - [八、相邻基本块合并](#八相邻基本块合并)
   - [九、概率修正](#九概率修正)
   - [十、并行 Reduction 合并](#十并行-reduction-合并)
   - [十一、清理与收尾](#十一清理与收尾)
   - [总体流程图](#总体流程图)
   - [关键设计要点](#关键设计要点)

---

## tryToUnrollLoop 完整解析

### 函数概览

**签名** (`llvm/lib/Transforms/Scalar/LoopUnrollPass.cpp:1243-1256`)：

```cpp
static LoopUnrollResult
tryToUnrollLoop(Loop *L, DominatorTree &DT, LoopInfo *LI, ScalarEvolution &SE,
                const TargetTransformInfo &TTI, AssumptionCache &AC,
                OptimizationRemarkEmitter &ORE, BlockFrequencyInfo *BFI,
                ProfileSummaryInfo *PSI, bool PreserveLCSSA, int OptLevel,
                bool OnlyFullUnroll, bool OnlyWhenForced, bool ForgetAllSCEV,
                std::optional<unsigned> ProvidedCount,
                std::optional<unsigned> ProvidedThreshold,
                std::optional<bool> ProvidedAllowPartial,
                std::optional<bool> ProvidedRuntime,
                std::optional<bool> ProvidedUpperBound,
                std::optional<bool> ProvidedAllowPeeling,
                std::optional<bool> ProvidedAllowProfileBasedPeeling,
                std::optional<unsigned> ProvidedFullUnrollMaxCount,
                AAResults *AA = nullptr);
```

**返回值**：`LoopUnrollResult` 枚举，包含 `Unmodified`（未修改）、`PartiallyUnrolled`（部分展开）、`FullyUnrolled`（完全展开）三种状态。

**总体作用**：这是 LLVM 循环展开（Loop Unrolling）的**核心决策与执行函数**。它整合了所有策略（完全展开、部分展开、运行时展开、循环剥离），决定是否以及如何展开一个循环，并执行展开操作。

---

### 阶段 1：前置检查

#### 1.1 `hasUnrollTransformation(L)` → `TransformationMode`

- **定义位置**：`LoopUtils.cpp:356`
- **作用**：通过读取循环上的 `llvm.loop.unroll.disable` / `llvm.loop.unroll.enable` / `llvm.loop.unroll.full` 等 metadata，判断展开转换的模式：
  - `TM_Disable`：禁止展开
  - `TM_ForcedByUser`：强制展开
  - `TM_Enable`：允许展开
- **含义**：若返回 `TM_Disable`（用户通过 `#pragma nounroll` 禁止），直接返回 `Unmodified`。

#### 1.2 父循环 `unroll-and-jam` 冲突检查

若父循环有显式的 `unroll-and-jam` pragma (`TM_ForcedByUser`)，而本循环没有对应的展开 pragma，则跳过本循环展开——防止自动展开干扰用户请求的 `unroll-and-jam` 变换。

#### 1.3 自身 `unroll-and-jam` 冲突检查

若本循环有显式的 `unroll-and-jam` pragma，但没有同时请求 unroll，则不展开（不干扰 unroll-and-jam）。

#### 1.4 `L->isLoopSimplifyForm()` → `bool`

- **定义位置**：`LoopInfo.h` 中 `Loop` 类的方法
- **作用**：检查循环是否处于 Loop Simplify 形式（有 preheader、有 dedicated exits、有 latch block 等）。不在该形式的循环不能安全展开。

#### 1.5 `OnlyWhenForced` 检查

当 `OnlyWhenForced=true`（即自动展开被关闭），且循环没有被 metadata 显式启用，则跳过。

---

### 阶段 2：收集偏好与代价估计

#### 2.1 `gatherUnrollingPreferences(...)` → `UnrollingPreferences`

- **定义位置**：`LoopUnrollPass.cpp:188-283`
- **作用**：整合多个层级来源，计算展开偏好参数：
  - **默认值**：如 `UP.Threshold = OptLevel > 2 ? UnrollThresholdAggressive : UnrollThresholdDefault`（O3 更激进）
  - **Target 特定设置**：调用 `TTI.getUnrollingPreferences(L, SE, UP, &ORE)` 让后端定制
  - **OptForSize 调整**：当优化大小 (`-Os`/`-Oz`/PGSO) 时降低 thresholds
  - **命令行参数覆盖**：`-unroll-threshold`, `-unroll-count`, `-unroll-runtime` 等 `cl::opt` 值
  - **函数参数覆盖**：用户代码传入的 `ProvidedCount`, `ProvidedThreshold` 等

- **关键字段**：

| 字段 | 含义 |
|------|------|
| `Threshold` | 展开后代码大小的上限阈值（超过则不展开） |
| `Count` | 要求的展开次数（0 = 由 pass 决定） |
| `Partial` | 是否允许部分展开 |
| `Runtime` | 是否允许运行展开（trip count 未知时） |
| `UpperBound` | 是否允许按上界展开 |
| `Force` | 是否强制展开（忽略代价模型） |
| `AllowRemainder` | 是否允许 remainder loop |
| `FullUnrollMaxCount` | 完全展开的最大 trip count |

#### 2.2 `gatherPeelingPreferences(...)` → `PeelingPreferences`

- **定义位置**：`LoopPeel.cpp:1058-1101`
- **作用**：整合 TTI 和命令行参数，决定循环剥离（peeling）偏好：
  - `PeelCount`：剥离的迭代次数（由 profile 信息或 TTI 决定）
  - `PeelLast`：剥离最后一次迭代还是前几次
  - `PeelProfiledIterations`：是否根据 profile 数据选择剥离次数
- **注意**：循环剥离是一种与展开互补的技术——在循环展开前剥离少量迭代，为后续优化（如常量折叠）创造条件。

#### 2.3 `CodeMetrics::collectEphemeralValues(L, &AC, EphValues)`

- **定义位置**：`Analysis/CodeMetrics.cpp`
- **作用**：收集 "ephemeral"（短暂的/会被消除的）值——这些值是 `assume` 指令、`musttail` call 等，它们在展开后不会贡献实际代价。后续代价估计会忽略这些指令。

#### 2.4 `UnrollCostEstimator` 构造函数

- **定义位置**：`LoopUnrollPass.cpp:688-712`
- **作用**：构造器中执行：
  - 调用 `CodeMetrics::analyzeBasicBlock()` 遍历循环所有基本块
  - 计算 `NumInlineCandidates`（可内联的调用数）、`NotDuplicatable`（不可复制的指令）、`Convergence`（收敛操作类型）、`LoopSize`（指令数）
  - `ConvergenceAllowsRuntime`：收敛操作不失控（`Uncontrolled`）且没有 convergence heart → 允许运行时展开
  - 确保 `LoopSize >= BEInsns + 1`（避免零大小导致编译时间问题）

#### 2.5 `UCE.canUnroll()` → `bool`

- **定义位置**：`LoopUnrollPass.cpp:714-731`
- **作用**：检查三种不可展开情况：
  - `Convergence == ConvergenceKind::ExtendedLoop`：包含收敛操作（如某些 GPU 程序中的 convergent 指令），展开会破坏语义
  - `!LoopSize.isValid()`：循环大小无法计算
  - `NotDuplicatable`：包含不可复制指令（如 `indirectbr`）

#### 2.6 `UCE.getRolledLoopSize()` → `unsigned`

返回原始循环的估计指令数。

#### 2.7 OptForSize 阈值调整

当优化大小时，将 `UP.Threshold` 设为 `max(UP.Threshold, LoopSize + 1)`——只有展开不增加代码大小时才展开。

#### 2.8 `NumInlineCandidates` 检查

若循环中有可内联的函数调用（`NumInlineCandidates != 0`），则不展开——先将内联机会交给 Inliner pass 处理。

---

### 阶段 3：Trip Count 分析

#### 3.1 `L->getExitingBlocks(ExitingBlocks)`

- **定义位置**：`LoopInfo.h`
- **作用**：获取所有"退出的基本块"（含跳转到循环外分支的块）。

#### 3.2 `SE.getSmallConstantTripCount(L, ExitingBlock)` → `unsigned`

- **定义位置**：`ScalarEvolution.h`
- **作用**：尝试计算循环的精确小常量 trip count。返回 0 表示无法确定。
- **特点**：对所有退出块计算，取**最小值**——因为任何退出块都可能提前退出（break），只有按最小值的 unroll 才保证可消除所有分支。

#### 3.3 `SE.getSmallConstantTripMultiple(L, ExitingBlock)` → `unsigned`

- **定义位置**：`ScalarEvolution.h`
- **作用**：当无法确定精确 trip count 时，获取 trip count 的倍数（即 trip count 是此值的整数倍）。用于确保部分展开或运行时展开时 remainder loop 能正常工作。

#### 3.4 `SE.getSmallConstantMaxTripCount(L)` → `unsigned`

获取最大 trip count（上界），若无法确定返回 0。

#### 3.5 `SE.isBackedgeTakenCountMaxOrZero(L)` → `bool`

判断背向边执行次数是否为 MaxOrZero（要么执行 max 次，要么 0 次）。这对 "upper bound unrolling" 策略很重要——允许完全展开时只保留一个循环入口检查。

---

### 阶段 4：computeUnrollCount（策略决策核心）

- **定义位置**：`LoopUnrollPass.cpp:981-1240`
- **作用**：按优先级（1st→7th）尝试各种策略，设置 `UP.Count`：

#### 4.1 显式剥离计数

若 `PP.PeelCount` 已指定，`UP.Count = 1` 返回。

#### 4.2 Pragma Unroll — `shouldPragmaUnroll(...)`

- **定义位置**：`LoopUnrollPass.cpp:801-864`
- **优先级**：UserCount → PragmaCount → PragmaFullUnroll → PragmaEnableUnroll
- 处理 `#pragma unroll(N)` / `#pragma unroll` / `#pragma clang loop unroll(enable)`

#### 4.3 完全展开 — `shouldFullUnroll(...)`

- **定义位置**：`LoopUnrollPass.cpp:866-913`
- trip count 已知且 `UnrolledSize < Threshold`，或经过 `analyzeLoopUnrollCost` 分析有利可图

**`analyzeLoopUnrollCost(...)`** (`LoopUnrollPass.cpp:347-687`)：
- **核心算法**：模拟展开后的简化效果，迭代 `TripCount` 次：
  1. 模拟每次迭代中的指令简化（常量折叠、SCCP等）
  2. 追踪哪些指令简化后变为 free（`IsFree`）
  3. 递归累加非 free 指令的代价到 `UnrolledCost`
  4. 同时计算 `RolledDynamicCost`（原始循环的动态执行代价）
- 返回 boost factor = `min(100 * RolledDynamicCost / UnrolledCost, MaxPercentThresholdBoost)`
- 如果 `UnrolledCost < BoostedThreshold`，则值得完全展开

#### 4.4 上界展开

trip count 未知但有上界，且满足 `UP.UpperBound || MaxOrZero`。

#### 4.5 循环剥离 — `computePeelCount(...)`

- **定义位置**：`LoopPeel.cpp:752-...`
- 尝试剥离少量迭代以便后续优化，`UP.Count = 1`

#### 4.6 部分展开 — `shouldPartialUnroll(...)`

- **定义位置**：`LoopUnrollPass.cpp:915-973`
- trip count 已知但不适合完全展开，按 `PartialThreshold` 找一个整除 trip count 的因子

#### 4.7 运行时展开

- trip count 未知时，使用 `UP.DefaultUnrollRuntimeCount`（默认 8）作为展开次数
- 逐步除以 2 直到满足 `PartialThreshold`

---

### 阶段 5：执行展开或剥离

#### 5.1 `peelLoop(L, PeelCount, PeelLast, LI, &SE, DT, &AC, PreserveLCSSA, VMap)`

- **定义位置**：`LoopPeel.cpp:1103-...`
- **作用**：执行循环剥离——创建循环体的 `PeelCount` 份拷贝（剥离版本），每次迭代折叠条件分支。
- **参数**：`PeelLast=true` → 剥离最后几次迭代；`PeelLast=false` → 剥离前几次迭代。

#### 5.2 `simplifyLoopAfterUnroll(L, true, LI, &SE, &DT, &AC, &TTI, ...)`

- **定义位置**：`LoopUnroll.cpp:345-...`
- **作用**：简化展开/剥离后的循环——包括 IV 简化、常量传播、死代码消除等。

#### 5.3 `getLoopConvergenceHeart(L)`

- **定义位置**：`ConvergenceVerifier.h`
- **作用**：获取循环的收敛心（convergence heart），这标识了存在收敛操作的循环区域。若存在收敛心，运行时展开可能不安全——不能插入额外的控制流依赖。

#### 5.4 `UnrollLoop(L, ULO, LI, &SE, &DT, &AC, &TTI, &ORE, PreserveLCSSA, &RemainderLoop, AA)`

- **定义位置**：`LoopUnroll.cpp:680-...`
- **作用**：**真正的循环展开执行函数**。详见本文第二部分。

#### 5.5 `makeFollowupLoopID(OrigLoopID, {MDKind1, MDKind2})`

- **定义位置**：`LoopUnroll.cpp`
- **作用**：根据原始的循环 ID metadata，为新生成的 remainder loop / unrolled loop 生成跟随的 metadata，用于标记展开后的循环（"remainder" 或 "unrolled"），方便后续 pass 追踪。

#### 5.6 `L->setLoopAlreadyUnrolled()`

- **定义位置**：`LoopInfo.h` (在 `Loop` 类上)
- **作用**：标记循环已被展开，防止后续 pass 再次展开（尤其在 `PInfo.ExplicitUnroll` 为 true 时，即用户显式指定了展开次数）。

---

### 决策优先级总结

`computeUnrollCount` 中的策略优先级（从高到低）:

| 优先级 | 策略 | 条件 |
|--------|------|------|
| 1st | 显式 Peel Count | `PP.PeelCount` 由命令行提供 |
| 2nd | Pragma Unroll (Count/Full/En) | `#pragma unroll` / `clang loop` |
| 3rd | Exact Full Unroll | TripCount 已知且有利可图 |
| 4th | Upper Bound Unroll | MaxTripCount 已知 + UB/MaxOrZero |
| 5th | Loop Peeling | Profile 数据或启发式支持 |
| 6th | Partial Unroll | TripCount 已知 |
| 7th | Runtime Unroll | TripCount 未知, 动态检查 |

---

### 调用关系图

```
tryToUnrollLoop()
├── hasUnrollTransformation(L)              // 读取展开 metadata
├── hasUnrollAndJamTransformation(L)        // 读取 unroll-and-jam metadata
├── L->isLoopSimplifyForm()                 // 循环形式检查
├── gatherUnrollingPreferences()            // 收集展开偏好
│   ├── TTI.getUnrollingPreferences()       // 后端定制
│   └── hasUnrollTransformation(L)
├── gatherPeelingPreferences()              // 收集剥离偏好
│   └── TTI.getPeelingPreferences()         // 后端定制
├── CodeMetrics::collectEphemeralValues()   // 收集临时值
├── UnrollCostEstimator::UnrollCostEstimator() // 构造代价估计
│   └── CodeMetrics::analyzeBasicBlock()    // 分析每个 BB
├── UCE.canUnroll()                         // 可展开性检查
├── UCE.getRolledLoopSize()                // 获取循环大小
├── SE.getSmallConstantTripCount()          // 精确 trip count
├── SE.getSmallConstantTripMultiple()       // trip count 倍数
├── SE.getSmallConstantMaxTripCount()       // 最大 trip count
├── SE.isBackedgeTakenCountMaxOrZero()      // MaxOrZero 判断
├── computeUnrollCount()                    // ★ 策略决策核心
│   ├── UnrollPragmaInfo::UnrollPragmaInfo() // 解析 pragma
│   ├── shouldPragmaUnroll()                // Pragma 策略
│   ├── shouldFullUnroll()                  // 完全展开策略
│   │   ├── UCE.getUnrolledLoopSize()      // 计算展开后大小
│   │   └── analyzeLoopUnrollCost()         // 精细化代价分析
│   │       ├── TTI.getInstructionCost()   // 每条指令的代价
│   │       └── (模拟 TripCount 次迭代简化)
│   ├── computePeelCount()                  // 剥离策略
│   ├── shouldPartialUnroll()               // 部分展开策略
│   │   └── UCE.getUnrolledLoopSize()
│   └── (Runtime Unroll 决策)               // 运行时展开策略
├── peelLoop()                              // 执行循环剥离
│   └── simplifyLoopAfterUnroll()           // 简化剥离后的循环
├── getLoopConvergenceHeart()               // 收敛心检查
├── UnrollLoop()                            // ★ 执行展开
│   ├── SE.getSmallConstantMaxTripCount()
│   ├── SE.getSmallConstantTripCount()
│   ├── SE.getSmallConstantTripMultiple()
│   ├── (克隆循环体、重连边、DCE 死迭代)
│   └── simplifyLoopAfterUnroll()           // 简化展开后的循环
├── makeFollowupLoopID()                    // 生成 followup metadata
└── L->setLoopAlreadyUnrolled()             // 标记已展开
```

---

## UnrollLoop 实现细节完整解析

### 函数签名与返回值

```cpp
// llvm/lib/Transforms/Utils/LoopUnroll.cpp:680
LoopUnrollResult llvm::UnrollLoop(
    Loop *L,                    // 要展开的循环
    UnrollLoopOptions ULO,      // 展开选项 (Count, Runtime, Force, ...)
    LoopInfo *LI,               // 循环信息
    ScalarEvolution *SE,        // 标量演化
    DominatorTree *DT,          // 支配树
    AssumptionCache *AC,        // 假设缓存
    const TargetTransformInfo *TTI,
    OptimizationRemarkEmitter *ORE,
    bool PreserveLCSSA,         // 是否保持 LCSSA 形式
    Loop **RemainderLoop,       // [输出] 剩余循环(若存在)
    AAResults *AA);
```

返回 `FullyUnrolled` / `PartiallyUnrolled` / `Unmodified`。

`UnrollLoopOptions` 结构体包含：
- `Count`：展开次数
- `Force`：强制展开标志
- `AllowExpensiveTripCount`：允许高代价的 trip count 计算
- `UnrollRemainder`：是否展开 remainder loop
- `Runtime`：是否运行时展开
- `ForgetAllSCEV`：是否忘记所有 SCEV 信息
- `Heart`：convergence heart 指令
- `SCEVExpansionBudget`：SCEV 表达式展开的代价预算
- `RuntimeUnrollMultiExit`：运行时展开支持多退出
- `AddAdditionalAccumulators`：启用并行 reduction 累加器

---

### 一、前置安全检查 (行 686-807)

#### 1.1 结构完整性检查

| 检查 | 失败原因 |
|------|----------|
| `L->getLoopPreheader() == nullptr` | 无 preheader 块 |
| `L->getLoopLatch() == nullptr` | 无 latch 块 |
| `L->isSafeToClone() == false` | 含 indirectbr，无法克隆 |
| `Header->hasAddressTaken()` | header 地址被取 (`blockaddress`) |

#### 1.2 Latch 终结指令检查 (行 796-806)

LoopUnroll 限制 Latch 必须是：
- **无条件分支** (`UncondBrInst`)，或
- **有条件分支** (`CondBrInst`) **且** 该 latch 是 exiting block

如果条件 latch 不退出循环，则展开后无法正确重连边。

---

### 二、ExitInfo 构建与退出分析 (行 731-765)

**`ExitInfo` 结构体**：

```cpp
struct ExitInfo {
    unsigned TripCount;            // 此退出的精确 trip count (0=未知)
    unsigned TripMultiple;         // trip count 的倍数
    unsigned BreakoutTrip;         // 在此迭代退出 (在 unrolled body 中的位置)
    bool ExitOnTrue;               // true分支退出 还是 false分支退出
    BasicBlock *FirstExitingBlock; // 第一个保留为条件的退出块
    SmallVector<BasicBlock *> ExitingBlocks; // 所有退出块的副本
};
```

对每个 exiting block 分析：

- **TripCount 已知**（非 0）:
  - `BreakoutTrip = TripCount % ULO.Count` （退出发生在展开体的第几个迭代）
  - `TripMultiple = 0` （精确 count 已知，不需要倍数信息）

- **TripCount 未知**:
  - `BreakoutTrip = TripMultiple = gcd(ULO.Count, TripMultiple)` （利用倍数信息缩小可能的退出位置）

- **ExitOnTrue = !L->contains(BI->getSuccessor(0))**: 判断 true 分支是否指向循环外

---

### 三、完全展开判定与运行时展开 (行 767-828)

#### 3.1 `CompletelyUnroll` 判定

```cpp
const bool CompletelyUnroll = ULO.Count == MaxTripCount;
```

当 `ULO.Count == MaxTripCount`，展开迭代数等于最大 trip count → 可完全消除循环控制流。

#### 3.2 `PreserveOnlyFirst`

```cpp
const bool PreserveOnlyFirst = CompletelyUnroll && MaxOrZero;
```

若完全展开且 trip count 是 MaxOrZero（要么执行 Max 次要么 0 次），只需要保留第一次迭代的条件分支（作为 0 次执行的 guard）。

#### 3.3 LCSSA 修复需求检测 (行 785-788)

```cpp
bool NeedToFixLCSSA =
    PreserveLCSSA && CompletelyUnroll &&
    any_of(ExitBlocks, [](const BasicBlock *BB) { return isa<PHINode>(BB->begin()); });
```

完全展开时，exit block 中的 LCSSA phi 节点需要修复。

#### 3.4 `UnrollRuntimeLoopRemainder(...)` (行 815-828)

- **条件**: `ULO.Runtime == true`（trip count 运行时确定）
- **作用**: 插入运行时 guard，根据实际 trip count 决定跳转到 unrolled loop 还是 remainder loop
- **失败时**: 若 `ULO.Force` → 禁用 Runtime 模式继续；否则返回 `Unmodified`
- **关键参数**:
  - `EpilogProfitability`: 是否生成 epilogue remainder（vs prologue）
  - `UnrollRemainder`: 是否也展开 remainder loop 自身
  - `RuntimeUnrollMultiExit`: 支持多退出的运行时展开
  - `SCEVExpansionBudget`: SCEV 展开的代价预算上限

---

### 四、SCEV 失效 (行 860-875)

展开对循环的修改会使 SCEV 缓存失效：

- **`ForgetAllSCEV`**: 调用 `SE->forgetAllLoops()` 忘记所有循环
- **否则**: 调用 `SE->forgetTopmostLoop(L)` 只忘记最外层 + `forgetBlockAndLoopDispositions()`

> 必须忘记最外层循环而不仅是当前循环，因为内层退出分支的改变会影响外层循环的 trip count。

---

### 五、核心展开循环 (行 880-1113) — 展开操作的实质

这是整个函数最核心的部分——循环体的克隆与重组。

#### 5.1 Phi 节点收集 (行 882-886)

```cpp
ValueToValueMapTy LastValueMap;        // 追踪最新副本 -> 原始值的映射
std::vector<PHINode*> OrigPHINode;     // header 中所有 phi 节点
```

#### 5.2 并行 Reduction 检测 (行 893-921)

```cpp
DenseMap<PHINode *, RecurrenceDescriptor> Reductions;
bool CanAddAdditionalAccumulators = ...;
```

- **条件**：非完全展开、单基本块循环、展开次数 ≤ 4、BreakoutTrip == 0
- **作用**：对能被并行化的 reduction phi，展开后的每个迭代体内部将拥有自己的累加器 phi，最终在循环退出块合并，暴露指令级并行（ILP）

#### 5.3 RPO 遍历准备 (行 928-937)

```cpp
LoopBlocksDFS DFS(L);
DFS.perform(LI);
```

使用 RPO（Reverse Post Order）遍历保证 SSA 构建的正确性——`LastValueMap` 在使用前必须拥有正确的值。

#### 5.4 Debug 信息处理 (行 947-962)

若启用了 profiling 且非 FS Discriminator 模式，将 debug location 的 duplication factor 乘以 `ULO.Count`。

#### 5.5 noalias 元数据收集 (行 964-967)

```cpp
identifyNoAliasScopesToClone(L->getBlocks(), LoopLocalNoAliasDeclScopes);
```

循环内的 `!alias.scope` / `!noalias` 元数据需要在每次克隆时复制和适应。

#### 5.6 主克隆循环 (行 974-1113) — `It = 1 .. ULO.Count-1`

```cpp
for (unsigned It = 1; It != ULO.Count; ++It) {
```

每一轮迭代包含以下步骤：

**a) 克隆每个基本块** (行 979-981):

```cpp
BasicBlock *New = CloneBasicBlock(*BB, VMap, "." + Twine(It));
```

`CloneBasicBlock` 创建基本块的完整副本，用 `VMap` 记录原指令→新指令的映射。

**b) 插入函数并更新 LoopInfo** (行 982-989):

```cpp
Header->getParent()->insert(BlockInsertPt, New);  // 插入到上一个 latch 之后
addClonedBlockToLoopInfo(*BB, New, LI, NewLoops); // 更新循环信息
```

**c) Header 块特殊处理** (行 991-1037) — **这是展开中最核心的部分**：

- **普通 Phi** (行 994-1027):
  ```cpp
  Value *InVal = NewPHI->getIncomingValueForBlock(LatchBlock);
  if (It > 1 && L->contains(InValI))
      InVal = LastValueMap[InValI];  // 取上一次迭代的值
  VMap[OrigPHI] = InVal;             // 用前一次迭代的值作为本次迭代的输入
  NewPHI->eraseFromParent();         // 消除 phi
  ```
  关键洞察：展开后 phi 不再需要——每次迭代直接用前一次迭代产生的新值。

- **并行 Reduction Phi** (行 1000-1020):
  ```cpp
  // 用 recurrence identity 作为 phi 的初始值 (如加法用0, 乘法用1)
  NewPHI->setIncomingValueForBlock(Preheader,
      getRecurrenceIdentity(RdxDesc.getRecurrenceKind(), ...));
  // 用克隆体的值替换
  NewPHI->replaceUsesOfWith(InVal, VMap[InVal]);
  ```

- **Convergence Heart** (行 1030-1036): 消除 convergence heart intrinsic 的副本。

**d) 更新 LastValueMap** (行 1048-1051):

```cpp
LastValueMap[*BB] = New;
for (auto &VI : VMap)
    LastValueMap[VI->first] = VI->second;
```

维护从原始值到**最新迭代副本**的映射——后续迭代的 phi 需要从前一次迭代取值。

**e) Exit Block Phi 更新** (行 1054-1064):

```cpp
for (BasicBlock *Succ : successors(*BB)) {
    if (L->contains(Succ)) continue;  // 跳过循环内后继
    for (PHINode &PHI : Succ->phis()) {
        // 为新建的出口块后继添加 phi incoming value
        PHI.addIncoming(Incoming, New);
        SE->forgetLcssaPhiWithNewPredecessor(L, &PHI);
    }
}
```

为新创建的 exit 路径添加 phi 入边。

**f) 数组追踪** (行 1066-1078):

记录每次迭代的 header (`Headers.push_back(New)`)、latch (`Latches.push_back(New)`)、exiting block。

**g) DominatorTree 更新** (行 1082-1094):

```cpp
if (*BB == Header)
    DT->addNewBlock(New, Latches[It - 1]);  // 新 header 被上一次迭代的 latch 支配
else
    DT->addNewBlock(New, LastValueMap[BBIDom]);  // 其他块被上轮 idom 的副本支配
```

关键洞察：不需要重建 DT——展开的规律性允许增量更新：
- 新 header 被上一轮迭代的 latch 支配（因为只有从它才能跳过来）
- 其他块被上一轮迭代中该块 idom 的副本支配

**h) 指令重映射和假设注册** (行 1098-1103):

```cpp
remapInstructionsInBlocks(NewBlocks, LastValueMap);  // 重映射所有引用到最新副本
for (auto *II : assumes) AC->registerAssumption(II);
```

**i) noalias 元数据适应** (行 1105-1112):

```cpp
cloneAndAdaptNoAliasScopes(LoopLocalNoAliasDeclScopes, NewBlocks, ...);
```

#### 5.7 原始 Header Phi 节点收尾 (行 1115-1134)

```cpp
for (PHINode *PN : OrigPHINode) {
    if (CompletelyUnroll) {
        // 完全展开: 所有 phi 用 preheader 的值替换, 然后删除
        PN->replaceAllUsesWith(PN->getIncomingValueForBlock(Preheader));
        PN->eraseFromParent();
    } else if (ULO.Count > 1) {
        // 部分展开: 将 latch 入边重定向到最后一次迭代的 latch
        Value *InVal = PN->removeIncomingValue(LatchBlock, false);
        if (L->contains(InValI))
            InVal = LastValueMap[InVal];  // 取最后迭代的值
        PN->addIncoming(InVal, Latches.back());
    }
}
```

---

### 六、Latch 链重连 (行 1136-1147)

```cpp
for (unsigned i = 0, e = Latches.size(); i != e; ++i) {
    unsigned j = (i + 1) % e;
    Latches[i]->getTerminator()->replaceSuccessorWith(Headers[i], Headers[j]);
}
```

形成链式连接：

```
Iteration 0 latch ──→ Iteration 1 header
Iteration 1 latch ──→ Iteration 2 header
   ...
Last iteration latch ──→ Iteration 0 header (backedge)
```

**移除不适用的循环元数据**: 除最后一个 latch（即 backedge）外，所有中间 latch 的 `llvm.loop` 元数据被清除（因为中间 latch 不再是循环的 backedge）。

---

### 七、分支折叠 (行 1175-1296)

#### 7.1 `SetDest` Lambda (行 1176-1191)

将条件分支转换为无条件分支（当已知该迭代是退出还是不退出时）:

```cpp
auto SetDest = [&](BasicBlock *Src, bool WillExit, bool ExitOnTrue) {
    BasicBlock *Dest = Term->getSuccessor(ExitOnTrue ^ WillExit);
    BasicBlock *DeadSucc = Term->getSuccessor(1 - (ExitOnTrue ^ WillExit));
    DeadSucc->removePredecessor(Src, true);
    UncondBrInst::Create(Dest, Term->getIterator());
    Term->eraseFromParent();
};
```

#### 7.2 `WillExit` Lambda (行 1193-1224) — 决定某次迭代是否会退出

三种模式：

| 模式 | 逻辑 |
|------|------|
| **CompletelyUnroll + PreserveOnlyFirst** | 第1次迭代保留条件 (guard), 其余展开迭代中 j==0 时退出 |
| **CompletelyUnroll (一般)** | j==0 必定退出, j==TripCount 可能退出, 其余不退出 |
| **Runtime** | latch 的 j!=0 不退出, non-latch 保留条件 |
| **Partial (static trip count)** | `j != BreakoutTrip && j % TripMultiple != 0` → 不退出 |

#### 7.3 分支折叠执行 (行 1230-1263)

对每个 exit 的每个 iteration 副本:
- 调用 `WillExit` 判断对该迭代是否知道会退出/不退出
- 若确定：non-latch exiting → 记录 `FirstExitingBlock` 保留条件；latch → `SetDest()` 折叠
- 若不确定：`FirstExitingBlock` 指向第一个保留条件分支的迭代

#### 7.4 DominatorTree 更新 (行 1266-1286)

- **单退出块**: 手动将 exit block 的支配者从原始 exiting block 改为 `FirstExitingBlock`
- **多退出块**: 通过 `DTU.applyUpdates(DTUpdates)` 批量更新

#### 7.5 完全展开收尾 (行 1288-1295)

```cpp
if (!LatchIsExiting && CompletelyUnroll)
    changeToUnreachable(Latches.back()->getTerminator(), PreserveLCSSA);
```

若 latch 是非退出的无条件分支（且完全展开），最后一个 latch 变得不可达（因为 backedge 被移除）。

---

### 八、相邻基本块合并 (行 1318-1341)

```cpp
for (auto [I, Latch] : enumerate(Latches)) {
    ++IterCounts.back();
    if (auto *Term = dyn_cast<UncondBrInst>(Latch->getTerminator())) {
        BasicBlock *Dest = Term->getSuccessor();
        // 如果目标有唯一 predecessor，合并
        MergeBlockIntoPredecessor(Dest, DTUToUse, LI, ...);
    } else if (isa<CondBrInst>(Latch->getTerminator())) {
        // 条件 latch → 开始新的计数
        IterCounts.push_back(0);
        CondLatches.push_back(Latch);
        CondLatchNexts.push_back(Headers[(I + 1) % Latches.size()]);
    }
}
```

目的：将无条件 latch → header 的跳转简化为单一基本块，减少 CFG 开销。对于条件 latch，记录跨过的原始迭代数（`IterCounts`），用于后续概率修正。

---

### 九、概率修正 (行 1343-1347)

```cpp
if (ProbUpdateRequired)
    fixProbContradiction(ULO, OriginalLoopProb, CompletelyUnroll,
                         IterCounts, CondLatches, CondLatchNexts);
```

若折叠了条件分支（矛盾于原始循环的概率 `OriginalLoopProb`），修正各剩余条件 latch 的 branch weight，使其反映折叠后的正确概率。

---

### 十、并行 Reduction 合并 (行 1349-1379)

```cpp
if (!PartialReductions.empty()) {
    BasicBlock *ExitBlock = L->getExitBlock();
    // 在 exit block 中:
    //   result = PartialReductions[0] op PartialReductions[1] op ... op PartialReductions[n]
    Value *RdxResult = PartialReductions.front();
    for (Instruction *RdxPart : drop_begin(PartialReductions))
        RdxResult = Builder.CreateBinOp(Opcode, RdxPart, RdxResult, "bin.rdx");
    Phi.replaceAllUsesWith(RdxResult);
}
```

以加法 reduction 为例，原始代码：

```c
sum += A[i];
sum += A[i+1];
sum += A[i+2];
sum += A[i+3];
```

通过并行累加器展开为：

```c
acc0 += A[i+0];
acc1 += A[i+1];
acc2 += A[i+2];
acc3 += A[i+3];
// 最后合并 sum = acc0 + acc1 + acc2 + acc3
```

这消除了串行依赖，暴露了 ILP。

---

### 十一、清理与收尾 (行 1388-1500)

#### 11.1 循环移除

```cpp
if (CompletelyUnroll) {
    LI->erase(L);   // 从 LoopInfo 中删除循环
    L = nullptr;
}
```

#### 11.2 `simplifyLoopAfterUnroll(...)` (行 1400-1402)

对结果循环进行简化：常量传播、死代码消除、IV 简化、新 phi 节点的优化。

#### 11.3 Trip Count 元数据更新 (行 1444-1450)

```cpp
unsigned NewTripCount = *OriginalTripCount / ULO.Count;
if (!ULO.Runtime && *OriginalTripCount % ULO.Count)
    ++NewTripCount;  // 不能整除 → ceil
setLoopEstimatedTripCount(L, NewTripCount);
```

#### 11.4 LCSSA 修复 (行 1474-1488)

若 `NeedToFixLCSSA`：在最外层受影响循环上调用 `formLCSSARecursively(...)`。

#### 11.5 `simplifyLoop(...)` (行 1492-1497)

```cpp
simplifyLoop(OuterL, DT, LI, SE, AC, nullptr, PreserveLCSSA);
```

将外层循环（或受影响的子循环）恢复到 LoopSimplify 形式。

---

### 总体流程图

```
UnrollLoop()
│
├─ [1] 前置检查: preheader, latch, isSafeToClone, hasAddressTaken
│
├─ [2] 分析 ExitingBlocks → ExitInfo {TripCount, TripMultiple, BreakoutTrip, ExitOnTrue}
│          │
│          ├─ TripCount 已知 ──→ BreakoutTrip = TripCount % Count
│          └─ TripCount 未知 ──→ BreakoutTrip = gcd(Count, TripMultiple)
│
├─ [3] CompletelyUnroll = (Count == MaxTripCount)
│      ├─ PreserveOnlyFirst = CompletelyUnroll && MaxOrZero
│      └─ Runtime: 调用 UnrollRuntimeLoopRemainder() 插入运行时 guard
│
├─ [4] SCEV 失效: forgetTopmostLoop() 或 forgetAllLoops()
│
├─ [5] 主克隆循环 (It = 1 .. Count-1):
│      │  for each BB in RPO:
│      │    ├─ CloneBasicBlock(BB, VMap)
│      │    ├─ if Header:
│      │    │    ├─ 普通 Phi: 用 LastValueMap[上一次迭代的值] 替换, 消除 Phi
│      │    │    └─ Reduction Phi: 设置 identity 初值, 追踪 partial reduction
│      │    ├─ 更新 LastValueMap (映射到最新副本)
│      │    ├─ 更新 exit block phi (添加新入边)
│      │    ├─ 更新 DT (新 header 被上轮 latch 支配)
│      │    └─ remapInstructionsInBlocks() + noalias 适应
│
├─ [6] 原始 header Phi 收尾:
│      ├─ 完全展开: replaceAllUsesWith(preheader 入边值), phi 删除
│      └─ 部分展开: latch 入边重定向到 Latches.back()
│
├─ [7] Latch 链重连: latch[i] → header[i+1], 最后 latch → header[0]
│
├─ [8] 分支折叠 (WillExit + SetDest):
│      ├─ 知道退出的迭代 → UncondBrInst
│      └─ 知道不退出的迭代 → 删除未执行的出边
│
├─ [9] 相邻 BB 合并 (MergeBlockIntoPredecessor)
│
├─ [10] 概率修正 (fixProbContradiction)
│
├─ [11] 并行 Reduction 合并 (若启用: 在 exit block 中 BinOp 合并)
│
├─ [12] simplifyLoopAfterUnroll(): 常量传播/死代码消除
│
├─ [13] 元数据更新: trip count, branch weights
│
├─ [14] 完全展开: LI->erase(L), LCSSA 修复
│
├─ [15] simplifyLoop(OuterL): 恢复 LoopSimplify 形式
│
└─ [16] 返回 FullyUnrolled / PartiallyUnrolled
```

---

### 关键设计要点

1. **RPO 顺序保证 SSA 正确性**：克隆必须按 RPO 顺序，才能使 `LastValueMap` 在使用前拥有正确的值。如果先克隆一个使用 phi 值的块再克隆 header，就会拿到旧的值。

2. **Phi 消除是关键优化**：展开后的 phi 用上一次迭代的值直接替换——这正是展开消除循环开销的核心。在每次展开的迭代中，phi 节点被替换为实际的流水线化值。

3. **ExitInfo 的分支折叠**：TripCount 信息被充分利用来将条件分支转为无条件分支。例如当 TripCount=10、Count=4 时，第 2-3 次迭代的 latch 分支可以无条件跳回（不是退出点）。

4. **DominatorTree 增量更新**：不是重建 DT，而是利用展开的规律性做增量更新——新 header 被上轮 latch 支配，其他块的 copy 被上轮 idom 的 copy 支配。这比重建 DT 高效得多。

5. **并行 Reduction**：通过创建独立累加器暴露 ILP（指令级并行），在 exit block 最终合并。虽然实现目前限制为单基本块循环且 ≤4 次展开，但这是一个积极的优化方向。

6. **Remainder Loop 处理**：当 trip count 不是展开次数的整数倍时，需要 remainder loop 处理剩余的迭代。运行时展开模式下，通过 `UnrollRuntimeLoopRemainder` 生成 guard 分支在运行时选择路径。

7. **LCSSA 保持**：整个过程中时刻跟踪 LCSSA 形式是否需要修复，确保 exit block 的 phi 节点有正确的 incoming value。

---

## 相关源文件

| 文件 | 内容 |
|------|------|
| `llvm/lib/Transforms/Scalar/LoopUnrollPass.cpp` | `tryToUnrollLoop`, `computeUnrollCount`, `gatherUnrollingPreferences`, `shouldFullUnroll`, `shouldPartialUnroll`, `shouldPragmaUnroll`, `analyzeLoopUnrollCost`, `UnrollCostEstimator` |
| `llvm/lib/Transforms/Utils/LoopUnroll.cpp` | `UnrollLoop`, `simplifyLoopAfterUnroll`, `UnrollRuntimeLoopRemainder` |
| `llvm/lib/Transforms/Utils/LoopPeel.cpp` | `peelLoop`, `computePeelCount`, `gatherPeelingPreferences` |
| `llvm/lib/Transforms/Utils/LoopUtils.cpp` | `hasUnrollTransformation`, `hasUnrollAndJamTransformation` |
