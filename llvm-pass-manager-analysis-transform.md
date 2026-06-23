# LLVM New Pass Manager: Analysis ↔ Transform 交互机制全解

> 以 `opt -aa-pipeline=basic-aa -passes='loop-mssa(licm)' licm_test.ll` 为完整追踪案例

---

## 目录

1. [测试用例](#1-测试用例)
2. [编译与测试命令](#2-编译与测试命令)
3. [optnone 陷阱](#3-optnone-陷阱)
4. [noalias 的作用](#4-noalias-的作用)
5. [命令解析与 pipeline 构造](#5-命令解析与-pipeline-构造)
6. [AnalysisManager 的创建与管理](#6-analysismanager-的创建与管理)
7. [Analysis Result 的惰性运行与缓存](#7-analysis-result-的惰性运行与缓存)
8. [FunctionToLoopPassAdaptor 与 LoopPassManager](#8-functiontoloopassadaptor-与-looppassmanager)
9. [Analysis → Transform 传递机制](#9-analysis--transform-传递机制)
10. [LICM 如何消费 Analysis Result](#10-licm-如何消费-analysis-result)
11. [basic-aa 别名分析详解](#11-basic-aa-别名分析详解)
12. [AAResults 运行时结构](#12-aaresults-运行时结构)
13. [ResultConcept 类型擦除设计](#13-resultconcept-类型擦除设计)
14. [Analysis Result 失效管理](#14-analysis-result-失效管理)
15. [完整调用链总结](#15-完整调用链总结)
16. [参考源码位置](#16-参考源码位置)

---

## 1. 测试用例

### 1.1 对应的 C 源文件 (`licm_test.c`)

```c
// licm_test.c — corresponding C source for licm_test.ll
// Compile: clang -O0 -Xclang -disable-O0-optnone -S -emit-llvm licm_test.c -o licm_test_from_c.ll
// Then run: opt -aa-pipeline=basic-aa -passes='mem2reg,loop-rotate,loop-mssa(licm)' licm_test_from_c.ll -S

// =============================================================================
// Test 1: loop-invariant arithmetic
// x*y is loop-invariant — LICM should hoist the multiply out of the loop.
void test_licm(int *a, int *b, int x, int y) {
    for (int i = 0; i < 100; i++)
        a[i] = b[i] + x * y;
}

// =============================================================================
// Test 2: loop-invariant load from global (non-const to prevent frontend
// from constant-folding; the load stays visible for LICM to hoist).
// global_g is never modified in this TU — LICM can hoist the load.
// restrict tells the compiler a and b don't alias with global_g.
int global_g = 42;

void test_licm_load(int *restrict a, const int *restrict b, int n) {
    for (int i = 0; i < n; i++)
        a[i] = b[i] + global_g;
}

// =============================================================================
// Test 3: loop-invariant pure function call
// pure_func is __attribute__((const)) — same input always gives same output.
// LICM should hoist the call out of the loop.

__attribute__((noinline, const))
int pure_func(int x) {
    return x * x + 1;  // pure computation, no side effects
}

void test_licm_call(int *restrict a, const int *restrict b, int x, int n) {
    for (int i = 0; i < n; i++)
        a[i] = b[i] + pure_func(x);
}
```

**注意**：`test_licm_load` 中 `global_g` 使用非 const 的 `int`，避免 clang 前端在 `-O0` 时仍然对 `const int` 进行常量折叠。`test_licm_call` 中 `pure_func` 需要 `__attribute__((noinline))` 防止内联，`__attribute__((const))` 等价于 LLVM IR 中的 `readnone`。

### 1.2 手工 LLVM IR (`licm_test.ll`)

这个手工版本不依赖 `-Xclang -disable-O0-optnone`，直接可用于 opt 测试：

```llvm
; LICM test: loop-invariant computation hoisting

; =============================================================================
; Test 1: loop-invariant arithmetic hoisting (no AA needed)
; Equivalent C:
;   void foo(int *a, int *b, int x, int y) {
;     for (int i = 0; i < 100; i++)
;       a[i] = b[i] + x * y;  // x*y is loop-invariant
;   }
; Hoists: %mul (arithmetic is always safe to speculate)

define void @test_licm(ptr %a, ptr %b, i32 %x, i32 %y) {
entry:
  br label %loop

loop:
  %i = phi i32 [ 0, %entry ], [ %i.next, %loop ]
  %mul = mul nsw i32 %x, %y       ; <--- loop-invariant! LICM will hoist this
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

; =============================================================================
; Test 2: loop-invariant load hoisting from mutable global
; Requires basic-aa to prove @global_g doesn't alias with stores through %a, %b.

@global_g = global i32 42

define void @test_licm_load(ptr noalias nocapture %a, ptr noalias nocapture readonly %b, i32 %n) {
entry:
  %cmp6 = icmp sgt i32 %n, 0
  br i1 %cmp6, label %loop.ph, label %exit

loop.ph:                                          ; preheader
  br label %loop

loop:
  %i = phi i32 [ 0, %loop.ph ], [ %i.next, %loop ]
  %g_val = load i32, ptr @global_g   ; <--- loop-invariant load! basic-aa needed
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

; =============================================================================
; Test 3: loop-invariant readnone call hoisting
; pure_func is readnone + nounwind + willreturn => safe to speculate.
; LICM can hoist the call to the preheader.

declare i32 @pure_func(i32) readnone nounwind willreturn

define void @test_licm_call(ptr nocapture %a, ptr nocapture readonly %b, i32 %x, i32 %n) {
entry:
  %cmp6 = icmp sgt i32 %n, 0
  br i1 %cmp6, label %loop.ph, label %exit

loop.ph:                                          ; preheader
  br label %loop

loop:
  %i = phi i32 [ 0, %loop.ph ], [ %i.next, %loop ]
  %call_res = call i32 @pure_func(i32 %x)  ; <--- loop-invariant call! LICM can hoist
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

### 1.3 LICM 依赖的 Analysis Pass

LICM 通过 `loop-mssa(licm)` 格式运行时，**自动请求**或**通过 LAR 接收**以下 analysis：

| Analysis Pass | Result 类型 | 提供方式 | 作用 |
|---|---|---|---|
| `loop-info` (LoopAnalysis) | `LoopInfo` | `loop-mssa` auto | 识别循环结构、header、preheader、latch、exit blocks |
| `domtree` (DominatorTreeAnalysis) | `DominatorTree` | `loop-mssa` auto | 判断指令安全插入位置（dominates 关系） |
| `memoryssa` (MemorySSAAnalysis) | `MemorySSA` | `loop-mssa` wrapper 启用 | 循环内内存依赖的 SSA 图（MemoryUse/Def/Phi） |
| `basic-aa` (via AAManager) | `AAResults` | `-aa-pipeline=basic-aa` 手动指定 | 别名分析，证明 load 不 alias store |
| `scalar-evolution` (ScalarEvolutionAnalysis) | `ScalarEvolution` | `loop-mssa` auto | 循环归纳变量分析 |
| `assumption-cache` (AssumptionAnalysis) | `AssumptionCache` | `loop-mssa` auto | `llvm.assume` 内置函数跟踪 |
| `targetlibinfo` (TargetLibraryAnalysis) | `TargetLibraryInfo` | `loop-mssa` auto | 目标库函数信息 |
| `targetir` (TargetIRAnalysis) | `TargetTransformInfo` | `loop-mssa` auto | 目标架构代价模型（指令 cost） |

### 1.4 三个测试的 hoist 结果

| 测试函数 | 被 hoist 的指令 | 从 | 到 | 关键前提 |
|----------|----------------|-----|-----|---------|
| `test_licm` | `%mul = mul nsw i32 %x, %y` | `loop` | `entry` | 算术指令无条件安全 |
| `test_licm_load` | `load i32, ptr @global_g` | `loop` | `loop.ph` | **`basic-aa`** + **`noalias`** |
| `test_licm_call` | `call i32 @pure_func(i32 %x)` | `loop` | `loop.ph` | `readnone nounwind willreturn` |

---

## 2. 编译与测试命令

### 2.1 手工 .ll 文件直接测试

```bash
# 方式一：仅 LICM（load 不 hoist，缺 basic-aa）
build/bin/opt -passes='loop-mssa(licm)' licm_test.ll -S -o licm_test_1.ll

# 方式二：LICM + basic-aa（load 被 hoist ✅ — 推荐）
build/bin/opt -aa-pipeline=basic-aa -passes='loop-mssa(licm)' licm_test.ll -S -o licm_test_opt.ll
```

### 2.2 C → LLVM IR → LICM 管道

```bash
# 编译：必须用 -disable-O0-optnone 去掉 optnone 属性
clang -O0 -Xclang -disable-O0-optnone -S -emit-llvm licm_test.c -o licm_test_from_c.ll

# 运行：需要 mem2reg + loop-rotate + LICM
build/bin/opt -aa-pipeline=basic-aa \
  -passes='mem2reg,loop-rotate,loop-mssa(licm)' \
  licm_test_from_c.ll -S -o licm_test_c_opt.ll
```

### 2.3 对比有无 basic-aa 对 load hoisting 的影响

```bash
# Without basic-aa：load 仍在 loop 中（MayAlias → 不 hoist）
echo "=== Without basic-aa: load NOT hoisted ===" && \
  build/bin/opt -passes='loop-mssa(licm)' licm_test.ll -S 2>&1 | \
  sed -n '/^define void @test_licm_load/,/^}/p'

# With basic-aa：load 被 hoist 到 loop.ph（NoAlias → hoist）
echo "=== With basic-aa: load IS hoisted ===" && \
  build/bin/opt -aa-pipeline=basic-aa -passes='loop-mssa(licm)' licm_test.ll -S 2>&1 | \
  sed -n '/^define void @test_licm_load/,/^}/p'
```

### 2.4 hoist 前后的 IR 对比

**Before LICM** (`test_licm_load`)：
```llvm
define void @test_licm_load(ptr noalias nocapture %a, ptr noalias nocapture readonly %b, i32 %n) {
entry:
  %cmp6 = icmp sgt i32 %n, 0
  br i1 %cmp6, label %loop.ph, label %exit

loop.ph:                                          ; preheader
  br label %loop

loop:
  %i = phi i32 [ 0, %loop.ph ], [ %i.next, %loop ]
  %g_val = load i32, ptr @global_g   ; ← 还在 loop 中
  %gep_b = getelementptr i32, ptr %b, i32 %i
  %val_b = load i32, ptr %gep_b
  %add = add nsw i32 %val_b, %g_val
  %gep_a = getelementptr i32, ptr %a, i32 %i
  store i32 %add, ptr %gep_a
  ...
```

**After LICM** (`test_licm_load` 有 `noalias` + `basic-aa`)：
```llvm
define void @test_licm_load(ptr noalias captures(none) %a, ptr noalias readonly captures(none) %b, i32 %n) {
entry:
  %cmp6 = icmp sgt i32 %n, 0
  br i1 %cmp6, label %loop.ph, label %exit

loop.ph:                                          ; preheader
  %g_val = load i32, ptr @global_g, align 4   ; ← 已 hoist！
  br label %loop

loop:
  %i = phi i32 [ 0, %loop.ph ], [ %i.next, %loop ]
  %gep_b = getelementptr i32, ptr %b, i32 %i
  %val_b = load i32, ptr %gep_b, align 4
  %add = add nsw i32 %val_b, %g_val
  ...
```

---

## 3. optnone 陷阱

### 3.1 现象

当你用 `clang -O0` 编译 C 文件然后直接运行 opt 时，LICM 完全不做任何变换。

### 3.2 原因

`clang -O0` 生成的 IR 会在每个函数上打 `optnone` 属性：

```llvm
attributes #0 = { noinline nounwind optnone uwtable ... }
```

`optnone` 告诉优化器：**不要对这个函数做任何优化**。包括 mem2reg、LICM 等所有 pass 都会被跳过。

### 3.3 解决方案

```bash
# 方案 A：编译时禁用 optnone
clang -O0 -Xclang -disable-O0-optnone -S -emit-llvm input.c

# 方案 B：用手工 .ll 文件（推荐用于测试）
# 手工 .ll 不经过 clang 前端，自然没有 optnone
```

### 3.4 效果对比

```
默认 -O0 → IR 带 optnone → LICM 无效 ❌
加上 -disable-O0-optnone → IR 不带 optnone → LICM 有效 ✅
手工 .ll → 没有 optnone → LICM 有效 ✅
```

---

## 4. noalias 的作用

### 4.1 定义

`noalias` 是 LLVM IR 中参数的属性，告诉编译器：**这个指针不会和其他任何指针指向同一块内存**。它在 C 语言中对应 `restrict` 关键字：

```c
// C: restrict → LLVM IR: noalias
void foo(int *restrict a, const int *restrict b, ...);
```

```llvm
define void @foo(ptr noalias %a, ptr noalias %b, ...)
```

### 4.2 LICM 为什么需要 noalias？

以 `test_licm_load` 为例，循环中有两种内存操作在竞争：

```
loop:
  %g_val = load i32, ptr @global_g    ← 想 hoist 的 load
  ...
  store i32 %add, ptr %gep_a          ← 往 %a 写（可能覆盖 @global_g？）
```

LICM 想把 `%g_val` 提到循环外，但必须确保**循环内的 `store` 永远不会覆盖 `@global_g`**。

### 4.3 有 noalias vs 没有 noalias

```
没有 noalias:
┌─────────────────────┐
│ @global_g           │
│   ╲                 │
│    ╲ alias??        │
│     ╲               │
│   %a ──→ [store]    │  basic-aa 保守认为 %a 可能指向 @global_g
└─────────────────────┘
→ alias(@global_g, %a) = MayAlias → 不能 hoist load ❌

有 noalias:
┌─────────────────────┐
│ @global_g           │
│                     │
│  (绝不 alias)        │
│                     │
│   %a ──→ [store]    │  basic-aa 确定 %a 不可能指向 @global_g
└─────────────────────┘
→ alias(@global_g, %a) = NoAlias → 可以 hoist load ✅
```

### 4.4 三种参数属性的对比

| 参数属性 | load 能 hoist？ | 原因 |
|---|---|---|
| `nocapture` | ❌ | 只保证不捕获指针值，但仍可能和其他指针 alias |
| `noalias` | ✅ | 保证不 alias 任何其他指针 |
| 不加属性 | ❌ | 完全未知，保守拒绝 |

---

## 5. 命令解析与 pipeline 构造

### 5.1 `loop-mssa(licm)` 的解析过程

**所有操作发生在命令行解析时（运行时之前）。**

```cpp
// PassBuilder.cpp:2295-2303
if (Name == "loop" || Name == "loop-mssa") {
    LoopPassManager LPM;                              // ① 创建空的 LoopPassManager
    if (auto Err = parseLoopPassPipeline(LPM, InnerPipeline))
        return Err;                                   // ② 解析 "licm" → LPM.addPass(LICMPass())
    bool UseMemorySSA = (Name == "loop-mssa");        // ③ "loop-mssa" → true
    FPM.addPass(                                      // ④ 包装成 FunctionToLoopPassAdaptor
        createFunctionToLoopPassAdaptor(std::move(LPM), UseMemorySSA));
    return Error::success();
}
```

### 5.2 构造顺序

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
 最终 pipeline:  FPM = [FunctionToLoopPassAdaptor {LPM: [LICMPass]}]
```

### 5.3 `loop-mssa(licm)` vs 普通 `licm` 的区别

```
-plasses='licm'
  ┌──────────────────────────────────────────────┐
  │ LICMPass 作为普通 function pass 运行          │
  │ → 自己内部遍历 LoopInfo                       │
  │ → 无 MemorySSA（某些 LICM 功能关闭）           │
  │ → 无 LoopStandardAnalysisResults 封装          │
  └──────────────────────────────────────────────┘

-plasses='loop-mssa(licm)'
  ┌──────────────────────────────────────────────┐
  │ FunctionToLoopPassAdaptor {                  │
  │   UseMemorySSA = true                        │
  │   LoopCanonicalizationFPM: [LoopSimplify, LCSSA] │
  │                                              │
  │   LoopPassManager {                          │
  │     Passes: [LICMPass]                       │
  │   }                                          │
  │ }                                            │
  └──────────────────────────────────────────────┘
```

### 5.4 嵌套 pipeline 语法

`loop-mssa` 支持多个 pass 串联，按顺序在每个循环上执行：

```bash
# 单个 pass
opt -passes='loop-mssa(licm)'

# 多个 pass 串联（先旋转，再 hoist，再化简归纳变量）
opt -passes='loop-mssa(loop-rotate,licm,indvars)'

# LICM 需要 MemorySSA 的强制检查
```

```cpp
// LICM.cpp:303-305
if (!AR.MSSA)
    reportFatalUsageError("LICM requires MemorySSA (loop-mssa)");
```

---

## 6. AnalysisManager 的创建与管理

### 6.1 何时创建

**在 opt 启动时，所有 pass 运行之前。** 四个 AnalysisManager 同时创建：

```cpp
// llvm/tools/opt/NewPMDriver.cpp:415-418
LoopAnalysisManager  LAM;     // 管理循环级 analysis
FunctionAnalysisManager FAM;  // 管理函数级 analysis
CGSCCAnalysisManager CGAM;    // 管理调用图层级 analysis
ModuleAnalysisManager MAM;    // 管理模块级 analysis
```

### 6.2 注册所有 analysis pass 的工厂

```cpp
// NewPMDriver.cpp:487-496

// 1. 先注册 AAManager（别名分析管道）
AAManager AA;
if (auto Err = PB.parseAAPipeline(AA, AAPipeline)) { ... }
FAM.registerPass([&] { return std::move(AA); });
FAM.registerPass([&] { return TargetLibraryAnalysis(*TLII); });

// 2. 注册所有基础 analysis
PB.registerModuleAnalyses(MAM);
PB.registerCGSCCAnalyses(CGAM);
PB.registerFunctionAnalyses(FAM);   // AAManager, LoopAnalysis, DominatorTree, SE, MSSA, AC, TTI, ...
PB.registerLoopAnalyses(LAM);       // LazyBlockFrequency, LoopNest, IVUsers, ...

// 3. 建立层级间的双向代理
PB.crossRegisterProxies(LAM, FAM, CGAM, MAM);
```

#### 注册后 FAM 内部状态

```
FAM.AnalysisPasses = {                      ← 所有 analysis pass 的工厂（lambda）
  AAManager::ID       → λ { return std::move(AA); },
  BasicAA::ID         → λ { return BasicAA(); },
  LoopAnalysis::ID    → λ { return LoopAnalysis(); },
  DominatorTreeAnalysis::ID → λ { return DominatorTreeAnalysis(); },
  MemorySSAAnalysis::ID     → λ { return MemorySSAAnalysis(); },
  ScalarEvolutionAnalysis::ID → λ { return ScalarEvolutionAnalysis(); },
  AssumptionAnalysis::ID → λ { return AssumptionAnalysis(); },
  TargetLibraryAnalysis::ID → λ { return TargetLibraryAnalysis(*TLII); },
  TargetIRAnalysis::ID → λ { return TargetIRAnalysis(); },
  ...
  LoopAnalysisManagerFunctionProxy::ID → λ { return LoopAnalysisManagerFunctionProxy(LAM); },
  ModuleAnalysisManagerFunctionProxy::ID → λ { return ModuleAnalysisManagerFunctionProxy(MAM); },
  ...
}

FAM.AnalysisResults = {}                   ← 缓存为空，跑 pass 时才填入
FAM.AnalysisResultLists = {}               ← IR 单元的结果列表为空
```

### 6.3 crossRegisterProxies 建立的双向访问

```cpp
// PassBuilder.cpp:2591-2613
void PassBuilder::crossRegisterProxies(LoopAnalysisManager &LAM,
                                       FunctionAnalysisManager &FAM,
                                       CGSCCAnalysisManager &CGAM,
                                       ModuleAnalysisManager &MAM, ...) {
    MAM.registerPass([&] { return FunctionAnalysisManagerModuleProxy(FAM); });
    MAM.registerPass([&] { return CGSCCAnalysisManagerModuleProxy(CGAM); });
    CGAM.registerPass([&] { return ModuleAnalysisManagerCGSCCProxy(MAM); });
    FAM.registerPass([&] { return CGSCCAnalysisManagerFunctionProxy(CGAM); });
    FAM.registerPass([&] { return ModuleAnalysisManagerFunctionProxy(MAM); });
    FAM.registerPass([&] { return LoopAnalysisManagerFunctionProxy(LAM); });
    LAM.registerPass([&] { return FunctionAnalysisManagerLoopProxy(FAM); });
    // ... MachineFunction 代理等
}
```

### 6.4 层级关系图

```
MAM (Module Analysis Manager)
 │  管理：ModuleSummaryIndex, ProfileSummary...
 │  通过 FunctionAnalysisManagerModuleProxy 可以访问 FAM
 │
 ├── FAM (Function Analysis Manager)
 │    │  管理：AAResults, LoopInfo, DominatorTree, MemorySSA,
 │    │        ScalarEvolution, AssumptionCache, TLI, TTI...
 │    │  每个 Function 有独立的 analysis 缓存
 │    │  通过 LoopAnalysisManagerFunctionProxy 持有 LAM 引用
 │    │
 │    └── LAM (Loop Analysis Manager)
 │         │  管理：LazyBlockFrequency, LoopNest, IVUsers...
 │         │  每个 Loop 有独立的 analysis 缓存
 │         │  通过 FunctionAnalysisManagerLoopProxy 访问 FAM
 │         │  LICMPass 拿到的是 LoopStandardAnalysisResults（含 FAM 的 result 引用）
 │
 └── CGAM (CGSCC Analysis Manager)
      管理：LazyCallGraph, CGSCCAnalysis...
      通过 ModuleAnalysisManagerCGSCCProxy 访问 MAM
```

---

## 7. Analysis Result 的惰性运行与缓存

### 7.1 核心问题：Transform 在调用 getResult 之前，analysis 已经跑过了吗？

**答：没有。Analysis 是在 `getResult<>()` 被调用的那一刻才惰性运行的。**

```cpp
// FunctionToLoopPassAdaptor::run() 内部
// 每一行 getResult 都是触发点：

LoopInfo &LI = AM.getResult<LoopAnalysis>(F);        // ← LoopAnalysis 在这里跑
MemorySSA *MSSA = AM.getResult<MemorySSAAnalysis>(F); // ← MemorySSA 在这里跑
LoopStandardAnalysisResults LAR = {
    AM.getResult<AAManager>(F),             // ← AAManager (含 basic-aa) 在这里跑
    AM.getResult<AssumptionAnalysis>(F),    // ← AssumptionAnalysis 在这里跑
    AM.getResult<DominatorTreeAnalysis>(F), // ← DominatorTree 在这里跑
    ...
};
```

### 7.2 getResult 的惰性机制源码

```cpp
// PassManager.h:411-422
template <typename PassT>
typename PassT::Result &getResult(IRUnitT &IR, ExtraArgTs... ExtraArgs) {
    ResultConceptT &ResultConcept = getResultImpl(PassT::ID(), IR, ExtraArgs...);

    using ResultModelT =
        detail::AnalysisResultModel<IRUnitT, PassT, typename PassT::Result, Invalidator>;

    return static_cast<ResultModelT &>(ResultConcept).Result;
}
```

### 7.3 getResultImpl — 惰性运行核心

```cpp
// PassManagerImpl.h:132-161
template <typename IRUnitT, typename... ExtraArgTs>
inline typename AnalysisManager<IRUnitT, ExtraArgTs...>::ResultConceptT &
AnalysisManager<IRUnitT, ExtraArgTs...>::getResultImpl(
    AnalysisKey *ID, IRUnitT &IR, ExtraArgTs... ExtraArgs) {

    // ① 先查缓存
    auto [RI, Inserted] = AnalysisResults.try_emplace(std::make_pair(ID, &IR));

    if (Inserted) {
        // ② 缓存未命中 → 现在运行 analysis
        auto &P = this->lookUpPass(ID);

        PassInstrumentation PI;
        if (ID != PassInstrumentationAnalysis::ID()) {
            PI = getResult<PassInstrumentationAnalysis>(IR, ExtraArgs...);
            PI.runBeforeAnalysis(P, IR);
        }

        // ③ 运行 analysis，结果存入 AnalysisResultLists[&IR]
        AnalysisResultListT &ResultList = AnalysisResultLists[&IR];
        ResultList.emplace_back(ID, P.run(IR, *this, ExtraArgs...));

        PI.runAfterAnalysis(P, IR);

        // ④ 更新快速查找索引
        RI = AnalysisResults.find({ID, &IR});
        RI->second = std::prev(ResultList.end());
    }

    // ⑤ 返回缓存的引用
    return *RI->second->second;
}
```

### 7.4 AnalysisManager 的三个核心数据结构

```cpp
template <typename IRUnitT, typename... ExtraArgTs>
class AnalysisManager {
private:
    // ① 注册的 analysis pass 工厂
    //    DenseMap<AnalysisKey*, unique_ptr<PassConceptT>>
    //    例：BasicAA::ID() → λ { return BasicAA(); }
    AnalysisPassMapT AnalysisPasses;

    // ② 每个 IR 单元的结果列表（按运行顺序，也用于 invalidation 时的遍历清理）
    //    DenseMap<IRUnitT*, list<pair<AnalysisKey*, unique_ptr<ResultConcept>>>>
    //
    //    Function* f_test_licm → [
    //      {AAManager::ID(),        AAResults {BasicAAResult, ...}},
    //      {LoopAnalysis::ID(),     LoopInfo {3 loops}},
    //      {DominatorTree::ID(),    DominatorTree},
    //      {MemorySSA::ID(),        MemorySSA},
    //      {ScalarEvolution::ID(),  ScalarEvolution},
    //      ...
    //    ]
    AnalysisResultListMapT AnalysisResultLists;

    // ③ 快速查找索引：(AnalysisKey, IRUnit) → 指向 ② 中元素的迭代器
    //    DenseMap<pair<AnalysisKey*, IRUnitT*>, iterator>
    //
    //    {(AAManager::ID(), &f_test_licm) → iterator to element in ②}
    AnalysisResultMapT AnalysisResults;
};
```

### 7.5 实战时间线：FAM 缓存如何逐步填充

```
时刻 1：FAM 创建
  FAM.AnalysisResults = {}   ← 完全为空

时刻 2：第一个 transform pass 调用 FAM.getResult<DominatorTreeAnalysis>(F)
  → AnalysisResults 中找不到 (DominatorTree::ID(), &F)
  → 运行 DominatorTreeAnalysis::run(F)
  → 结果存入 AnalysisResultLists[&F]，更新 AnalysisResults
  FAM.AnalysisResults = {(DominatorTree::ID(), &F) → DT结果}

时刻 3：第二个 transform pass 也调用 FAM.getResult<DominatorTreeAnalysis>(F)
  → AnalysisResults 中找到 (DominatorTree::ID(), &F)
  → 直接返回缓存 ✅（不重跑）

时刻 4：第三个 transform pass 返回 PA.preserve<DominatorTreeAnalysis>()
  → DominatorTree 结果保留

时刻 5：第四个 transform pass 不 preserve DominatorTree
  → DominatorTree 结果被 invalidate
  → 从 AnalysisResults 和 AnalysisResultLists 中移除
  → 下次 getResult 会重新跑
```

### 7.6 LICM 场景的完整时间线

```
opt 启动
  ├─ FAM = FunctionAnalysisManager {}            ← 空壳
  ├─ PB.registerFunctionAnalyses(FAM)            ← 注册 30+ analysis pass 工厂
  ├─ FAM.AnalysisResults = {}                    ← 缓存为空
  │
  └─ MPM.run(M, MAM)                            ← 开始执行
       └→ 对每个 Function F:
            FunctionToLoopPassAdaptor::run(F, FAM)
              │
              ├─ LoopCanonicalizationFPM.run(F, FAM) ← LoopSimplify + LCSSA
              │    (这个过程内部也会触发一些 analysis，产生第一批缓存)
              │
              ├─ FAM.getResult<LoopAnalysis>(F)         ← ★ LoopAnalysis 运行，结果缓存
              ├─ FAM.getResult<AAManager>(F)            ← ★ AAManager 运行，结果缓存
              │    └→ AAManager::run():
              │         AM.getResult<BasicAA>(F)        ← ★ BasicAA 运行，加入链
              │         AM.getResult<ScopedNoAliasAA>(F)← (如果注册了) 运行，加入链
              │         ...
              ├─ FAM.getResult<MemorySSAAnalysis>(F)    ← ★ MemorySSA 运行，结果缓存
              ├─ FAM.getResult<DominatorTreeAnalysis>(F)← ★ DT 运行，结果缓存
              ├─ ... (其他 analysis)
              │
              ├─ 组装 LAR = {AA&, AC&, DT&, LI&, SE&, TLI&, TTI&, MSSA*} ← 全是引用
              │
              └─ for each Loop L (后序遍历):
                   LPM::run(L, LAM, LAR, Updater)
                     └→ LICMPass::run(L, LAM, LAR, ...)
                          └→ LICM.runOnLoop(L, &LAR.AA, ...)
                               └→ AA->alias(...) ← 直接使用 FAM 缓存的 AAResults
```

---

## 8. FunctionToLoopPassAdaptor 与 LoopPassManager

### 8.1 LoopPassManager — 类型定义

```cpp
// LoopAnalysisManager.h:179-181
typedef PassManager<Loop, LoopAnalysisManager,
                    LoopStandardAnalysisResults &, LPMUpdater &>
    LoopPassManager;
```

LoopPassManager 是 PassManager 模板在 Loop 级别上的特化。它存着一个 loop pass 的列表，按顺序在每个循环上调度。

### 8.2 LoopPassManager::run() 实现

```cpp
// LoopPassManager.cpp:20-39
PreservedAnalyses
PassManager<Loop, LoopAnalysisManager, LoopStandardAnalysisResults &,
            LPMUpdater &>::run(Loop &L, LoopAnalysisManager &AM,
                               LoopStandardAnalysisResults &AR, LPMUpdater &U) {
    // 检查是否有 loop-nest pass（先不做展开）
    PreservedAnalyses PA = (L.isOutermost() && !LoopNestPasses.empty())
                               ? runWithLoopNestPasses(L, AM, AR, U)
                               : runWithoutLoopNestPasses(L, AM, AR, U);

    // 标记所有 Loop 级 analysis 被保留
    PA.preserveSet<AllAnalysesOn<Loop>>();
    return PA;
}
```

### 8.3 FunctionToLoopPassAdaptor 构造

```cpp
// LoopAnalysisManager.h:398-431
class FunctionToLoopPassAdaptor : public PassInfoMixin<FunctionToLoopPassAdaptor> {
public:
    explicit FunctionToLoopPassAdaptor(std::unique_ptr<PassConceptT> Pass,
                                       bool UseMemorySSA = false,
                                       bool LoopNestMode = false)
        : Pass(std::move(Pass)), UseMemorySSA(UseMemorySSA),
          LoopNestMode(LoopNestMode) {
        LoopCanonicalizationFPM.addPass(LoopSimplifyPass());  // 自动加 preheader
        LoopCanonicalizationFPM.addPass(LCSSAPass());         // 自动加 LCSSA
    }

    PreservedAnalyses run(Function &F, FunctionAnalysisManager &AM);

private:
    std::unique_ptr<PassConceptT> Pass;            // 包含 LoopPassManager
    FunctionPassManager LoopCanonicalizationFPM;   // LoopSimplify + LCSSA
    bool UseMemorySSA = false;
    const bool LoopNestMode;
};
```

**关键**：构造函数中自动往 `LoopCanonicalizationFPM` 加了 `LoopSimplifyPass` 和 `LCSSAPass`。这意味着每次 `FunctionToLoopPassAdaptor::run()` 时，会先确保所有循环都有 preheader 和 LCSSA 形式。

### 8.4 FunctionToLoopPassAdaptor::run() 核心逻辑

```cpp
// LoopPassManager.cpp:193-290
PreservedAnalyses FunctionToLoopPassAdaptor::run(Function &F,
                                                 FunctionAnalysisManager &AM) {
    // ========== 阶段 0：规范循环 ==========
    PassInstrumentation PI = AM.getResult<PassInstrumentationAnalysis>(F);
    PreservedAnalyses PA = PreservedAnalyses::all();
    if (PI.runBeforePass<Function>(LoopCanonicalizationFPM, F)) {
        PA = LoopCanonicalizationFPM.run(F, AM);     // ← LoopSimplify + LCSSA
        PI.runAfterPass<Function>(LoopCanonicalizationFPM, F, PA);
    }

    // ========== 阶段 1：收集 analysis ==========
    LoopInfo &LI = AM.getResult<LoopAnalysis>(F);              // 发现循环
    if (LI.empty()) return PA;                                  // 无循环 → 直接返回

    MemorySSA *MSSA =
        UseMemorySSA ? (&AM.getResult<MemorySSAAnalysis>(F).getMSSA()) : nullptr;

    LoopStandardAnalysisResults LAR = {
        AM.getResult<AAManager>(F),              // AAResults&
        AM.getResult<AssumptionAnalysis>(F),     // AssumptionCache&
        AM.getResult<DominatorTreeAnalysis>(F),  // DominatorTree&
        AM.getResult<LoopAnalysis>(F),           // LoopInfo&
        AM.getResult<ScalarEvolutionAnalysis>(F),// ScalarEvolution&
        AM.getResult<TargetLibraryAnalysis>(F),  // TargetLibraryInfo&
        AM.getResult<TargetIRAnalysis>(F),       // TargetTransformInfo&
        MSSA                                     // MemorySSA* (可能为 null)
    };

    // ========== 阶段 2：获取 LoopAnalysisManager ==========
    auto &LAMFP = AM.getResult<LoopAnalysisManagerFunctionProxy>(F);
    if (UseMemorySSA)
        LAMFP.markMSSAUsed();
    LoopAnalysisManager &LAM = LAMFP.getManager();

    // ========== 阶段 3：后序遍历循环 ==========
    SmallPriorityWorklist<Loop *, 4> Worklist;
    LPMUpdater Updater(Worklist, LAM, LoopNestMode);
    appendLoopsToWorklist(LI, Worklist);

    do {
        Loop *L = Worklist.pop_back_val();
        Updater.CurrentL = L;
        Updater.SkipCurrentLoop = false;

        if (!PI.runBeforePass<Loop>(*Pass, *L))
            continue;

        PreservedAnalyses PassPA = Pass->run(*L, LAM, LAR, Updater);
        //                         ↑ 这里调用 LoopPassManager::run()
        //                           在其内部调度 LICMPass::run()

        // ... 检查 invalidation，处理被删除的循环
    } while (!Worklist.empty());
}
```

### 8.5 三个角色的职责对比

```
FunctionToLoopPassAdaptor  =  工地领班（function 级）
  - 规划阶段：自动加 LoopSimplify + LCSSA（建立规范循环形式）
  - 准备阶段：收集所有工具箱材料（LAR: AA, DT, LI, SE, MSSA...）
  - 调度阶段：后序遍历所有循环，逐个交给施工队
  - 对所有循环共享同一套 analysis result

LoopPassManager            =  施工队调度（loop 级 pass 容器）
  - 管理 LAM（loop 级 analysis 缓存）
  - 持有 loop pass 列表（[LICMPass, LoopRotatePass, ...]）
  - 顺序调度每个 loop pass，处理 pass 间 invalidation
  - 对每个循环，依次跑完所有 loop pass

LICMPass                   =  具体工人
  - 从 LAR 拿 AA 引用
  - 从 LAM 请求 loop 级 analysis（如果需要）
  - 执行 hoist / sink 逻辑
```

---

## 9. Analysis → Transform 传递机制

### 9.1 三个问题：依赖是既定的吗？PassManager 一上来就执行 transform 吗？Analysis 在 transform 内惰性运行吗？

**答：不是、是的、是的。**

```cpp
// 没有静态依赖声明。Transform 在 run() 中通过 getResult 按需请求。
// PassManager 只调度 transform，不管 analysis。
// Analysis 在 getResult 第一次被调用时惰性运行。

// ── 概念代码 ──
// 整个 Module → Function → Loop 调度过程

MPM.run(Module, MAM)
  for each Function F:
    // PassManager 直接调度每个 transform：
    for each FunctionPass P in FPM:
      PA = P.run(F, FAM);              // 调度 transform（不管 analysis）
      FAM.invalidate(F, PA);           // 根据 PA 清理失效的缓存

    // 在某个 transform 内部（比如 FunctionToLoopPassAdaptor）:
    LI = FAM.getResult<LoopAnalysis>(F);     // ← analysis 在这里惰性运行
    AA = FAM.getResult<AAManager>(F);        // ← analysis 在这里惰性运行
```

### 9.2 三步传递：生产 → 封装 → 消费

#### 第一步：AAManager 生产 AAResults

```cpp
// AliasAnalysis.cpp:847
AAManager::Result AAManager::run(Function &F, FunctionAnalysisManager &AM) {
    Result R(AM.getResult<TargetLibraryAnalysis>(F));   // 空壳 AAResults
    for (auto &Getter : ResultGetters)                  // 逐个跑注册的分析
        (*Getter)(F, AM, R);                            // basic-aa → addAAResult
    return R;
}
```

`Result` 就是 `AAResults`。

#### 第二步：FunctionToLoopPassAdaptor 封装

```cpp
// LoopPassManager.cpp:219
LoopStandardAnalysisResults LAR = {
    AM.getResult<AAManager>(F),      // ← 触发 AAManager::run()，拿到 AAResults&
    AM.getResult<AssumptionAnalysis>(F),
    AM.getResult<DominatorTreeAnalysis>(F),
    AM.getResult<LoopAnalysis>(F),
    // ...
};

// 然后通过引用传给每个 loop pass：
Pass->run(*L, LAM, LAR, Updater);
//                 ↑ LAR 持有 AAResults 的引用
```

#### 第三步：LICM 消费

```cpp
// LICM.cpp:303-323
PreservedAnalyses LICMPass::run(Loop &L, LoopAnalysisManager &AM,
                                LoopStandardAnalysisResults &AR, LPMUpdater &) {
    // AR.AA 就是 FunctionToLoopPassAdaptor 中收集的同一个 AAResults 对象
    LICM.runOnLoop(&L, &AR.AA, &AR.LI, &AR.DT, &AR.AC,
                   &AR.TLI, &AR.TTI, &AR.SE, AR.MSSA, &ORE);
}
```

### 9.3 传递全是引用，不是拷贝

```
FunctionAnalysisManager (缓存)              一次创建、多次复用
  ┌──────────────────────────────────┐
  │ AAManager → AAResults {AAs: ...} │ ← 只生产一次
  │ LoopAnalysis → LoopInfo           │
  │ DominatorTree → DT                │
  │ MemorySSA → MSSA                  │
  └──────────┬───────────────────────┘
             │ getResult<>() 返回引用（不是拷贝）
             │
  ┌──────────┴───────────────────────┐
  │ LoopStandardAnalysisResults LAR  │ ← 每个函数创建一次，持有引用
  │   .AA = &AAResults               │
  │   .LI = &LoopInfo                │
  │   .DT = &DominatorTree           │
  │   .MSSA = &MemorySSA             │
  └──────────┬───────────────────────┘
             │ 按引用传入每个 loop pass
     ┌───────┼────────┬─────────┐
     ↓       ↓        ↓         ↓
   LICM    LoopRotate  LV     LoopUnroll
   AR.AA   AR.AA      AR.AA    AR.AA      ← 同一个 AAResults 对象
```

### 9.4 LoopStandardAnalysisResults 定义

```cpp
// LoopAnalysisManager.h:52-61
struct LoopStandardAnalysisResults {
    AAResults &AA;            // → FAM.getResult<AAManager>(F)
    AssumptionCache &AC;      // → FAM.getResult<AssumptionAnalysis>(F)
    DominatorTree &DT;        // → FAM.getResult<DominatorTreeAnalysis>(F)
    LoopInfo &LI;             // → FAM.getResult<LoopAnalysis>(F)
    ScalarEvolution &SE;      // → FAM.getResult<ScalarEvolutionAnalysis>(F)
    TargetLibraryInfo &TLI;   // → FAM.getResult<TargetLibraryAnalysis>(F)
    TargetTransformInfo &TTI; // → FAM.getResult<TargetIRAnalysis>(F)
    MemorySSA *MSSA;          // → FAM.getResult<MemorySSAAnalysis>(F).getMSSA()
};
```

---

## 10. LICM 如何消费 Analysis Result

### 10.1 LICMPass::run() 入口

```cpp
// LICM.cpp:303-323
PreservedAnalyses LICMPass::run(Loop &L, LoopAnalysisManager &AM,
                                LoopStandardAnalysisResults &AR, LPMUpdater &) {
    // 强制检查：没有 MemorySSA → fatal error
    if (!AR.MSSA)
        reportFatalUsageError("LICM requires MemorySSA (loop-mssa)");

    OptimizationRemarkEmitter ORE(L.getHeader()->getParent());

    LoopInvariantCodeMotion LICM(Opts.MssaOptCap, Opts.MssaNoAccForPromotionCap,
                                 Opts.AllowSpeculation);
    if (!LICM.runOnLoop(&L, &AR.AA, &AR.LI, &AR.DT, &AR.AC,
                        &AR.TLI, &AR.TTI, &AR.SE, AR.MSSA, &ORE))
        return PreservedAnalyses::all();
    ...
}
```

### 10.2 LICM hoist 决策的完整流程（以 `test_licm_load` 为例）

```
输入：
  %g_val = load i32, ptr @global_g   ← 候选 hoist 指令
  Loop: header=%loop, preheader=%loop.ph
  LAR: {AA, LI, DT, SE, MSSA, ...}

═══════════════ 步骤 1：判断 loop-invariant ═══════════════
  使用 Analysis: LoopInfo + ScalarEvolution

  L->hasLoopInvariantOperands(&load_inst)
  → 遍历 load 的所有操作数：
    Operand: @global_g
      isa<GlobalValue> → true → invariant ✓
      isa<Argument>    → false
      isa<Instruction> → false
      → 返回 true（操作数全部 invariant）

  L->isLoopInvariant(&load_inst) → true

═══════════════ 步骤 2：找安全插入点 ═══════════════
  使用 Analysis: LoopInfo + DominatorTree

  BasicBlock *Preheader = L->getLoopPreheader();
  → LoopInfo 返回 %loop.ph（之前 LoopSimplify 创建的）

  assert(DT->dominates(Preheader, L->getHeader()));
  → DominatorTree 确认 %loop.ph 支配 %loop
  → dominates(%loop.ph, %loop) = true ✓

  // dominates 语义：从函数入口到 %loop 的任何路径都必须经过 %loop.ph
  // 因此把指令放到 %loop.ph 不会改变程序语义（不会在本来不执行的路径上执行）

═══════════════ 步骤 3：检查内存安全 ═══════════════
  使用 Analysis: MemorySSA + AAResults

  // 3a. 查 MemorySSA 图
  MemoryUseOrDef *MUD = MSSA->getMemoryAccess(&load_inst);
  // MUD 是 MemoryDef: "这里定义了一个新的内存版本"

  // 追踪定义链：MemoryDef → MemoryPhi → LiveOnEntry
  // 如果定义链中所有操作数都来自循环外 → 不依赖循环内的 store

  for (auto *Op : MUD->getDefiningAccess()) {
      if (isInLoop(Op)) return false;  // 依赖循环内 → 不能 hoist
  }
  // → 全部来自循环外 → invariant

  // 3b. 查别名分析（最关键一步）
  for each StoreInst *SI in L->blocks():
      AliasResult AR = AA->alias(
          MemoryLocation::get(&load_inst),   // @global_g (全局变量)
          MemoryLocation::get(SI)             // %gep_a (= %a + i*4)
      );

      if (AR == AliasResult::MayAlias)
          return false;  // 可能冲突 → 不 hoist ❌
      if (AR == AliasResult::MustAlias)
          return false;  // 一定冲突 → 不 hoist ❌

  // 全部 store 都返回 NoAlias → 安全 ✓

  AA->alias() 的具体执行（如果你用了 basic-aa）：
    BasicAAResult::alias(global_g, %gep_a)
      → %gep_a 是从 %a 通过 getelementptr 派生出来的
      → %a 有 noalias 属性
      → noalias 保证 %a 不指向 @global_g
      → 所以 %gep_a 也不指向 @global_g
      → NoAlias ✓

═══════════════ 步骤 4：执行 hoist ═══════════════

  // 将 load 从原位置移到 preheader
  load_inst.moveBefore(Preheader->getTerminator());

  // 更新 MemorySSA（如果启用了）
  if (MSSA) {
      MSSAUpdater->moveAfter(..., Preheader->getTerminator());
  }
```

### 10.3 三个测试各用了哪些 analysis

```
test_licm (mul hoist):
  ✓ LoopInfo     (isLoopInvariant, getLoopPreheader)
  ✓ DominatorTree (dominates)

test_licm_load (load hoist):
  ✓ LoopInfo     (isLoopInvariant, getLoopPreheader)
  ✓ DominatorTree (dominates)
  ✓ MemorySSA    (检查内存依赖链)
  ✓ AAResults    (alias(global_g, gep_a) → NoAlias ← 需要 basic-aa + noalias)

test_licm_call (call hoist):
  ✓ LoopInfo     (isLoopInvariant, getLoopPreheader)
  ✓ DominatorTree (dominates)
  ✓ TargetTransformInfo (代价模型：call 的 cost 是否值得 hoist)
  ✓ TargetLibraryInfo (是否能识别这个库函数)
```

---

## 11. basic-aa 别名分析详解

### 11.1 别名分析的四种结果

```cpp
enum class AliasResult {
    NoAlias,       // 绝不相同（最精确，允许优化）
    MayAlias,      // 可能相同（保守，这是默认值）
    MustAlias,     // 一定相同（精确别名）
    PartialAlias,  // 部分重叠
};
```

### 11.2 AAResults::alias() 的链式查询

```cpp
// AliasAnalysis.cpp:104-149
AliasResult AAResults::alias(const MemoryLocation &LocA,
                             const MemoryLocation &LocB,
                             AAQueryInfo &AAQI, const Instruction *CtxI) {
    AliasResult Result = AliasResult::MayAlias;
    AAQI.Depth++;
    for (const auto &AA : AAs) {
        Result = AA->alias(LocA, LocB, AAQI, CtxI);
        if (Result != AliasResult::MayAlias)
            break;                          // NoAlias / MustAlias → 立即返回
        // MayAlias → 继续问下一个 AA
    }
    AAQI.Depth--;
    return Result;
}
```

**关键语义**：每个 AA 只说"我能证明 NoAlias"或者"我能证明 MustAlias"。如果证明不了（返回 MayAlias），就交给下一个 AA。最后一个 AA 也证明不了 → 最终返回 MayAlias（保守）。

### 11.3 basic-aa 的部分判断规则

| 查询对 | 结果 | 原因 |
|--------|------|------|
| `GlobalVariable` vs `AllocaInst` | NoAlias | 不同地址空间段：globals 在 .data/.bss，allocas 在栈 |
| `noalias` ptr vs `GlobalVariable` | NoAlias | noalias 保证此指针只指向自己，不和全局变量重叠 |
| `noalias` ptr1 vs `noalias` ptr2 (不同参数) | NoAlias | 两个标记 noalias 的不同参数，互不重叠 |
| 同一个 `AllocaInst` 的两次访问 | MustAlias | 栈地址固定，两次引用是同一个位置 |
| 两个普通 `ptr` 参数 | MayAlias | 什么信息也没有，保守假设可能别名 |
| `readonly` ptr vs 普通 ptr | MayAlias | readonly 只是承诺"不写"，不是"不重叠" |

### 11.4 你的例子中的实际判断

```
Query: AA->alias( MemoryLocation::get(&load), MemoryLocation::get(&store) )
       = alias( {ptr: @global_g}, {ptr: %gep_a (= %a + i*4)} )

情况 A：%a 有 noalias
  BasicAAResult::alias(@global_g, %gep_a)
    → 追踪 %gep_a 的底层对象：%a (函数参数, noalias)
    → noalias 指针 ≠ 全局变量（不同分配域）
    → AliasResult::NoAlias
    → break！（立即返回给 LICM）

  结果：LICM hoist load 到 loop.ph ✅

情况 B：%a 没有 noalias（或用了 nocapture）
  BasicAAResult::alias(@global_g, %gep_a)
    → 追踪 %gep_a 的底层对象：%a (函数参数, 无特殊属性)
    → 普通指针可以指向任何地方，包括 global
    → AliasResult::MayAlias
    → （链中下一个 AA 尝试，如果也没有结论）
    → 最终 AliasResult::MayAlias

  结果：LICM 不 hoist ❌
```

### 11.5 命令行到 BasicAA 的完整链路

```
命令行: -aa-pipeline=basic-aa
  │
  ▼
PassBuilder::parseAAPipeline("basic-aa")
  ├─ 按 ',' 分割："basic-aa"
  └─ PassBuilder::parseAAPassName(AA, "basic-aa")
       └→ AA.registerFunctionAnalysis<BasicAA>()
            └→ ResultGetters.push_back(&getFunctionAAResultImpl<BasicAA>)
                 └→ 这个函数指针在 AAManager::run() 时被调用
  │
  ▼
AAManager::run(F, FAM)
  ├─ Result R(TLI)           ← 创建空壳 AAResults
  └─ for each Getter in ResultGetters:
       (*Getter)(F, FAM, R)
         → getFunctionAAResultImpl<BasicAA>(F, FAM, R)
           → BasicAAResult result = AM.getResult<BasicAA>(F)
           → R.addAAResult(result)    ← BasicAAResult 加入 AAs
           → R.addAADependencyID(BasicAA::ID())  ← 记录依赖
  │
  ▼
FAM 缓存:
  {(AAManager::ID(), &f)} → AAResults {AAs: [BasicAAResult], AADeps: [BasicAA::ID()]}
  │
  ▼
FunctionToLoopPassAdaptor::run()
  → LAR.AA = FAM.getResult<AAManager>(F)  ← 拿到同一个 AAResults&
  │
  ▼
LICM::hoistRegion()
  → AA->alias(load @global_g, store %gep_a)
    → AAResults::alias()
      → for each AA in AAs:   ← 只有 BasicAAResult
          BasicAAResult::alias() → NoAlias!
      → 返回 NoAlias
    → LICM hoist ✅
```

---

## 12. AAResults 运行时结构

### 12.1 类定义

```cpp
// AliasAnalysis.h:321-335
class AAResults {
public:
    AAResults(const TargetLibraryInfo &TLI);
    AAResults(AAResults &&Arg);
    ~AAResults();

    /// 注册一个具体的 AA result（如 BasicAAResult）
    template <typename AAResultT>
    void addAAResult(AAResultT &AAResult) {
        AAs.emplace_back(new Model<AAResultT>(AAResult, *this));
    }

    /// 记录这个 AA result 依赖哪个 analysis pass（用于 invalidation）
    void addAADependencyID(AnalysisKey *ID) { AADeps.push_back(ID); }

    /// 别名查询入口
    AliasResult alias(const MemoryLocation &LocA, const MemoryLocation &LocB);

    bool invalidate(Function &F, const PreservedAnalyses &PA,
                    FunctionAnalysisManager::Invalidator &Inv);

private:
    // 链式别名分析器列表（类型擦除的包装）
    // 例：[Model<BasicAAResult>, Model<GlobalsAAResult>, Model<TypeBasedAAResult>, ...]
    SmallVector<std::unique_ptr<Concept>, 4> AAs;

    // 依赖的 analysis ID 列表（用于 invalidation propagation）
    SmallVector<AnalysisKey *, 4> AADeps;

    TargetLibraryInfo TLI;  // 目标库信息（判断库函数是否访问内存）
};
```

### 12.2 运行时的内存布局

```
AAResults {
  TLI: TargetLibraryInfo*
  AAs: [                                       ← SmallVector<unique_ptr<Concept>, 4>
    ┌─────────────────────────────────────────┐
    │ Model<BasicAAResult>                    │  ← 第 0 个：基础规则
    │   .Result = BasicAAResult {             │
    │       LI:   &LoopInfo                   │
    │       TLI:  &TargetLibraryInfo          │
    │       DT:   &DominatorTree              │
    │       ...                               │
    │   }                                     │
    │   .alias(LocA, LocB) → AliasResult      │
    └─────────────────────────────────────────┘
    ┌─────────────────────────────────────────┐
    │ Model<GlobalsAAResult>                  │  ← 第 1 个：全局变量特化
    │   .Result = GlobalsAAResult { ... }     │
    │   .alias(LocA, LocB) → AliasResult      │
    └─────────────────────────────────────────┘
    ┌─────────────────────────────────────────┐
    │ Model<SCEVAAWrapPass::Result>           │  ← 第 2 个：用 SCEV 分析循环内指针
    │   .Result = SCEVAAWrapPass::Result {...}│
    │   .alias(LocA, LocB) → AliasResult      │
    └─────────────────────────────────────────┘
  ]
  AADeps: [BasicAA::ID(), GlobalsAA::ID(), SCEVAA::ID(), ...]
}
```

### 12.3 alias() 调用时的遍历顺序

```
LICM 调用 AA->alias(MemLoc(load @global_g), MemLoc(store %gep_a))

AAResults::alias(LocA, LocB)
  │
  ├─ AAQI.Depth++
  │
  ├─ for AA in AAs:              // 按注册顺序遍历
  │    ├─ [0] BasicAAResult::alias(LocA, LocB)
  │    │      → 底层对象追踪：
  │    │          LocA.ptr = @global_g (GlobalVariable)
  │    │          LocB.ptr = %gep_a → 底层对象 %a (函数参数, noalias)
  │    │          noalias ptr ≠ GlobalVariable
  │    │      → NoAlias
  │    │      → break!（立即返回，不问后面）
  │    │
  │    └─ (不再执行) [1] GlobalsAAResult::alias(...)
  │
  ├─ AAQI.Depth--
  └─ return NoAlias ✓
```

对比：**如果没有 noalias，BasicAA 返回 MayAlias → 继续问下一个 → 都返回 MayAlias → 最终 MayAlias → LICM 不 hoist。**

---

## 13. ResultConcept 类型擦除设计

### 13.1 设计目的

AnalysisManager 需要存储 30+ 种不同类型的 analysis result（`AAResults`, `LoopInfo`, `DominatorTree`, `MemorySSA`, `ScalarEvolution`...），每个类型各不相同。C++ 的 `std::vector` 和 `std::map` 要求元素类型一致，所以需要一个统一的"壳"来包裹任意类型的"核"。

### 13.2 类型擦除基类

```cpp
// PassManagerInternal.h:121-141
template <typename IRUnitT, typename InvalidatorT>
struct AnalysisResultConcept {
    virtual ~AnalysisResultConcept() = default;

    /// 当底层 IR 变化时，尝试将结果标记为失效
    /// \returns true 如果结果确实失效了（默认行为）
    virtual bool invalidate(IRUnitT &IR, const PreservedAnalyses &PA,
                            InvalidatorT &Inv) = 0;
};
```

**关键**：`AnalysisResultConcept` 本身不存任何业务数据。它只提供：
1. 虚析构函数（确保子类正确析构）
2. 纯虚函数 `invalidate()`（统一的失效接口）

### 13.3 模板子类：持有真实数据

```cpp
// PassManagerInternal.h:195-218
template <typename IRUnitT, typename PassT, typename ResultT,
          typename InvalidatorT>
struct AnalysisResultModel<IRUnitT, PassT, ResultT, InvalidatorT, false>
    : AnalysisResultConcept<IRUnitT, InvalidatorT> {
    explicit AnalysisResultModel(ResultT Result) : Result(std::move(Result)) {}
    // ...
    ResultT Result;   // ★ 真正的业务数据存在这里
};
```

### 13.4 各 Analysis 对应的具体 ResultT

```
Analysis pass               → ResultT 类型
─────────────────────────────────────────────────────────
AAManager                   → AAResults
  .AAs: [BasicAAResult, GlobalsAAResult, ...]
  .AADeps: [BasicAA::ID(), ...]

LoopAnalysis                → LoopInfo
  .TopLevelLoops: [Loop*, Loop*, ...]
  Each Loop:
    .Blocks: [BasicBlock*, ...]
    .getHeader()    → BasicBlock*
    .getLoopPreheader() → BasicBlock*
    .getLoopLatch() → BasicBlock*
    .getExitingBlock()  → BasicBlock*
    .getExitBlock() → BasicBlock*

DominatorTreeAnalysis      → DominatorTree
  .IDoms: 每个 BasicBlock* 的支配者
  .DTNode: 支配树节点

MemorySSAAnalysis           → MemorySSA
  .ValueToMemoryAccess: DenseMap<Instruction*, MemoryUseOrDef*>
  .LiveOnEntry: MemoryAccess* (循环外的起始内存状态)

ScalarEvolutionAnalysis     → ScalarEvolution
  .ValueExprMap: DenseMap<Value*, const SCEV*>
  (缓存的 SCEV 表达式)

AssumptionAnalysis          → AssumptionCache
  .Assumptions: 每个函数的 llvm.assume 调用列表

TargetLibraryAnalysis       → TargetLibraryInfo
  .Impl: 目标库函数表（memcpy, sin, ...）

TargetIRAnalysis            → TargetTransformInfo
  .Impl: 指令代价模型（add=1 cycle, mul=3 cycles, ...）
```

### 13.5 FAM 缓存的内部视角

```
FAM.AnalysisResultLists[&f_test_licm] = [
  {AAManager::ID(),
     AnalysisResultModel<AAResults> {
       Result = AAResults {
         AAs: [Model<BasicAAResult> { Result = BasicAAResult { ... } }]
       }
     }
  },
  {LoopAnalysis::ID(),
     AnalysisResultModel<LoopInfo> {
       Result = LoopInfo {
         TopLevelLoops = [
           Loop { Header=%loop, Blocks=[%loop], Preheader=%loop.ph }
         ]
       }
     }
  },
  {DominatorTreeAnalysis::ID(),
     AnalysisResultModel<DominatorTree> {
       Result = DominatorTree {
         IDoms: {%entry→root, %loop.ph→%entry, %loop→%loop.ph, %exit→%loop.ph}
       }
     }
  },
  {MemorySSAAnalysis::ID(),
     AnalysisResultModel<MemorySSA> {
       Result = MemorySSA {
         ValueToMemoryAccess: {
           %g_val → MemoryDef(LiveOnEntry),
           store  → MemoryDef(MemDef(%g_val)),
         }
       }
     }
  },
  ...
]

FAM.AnalysisResults = {
  {(AAManager::ID(), &f_test_licm) → iterator to AAResults entry},
  {(LoopAnalysis::ID(), &f_test_licm) → iterator to LoopInfo entry},
  {(DominatorTree::ID(), &f_test_licm) → iterator to DominatorTree entry},
  {(MemorySSA::ID(), &f_test_licm) → iterator to MemorySSA entry},
  ...
}
```

### 13.6 getResult 的完整类型恢复过程

```cpp
// 用户代码：
AAResults &AA = FAM.getResult<AAManager>(F);

// getResult 内部展开：
// 1. getResultImpl(AAManager::ID(), F)
//    → AnalysisResults 中查找 {(AAManager::ID(), &F)}
//    → 找到 → 返回 AnalysisResultConcept&（类型擦除的引用）
//
// 2. static_cast<AnalysisResultModel<AAResults>&>(ResultConcept).Result
//    → 类型恢复：从 AnalysisResultConcept& 转回具体类型
//    → 拿到 ResultT Result = AAResults 的业务数据
//    → 返回 AAResults&
```

---

## 14. Analysis Result 失效管理

### 14.1 什么时候会失效？

每个 transform pass 返回一个 `PreservedAnalyses`，声明哪些 analysis result 被"保留"了：

```cpp
// LICM 返回：
return PreservedAnalyses::all();    // 我保留了所有 analysis results（标准情况）

// 改变了循环结构的 pass 返回：
PA.preserve<LoopAnalysis>();        // 我保留了 LoopAnalysis
PA.abandon<AAManager>();            // 我可能改了内存访问 → AAManager 失效
// 未列出的 analysis → 默认失效
```

### 14.2 PassManager 收到后触发清理

```cpp
// 每次 transform pass 执行后的概念代码
for (auto &Pass : Passes) {
    PA = Pass->run(IR, AM);
    AM.invalidate(IR, PA);   // ★ 清理 PA 中未 preserve 的所有 analysis
}
```

### 14.3 AnalysisManager::invalidate() 内部

```cpp
// PassManagerImpl.h:164-
void AnalysisManager::invalidate(IRUnitT &IR, const PreservedAnalyses &PA) {
    // 如果所有 analysis 都被保留 → 直接返回
    if (PA.allAnalysesInSetPreserved<AllAnalysesOn<IRUnitT>>())
        return;

    // 遍历该 IR 单元的所有 analysis result
    AnalysisResultListT &ResultsList = AnalysisResultLists[&IR];
    for (auto &AnalysisResultPair : ResultsList) {
        AnalysisKey *ID = AnalysisResultPair.first;
        auto &ResultConcept = *AnalysisResultPair.second;

        // 检查：这个 analysis 是否在 PA 中被标记为 preserved？
        // 如果没有 → 调用 ResultConcept.invalidate()
        // 如果 invalidate() 返回 true → 从缓存中移除该 result
    }
}
```

### 14.4 对后续 pass 的影响

```
Pass A 运行 → PA = PreservedAnalyses::none()  ← 什么都没保留

AM.invalidate(F, PA)：
  → 遍历 FAM.AnalysisResultLists[&F] 中所有 entry
  → DominatorTree:   不在 preserved 集合 → invalidate() → 从缓存移除
  → LoopInfo:        不在 preserved 集合 → invalidate() → 从缓存移除
  → AAResults:       不在 preserved 集合 → invalidate() → 从缓存移除
  → ...

Pass B 运行：
  → FAM.getResult<DominatorTreeAnalysis>(F)
  → 缓存中已无 DominatorTree → Inserted = true → 重新运行 DT analysis ✓
```

---

## 15. 完整调用链总结

### 15.1 解析阶段（opt 启动时）

```
命令行: opt -aa-pipeline=basic-aa -passes='loop-mssa(licm)' licm_test.ll

═══════════════════ 解析 AA 管道 ════════════════════

  1. AAManager AA = AAManager{}                   ← 创建空的 AAManager
  2. PassBuilder::parseAAPipeline(AA, "basic-aa")
       → 按 ',' 分割 → "basic-aa"
       → parseAAPassName(AA, "basic-aa")
           → AA.registerFunctionAnalysis<BasicAA>()
               → ResultGetters.push_back(&getFunctionAAResultImpl<BasicAA>)
  3. FAM.registerPass([&] { return std::move(AA); })   ← AAManager 注册进 FAM

═══════════════════ 解析 Pass 管道 ════════════════════

  4. PassBuilder::parsePassPipeline(MPM, "loop-mssa(licm)")
       → parseFunctionPassPipeline(FPM, "loop-mssa(licm)")
         → 识别外层 "loop-mssa" + 内层 "licm"
           → LoopPassManager LPM                           ← 创建 LPM
           → parseLoopPassPipeline(LPM, "licm")
               → LPM.addPass(LICMPass())                   ← LICM 加入 LPM
           → UseMemorySSA = true                           ← "loop-mssa" 触发
           → FPM.addPass(
               createFunctionToLoopPassAdaptor(LPM, UseMemorySSA)
             )                                              ← 包装成 adaptor

═══════════════════ 最终 pipeline 对象 ════════════════════

  MPM: [createModuleToFunctionPassAdaptor(
          FPM: [FunctionToLoopPassAdaptor(
                  LPM: [LICMPass],
                  UseMemorySSA=true,
                  LoopCanonicalizationFPM: [LoopSimplify, LCSSA]
                )]
        )]

  四个 AnalysisManager 创建并交叉注册：
  LAM ↔ FAM ↔ CGAM ↔ MAM
```

### 15.2 执行阶段（运行时）

```
MPM.run(Module, MAM)                                ← 顶层入口
  │
  └→ 对每个 Function F (由 ModuleToFunctionPassAdaptor 驱动):
       │
       FunctionToLoopPassAdaptor::run(F, FAM)       ← function 级 transform
         │
         ├─ [Step 0] 规范循环
         │   PI = FAM.getResult<PassInstrumentationAnalysis>(F)
         │   LoopCanonicalizationFPM.run(F, FAM)    ← LoopSimplify + LCSSA
         │
         ├─ [Step 1] 收集 analysis results（惰性运行）:
         │   FAM.getResult<LoopAnalysis>(F)          ← ★ LoopAnalysis::run() 触发
         │   FAM.getResult<AAManager>(F)              ← ★ AAManager::run() 触发
         │   │  └→ AAManager::run():                 ← 内部惰性触发
         │   │       AM.getResult<BasicAA>(F)          ← ★ BasicAA::run() 触发
         │   │       AM.getResult<TargetLibraryAnalysis>(F)
         │   │       → 构建 AAResults {AAs: [BasicAAResult]}
         │   │       → 缓存在 FAM: {(AAManager::ID(), &F)}
         │   FAM.getResult<MemorySSAAnalysis>(F)      ← ★ MemorySSA::run() 触发
         │   FAM.getResult<DominatorTreeAnalysis>(F)   ← ★ DT::run() 触发
         │   FAM.getResult<ScalarEvolutionAnalysis>(F) ← ★ SE::run() 触发
         │   FAM.getResult<AssumptionAnalysis>(F)      ← ★ AC::run() 触发
         │   FAM.getResult<TargetLibraryAnalysis>(F)   ← 已缓存 → 直接返回
         │   FAM.getResult<TargetIRAnalysis>(F)        ← ★ TTI::run() 触发
         │
         ├─ [Step 2] 组装 LoopStandardAnalysisResults
         │   LAR = {AA, AC, DT, LI, SE, TLI, TTI, MSSA}
         │   (所有成员都是 FAM 缓存中 analysis result 的引用)
         │
         ├─ [Step 3] 获取 LoopAnalysisManager
         │   LAM = AM.getResult<LoopAnalysisManagerFunctionProxy>(F).getManager()
         │
         └─ [Step 4] 后序遍历每个循环
              for each Loop L (inner-to-outer):
                LoopPassManager::run(L, LAM, LAR, Updater)
                  │
                  └→ LICMPass::run(L, LAM, LAR, Updater)   ← loop 级 transform
                       │
                       ├─ assert(AR.MSSA != nullptr)      ← 强制有 MemorySSA
                       │
                       └─ LICM.runOnLoop(
                            &L,           // 当前循环
                            &AR.AA,       // AAResults (含 basic-aa)
                            &AR.LI,       // LoopInfo
                            &AR.DT,       // DominatorTree
                            &AR.AC,       // AssumptionCache
                            &AR.TLI,      // TargetLibraryInfo
                            &AR.TTI,      // TargetTransformInfo
                            &AR.SE,       // ScalarEvolution
                            AR.MSSA,      // MemorySSA
                            &ORE          // OptimizationRemarkEmitter
                          )
                            │
                            ├─ hoistRegion(L, AA, LI, DT, MSSA, ...)
                            │   for each instruction I in loop:
                            │     if (!isLoopInvariant(I, L, LI, SE))
                            │       continue                    ← skip non-invariant
                            │     Preheader = L->getLoopPreheader()   ← 用 LoopInfo
                            │     if (!isSafeToSpeculativelyExecute(I))
                            │       continue                    ← skip unsafe
                            │     if (isa<LoadInst>(I))
                            │       for each StoreInst S in loop:
                            │         if (AA->alias(LoadLoc, StoreLoc) != NoAlias)
                            │           skip                   ← 用 AAResults!
                            │     I.moveBefore(Preheader->getTerminator())  ← hoist!
                            │
                            └─ sinkRegion(...) (类似的反向逻辑)

                          return PreservedAnalyses::all()
```

### 15.3 流程图

```
command line:  -aa-pipeline=basic-aa  -passes='loop-mssa(licm)'  licm_test.ll
                         │                        │
          ┌──────────────┘                        └──────────────┐
          ▼                                                      ▼
   parseAAPipeline()                                  parsePassPipeline()
          │                                                      │
   AA.register<BasicAA>()                            ┌───────────┴────────────┐
          │                                          │ LoopPassManager        │
          ▼                                          │  addPass(LICMPass())   │
   FAM.registerPass(AAManager)                       │                        │
                                                     │ FunctionToLoopPass     │
          ┌──────────────────────────────────────────│  Adaptor(LPM, MSSA)    │
          │                                          └───────────┬────────────┘
          ▼                                                      │
   ┌──────────────────┐                                 ┌────────┴────────┐
   │ FAM              │                                 │ MPM             │
   │  AnalysisPasses: │                                 │  passes: [...]  │
   │  AnalysisResults │                                 └────────┬────────┘
   └────────┬─────────┘                                          │
            │                                          ┌─────────┴──────────┐
            │                                          │ MPM.run(Module)    │
            │                                          └─────────┬──────────┘
            │                                                    │
            │                        ┌───────────────────────────┘
            │                        ▼
            │             ┌────────────────────────────┐
            │             │ For each Function F:       │
            │             │  F2LAdaptor::run(F, FAM)   │
            │             │   ┌──────────────────────┐ │
            │◄────────────│   │ Step 1: getResult()  │ │
            │             │   │  FAM 缓存全部填入 ↑   │ │
            │             │   └──────────────────────┘ │
            │             │   ┌──────────────────────┐ │
            │             │   │ Step 2: LAR = {...}  │ │
            │             │   │  (都是 ↑ 的引用)      │ │
            │             │   └──────────────────────┘ │
            │             │   ┌──────────────────────┐ │
            │             │   │ Step 3: for each Loop│ │
            │             │   │  LPM::run(L, LAR)    │ │
            │             │   │   LICM::run(L, LAR)  │ │
            │             │   │    hoistRegion()      │ │
            │             │   │    AA->alias()  ◄─────┼─┘  ← 用同一个 AAResults
            │             │   └──────────────────────┘ │
            │             └────────────────────────────┘
```

---

## 16. 参考源码位置

| 文件 | 关键内容 |
|------|---------|
| `llvm/tools/opt/NewPMDriver.cpp:415-496` | 四个 AnalysisManager 创建、注册、启动 |
| `llvm/lib/Passes/PassBuilder.cpp:2295-2303` | `loop-mssa(licm)` 解析 → LPM + Adaptor 构造 |
| `llvm/lib/Passes/PassBuilder.cpp:2534-2553` | `basic-aa` 解析 → AAPipeline 注册 |
| `llvm/lib/Passes/PassBuilder.cpp:2591-2613` | `crossRegisterProxies` — MAM↔FAM↔LAM 双向代理 |
| `llvm/lib/Transforms/Scalar/LoopPassManager.cpp:193-290` | `FunctionToLoopPassAdaptor::run()` — 收集 LAR + 调度循环 |
| `llvm/lib/Transforms/Scalar/LoopPassManager.cpp:20-39` | `LoopPassManager::run()` — 调度 loop pass 列表 |
| `llvm/lib/Transforms/Scalar/LICM.cpp:303-323` | `LICMPass::run()` — 接收 LAR，检查 MSSA，调用核心逻辑 |
| `llvm/lib/Analysis/AliasAnalysis.cpp:847-852` | `AAManager::run()` — 构建 AAResults 链 |
| `llvm/lib/Analysis/AliasAnalysis.cpp:104-149` | `AAResults::alias()` — 链式查询 |
| `llvm/include/llvm/Analysis/LoopAnalysisManager.h:52-61` | `LoopStandardAnalysisResults` 定义 |
| `llvm/include/llvm/Analysis/LoopAnalysisManager.h:179-181` | `LoopPassManager` typedef |
| `llvm/include/llvm/Analysis/LoopAnalysisManager.h:398-431` | `FunctionToLoopPassAdaptor` 类定义 |
| `llvm/include/llvm/IR/PassManager.h:254-552` | `AnalysisManager` 完整声明 |
| `llvm/include/llvm/IR/PassManager.h:411-443` | `getResult` / `getCachedResult` |
| `llvm/include/llvm/IR/PassManagerImpl.h:132-161` | `getResultImpl` 惰性运行核心 |
| `llvm/include/llvm/IR/PassManagerInternal.h:121-141` | `AnalysisResultConcept` 类型擦除基类 |
| `llvm/include/llvm/IR/PassManagerInternal.h:195-218` | `AnalysisResultModel<ResultT>` 持有真实数据 |
| `llvm/include/llvm/Analysis/AliasAnalysis.h:321-335` | `AAResults` 类定义 |
| `llvm/include/llvm/Analysis/AliasAnalysis.h:994-1038` | `AAManager` 类定义 |
| `llvm/lib/Analysis/AliasAnalysis.cpp:164-` | `BasicAAResult::alias()` 基础别名规则 |
| `llvm/test/Transforms/LICM/` | LICM 测试目录 |

---

> 文档生成于 2026-05-31，基于 LLVM 项目源码分析，配合 `-passes='loop-mssa(licm)' -aa-pipeline=basic-aa` 测试用例。完整测试文件：`licm_test.ll`、`licm_test.c`。
