# Loop Unrolling in LLVM — Examples and Optimization

## What LoopUnrolling Does

**LoopUnrolling** is an LLVM optimization pass that duplicates the body of a loop multiple times to reduce loop overhead (branches, induction variable updates, exit checks) and expose further optimization opportunities.

From `llvm/lib/Transforms/Scalar/LoopUnrollPass.cpp`:

> *"This pass implements a simple loop unroller. It works best when loops have been canonicalized by the `-indvars` pass, allowing it to determine the trip counts of loops easily."*

The pass supports three strategies:

| Strategy | Description |
|---|---|
| **Full unrolling** | When the trip count is known and small enough, the entire loop body is replicated that many times and the loop is eliminated entirely |
| **Partial unrolling** | Replicates the loop body `N` times per iteration, reducing total iterations by a factor of `N` (e.g., unroll by 4 → 4 copies of the body, loop runs `N/4` times) |
| **Runtime unrolling** | For variable trip counts, unrolling is done with a runtime check to handle the remainder |

### Why It's Beneficial

From the cost analysis comment in the source:

> *"Complete loop unrolling can make some loads constant, and we need to know if that would expose any further optimization opportunities."*

Concretely, unrolling:

1. **Eliminates loop overhead** — fewer branches, phi nodes, and induction variable increments
2. **Enables constant propagation** — loads that depend on the loop index become constants
3. **Exposes instruction-level parallelism** — more independent instructions for the CPU scheduler
4. **Reduces register pressure from loop-carried dependencies** in some cases
5. **Enables further optimizations** like load/store elimination, CSE, and vectorization

### The Cost Model

The pass uses `analyzeLoopUnrollCost()` which simulates each iteration to compute:

- **`UnrolledCost`** — static size of the fully unrolled code
- **`RolledDynamicCost`** — dynamic cost of the original loop (accounting for branches resolved at compile time)

It only proceeds when the benefit ratio (simplifications gained) justifies the code size increase, using thresholds from target-specific tuning (`TTI`), optimization level (`-Ox`), `optsize`/`minsize` attributes, and user pragmas like `#pragma clang loop unroll_count(N)`.

### In the Pass Pipeline

At `NewPMDriver.cpp:455`, `PTO.LoopUnrolling` is a `PipelineTuningOptions` flag that enables/disables the entire unrolling pipeline (full + partial) in the new pass manager. It defaults to `true` and can be turned off with `-disable-loop-unrolling`.

---

## Example 1: Exposing Constants (the biggest win)

```c
int sum_first_4(int *arr) {
    int sum = 0;
    for (int i = 0; i < 4; i++)
        sum += arr[i];
    return sum;
}
```

**Before unrolling** (pseudo-IR):
```llvm
loop:
  %i = phi i32 [0, %entry], [%next, %loop]
  %sum = phi i32 [0, %entry], [%add, %loop]
  %ptr = getelementptr i32, ptr %arr, i32 %i
  %val = load i32, ptr %ptr
  %add = add i32 %sum, %val
  %next = add i32 %i, 1
  %cmp = icmp slt i32 %next, 4
  br i1 %cmp, label %loop, label %exit
```

**After full unrolling** (the loop vanishes):
```llvm
  %ptr0 = getelementptr i32, ptr %arr, i32 0
  %v0 = load i32, ptr %ptr0
  %a1 = add i32 0, %v0
  %ptr1 = getelementptr i32, ptr %arr, i32 1   ; constant index!
  %v1 = load i32, ptr %ptr1
  %a2 = add i32 %a1, %v1
  %ptr2 = getelementptr i32, ptr %arr, i32 2   ; constant index!
  %v2 = load i32, ptr %ptr2
  %a3 = add i32 %a2, %v2
  %ptr3 = getelementptr i32, ptr %arr, i32 3   ; constant index!
  %v3 = load i32, ptr %ptr3
  %a4 = add i32 %a3, %v3
```

Now `%i` is gone — each `getelementptr` has a **constant** index. Later passes (InstCombine, DSE) can merge these into contiguous loads or even a vector load. The phi nodes, branch, and icmp all disappear.

---

## Example 2: Eliminating Loop Overhead (partial unrolling)

```c
void copy(int *dst, int *src, int n) {
    for (int i = 0; i < n; i++)
        dst[i] = src[i];
}
```

**Unrolled by 4:**

```llvm
loop:
  %i = phi i64 [0, %entry], [%next, %loop]
  ; --- iteration i+0 ---
  %s0 = getelementptr i32, ptr %src, i64 %i
  %v0 = load i32, ptr %s0
  %d0 = getelementptr i32, ptr %dst, i64 %i
  store i32 %v0, ptr %d0
  ; --- iteration i+1 ---
  %i1 = add i64 %i, 1
  %s1 = getelementptr i32, ptr %src, i64 %i1
  %v1 = load i32, ptr %s1
  %d1 = getelementptr i32, ptr %dst, i64 %i1
  store i32 %v1, ptr %d1
  ; ... i+2, i+3 ...
  %next = add i64 %i, 4
  %cmp = icmp slt i64 %next, %n
  br i1 %cmp, label %loop, label %exit
```

**What's saved:** The `icmp`, `br`, and `phi` update now happen only once per 4 iterations — a 4× reduction in branch overhead. It also creates 4 independent load/store pairs the CPU can execute in parallel.

---

## Example 3: Runtime Unrolling with a Small Known Trip Count

```c
int dot_product(short *a, short *b) {
    int sum = 0;
    for (int i = 0; i < 8; i++)   // trip count known at compile time
        sum += a[i] * b[i];
    return sum;
}
```

**After unrolling + SLP vectorization:**

The unroller flattens the loop, then the **SLP vectorizer** sees 8 independent `mul` + `add` pairs and packs them into SIMD:

```asm
pmaddwd  xmm0, xmm1    ; 4x i16 mul + horizontal add in one instruction
phaddd   xmm0, xmm0    ; horizontal add of pairs
pextrd   eax, xmm0, 0  ; extract scalar result
```

Without unrolling first, SLP can't see across iterations — it only has one `mul` per iteration to work with.

---

## Example 4: Loop Peeling (a form of unrolling)

```c
for (int i = 1; i < n; i++) {
    if (i == 1) do_expensive_init();
    do_work(i);
}
```

The condition `i == 1` is true only on the first iteration. **Peeling** extracts that iteration:

```c
// Peeled iteration 0 (i=1):
do_expensive_init();
do_work(1);
// Remaining loop:
for (int i = 2; i < n; i++)
    do_work(i);
```

The branch `if (i == 1)` is completely eliminated from the loop body — it was always false after the first iteration, but the compiler couldn't prove it without peeling.

---

## Summary

| Mechanism | What unrolling enables |
|---|---|
| **Trip count becomes constant** | GEP indices, shift amounts, etc. become compile-time constants → InstCombine fires |
| **Adjacent operations exposed** | Loads/stores become contiguous → merged by DSE, vectorized by SLP/LoopVectorize |
| **Branches per iteration drop** | Less branch predictor pressure, fewer phi nodes |
| **Cross-iteration redundancy visible** | CSE, LICM, and GVN see repeated expressions they couldn't see before |
| **Peeling** | Conditions true only in the first/last few iterations get hoisted out |

The key insight is that unrolling rarely wins on its own — it wins by **exposing structure** that downstream passes (InstCombine, SLP, LoopVectorize, GVN) can exploit.