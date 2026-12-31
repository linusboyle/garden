---
title: "Lachesis: Proving GPU kernels in Lean (Part 1)"
date: "2026-12-31"
source: "https://p-b-p-b.github.io/blog/2026/lachesis-part-1/"
author:
  - "[[Bo Peng]]"
description: "A succinct formalization of PTX semantics with extensive hardware tests"
tags:
  - "clipped"
aliases:
---
![Lachesis](https://p-b-p-b.github.io/assets/img/lachesis/lachesis-cover.png)

## TL;DR

- We present [Lachesis](https://github.com/builtin-pb/lachesis), a formal model of PTX, the language of GPU kernels, and ==prove kernels race-free, fault-free, deadlock-free, and correct within an explicit error bound.==
- PTX is defined only in a prose manual, which is silent or ambiguous about many of the orderings kernels rely on. We settle each ambiguity leveraging hardware knowledge, then pair it with well over a thousand hardware tests that directly translate into Lean tests.
- Along the way, ==we reported 26 bugs in kernels and libraries== such as FBGEMM and CUTLASS, and filed 13 reports with NVIDIA.

## Every language model runs on PTX

Every language model runs on GPU kernels: programs that thousands of threads run at once and, on NVIDIA’s newest GPUs, alongside hardware units that copy and multiply data on their own. These threads and units coordinate through memory, and ==when a kernel leaves out a single fence or barrier, the instructions that order their accesses, nothing raises an error; the kernel just returns wrong numbers in some fraction of its runs==. For example, `bf16_fast_gemv`, a matrix-vector kernel in PyTorch’s FBGEMM library, let one group of threads overwrite a partial sum that another group was still reading, and at the shapes it is tuned for, about one call in 70 returned a wrong result. We [reported it](https://github.com/pytorch/FBGEMM/issues/6420), and it has been fixed.

A bug like this passes tests and ships, because tests see only the timings they happen to hit. A proof, by contrast, covers every run, but it needs a formal model: a precise account of every run a program can have. ==On NVIDIA GPUs, the language to model is [PTX](https://docs.nvidia.com/cuda/parallel-thread-execution/), which kernels written in [CUDA](https://docs.nvidia.com/cuda/cuda-programming-guide/), [Triton](https://triton-lang.org/) or [CUTLASS](https://github.com/NVIDIA/cutlass) all compile to. But NVIDIA defines PTX only in a prose manual, and its formal models of that manual ([2019](https://research.nvidia.com/publication/2019-04_formal-analysis-nvidia-ptx-memory-consistency-model), [2022](https://research.nvidia.com/publication/2022-06_mixed-proxy-extensions-nvidia-ptx-memory-consistency-model)) came before the hardware units that today’s kernels are built around==. So we built one.

![From source code to the GPU. Our model describes PTX, the last level NVIDIA documents; ptxas, which compiles it, is closed source, and SASS, what it compiles to, is undocumented.](https://p-b-p-b.github.io/assets/img/lachesis/lachesis-stack.png)

From source code to the GPU. Our model describes PTX, the last level NVIDIA documents; ==ptxas, which compiles it, is closed source, and SASS, what it compiles to, is undocumented.==

## From a prose manual to a formal model

[Lachesis](https://github.com/builtin-pb/lachesis) is our formal model of PTX, written in [Lean](https://lean-lang.org/), a language in which a computer checks every step of a proof. Against it, we can prove that a kernel, at every launch size and input it is written for, never faults or races, never hangs, and always computes the right result, within an error bound for floating point.

But building the model meant reading PTX’s manual, which says precisely what each instruction computes but is often ambiguous or silent about order, about when one thread’s write becomes visible to another. That order is exactly what kernels depend on, and the gaps are widest around the newest hardware. Each gap forces a choice, and every wrong choice is costly. Read a gap as promising more order than the hardware gives, and a proof can certify a kernel that the hardware breaks. Read it as promising less, and correct kernels can no longer be proved. Or patch the gaps one kernel at a time, and a patch that fits one kernel can quietly be wrong for the next.

Instead, we decided each gap by asking what the hardware does. This works because ==each ordering rule that the manual does state turned out to have a simple reason in the hardware, such as an old copy of data left in a cache, and the reason told us how to read the places where the manual is silent==. Then we tested every reading on the machine with *litmus tests*: small programs of a few threads, run millions of times on a GPU while we count how often each outcome appears. ==We ran well over a thousand of them on A100, H200 and B300 GPUs, and each one is also a test on which Lean judges the model.==

![From a run to a verdict. The GPU runs a litmus test many times and records which outcomes appear; the same PTX goes to the model, whose search finds its runs and Lean checks each one; the two answers must agree.](https://p-b-p-b.github.io/assets/img/lachesis/lachesis-verdict.png)

From a run to a verdict. The GPU runs a litmus test many times and records which outcomes appear; the same PTX goes to the model, whose search finds its runs and Lean checks each one; the two answers must agree.

Measured on these tests, the model is sound: with one exception, a compiler fusing a multiply and an add, which the model flags, it never rules out an outcome our GPUs showed. It is also precise enough for every kernel we proved, ruling out every outcome those kernels rely on never happening. ==And it is succinct: the model itself takes about 1,900 lines of Lean, not counting comments or proofs==. That is a fifth of the 9,900 lines the same count gives for [TxVerify](https://github.com/mlc-ai/tx-verify), which covers much the same hardware. [TensorLean](https://arxiv.org/abs/2612.05654)’s semantics takes 3,800 lines, and by its paper’s own count its proofs also trust a 71,000-line engine that summarizes each kernel for them. Our proofs trust nothing beyond the model, the parser that reads PTX into it, and Lean’s compiler.

![Lines of Lean in the model itself, in three formalizations of PTX: Lachesis about 1,900, TxVerify about 9,900, TensorLean about 3,800, and beside TensorLean's, hatched on a broken axis, the 71,000-line engine its proofs also trust, by its paper's count. Comments and proofs not counted in the models.](https://p-b-p-b.github.io/assets/img/lachesis/lachesis-sizes.png)

Lines of Lean in the model itself, in three formalizations of PTX: Lachesis about 1,900, TxVerify about 9,900, TensorLean about 3,800, and beside TensorLean's, hatched on a broken axis, the 71,000-line engine its proofs also trust, by its paper's count. Comments and proofs not counted in the models.

==The model paid off even before the proofs: while building and testing it, we reported 26 bugs in kernels and libraries==, among them FBGEMM, CUTLASS, FlashAttention, FlashInfer, SGLang and Triton, and filed 13 reports with NVIDIA. The rest of this post is what the hardware taught us, for anyone who writes kernels: what PTX’s ordering rules mean on the machine.

## A crash course on the GPU memory hierarchy

A kernel runs as many threads, grouped at several levels. ==Thirty-two threads form a *warp*, which issues its instructions together==. ==Warps form a *block* of up to 1,024 threads, which PTX calls a CTA==. ==Each block runs on one *streaming multiprocessor*, or SM==, the GPU’s counterpart of a core, and a large GPU has more than a hundred of them. On Hopper (H200) and Blackwell (B300) GPUs, a few blocks can also form a *cluster*, which runs on neighboring SMs.

Memory is grouped the same way. ==Each SM has a small, fast *shared memory*, which the threads of its block use to pass data to each other, and which the other blocks of its cluster can reach too. Every thread, by contrast, can reach *global memory*, the GPU’s large main memory, through two levels of cache: a small *L1* inside each SM, and a much larger *L2* that all the SMs share.==

![How a kernel's threads are grouped, and where its memory lives. Threads form warps, warps form a block on one SM, and blocks can form a cluster on neighboring SMs. Each SM has its own shared memory and L1 cache; all SMs share the L2 cache and global memory.](https://p-b-p-b.github.io/assets/img/lachesis/lachesis-hierarchy.png)

How a kernel's threads are grouped, and where its memory lives. Threads form warps, warps form a block on one SM, and blocks can form a cluster on neighboring SMs. Each SM has its own shared memory and L1 cache; all SMs share the L2 cache and global memory.

A load from global memory looks in its own SM’s L1 first, and goes out to the L2 only if the data is not there. A store, by contrast, goes out to the L2. The L2 is split into many slices, each holding its own share of the addresses, so two stores from one thread can travel different paths and arrive in a different order than they were made. ==And no SM updates another SM’s L1: once an SM holds a copy of some data, a write from another SM changes the L2 but leaves that copy as it was.==

So two SMs can disagree, for a while, about what memory holds. A CPU hides this by keeping every core’s cache up to date, but a GPU with more than a hundred SMs would pay for that on every write. It promises much less instead, and a kernel has to ask for order wherever it needs it.

## Release and acquire

To see where a kernel must ask for order, take the simplest way for one block to hand data to another, a flag: the writer stores the data and then raises the flag, and the reader waits for the flag and then reads the data.

```cpp
// data and flag start at 0; flag is volatile, so each check reads memory
// Block A, on one SM       // Block B, on another SM
data = 1;                   while (flag == 0) { }
flag = 1;                   int r = data;   // 1, surely?
```

This fails at both ends. At the writer’s end, A’s two stores travel to the L2 by different paths, so the flag can arrive first. At the reader’s end, if B has read the data before, say in an earlier round, its SM’s L1 still holds the old copy: B’s check of the flag goes to the L2 and sees the new flag, but its read of the data stops at the L1. The writer’s end fails only rarely, but the reader’s end is common: on a B300, a B that had read the data before read the old value in 96% of the runs in which it saw the new flag, even with the writer’s end fixed.

<video src="https://p-b-p-b.github.io/assets/video/lachesis/lachesis-flag.mp4" controls="controls" aria-label="A flag hand-off between two SMs, run three times. Without fences, the flag reaches the L2 before A&#39;s data, and B, seeing the flag, reads the old data from the L2. With a fence in A only, the flag waits for the data, but B&#39;s L1 still holds the old copy from the first run, and B reads that. With a fence on both sides, B empties its L1 after seeing the flag, and its read goes to the L2 and finds the new data."></video>

A flag hand-off between two SMs, run three times. Without fences, the flag reaches the L2 before A's data, and B, seeing the flag, reads the old data from the L2. With a fence in A only, the flag waits for the data, but B's L1 still holds the old copy from the first run, and B reads that. With a fence on both sides, B empties its L1 after seeing the flag, and its read goes to the L2 and finds the new data.

PTX’s fix has a half for each end. ==A **release**, on the writer’s side, keeps the flag behind everything the writer did before it: on the machine, the flag may not leave until every earlier write has reached the L2. An **acquire**, on the reader’s side, makes the reader forget: once it has seen the flag, it may not use any copy it fetched before, so on the machine it empties its SM’s L1==. PTX states this without mentioning caches, which change from one GPU generation to the next: ==when an acquire reads the value a release wrote, everything the writer did before the release comes before everything the reader does after the acquire.==

In code, ==the simplest way to get either half is a fence: as long as the flag is volatile or atomic, a store of it after a fence is a release, and a load of it before a fence is an acquire==. So the flag hand-off needs a fence on each side:

```cpp
data = 1;                   while (flag == 0) { }
__threadfence();            __threadfence();
flag = 1;                   int r = data;   // now 1
```

In our tests, with its own fence, B never read the old value. That second fence is the easy one to miss: the CUDA programming guide’s example, which many kernels follow, fences only the writer.

A flag, though, hands data from only one thread to another. When many threads hand data to many others, as when a whole block fills a tile in shared memory that all of it then reads, a flag for each pair would be clumsy, so kernels use a barrier, which counts the threads that arrive. For example, `__syncthreads()` makes every thread of a block wait until all of them have reached it. Hopper and Blackwell kernels, however, mostly use an ==*mbarrier*, a counter in shared memory that threads *arrive* on and other threads *wait* on until all the expected arrivals have come in. By default an arrive is a release and a wait is an acquire, so an mbarrier is a flag that many threads raise together.==

## Block, cluster and GPU scopes

What a release and an acquire do between SMs, waiting for the L2 and emptying the L1, is slow, and most hand-offs need neither, because most of them stay inside one block. The warps of a block all run on the same SM, so they share its L1 and its shared memory, and every access any of them makes goes to the same place. A reader in the block therefore has no old copy to drop, and, as we will see, its writer has nothing to wait for. So ==PTX lets each release and acquire say how far its order has to reach. This is its *scope*: `.cta` for the threads of one block, `.cluster` for the blocks of one cluster, and `.gpu` for every thread on the GPU.== `__threadfence()` has scope `.gpu`, while `__syncthreads()` and an mbarrier’s default arrive and wait have scope `.cta`.

You can see the difference in the machine code that ptxas emits. For example, an mbarrier arrive with `.release.cta`, the default, compiles to the bare arrive, with nothing in front of it. The same arrive with `.release.cluster` gets an instruction in front of it that waits for the thread’s earlier writes, and a wait that acquires at cluster scope gets an instruction after it that empties the L1.

![The three scopes, and what each costs. Within a block, a release or acquire needs no extra instruction; across the blocks of a cluster or the whole GPU, a release waits for the thread's earlier writes and an acquire empties the L1.](https://p-b-p-b.github.io/assets/img/lachesis/lachesis-scopes.png)

The three scopes, and what each costs. ==Within a block, a release or acquire needs no extra instruction; across the blocks of a cluster or the whole GPU, a release waits for the thread's earlier writes and an acquire empties the L1.==

Why is a bare arrive enough inside a block? An SM is split into four parts, each issuing the instructions of its own warps, but all four send their loads and stores to one unit that holds both the L1 and the shared memory, and requests wait their turn there. A request can wait a long time: shared memory is divided into banks, and when many threads of a warp touch the same bank, their accesses are served one after another. But the warp does not wait for any of this. It moves on to its next instruction, which may well be the arrive.

So when a thread arrives, its earlier accesses may only be *in line*, not *done*. For another thread of the same block, in line is enough, because whatever that thread does after seeing the arrive reaches the same unit later and waits behind them. In our tests on the B300, an access that another warp made after waiting on the arrive was never served before the accesses still in line when the first warp arrived. Still, that the unit serves a block’s accesses in order is only our inference from tests like this one.

<video src="https://p-b-p-b.github.io/assets/video/lachesis/lachesis-line.mp4" controls="controls" aria-label="Inside an SM. The warps&#39; loads and stores join one line at the memory unit. A warp issues a store, then arrives while the store still waits in line; another warp of the block sees the arrive, and its next access joins the line behind the store, so it is served after it. Then a thread of another block reaches this shared memory over the links between SMs and is served at once, ahead of the line."></video>

Inside an SM. The warps' loads and stores join one line at the memory unit. A warp issues a store, then arrives while the store still waits in line; another warp of the block sees the arrive, and its next access joins the line behind the store, so it is served after it. Then a thread of another block reaches this shared memory over the links between SMs and is served at once, ahead of the line.

A thread in another block, however, is not in that line. It usually runs on another SM, and its requests reach this block’s shared memory over the links between the SMs of a cluster, served, as far as we can tell, without regard to what is still waiting in line. In our tests, when a thread wrote words into its own block’s shared memory and then arrived, with the default `.release.cta`, on an mbarrier in another block of its cluster, a thread there that waited on the mbarrier and then read those words, over the links, ==got old words in up to 44% of reads on the B300, even after a cluster-scope acquire. With a cluster-scope release as well, it read none.==

So ==a scope is part of a program’s meaning, not a hint about speed. PTX’s text agrees: it lets a release and an acquire synchronize only when each one’s scope includes the other’s thread==, so a `.cta` release seen from another block orders nothing, and the old values above are exactly what PTX allows. However, even a `.cta` release still means something, because the compiler respects it: ptxas can move a thread’s stores below an arrive that is not a release, as PTX allows, and a release at any scope forbids that move.

Back on the machine, the savings of the narrow scope matter most in the *ring*, which CUTLASS calls a multistage pipeline and which most fast kernels use to hand data back and forth on every slot of every round. A ring is a few slots of shared memory used in turn, so that a producer can fill one slot while other threads still read another. ==Each slot has two mbarriers: one says the slot is full, the other that it is empty again.==

<video src="https://p-b-p-b.github.io/assets/video/lachesis/lachesis-ring.mp4" controls="controls" aria-label="A ring of two slots over a few rounds. The producer fills a slot and arrives on its &#34;full&#34; mbarrier; the readers wait on it, read the slot and arrive on its &#34;empty&#34; mbarrier; the producer waits on that and refills the slot while the readers read the other one. Each refill joins the SM&#39;s line behind the readers&#39; load of that slot."></video>

A ring of two slots over a few rounds. The producer fills a slot and arrives on its "full" mbarrier; the readers wait on it, read the slot and arrive on its "empty" mbarrier; the producer waits on that and refills the slot while the readers read the other one. Each refill joins the SM's line behind the readers' load of that slot.

The readers arrive on the empty mbarrier with the default `.release.cta`, and that is enough, because the producer is in the same block: its refill of the slot joins the line behind the readers’ loads.

## Why the TMA needs a proxy fence

So far, every access came from a thread. But on Hopper and Blackwell, much of a kernel’s data never passes through a thread at all. It moves through the ==TMA (Tensor Memory Accelerator): each SM has one, a unit that copies a tile of a matrix from global memory into shared memory, or back out, while the threads do other work.== The TMA writes shared memory directly: as far as our tests show, it does not join the line we just described, any more than a thread of another block does.

![The same SM with its TMA. The threads' loads and stores wait their turn in one line; the TMA writes shared memory directly, without joining that line.](https://p-b-p-b.github.io/assets/img/lachesis/lachesis-tma.png)

The same SM with its TMA. The threads' loads and stores wait their turn in one line; the TMA writes shared memory directly, without joining that line.

Take the ring from the last section and let the TMA fill the slots instead of the producer thread, as most modern matrix multiplies do. The producer now asks the TMA to refill a slot once the readers have arrived on its empty mbarrier. Nothing else changes, and every rule so far is met. Yet in our tests, with the SM’s shared memory kept busy, about one word in ten that the readers loaded came from the next tile.

The last section tells us why. The readers’ arrive said only that their loads were in line, which protects them from later accesses by threads of the same block; but the TMA does not join the line, so nothing makes it wait. Nor does the arrive itself wait behind the loads, so the producer can start the refill before they are served.

PTX’s remedy rests on proxies. ==A *proxy* is a way of reaching memory: the threads’ loads and stores go through the *generic proxy*, the line we have been describing, and the TMA goes through the *async proxy*.== PTX orders accesses made through different proxies only by a *proxy fence*; a release, at any scope, orders the generic proxy alone. On the machine, the proxy fence, `fence.proxy.async`, appears to hold the thread until its accesses in line are done. An arrive after it then means “done”, not just “in line”, so even a unit outside the line can safely come after it. With the fence before the readers’ arrive, no word in any of our tests came from the next tile.

<video src="https://p-b-p-b.github.io/assets/video/lachesis/lachesis-tma-refill.mp4" controls="controls" aria-label="One slot of the ring, refilled by the TMA. Without a fence: the readers arrive while their loads still wait in line, the producer has the TMA refill the slot, and the TMA&#39;s writes land before some loads are served, which then read the next tile. Replayed with a proxy fence before the arrive: the arrive waits until the loads are done, and the refill comes after."></video>

One slot of the ring, refilled by the TMA. Without a fence: the readers arrive while their loads still wait in line, the producer has the TMA refill the slot, and the TMA's writes land before some loads are served, which then read the next tile. Replayed with a proxy fence before the arrive: the arrive waits until the loads are done, and the refill comes after.

The same reasoning, that the TMA stands outside the line, tells which other hand-offs need the fence. When threads write a tile and the TMA then copies it out to global memory, the TMA reads the tile straight from shared memory, so the threads’ stores may still be in line when it reads: without a fence, nearly all the words it copied out were old, and with one, none were. But when the TMA copies a tile in and the threads read it after waiting for the copy to finish, no fence is needed: the TMA signals that it has finished only once its writes are in shared memory, and PTX counts the signal as a proxy fence.

![Which hand-offs between threads and the TMA need a proxy fence. Threads write a tile, then the TMA reads it: fence before handing it over. The TMA writes a tile, then threads read it: waiting for the TMA's signal is enough. Threads read a slot, then the TMA overwrites it: fence before arriving.](https://p-b-p-b.github.io/assets/img/lachesis/lachesis-proxy-cases.png)

Which hand-offs between threads and the TMA need a proxy fence. Threads write a tile, then the TMA reads it: fence before handing it over. The TMA writes a tile, then threads read it: waiting for the TMA's signal is enough. Threads read a slot, then the TMA overwrites it: fence before arriving.

The tensor cores, the units that multiply matrices, also reach shared memory through the async proxy, so threads that wrote a tile must pass a proxy fence before a multiply reads it.

## Case study: TMA copies across a cluster

Scopes and proxies meet in a hand-off that Hopper and Blackwell matrix multiplies use whenever the blocks of a cluster share a tile. In it, a thread in block A has the TMA copy a tile from global memory into the shared memory of block B, in the same cluster, and the copy signals that it has finished on an mbarrier in B’s shared memory. B waits on that mbarrier with the default wait, an acquire at `.cta` scope, and then reads the tile.

![A thread in block A asks the TMA to copy a tile into block B's shared memory. The tile and the TMA's signal both land on B's SM, where B waits on its mbarrier and then reads the tile.](https://p-b-p-b.github.io/assets/img/lachesis/lachesis-cluster-copy.png)

A thread in block A asks the TMA to copy a tile into block B's shared memory. The tile and the TMA's signal both land on B's SM, where B waits on its mbarrier and then reads the tile.

**Does B see the tile?** PTX says that the copy’s signal is a release at cluster scope, and B’s wait is an acquire at `.cta` scope. By the scope rule, the two synchronize only if each one’s scope includes the other’s thread, so B’s `.cta` acquire must include the thread that performed the release. But which thread is that? A thread in A asked for the copy, yet the TMA performed it, and the TMA is no thread at all. PTX does not say: this is one of the gaps in the manual. If the answer is “the thread in A”, B’s `.cta` wait does not reach it, and every kernel that waits for a peer’s copy with the default wait has a race.

We read it the other way: t==he TMA’s writes into shared memory, and its signal, are performed in the block whose shared memory they land in, and so within B’s `.cta` scope==, because that is where the hardware puts them. The tile and the signal both land in B’s shared memory, on B’s SM, and B’s wait and loads use that same memory, so there is nothing elsewhere for B to wait for or to drop, and an acquire at `.cta` scope is all it needs. The B300 agrees: in our tests, B never read an old word after its `.cta` wait.

**Does B see what A wrote before the copy?** Suppose the thread in A first wrote some data to global memory that B will also read, and then asked for the copy. B has waited for the copy, so it is tempting to think that the copy carried A’s earlier writes along. It did not: on the B300, B missed A’s earlier write in about 48% of reads, even with a cluster-scope wait and a cluster-scope fence after it. PTX says the same: ==the copy’s signal comes after the copy’s own writes, not after what its thread did before asking for it.==

Since a copy is involved, the tempting fix is a proxy fence in B after its wait. It does not help: B still missed A’s writes in up to 12% of reads. The problem is not the proxy but where the order starts: A’s earlier write is still on its way from A’s SM to the L2, and only A can wait for it, so no fence in B, at any scope, can cover it. In A, by contrast, a cluster-scope fence just before the copy, with B’s cluster-scope wait unchanged, gave no misses: PTX counts a release fence followed by an operation like the copy as a release, so the fence’s order reaches B through the copy’s signal. So waiting on a copy, by itself, tells B about the copy and nothing else. Whatever else A wants B to see, A must release before the copy, at a scope that reaches B, and B must acquire at that scope too.

<video src="https://p-b-p-b.github.io/assets/video/lachesis/lachesis-copy-signal.mp4" controls="controls" aria-label="What the copy&#39;s signal carries. A writes some data to global memory, which waits in its SM&#39;s line on its way to the L2, then has the TMA copy a tile into B. The tile and the signal land in B; B waits, reads the tile, and reads A&#39;s data from the L2 before A&#39;s write has arrived. Replayed with a cluster-scope release fence in A before the copy: the copy starts only once A&#39;s write has reached the L2."></video>

What the copy's signal carries. A writes some data to global memory, which waits in its SM's line on its way to the L2, then has the TMA copy a tile into B. The tile and the signal land in B; B waits, reads the tile, and reads A's data from the L2 before A's write has arrived. Replayed with a cluster-scope release fence in A before the copy: the copy starts only once A's write has reached the L2.

## Testing the model on real GPUs

==The answers in this post, from the stale data to the copy into another block, all came from litmus tests, and so did every reading of the manual in our model.== Testing a GPU for these outcomes, however, takes tricks of its own, ==because an outcome the hardware allows can stay hidden for millions of runs: it shows only when the hardware is in the right state at the right moment. So a test first sets up that state==. For example, to catch the stale read, B reads the data before the hand-off, so that its L1 holds an old copy; to catch the TMA overtaking the readers’ loads, the test keeps the SM’s shared memory busy, so that loads wait in line. The test then runs millions of times, with delays that vary the timing between its threads.

Even then, a test that never shows an outcome proves little by itself, since the timing may never have lined up. So wherever we could, a test came with a *control*: a variant with one order removed, such as the TMA ring without its proxy fence, which must show the outcome. Only when the control showed it did we trust the test’s zero. And even a trusted zero might mean only that the fence’s delay, not its order, kept the outcome away, so where we could, we also ran a plain delay as long as the fence, to see whether the delay alone would do.

![A test and its control, on the TMA ring. The control drops the proxy fence and shows the bad outcome, about one word in ten from the next tile; the test keeps the fence and shows none. Only because the control shows the outcome does the test's zero count.](https://p-b-p-b.github.io/assets/img/lachesis/lachesis-control.png)

A test and its control, on the TMA ring. The control drops the proxy fence and shows the bad outcome, about one word in ten from the next tile; the test keeps the fence and shows none. Only because the control shows the outcome does the test's zero count.

To compare the model with what the machine did, each test becomes a file that the model judges in Lean: the PTX the machine ran, without the delays and repetitions that made the outcome show, together with the outcome in question and what the machine showed. To judge it, a search finds the model’s runs of the program, and Lean checks every run it reports against the model’s definitions, so every outcome the model admits is confirmed by Lean; only a verdict that no run shows the test’s outcome rests on the search alone.

But the model was built from these tests, so agreeing with them proves less; to check that we were not fitting the model to them, we ran two blind rounds. Across both rounds, we generated over a thousand new programs from the synchronization instructions of real kernels, along with variants that each weaken one order, froze the model’s verdicts, and only then ran the programs on the B300. In those runs, none of the outcomes the model ruled out appeared. We therefore have good confidence that the model’s rules hold beyond the tests we built them from.

## Limitations

Lachesis has a few limits. ==It misses one kind of broken program: two threads of one warp reach an aligned barrier such as `bar.sync` on different passes of a loop. PTX calls this undefined, but the model lets them meet there, as today’s compiler and GPUs do. We leave it open for now.==

*Update, December 17:* when this post was published, the model also missed a second kind. A load reads a value that its own thread writes only later (*load buffering*, which PTX allows and our GPUs do), and that value leads the thread into a fault, such as a misaligned store; a test of this faulted in all 50 of its runs on a B300. The model now catches it: a thread that goes past an undefined step keeps issuing what follows it, and every proof still holds.

The model also refuses some instructions, among them Hopper’s `wgmma`, function calls, and sparse and block-scaled `tcgen05` MMAs; a program that uses one is not judged at all. Finally, it departs from the manual’s text on purpose in 65 places, each marked in the code with its reason. About half are stricter than the manual, which can only cost us a proof, never certify a broken kernel.

## Conclusion

In short, to prove GPU kernels we first needed what PTX’s manual leaves out: a precise account of the orders kernels depend on. We filled each gap by asking what the hardware does, and checked our answers with litmus tests on A100, H200 and B300 GPUs. The result is Lachesis, a succinct model of PTX, tested against what the machines actually do.

Beyond filling the gaps, the hardware also explains the rules PTX does state: each has a piece of hardware behind it, and knowing that piece tells you how to read the rule.

| Rule | What it does on the machine | When you need it |
| --- | --- | --- |
| Release or acquire at `.cta` scope | nothing extra, since, as far as our tests show, the block’s accesses wait in one line; the release still stops the compiler from moving earlier stores past it | hand-offs within a block |
| Release at `.cluster` or `.gpu` scope | waits until the writer’s earlier writes are done | handing data to another block |
| Acquire at `.cluster` or `.gpu` scope | drops the reader’s old copies from its L1 | after seeing a flag from another block |
| Proxy fence | holds the thread until its accesses in line are done | before the TMA or the tensor cores touch what threads read or wrote |
| A TMA copy’s signal | tells the waiter only about the copy | release whatever else the receiver must see before issuing the copy |

None of this hardware appears in a proof, however. A proof uses only PTX’s rules and our readings of their gaps, not the caches behind them, so it holds whatever a future GPU does with its caches, as long as the GPU keeps those rules; rerunning the litmus tests on a new GPU would show if it does not.

A common assumption is that a proof in Lean settles whether a kernel is correct. It settles only half of the question: Lean checks that the proof follows from the model, but whether the model tells the truth about the hardware is a separate matter, and a model that promises more order than the hardware gives lets Lean certify a kernel that the hardware breaks. Every proof is only as good as the model it is checked against. That is why we kept Lachesis small, about 1,900 lines of Lean with each rule stated once and traced to the manual’s text, and tested it with well over a thousand litmus tests on three generations of GPUs, so that it is a basis proofs can stand on.

That basis is what lets us prove real kernels. In Part 2, coming soon, we use it to prove FlashAttention-4, the newest of the attention kernels that nearly every large-model codebase uses or borrows from, correct on every run the model allows. Stay tuned, and we are excited to see what the community builds with [Lachesis](https://github.com/builtin-pb/lachesis).

## Acknowledgments

We thank Ruyi Ji, Bohan Hou, Wentao Guo, Lijie Yang, Qiuyang Mang, Jimmy Liu, Daniel Lustig and Tri Dao for helpful discussions and feedback.