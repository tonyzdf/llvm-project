# LLVM New Pass Manager: 架构全解

> 以 `opt -aa-pipeline=basic-aa -passes='loop-mssa(licm)' licm_test.ll` 为追踪案例

---

## 目录

**Part 1 — 基础概念**
- [1.1 IR 单元层级](#11-ir-单元层级)
- [1.2 AnalysisManager 与 PassManager](#12-analysismanager-与-passmanager)
- [1.3 核心问题：跨层访问](#13-核心问题跨层访问)

**Part 2 — Proxy 系统：跨层桥接**
- [2.1 为什么需要 Proxy](#21-为什么需要-proxy)
- [2.2 InnerAnalysisManagerProxy（向下代理）](#22-inneranalysismanagerproxy向下代理)
- [2.3 OuterAnalysisManagerProxy（向上代理）](#23-outeranalysismanagerproxy向上代理)
- [2.4 Inner vs Outer 对比](#24-inner-vs-outer-对比)
- [2.5 完整代理矩阵](#25-完整代理矩阵)
- [2.6 crossRegisterProxies：编织代理网络](#26-crossregisterproxies编织代理网络)
- [2.7 为什么 LoopAnalysisManager 需要 Proxy，而 DominatorTreeAnalysis 不需要](#27-为什么-loopanalysismanager-需要-proxy而-dominatortreeanalysis-不需要)

**Part 3 — Pass Adaptor：跨层执行**
- [3.1 FunctionToLoopPassAdaptor](#31-functiontoloopassadaptor)
- [3.2 Proxy 与 Adaptor 的根本区别](#32-proxy-与-adaptor-的根本区别)
- [3.3 Pipeline 构造](#33-pipeline-构造)

**Part 4 — Analysis 生命周期**
- [4.1 注册：registerPass](#41-注册registerpass)
- [4.2 惰性运行：getResult → getResultImpl](#42-惰性运行getresult--getresultimpl)
- [4.3 缓存结构](#43-缓存结构)
- [4.4 LoopStandardAnalysisResults](#44-loopstandardanalysisresults)

**Part 5 — Invalidation：失效管理**
- [5.1 PreservedAnalyses 机制](#51-preservedanalyses-机制)
- [5.2 同层失效：AM::invalidate](#52-同层失效aminvalidate)
- [5.3 跨层失效：为什么 Proxy 需要 invalidate](#53-跨层失效为什么-proxy-需要-invalidate)
- [5.4 Inner Proxy invalidate：积极清理](#54-inner-proxy-invalidate积极清理)
- [5.5 Outer Proxy invalidate：延迟映射](#55-outer-proxy-invalidate延迟映射)
- [5.6 完整跨层失效流程](#56-完整跨层失效流程)

**Part 6 — 完整追踪**
- [6.1 Pipeline 解析](#61-pipeline-解析)
- [6.2 AM 创建与注册](#62-am-创建与注册)
- [6.3 执行追踪](#63-执行追踪)

**Part 7 — 深度专题**
- [7.1 AAResults 与 BasicAA](#71-aaresults-与-basicaa)
- [7.2 ResultConcept 类型擦除](#72-resultconcept-类型擦除)

**附录**
- [A. 测试用例](#a-测试用例)
- [B. optnone 陷阱](#b-optnone-陷阱)
- [C. noalias 的作用](#c-noalias-的作用)
- [D. 参考源码位置](#d-参考源码位置)

---

# Part 1 — 基础概念

## 1.1 IR 单元层级

LLVM 的 IR 组织成严格的包含层级：

```
Module                    (最外层 — 一个编译单元)
 ├── CGSCC (SCC)         (调用图强连通分量)
 │    └── Function        (函数)
 │         └── Loop       (循环，最内层)
 └── Function             (不在 SCC 中的函数)
      └── Loop
```

**物理包含关系**：每个 Function 被恰好一个 Module 包含。每个 Loop 被恰好一个 Function 包含。

---

## 1.2 AnalysisManager 与 PassManager

对应四个 IR 层级，有两组并行的管理器：

```
                     AnalysisManager                   PassManager
                     (管理分析结果)                     (管理变换执行)
Module   层:    ModuleAnalysisManager (MAM)       ModulePassManager (MPM)
CGSCC    层:    CGSCCAnalysisManager (CGAM)      CGSCCPassManager (CGPM)
Function 层:    FunctionAnalysisManager (FAM)    FunctionPassManager (FPM)
Loop     层:    LoopAnalysisManager (LAM)        LoopPassManager (LPM)
```

**关键区别**：

| | AnalysisManager | PassManager |
|---|---|---|
| 管理什么 | Analysis 的创建、缓存、失效 | Pass 的顺序执行 |
| 运行什么 | Analysis（分析，只读） | Transform（变换，可修改 IR） |
| 返回值 | `Result &`（分析结果引用） | `PreservedAnalyses`（声明哪些分析仍然有效） |
| 何时创建 | 启动时创建，一直存在 | 解析命令行时构造，运行时不变 |

```cpp
// NewPMDriver.cpp:415-418 — 四个 AM 在启动时同时创建
LoopAnalysisManager  LAM;     // 管理 Loop 级分析
FunctionAnalysisManager FAM;  // 管理 Function 级分析
CGSCCAnalysisManager CGAM;    // 管理 CGSCC 级分析
ModuleAnalysisManager MAM;    // 管理 Module 级分析
```

---

## 1.3 核心问题：跨层访问

每个 AnalysisManager 是独立的 — FAM 只知道如何为 Function 创建/缓存分析，LAM 只知道如何为 Loop 创建/缓存分析。但实际优化中，跨层访问无处不在：

```
场景 1: FunctionToLoopPassAdaptor（Function pass）需要运行 Loop pass
        → 需要访问 LoopAnalysisManager

场景 2: LICM（Loop pass）需要 AAResults、DominatorTree、ScalarEvolution
        → 这些都是 Function 级分析，存在 FAM 中

场景 3: Module pass 需要查看所有函数的分析汇总
        → 需要访问 FunctionAnalysisManager
```

**解决方案**：两个互补的机制 —

| 机制 | 解决什么问题 |
|---|---|
| **Proxy 系统** | AM 之间的互访（分析访问维度的桥接） |
| **Pass Adaptor** | PM 之间的嵌套（变换执行维度的桥接） |

---

# Part 2 — Proxy 系统：跨层桥接

## 2.1 为什么需要 Proxy

每个 AnalysisManager 是独立创建的，没有内置的层级连接：

```cpp
LoopAnalysisManager  LAM;     // 对象 A
FunctionAnalysisManager FAM;  // 对象 B — 完全独立，A 不知道 B 的存在
```

Proxy 的本质是**将一个 AnalysisManager 的引用包装成"分析"，注册到另一个 AnalysisManager 中**。这样跨层访问就可以通过标准的 `getResult<>()` 机制完成。

---

## 2.2 InnerAnalysisManagerProxy（向下代理）

### 命名逻辑

**"Inner" 描述的是被代理的 Manager** — 它代理的是内层（更具体的 IR 单元）的 AnalysisManager。

```
InnerAnalysisManagerProxy<FooAM, BarUnit>
→ 注册在 BarUnit 对应的 AM 中（外层）
→ 提供对 FooAM 的访问（内层）
→ FooAM 对应的 IR 单元被 BarUnit 对应的 IR 单元所包含
```

### 完整定义

```cpp
// PassManager.h:565-657
/// An analysis over an "outer" IR unit that provides access to an
/// analysis manager over an "inner" IR unit.  The inner unit must be
/// contained in the outer unit.
template <typename AnalysisManagerT, typename IRUnitT, typename... ExtraArgTs>
class InnerAnalysisManagerProxy
    : public AnalysisInfoMixin<
          InnerAnalysisManagerProxy<AnalysisManagerT, IRUnitT>> {
public:
  class Result {
  public:
    explicit Result(AnalysisManagerT &InnerAM) : InnerAM(&InnerAM) {}

    Result(Result &&Arg) : InnerAM(std::move(Arg.InnerAM)) {
      Arg.InnerAM = nullptr;   // move 后清空源，确保不会 double-clear
    }

    ~Result() {
      if (!InnerAM) return;
      InnerAM->clear();        // RAII: 析构时清空内层 AM 的所有缓存
    }

    /// 完整访问：可读可写，可触发新分析的创建
    AnalysisManagerT &getManager() { return *InnerAM; }

    /// 失效处理（见 Part 5）
    bool invalidate(IRUnitT &IR, const PreservedAnalyses &PA,
                    typename AnalysisManager<IRUnitT, ExtraArgTs...>::Invalidator &Inv);

  private:
    AnalysisManagerT *InnerAM;  // 指向内层 AM 的指针
  };

  explicit InnerAnalysisManagerProxy(AnalysisManagerT &InnerAM)
      : InnerAM(&InnerAM) {}

  Result run(IRUnitT &IR, AnalysisManager<IRUnitT, ExtraArgTs...> &AM,
             ExtraArgTs...) {
    return Result(*InnerAM);    // 创建 Result，嵌入 InnerAM 指针
  }

private:
  AnalysisManagerT *InnerAM;
};
```

### 关键特征

1. **提供完整访问**：`getManager()` 返回 AM 引用，可以触发新分析的惰性运行
2. **RAII 生命周期**：Result 析构时调用 `InnerAM->clear()`，彻底清空内层 AM 的所有缓存
3. **注册在外层 AM**：例如 `LoopAnalysisManagerFunctionProxy` 注册在 **FAM** 中
4. **active invalidation**：当核心分析失效时，主动清空内层 AM

### 实例

```cpp
// InnerAnalysisManagerProxy 的具体实例：

// 1. FAM 在 MAM 中可见
using FunctionAnalysisManagerModuleProxy =
    InnerAnalysisManagerProxy<FunctionAnalysisManager, Module>;
//  注册在 MAM → 提供对 FAM（内层）的访问

// 2. CGAM 在 MAM 中可见
using CGSCCAnalysisManagerModuleProxy =
    InnerAnalysisManagerProxy<CGSCCAnalysisManager, Module>;

// 3. LAM 在 FAM 中可见 ← 关键！FunctionToLoopPassAdaptor 依赖它
using LoopAnalysisManagerFunctionProxy =
    InnerAnalysisManagerProxy<LoopAnalysisManager, Function>;
//  注册在 FAM → 提供对 LAM（内层）的访问
```

---

## 2.3 OuterAnalysisManagerProxy（向上代理）

### 命名逻辑

**"Outer" 描述的是被代理的 Manager** — 它代理的是外层（更抽象的 IR 单元）的 AnalysisManager。

```
OuterAnalysisManagerProxy<FooAM, BarUnit>
→ 注册在 BarUnit 对应的 AM 中（内层）
→ 提供对 FooAM 的访问（外层）
→ FooAM 对应的 IR 单元包含 BarUnit 对应的 IR 单元
```

### 完整定义

```cpp
// PassManager.h:707-799
/// An analysis over an "inner" IR unit that provides access to an
/// analysis manager over an "outer" IR unit.
///
/// This proxy only exposes the const interface of the outer analysis
/// manager, to indicate that you cannot cause an outer analysis to run
/// from within an inner pass. Instead, you must rely on the
/// getCachedResult API.
template <typename AnalysisManagerT, typename IRUnitT, typename... ExtraArgTs>
class OuterAnalysisManagerProxy
    : public AnalysisInfoMixin<
          OuterAnalysisManagerProxy<AnalysisManagerT, IRUnitT, ExtraArgTs...>> {
public:
  class Result {
  public:
    explicit Result(const AnalysisManagerT &OuterAM) : OuterAM(&OuterAM) {}

    /// 只读访问：只能拿缓存，不能触发新分析的创建
    template <typename PassT, typename IRUnitTParam>
    typename PassT::Result *getCachedResult(IRUnitTParam &IR) const {
      typename PassT::Result *Res =
          OuterAM->template getCachedResult<PassT>(IR);
      if (Res)
        OuterAM->template verifyNotInvalidated<PassT>(IR, Res);
      return Res;   // 如果没缓存，返回 nullptr（不会惰性创建）
    }

    /// 失效处理（见 Part 5）— 维护延迟失效映射表
    bool invalidate(IRUnitT &IRUnit, const PreservedAnalyses &PA,
                    typename AnalysisManager<IRUnitT, ExtraArgTs...>::Invalidator &Inv) {
      SmallVector<AnalysisKey *, 4> DeadKeys;
      for (auto &KeyValuePair : OuterAnalysisInvalidationMap) {
        AnalysisKey *OuterID = KeyValuePair.first;
        auto &InnerIDs = KeyValuePair.second;
        llvm::erase_if(InnerIDs, [&](AnalysisKey *InnerID) {
          return Inv.invalidate(InnerID, IRUnit, PA);
        });
        if (InnerIDs.empty())
          DeadKeys.push_back(OuterID);
      }
      for (auto *OuterID : DeadKeys)
        OuterAnalysisInvalidationMap.erase(OuterID);

      return false;  // Proxy 本身永远有效
    }

    /// 注册延迟失效：InnerAnalysis 声明依赖 OuterAnalysis
    template <typename OuterAnalysisT, typename InvalidatedAnalysisT>
    void registerOuterAnalysisInvalidation() {
      AnalysisKey *OuterID = OuterAnalysisT::ID();
      AnalysisKey *InvalidatedID = InvalidatedAnalysisT::ID();
      auto &InvalidatedIDList = OuterAnalysisInvalidationMap[OuterID];
      if (!llvm::is_contained(InvalidatedIDList, InvalidatedID))
        InvalidatedIDList.push_back(InvalidatedID);
    }

    const SmallDenseMap<AnalysisKey *, TinyPtrVector<AnalysisKey *>, 2> &
    getOuterInvalidations() const {
      return OuterAnalysisInvalidationMap;
    }

  private:
    const AnalysisManagerT *OuterAM;   // 指向外层 AM 的指针（const）

    /// 外层分析 ID → 依赖它的内层分析 ID 列表
    SmallDenseMap<AnalysisKey *, TinyPtrVector<AnalysisKey *>, 2>
        OuterAnalysisInvalidationMap;
  };
};
```

### 关键特征

1. **只读访问**：`getCachedResult()` 只返回已有缓存，不会触发新分析。这是为了避免非确定性 — 不同 Loop pass 触发 Function 级分析的重算会导致不一致
2. **失效不积极清理**：`invalidate()` 永远返回 `false`，由 Inner proxy 负责实际清理
3. **延迟失效映射**：`OuterAnalysisInvalidationMap` 记录了跨层依赖关系
4. **注册在内层 AM**：例如 `FunctionAnalysisManagerLoopProxy` 注册在 **LAM** 中

### 实例

```cpp
// OuterAnalysisManagerProxy 的具体实例：

// 1. MAM 在 FAM 中可见（只读）
using ModuleAnalysisManagerFunctionProxy =
    OuterAnalysisManagerProxy<ModuleAnalysisManager, Function>;
//  注册在 FAM → 提供对 MAM（外层）的只读访问

// 2. MAM 在 CGAM 中可见（只读）
using ModuleAnalysisManagerCGSCCProxy =
    OuterAnalysisManagerProxy<ModuleAnalysisManager, CGSCC>;

// 3. CGAM 在 FAM 中可见（只读）
using CGSCCAnalysisManagerFunctionProxy =
    OuterAnalysisManagerProxy<CGSCCAnalysisManager, Function>;

// 4. FAM 在 LAM 中可见（只读）← Loop pass 可通过它读 Function 分析缓存
using FunctionAnalysisManagerLoopProxy =
    OuterAnalysisManagerProxy<FunctionAnalysisManager, Loop,
                              LoopStandardAnalysisResults &>;
//  注册在 LAM → 提供对 FAM（外层）的只读访问
```

---

## 2.4 Inner vs Outer 对比

| 维度 | `InnerAnalysisManagerProxy` | `OuterAnalysisManagerProxy` |
|---|---|---|
| **命名含义** | 代理 **Inner** AM | 代理 **Outer** AM |
| **注册位置** | 外层 AM | 内层 AM |
| **被代理的 AM** | 内层 AM（如 FAM 在 MAM 中、LAM 在 FAM 中） | 外层 AM（如 MAM 在 FAM 中、FAM 在 LAM 中） |
| **访问权限** | `getManager()` → **完整引用**，可触发新分析 | `getCachedResult()` → **只读**，仅返回已有缓存 |
| **物理包含关系** | 外层 IR ⊃ 内层 IR | 内层 IR ⊂ 外层 IR |
| **invalidate 行为** | **积极清理**：核心分析失效时直接清空内层 AM | **延迟映射**：维护失效表，返回 `false` |
| **Result 生命周期** | RAII — 析构时 `InnerAM->clear()` | 不拥有 AM — 析构无副作用 |

### 为什么访问权限不同

```
InnerProxy (向下):  Outer(Module) ⊃ Inner(Function)
  Module 包含很多 Function
  → Module pass 自然可以操作 Function 级分析
  → 允许创建新的 Function 分析 ✓

OuterProxy (向上):  Inner(Loop) ⊂ Outer(Function)
  Loop 被 Function 包含
  → Loop pass 触发 Function 分析重算会导致非确定性
    （因为其他 Loop pass 可能也依赖于相同 Function 分析的同一版本）
  → 只允许读取已有的缓存 ✗
```

---

## 2.5 完整代理矩阵

```
  IR 层级:   Module  ←──  CGSCC  ←──  Function  ←──  Loop
             (最外层)                            (最内层)


  ═══════════════════════════════════════════════════════════
  InnerAnalysisManagerProxy (向下，完整访问)
  ═══════════════════════════════════════════════════════════

  FunctionAnalysisManagerModuleProxy
    = InnerAnalysisManagerProxy<FAM, Module>
    → 注册在 MAM, 提供对 FAM 的完整访问

  CGSCCAnalysisManagerModuleProxy
    = InnerAnalysisManagerProxy<CGAM, Module>
    → 注册在 MAM, 提供对 CGAM 的完整访问

  LoopAnalysisManagerFunctionProxy
    = InnerAnalysisManagerProxy<LAM, Function>
    → 注册在 FAM, 提供对 LAM 的完整访问
    → FunctionToLoopPassAdaptor 通过它拿到 LAM，调度 Loop pass


  ═══════════════════════════════════════════════════════════
  OuterAnalysisManagerProxy (向上，只读访问)
  ═══════════════════════════════════════════════════════════

  ModuleAnalysisManagerCGSCCProxy
    = OuterAnalysisManagerProxy<MAM, CGSCC>
    → 注册在 CGAM, 提供对 MAM 的只读访问

  ModuleAnalysisManagerFunctionProxy
    = OuterAnalysisManagerProxy<MAM, Function>
    → 注册在 FAM, 提供对 MAM 的只读访问

  CGSCCAnalysisManagerFunctionProxy
    = OuterAnalysisManagerProxy<CGAM, Function>
    → 注册在 FAM, 提供对 CGAM 的只读访问

  FunctionAnalysisManagerLoopProxy
    = OuterAnalysisManagerProxy<FAM, Loop, LSAR&>
    → 注册在 LAM, 提供对 FAM 的只读访问
    → Loop pass 可通过它调用 getCachedResult 读取 FAM 缓存
```

---

## 2.6 crossRegisterProxies：编织代理网络

### 源码

```cpp
// PassBuilder.cpp:2591-2613
void PassBuilder::crossRegisterProxies(LoopAnalysisManager &LAM,
                                       FunctionAnalysisManager &FAM,
                                       CGSCCAnalysisManager &CGAM,
                                       ModuleAnalysisManager &MAM,
                                       MachineFunctionAnalysisManager *MFAM) {
  // Inner proxies (向下)
  MAM.registerPass([&] { return FunctionAnalysisManagerModuleProxy(FAM); });
  MAM.registerPass([&] { return CGSCCAnalysisManagerModuleProxy(CGAM); });
  FAM.registerPass([&] { return LoopAnalysisManagerFunctionProxy(LAM); });

  // Outer proxies (向上)
  CGAM.registerPass([&] { return ModuleAnalysisManagerCGSCCProxy(MAM); });
  FAM.registerPass([&] { return CGSCCAnalysisManagerFunctionProxy(CGAM); });
  FAM.registerPass([&] { return ModuleAnalysisManagerFunctionProxy(MAM); });
  LAM.registerPass([&] { return FunctionAnalysisManagerLoopProxy(FAM); });

  // MachineFunction proxies (可选)
  if (MFAM) { /* ... */ }
}
```

### 建立的双向网络

```
                    crossRegisterProxies

         Inner ↓                    Outer ↑
         ────────                   ───────

  MAM  ←──→  CGAM  ←──→  FAM  ←──→  LAM

  每个双向箭头 = 一对 Inner+Outer Proxy

  编程时的 lambda 捕获：
    MAM.registerPass([&] { return FunctionAnalysisManagerModuleProxy(FAM); });
                      ↑                                                  ↑
                      │                                   构造时捕获 FAM 引用
                      注册进 MAM
```

### 注册后 FAM 的内部状态

```
FAM.AnalysisPasses = {
  // ... 所有 Function 级分析的工厂 ...

  LoopAnalysisManagerFunctionProxy::ID → λ { return LoopAnalysisManagerFunctionProxy(LAM); },
  ModuleAnalysisManagerFunctionProxy::ID → λ { return ModuleAnalysisManagerFunctionProxy(MAM); },
  CGSCCAnalysisManagerFunctionProxy::ID → λ { return CGSCCAnalysisManagerFunctionProxy(CGAM); },
  // ...
}

FAM.AnalysisResults = {}                   ← 缓存为空，运行时才填入
```

---

## 2.7 为什么 LoopAnalysisManager 需要 Proxy，而 DominatorTreeAnalysis 不需要

这是两个**完全不同类型**的对象：

| | `DominatorTreeAnalysis` | `LoopAnalysisManager` |
|---|---|---|
| **是什么** | Analysis（分析） | AnalysisManager（分析管理器） |
| **运行在** | Function（同层） | Loop（不同层） |
| **被谁直接管理** | FAM | 自己就是一个 Manager |
| **是否需要 Proxy** | ❌ 同层直接访问 | ✅ 跨层必须桥接 |

**DominatorTreeAnalysis 不需要 Proxy** 因为它就是一个注册在 FAM 中的普通分析。Function pass 调用 `FAM.getResult<DominatorTreeAnalysis>(F)`，FAM 直接创建/缓存/返回 — 全程在同一层内完成。

**LoopAnalysisManager 需要 Proxy** 因为它本身是一个 Manager，且操作在不同的 IR 层级。`FunctionToLoopPassAdaptor` 收到 `FunctionAnalysisManager &AM`，但需要 `LoopAnalysisManager` 来运行 Loop pass。唯一的办法是通过 FAM 中的 Proxy 拿到 LAM 引用：

```cpp
// FunctionToLoopPassAdaptor::run() 中:
auto &LAMFP = AM.getResult<LoopAnalysisManagerFunctionProxy>(F);
LoopAnalysisManager &LAM = LAMFP.getManager();  // 拿到 LAM 引用
```

**类比**：

```
FAM 直接管理的（同层）：
  DominatorTreeAnalysis   → FAM 直接创建/缓存 DT
  LoopAnalysis            → FAM 直接创建/缓存 LoopInfo
  ScalarEvolutionAnalysis → FAM 直接创建/缓存 SE

FAM 通过 Proxy 管理的（跨层）：
  LoopAnalysisManagerFunctionProxy  → 指向 LAM（另一个独立对象）
  ModuleAnalysisManagerFunctionProxy → 指向 MAM
```

---

# Part 3 — Pass Adaptor：跨层执行

## 3.1 FunctionToLoopPassAdaptor

### 定义

```cpp
// LoopPassManager.h:398-431
class FunctionToLoopPassAdaptor
    : public PassInfoMixin<FunctionToLoopPassAdaptor> {
public:
  explicit FunctionToLoopPassAdaptor(std::unique_ptr<PassConceptT> Pass,
                                     bool UseMemorySSA = false,
                                     bool LoopNestMode = false)
      : Pass(std::move(Pass)), UseMemorySSA(UseMemorySSA),
        LoopNestMode(LoopNestMode) {
    LoopCanonicalizationFPM.addPass(LoopSimplifyPass());
    LoopCanonicalizationFPM.addPass(LCSSAPass());
  }

  PreservedAnalyses run(Function &F, FunctionAnalysisManager &AM);

private:
  std::unique_ptr<PassConceptT> Pass;            // 包含 LoopPassManager
  FunctionPassManager LoopCanonicalizationFPM;   // LoopSimplify + LCSSA
  bool UseMemorySSA = false;
  const bool LoopNestMode;
};
```

### run() 核心逻辑

```cpp
// LoopPassManager.cpp:193-342
PreservedAnalyses FunctionToLoopPassAdaptor::run(Function &F,
                                                 FunctionAnalysisManager &AM) {
  // ═══ 阶段 0: 规范循环 ═══
  PassInstrumentation PI = AM.getResult<PassInstrumentationAnalysis>(F);
  PreservedAnalyses PA = PreservedAnalyses::all();
  PA = LoopCanonicalizationFPM.run(F, AM);  // LoopSimplify + LCSSA

  // ═══ 阶段 1: 收集 Function 级分析 ═══
  LoopInfo &LI = AM.getResult<LoopAnalysis>(F);
  if (LI.empty()) return PA;

  MemorySSA *MSSA = UseMemorySSA
      ? (&AM.getResult<MemorySSAAnalysis>(F).getMSSA()) : nullptr;

  LoopStandardAnalysisResults LAR = {
      AM.getResult<AAManager>(F),
      AM.getResult<AssumptionAnalysis>(F),
      AM.getResult<DominatorTreeAnalysis>(F),
      AM.getResult<LoopAnalysis>(F),
      AM.getResult<ScalarEvolutionAnalysis>(F),
      AM.getResult<TargetLibraryAnalysis>(F),
      AM.getResult<TargetIRAnalysis>(F),
      MSSA
  };

  // ═══ 阶段 2: 获取 LAM ═══
  auto &LAMFP = AM.getResult<LoopAnalysisManagerFunctionProxy>(F);
  if (UseMemorySSA) LAMFP.markMSSAUsed();
  LoopAnalysisManager &LAM = LAMFP.getManager();

  // ═══ 阶段 3: 后序遍历所有循环 ═══
  SmallPriorityWorklist<Loop *, 4> Worklist;
  LPMUpdater Updater(Worklist, LAM, LoopNestMode);
  appendLoopsToWorklist(LI, Worklist);

  do {
    Loop *L = Worklist.pop_back_val();
    Updater.CurrentL = L;

    if (!PI.runBeforePass<Loop>(*Pass, *L)) continue;

    PreservedAnalyses PassPA = Pass->run(*L, LAM, LAR, Updater);
    //                         ↑ 调用 LoopPassManager::run()
    //                           在其内部依次调度 LICMPass::run()

    if (!Updater.skipCurrentLoop())
      LAM.invalidate(*L, PassPA);       // 处理 Loop 级分析失效

    PA.intersect(std::move(PassPA));     // 累积 PA 用于 Function 级失效
  } while (!Worklist.empty());

  PA.preserveSet<AllAnalysesOn<Loop>>();
  PA.preserve<LoopAnalysisManagerFunctionProxy>();
  PA.preserve<DominatorTreeAnalysis>();
  PA.preserve<LoopAnalysis>();
  PA.preserve<ScalarEvolutionAnalysis>();
  if (UseMemorySSA) PA.preserve<MemorySSAAnalysis>();
  return PA;
}
```

### 职责总结

```
FunctionToLoopPassAdaptor  =  领班
  ├─ 规划阶段：自动加 LoopSimplify + LCSSA（建立规范循环形式）
  ├─ 准备阶段：从 FAM 收集所有工具箱材料（LAR: AA, DT, LI, SE, MSSA...）
  ├─ 调度阶段：后序遍历所有循环，逐个交给施工队
  └─ 收尾阶段：处理失效，声明保留

LoopPassManager            =  施工队调度
  ├─ 管理 LAM（loop 级分析缓存）
  ├─ 持有 loop pass 列表（[LICMPass, LoopRotatePass, ...]）
  └─ 顺序调度每个 loop pass，处理 pass 间 invalidation

LICMPass                   =  具体工人
  ├─ 从 LAR 拿 AA 引用
  ├─ 从 LAM 请求 loop 级分析（如果需要）
  └─ 执行 hoist / sink 逻辑
```

---

## 3.2 Proxy 与 Adaptor 的根本区别

| 维度 | Proxy（如 FunctionAnalysisManagerModuleProxy） | Adaptor（如 FunctionToLoopPassAdaptor） |
|---|---|---|
| **是什么** | Analysis（分析） | Pass（变换） |
| **基类** | `AnalysisInfoMixin` | `PassInfoMixin` |
| **桥接方向** | AM ↔ AM（分析访问） | PM → PM（变换执行） |
| **是否修改 IR** | ❌ | ✅ 驱动下层 Pass 修改 IR |
| **是否遍历 IR 单元** | ❌ | ✅ 遍历所有 Loop |
| **返回值** | `Result`（含 AM 指针） | `PreservedAnalyses` |

---

## 3.3 Pipeline 构造

### `loop-mssa(licm)` 的解析

```cpp
// PassBuilder.cpp:2295-2303
if (Name == "loop" || Name == "loop-mssa") {
    LoopPassManager LPM;                              // ① 创建空的 LPM
    if (auto Err = parseLoopPassPipeline(LPM, InnerPipeline))
        return Err;                                   // ② 解析 "licm" → LPM.addPass(LICMPass())
    bool UseMemorySSA = (Name == "loop-mssa");        // ③ "loop-mssa" → true
    FPM.addPass(                                      // ④ 包装成 Adaptor
        createFunctionToLoopPassAdaptor(std::move(LPM), UseMemorySSA));
    return Error::success();
}
```

### 最终 pipeline

```
"loop-mssa(licm)"
       │
       ▼
 parseLoopPassPipeline → LPM.addPass(LICMPass())
       │
       ▼
 createFunctionToLoopPassAdaptor(LPM, UseMemorySSA=true) → FPM.addPass(adaptor)
       │
       ▼
 最终: MPM: [ModuleToFunctionPassAdaptor {
          FPM: [FunctionToLoopPassAdaptor {
                  UseMemorySSA = true
                  LoopCanonicalizationFPM: [LoopSimplify, LCSSA]
                  LPM: [LICMPass]
                }]
        }]
```

---

# Part 4 — Analysis 生命周期

## 4.1 注册：registerPass

启动时，所有 Analysis 的工厂函数注册进 AM：

```cpp
// NewPMDriver.cpp:487-496

// 1. AAManager
AAManager AA;
if (auto Err = PB.parseAAPipeline(AA, AAPipeline)) { ... }
FAM.registerPass([&] { return std::move(AA); });

// 2. 所有基础 analysis
PB.registerFunctionAnalyses(FAM);  // LoopAnalysis, DominatorTree, SE, MSSA, AC, TTI...
PB.registerLoopAnalyses(LAM);      // LazyBlockFrequency, LoopNest, IVUsers...

// 3. 跨层代理
PB.crossRegisterProxies(LAM, FAM, CGAM, MAM);
```

---

## 4.2 惰性运行：getResult → getResultImpl

Analysis **不会预先运行**。它们在第一次 `getResult<>()` 被调用时才惰性运行。

```cpp
// PassManager.h:411-422
template <typename PassT>
typename PassT::Result &getResult(IRUnitT &IR, ExtraArgTs... ExtraArgs) {
    ResultConceptT &ResultConcept =
        getResultImpl(PassT::ID(), IR, ExtraArgs...);
    using ResultModelT =
        detail::AnalysisResultModel<IRUnitT, PassT, typename PassT::Result, Invalidator>;
    return static_cast<ResultModelT &>(ResultConcept).Result;
}
```

```cpp
// PassManagerImpl.h:132-161
template <typename IRUnitT, typename... ExtraArgTs>
AnalysisManager<IRUnitT, ExtraArgTs...>::ResultConceptT &
AnalysisManager<IRUnitT, ExtraArgTs...>::getResultImpl(
    AnalysisKey *ID, IRUnitT &IR, ExtraArgTs... ExtraArgs) {

  // ① 先查缓存
  auto [RI, Inserted] = AnalysisResults.try_emplace(std::make_pair(ID, &IR));

  if (Inserted) {
    // ② 缓存未命中 → 现在运行 analysis
    auto &P = this->lookUpPass(ID);
    AnalysisResultListT &ResultList = AnalysisResultLists[&IR];
    ResultList.emplace_back(ID, P.run(IR, *this, ExtraArgs...));

    // ③ 更新快速查找索引
    RI = AnalysisResults.find({ID, &IR});
    RI->second = std::prev(ResultList.end());
  }

  // ④ 返回缓存的引用
  return *RI->second->second;
}
```

### 惰性运行时间线

```
时刻 1: FAM 创建
  FAM.AnalysisResults = {}   ← 完全为空

时刻 2: 第一个 pass 调用 FAM.getResult<DominatorTreeAnalysis>(F)
  → 缓存未命中 → 运行 DominatorTreeAnalysis::run(F)
  → 存入 FAM.AnalysisResults: {(DT::ID(), &F) → DT结果}

时刻 3: 第二个 pass 也调用 FAM.getResult<DominatorTreeAnalysis>(F)
  → 缓存命中 → 直接返回 ✅（不重跑）

时刻 4: 第三个 pass 不 preserve DominatorTree
  → DT 结果被移除 → 下次 getResult 重新运行
```

---

## 4.3 缓存结构

```cpp
template <typename IRUnitT, typename... ExtraArgTs>
class AnalysisManager {
private:
  // ① 注册的 analysis 工厂: DenseMap<AnalysisKey*, unique_ptr<PassConceptT>>
  AnalysisPassMapT AnalysisPasses;

  // ② 每个 IR 单元的结果列表（按运行顺序）:
  //    DenseMap<IRUnitT*, list<pair<AnalysisKey*, unique_ptr<ResultConcept>>>>
  AnalysisResultListMapT AnalysisResultLists;

  // ③ 快速查找索引: DenseMap<pair<AnalysisKey*, IRUnitT*>, iterator>
  AnalysisResultMapT AnalysisResults;
};
```

---

## 4.4 LoopStandardAnalysisResults

```cpp
// LoopAnalysisManager.h:52-61
struct LoopStandardAnalysisResults {
  AAResults &AA;            // FAM.getResult<AAManager>(F)
  AssumptionCache &AC;      // FAM.getResult<AssumptionAnalysis>(F)
  DominatorTree &DT;        // FAM.getResult<DominatorTreeAnalysis>(F)
  LoopInfo &LI;             // FAM.getResult<LoopAnalysis>(F)
  ScalarEvolution &SE;      // FAM.getResult<ScalarEvolutionAnalysis>(F)
  TargetLibraryInfo &TLI;   // FAM.getResult<TargetLibraryAnalysis>(F)
  TargetTransformInfo &TTI; // FAM.getResult<TargetIRAnalysis>(F)
  MemorySSA *MSSA;          // FAM.getResult<MemorySSAAnalysis>(F).getMSSA()
};
```

**LSAR 全是引用，不是拷贝**：

```
FAM 缓存 (一次创建，多次复用):
  ┌──────────────────────────────────┐
  │ AAManager → AAResults {AAs: ...} │ ← 只生产一次
  │ LoopAnalysis → LoopInfo           │
  │ DominatorTree → DT                │
  │ MemorySSA → MSSA                  │
  └──────────┬───────────────────────┘
             │ getResult<>() 返回引用
  ┌──────────┴───────────────────────┐
  │ LoopStandardAnalysisResults LAR  │ ← 每个函数创建一次
  │   .AA = &AAResults               │
  │   .LI = &LoopInfo                │
  └──────────┬───────────────────────┘
             │ 按引用传入每个 loop pass
     ┌───────┼────────┬─────────┐
     ↓       ↓        ↓         ↓
   LICM    LoopRotate  LV     LoopUnroll
   AR.AA   AR.AA       AR.AA  AR.AA      ← 同一个 AAResults 对象
```

---

# Part 5 — Invalidation：失效管理

## 5.1 PreservedAnalyses 机制

每个 Transform pass 返回 `PreservedAnalyses`，声明哪些分析仍然有效：

```cpp
// LICM 返回（标准情况 — 什么都没破坏）：
return PreservedAnalyses::all();

// 改变了循环结构的 pass：
PA.preserve<AAManager>();          // AA 还保留
PA.preserve<DominatorTreeAnalysis>(); // DT 还保留
// 未列出的 — 默认失效
```

---

## 5.2 同层失效：AM::invalidate

```cpp
// 每次 transform pass 执行后：
for (auto &Pass : Passes) {
    PA = Pass->run(IR, AM);
    AM.invalidate(IR, PA);   // 清理 PA 中未 preserve 的所有分析
}

// AM::invalidate 内部：
// 遍历该 IR 单元的所有 analysis result
// 对每个 analysis：如果在 PA 中未被 preserve → invalidate() → 从缓存移除
```

---

## 5.3 跨层失效：为什么 Proxy 需要 invalidate

LAM 和 FAM 是独立的 — 各自只知道如何失效自己这一层的分析。但**跨层依赖**是真实的：

```
问题场景：
  LICM (Loop pass) 修改了循环 → ScalarEvolution 不 preserved
  SE 是 Function 级分析 → 存在 FAM 中
  某个 Loop 分析 (LazyBlockFrequency) 依赖 SE

  FAM.invalidate() 知道要清理 SE
  但 FAM 不知道 LAM 中有哪些分析依赖了 SE！

解决方案：
  Proxy.invalidate() 作为"翻译器"
  当 FAM 检测到 SE 失效 → 触发 LoopAnalysisManagerFunctionProxy::invalidate()
  这个 invalidate() 知道要清空 LAM 中受影响的分析
```

---

## 5.4 Inner Proxy invalidate：积极清理

```cpp
// LoopAnalysisManager.cpp:32-83
bool LoopAnalysisManagerFunctionProxy::Result::invalidate(
    Function &F, const PreservedAnalyses &PA,
    FunctionAnalysisManager::Invalidator &Inv) {

  SmallVector<Loop *, 4> PreOrderLoops = LI->getLoopsInReverseSiblingPreorder();

  auto PAC = PA.getChecker<LoopAnalysisManagerFunctionProxy>();
  bool invalidateMemorySSAAnalysis = false;
  if (MSSAUsed)
    invalidateMemorySSAAnalysis = Inv.invalidate<MemorySSAAnalysis>(F, PA);

  // 检查核心分析是否失效
  if (!(PAC.preserved() || PAC.preservedSet<AllAnalysesOn<Function>>()) ||
      Inv.invalidate<AAManager>(F, PA) ||
      Inv.invalidate<AssumptionAnalysis>(F, PA) ||
      Inv.invalidate<DominatorTreeAnalysis>(F, PA) ||
      Inv.invalidate<LoopAnalysis>(F, PA) ||
      Inv.invalidate<ScalarEvolutionAnalysis>(F, PA) ||
      invalidateMemorySSAAnalysis) {

    // 核心分析失效 → 彻底清空 LAM
    for (Loop *L : PreOrderLoops)
      InnerAM->clear(*L, "<possibly invalidated loop>");

    InnerAM = nullptr;  // 防止析构时 double-clear
    return true;         // 标记自己失效 → FAM 创建新的 Proxy Result
  }

  // 核心分析未失效 → 按需失效特定 Loop 分析
  bool AreLoopAnalysesPreserved =
      PA.allAnalysesInSetPreserved<AllAnalysesOn<Loop>>();

  for (Loop *L : reverse(PreOrderLoops)) {
    std::optional<PreservedAnalyses> InnerPA;

    // 检查 OuterAnalysisInvalidationMap（由 Inner 分析的 registerOuterAnalysisInvalidation 填充）
    if (auto *OuterProxy =
            InnerAM->getCachedResult<FunctionAnalysisManagerLoopProxy>(*L))
      for (const auto &OuterInvalidationPair :
           OuterProxy->getOuterInvalidations()) {
        AnalysisKey *OuterAnalysisID = OuterInvalidationPair.first;
        const auto &InnerAnalysisIDs = OuterInvalidationPair.second;
        if (Inv.invalidate(OuterAnalysisID, F, PA)) {
          if (!InnerPA) InnerPA = PA;
          for (AnalysisKey *InnerAnalysisID : InnerAnalysisIDs)
            InnerPA->abandon(InnerAnalysisID);
        }
      }

    if (InnerPA)
      InnerAM->invalidate(*L, *InnerPA);
    else if (!AreLoopAnalysesPreserved)
      InnerAM->invalidate(*L, PA);
  }

  return false;  // Proxy 仍然有效
}
```

---

## 5.5 Outer Proxy invalidate：延迟映射

```cpp
// PassManager.h:742-763
bool OuterAnalysisManagerProxy::Result::invalidate(
    IRUnitT &IRUnit, const PreservedAnalyses &PA,
    typename AnalysisManager<IRUnitT, ExtraArgTs...>::Invalidator &Inv) {

  // 维护 OuterAnalysisInvalidationMap
  for (auto &KeyValuePair : OuterAnalysisInvalidationMap) {
    AnalysisKey *OuterID = KeyValuePair.first;
    auto &InnerIDs = KeyValuePair.second;

    // 移除那些内部已经失效的 Inner 分析
    llvm::erase_if(InnerIDs, [&](AnalysisKey *InnerID) {
      return Inv.invalidate(InnerID, IRUnit, PA);
    });

    if (InnerIDs.empty())
      DeadKeys.push_back(OuterID);
  }

  for (auto *OuterID : DeadKeys)
    OuterAnalysisInvalidationMap.erase(OuterID);

  return false;  // Proxy 本身永远有效
}
```

### OuterAnalysisInvalidationMap 的作用

当 Loop 级分析声明对 Function 级分析的依赖时：

```cpp
// 某个 Loop 分析注册依赖：
Result.registerOuterAnalysisInvalidation<LoopInfo, LazyBlockFrequencyAnalysis>();
//                                       ^^^^^^^^  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
//                                       外层(FAM)  内层(LAM) — 依赖外层
```

这产生映射：

```
OuterAnalysisInvalidationMap = {
    LoopInfo::ID  →  [LazyBlockFrequencyAnalysis::ID]
}
```

---

## 5.6 完整跨层失效流程

以 LICM 不保留 ScalarEvolution 为例：

```
  LICMPass::run(L, LAM, LAR, ...)
    → 修改了循环结构
    → 返回 PA (未 preserve SE)
    │
    ▼
  LoopPassManager:
    LAM.invalidate(*L, PassPA)              ← Step 1: 清除 L 的 Loop 级分析缓存
    PA.intersect(PassPA)                    ← Step 2: 累积 PA
    │
    ▼
  FunctionToLoopPassAdaptor::run() 返回:
    PA.preserveSet<AllAnalysesOn<Loop>>()
    PA.preserve<LoopAnalysisManagerFunctionProxy>()
    // 注意: SE 不在 preserve 列表中
    │
    ▼
  FunctionPassManager:
    FAM.invalidate(Function, PA)            ← Step 3: FAM 收到 PA
    │
    ├─ 清除 FAM 中的 SE 缓存
    │
    └─ 调用所有缓存结果的 invalidate()
       包括 LoopAnalysisManagerFunctionProxy::invalidate()
       │
       ├─ 检测到 SE 失效
       ├─ 遍历所有 Loop
       └─ LAM.clear(*L) 全部清空         ← Step 4: FAM 通过 Proxy 触发了 LAM 清理
```

---

# Part 6 — 完整追踪

## 6.1 Pipeline 解析

```
命令行: opt -aa-pipeline=basic-aa -passes='loop-mssa(licm)' licm_test.ll

═══════════════ 解析 AA 管道 ═══════════════
1. AAManager AA = AAManager{}
2. PassBuilder::parseAAPipeline(AA, "basic-aa")
     → AA.registerFunctionAnalysis<BasicAA>()
3. FAM.registerPass([&] { return std::move(AA); })

═══════════════ 解析 Pass 管道 ═══════════════
4. PassBuilder::parsePassPipeline(MPM, "loop-mssa(licm)")
     → 识别 "loop-mssa" + "licm"
       → LoopPassManager LPM
       → LPM.addPass(LICMPass())
       → UseMemorySSA = true
       → FPM.addPass(createFunctionToLoopPassAdaptor(LPM, UseMemorySSA))

═══════════════ 最终 pipeline ═══════════════
MPM: [ModuleToFunctionPassAdaptor {
        FPM: [FunctionToLoopPassAdaptor {
                UseMemorySSA = true
                LoopCanonicalizationFPM: [LoopSimplify, LCSSA]
                LPM: [LICMPass]
              }]
      }]
```

---

## 6.2 AM 创建与注册

```
LoopAnalysisManager  LAM;
FunctionAnalysisManager FAM;
CGSCCAnalysisManager CGAM;
ModuleAnalysisManager MAM;

PB.registerFunctionAnalyses(FAM);   // AA, LoopAnalysis, DT, SE, MSSA, AC, TTI...
PB.registerLoopAnalyses(LAM);       // LazyBlockFrequency, LoopNest, IVUsers...
PB.crossRegisterProxies(LAM, FAM, CGAM, MAM);
//   → 注册 7 个 Proxy
```

---

## 6.3 执行追踪

```
MPM.run(Module, MAM)
  │
  └→ 对每个 Function F:
       FunctionToLoopPassAdaptor::run(F, FAM)
         │
         ├─ [0] 规范循环
         │   LoopCanonicalizationFPM.run(F, FAM)   ← LoopSimplify + LCSSA
         │
         ├─ [1] 惰性运行所有需要的 Function 分析:
         │   FAM.getResult<LoopAnalysis>(F)          ← ★ LoopInfo 运行
         │   FAM.getResult<AAManager>(F)              ← ★ AAManager 运行
         │     └→ AAManager::run():
         │          AM.getResult<BasicAA>(F)          ← ★ BasicAA 运行
         │   FAM.getResult<MemorySSAAnalysis>(F)      ← ★ MemorySSA 运行
         │   FAM.getResult<DominatorTreeAnalysis>(F)  ← ★ DT 运行
         │   FAM.getResult<ScalarEvolutionAnalysis>(F) ← ★ SE 运行
         │   FAM.getResult<AssumptionAnalysis>(F)     ← ★ AC 运行
         │   FAM.getResult<TargetLibraryAnalysis>(F)  ← 已缓存 → 直接返回
         │   FAM.getResult<TargetIRAnalysis>(F)       ← ★ TTI 运行
         │
         ├─ [2] 组装 LAR
         │   LAR = {AA, AC, DT, LI, SE, TLI, TTI, MSSA}
         │
         ├─ [3] 获取 LAM
         │   LAM = AM.getResult<LoopAnalysisManagerFunctionProxy>(F).getManager()
         │
         └─ [4] 后序遍历每个循环
              for each Loop L (inner→outer):
                LoopPassManager::run(L, LAM, LAR, Updater)
                  └→ LICMPass::run(L, LAM, LAR, Updater)
                       ├─ assert(AR.MSSA != nullptr)
                       └─ LICM.runOnLoop(&L, &AR.AA, &AR.LI, &AR.DT, ...)
                            ├─ hoistRegion():
                            │   if isLoopInvariant(I):
                            │     if isSafeToSpeculativelyExecute(I):
                            │       if isa<LoadInst>(I):
                            │         AA->alias(LoadLoc, StoreLoc) → NoAlias
                            │       I.moveBefore(Preheader)
                            └─ return PreservedAnalyses::all()
```

---

# Part 7 — 深度专题

## 7.1 AAResults 与 BasicAA

### 四种 AliasResult

```cpp
enum class AliasResult {
    NoAlias,      // 绝不相同（最精确，允许优化）
    MayAlias,     // 可能相同（保守，这是默认值）
    MustAlias,    // 一定相同（精确别名）
    PartialAlias, // 部分重叠
};
```

### 链式查询

```cpp
// AliasAnalysis.cpp:104-149
AliasResult AAResults::alias(const MemoryLocation &LocA,
                             const MemoryLocation &LocB, ...) {
    AliasResult Result = AliasResult::MayAlias;
    for (const auto &AA : AAs) {
        Result = AA->alias(LocA, LocB, ...);
        if (Result != AliasResult::MayAlias) break;  // NoAlias/MustAlias → 立即返回
    }
    return Result;
}
```

**语义**：每个 AA 说"我能证明 NoAlias"或"我能证明 MustAlias"，否则交给下一个。最后没人能证明 → MayAlias。

### basic-aa 部分规则

| 查询对 | 结果 | 原因 |
|---|---|---|
| `GlobalVariable` vs `AllocaInst` | NoAlias | globals 在 .data/.bss，allocas 在栈 |
| `noalias` ptr vs `GlobalVariable` | NoAlias | noalias 保证指针不和全局变量重叠 |
| 两个普通 `ptr` 参数 | MayAlias | 无信息，保守假设 |

### LICM 场景的 alias 判断

```
没有 noalias:  AA->alias(@global_g, store %a) = MayAlias → 不 hoist ❌
有 noalias:    AA->alias(@global_g, store %a) = NoAlias  → 可以 hoist ✅
```

---

## 7.2 ResultConcept 类型擦除

### 为什么需要

AM 必须存储 30+ 种不同类型的分析结果（`AAResults`, `LoopInfo`, `DominatorTree`, ...）。C++ 的 map 要求元素类型一致 → 需要一个统一的"壳"。

### 实现

```cpp
// 抽象基类
struct AnalysisResultConcept {
    virtual ~AnalysisResultConcept() = default;
    virtual bool invalidate(IRUnitT &IR, const PreservedAnalyses &PA,
                            InvalidatorT &Inv) = 0;
};

// 模板子类 — 持有真实数据
template <typename ResultT>
struct AnalysisResultModel : AnalysisResultConcept {
    ResultT Result;   // ★ 真正的业务数据存在这里
};
```

### getResult 的类型恢复

```cpp
// 用户代码:
AAResults &AA = FAM.getResult<AAManager>(F);

// 内部:
// 1. getResultImpl → 查找缓存 → 返回 AnalysisResultConcept&（类型擦除的引用）
// 2. static_cast<AnalysisResultModel<AAResults>&>(ResultConcept).Result
//    → 恢复具体类型 → 返回 AAResults&
```

---

# 附录

## A. 测试用例

### 完整 C 源码

```c
// licm_test.c
// Compile: clang -O0 -Xclang -disable-O0-optnone -S -emit-llvm licm_test.c -o licm_test_from_c.ll
// Run: opt -aa-pipeline=basic-aa -passes='mem2reg,loop-rotate,loop-mssa(licm)' licm_test_from_c.ll -S

// Test 1: loop-invariant arithmetic — x*y always hoisted
void test_licm(int *a, int *b, int x, int y) {
    for (int i = 0; i < 100; i++)
        a[i] = b[i] + x * y;
}

// Test 2: loop-invariant load — needs basic-aa + noalias
int global_g = 42;
void test_licm_load(int *restrict a, const int *restrict b, int n) {
    for (int i = 0; i < n; i++)
        a[i] = b[i] + global_g;
}

// Test 3: loop-invariant pure call — needs readnone
__attribute__((noinline, const))
int pure_func(int x) { return x * x + 1; }
void test_licm_call(int *restrict a, const int *restrict b, int x, int n) {
    for (int i = 0; i < n; i++)
        a[i] = b[i] + pure_func(x);
}
```

### 三个测试的 hoist 结果

| 测试函数 | 被 hoist 的指令 | 关键前提 |
|---|---|---|
| `test_licm` | `%mul = mul nsw i32 %x, %y` | 无条件安全 |
| `test_licm_load` | `load i32, ptr @global_g` | **basic-aa** + **noalias** |
| `test_licm_call` | `call i32 @pure_func(i32 %x)` | `readnone nounwind willreturn` |

### 手工 LLVM IR

```llvm
; Test 1: loop-invariant arithmetic
define void @test_licm(ptr %a, ptr %b, i32 %x, i32 %y) {
entry:
  br label %loop

loop:
  %i = phi i32 [ 0, %entry ], [ %i.next, %loop ]
  %mul = mul nsw i32 %x, %y       ; ← loop-invariant! LICM hoists to entry
  %gep_b = getelementptr i32, ptr %b, i32 %i
  %val_b = load i32, ptr %gep_b
  %add = add nsw i32 %val_b, %mul
  %gep_a = getelementptr i32, ptr %a, i32 %i
  store i32 %add, ptr %gep_a
  %i.next = add nsw i32 %i, 1
  %cmp = icmp slt i32 %i.next, 100
  br i1 %cmp, label %loop, label %exit

exit:
  ret void
}

; Test 2: loop-invariant load — needs basic-aa
@global_g = global i32 42

define void @test_licm_load(ptr noalias nocapture %a, ptr noalias nocapture readonly %b, i32 %n) {
entry:
  %cmp6 = icmp sgt i32 %n, 0
  br i1 %cmp6, label %loop.ph, label %exit

loop.ph:
  br label %loop

loop:
  %i = phi i32 [ 0, %loop.ph ], [ %i.next, %loop ]
  %g_val = load i32, ptr @global_g   ; ← hoisted to loop.ph when basic-aa active
  %gep_b = getelementptr i32, ptr %b, i32 %i
  %val_b = load i32, ptr %gep_b
  %add = add nsw i32 %val_b, %g_val
  %gep_a = getelementptr i32, ptr %a, i32 %i
  store i32 %add, ptr %gep_a
  %i.next = add nsw i32 %i, 1
  %cmp = icmp slt i32 %i.next, %n
  br i1 %cmp, label %loop, label %exit

exit:
  ret void
}

; Test 3: loop-invariant readnone call
declare i32 @pure_func(i32) readnone nounwind willreturn

define void @test_licm_call(ptr nocapture %a, ptr nocapture readonly %b, i32 %x, i32 %n) {
entry:
  %cmp6 = icmp sgt i32 %n, 0
  br i1 %cmp6, label %loop.ph, label %exit

loop.ph:
  br label %loop

loop:
  %i = phi i32 [ 0, %loop.ph ], [ %i.next, %loop ]
  %call_res = call i32 @pure_func(i32 %x)  ; ← hoisted to loop.ph
  %gep_b = getelementptr i32, ptr %b, i32 %i
  %val_b = load i32, ptr %gep_b
  %add = add nsw i32 %val_b, %call_res
  %gep_a = getelementptr i32, ptr %a, i32 %i
  store i32 %add, ptr %gep_a
  %i.next = add nsw i32 %i, 1
  %cmp = icmp slt i32 %i.next, %n
  br i1 %cmp, label %loop, label %exit

exit:
  ret void
}
```

---

## B. optnone 陷阱

`clang -O0` 生成的 IR 带 `optnone` 属性，阻止所有优化。解决方案：

```bash
# 方案 A: 编译时禁用 optnone
clang -O0 -Xclang -disable-O0-optnone -S -emit-llvm input.c

# 方案 B: 用手工 .ll 文件（推荐）
```

---

## C. noalias 的作用

`noalias` = C 的 `restrict`，保证指针**不和任何其他指针 alias**。

| 参数属性 | load 能 hoist？ | 原因 |
|---|---|---|
| `nocapture` | ❌ | 只保证不捕获指针值，但仍可能和其他指针 alias |
| `noalias` | ✅ | 保证不 alias 任何其他指针 |
| 不加属性 | ❌ | 完全未知，保守拒绝 |

---

## D. 参考源码位置

| 文件 | 关键内容 |
|---|---|
| `llvm/include/llvm/IR/PassManager.h:254-552` | `AnalysisManager` 完整声明 |
| `llvm/include/llvm/IR/PassManager.h:565-657` | `InnerAnalysisManagerProxy` |
| `llvm/include/llvm/IR/PassManager.h:707-799` | `OuterAnalysisManagerProxy` |
| `llvm/include/llvm/IR/PassManagerImpl.h:132-161` | `getResultImpl` 惰性运行核心 |
| `llvm/include/llvm/IR/PassManagerInternal.h:121-218` | `ResultConcept` + `ResultModel` |
| `llvm/include/llvm/Analysis/LoopAnalysisManager.h:52-75` | `LoopStandardAnalysisResults`, LAM typedef |
| `llvm/include/llvm/Analysis/LoopAnalysisManager.h:77-156` | `LoopAnalysisManagerFunctionProxy` |
| `llvm/include/llvm/Transforms/Scalar/LoopPassManager.h:398-431` | `FunctionToLoopPassAdaptor` |
| `llvm/include/llvm/Analysis/AliasAnalysis.h:321-335` | `AAResults` |
| `llvm/lib/IR/PassManager.cpp` | Core PM implementations |
| `llvm/lib/Passes/PassBuilder.cpp:2295-2303` | `loop-mssa(licm)` 解析 |
| `llvm/lib/Passes/PassBuilder.cpp:2591-2613` | `crossRegisterProxies` |
| `llvm/lib/Transforms/Scalar/LoopPassManager.cpp:193-342` | `FunctionToLoopPassAdaptor::run()` |
| `llvm/lib/Analysis/LoopAnalysisManager.cpp:32-131` | `LoopAnalysisManagerFunctionProxy::invalidate()` |
| `llvm/lib/Analysis/AliasAnalysis.cpp:104-149` | `AAResults::alias()` 链式查询 |
| `llvm/lib/Analysis/AliasAnalysis.cpp:847-852` | `AAManager::run()` |
| `llvm/lib/Transforms/Scalar/LICM.cpp:303-323` | `LICMPass::run()` |
| `llvm/tools/opt/NewPMDriver.cpp:415-496` | AM 创建/注册 |

---

> 基于 LLVM 源码分析，以 `opt -aa-pipeline=basic-aa -passes='loop-mssa(licm)'` 为追踪案例。
