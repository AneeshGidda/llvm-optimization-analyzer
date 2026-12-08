### LLVM Optimization Analyzer

This is a command-line tool that explains why the compiler didn't speed up a loop and suggests a fix it has already tested against LLVM itself. It works on C and C++ loops and on CUDA and HIP GPU kernels.

<table>
<tr>
<td>

<img src="docs/demo.gif" width="100%" alt="Demo in four panels. First, a loop that sums an array of floats. Second, clang's one-line remark that vectorization is not beneficial. Third, the analyzer's report, which names the variable responsible, says it tested a fix, and gives the fix. Fourth, after the fix is applied, the analyzer reports the loop as vectorized.">

</td>
</tr>
</table>

The compiler explains the slow loop in one line. The analyzer names the variable responsible, gives a one-line fix, and has already confirmed that the fix works.

[Still version](docs/demo.png) of the demo.

#### What it finds

| Problem | What the tool tells you |
|---|---|
| A float sum the compiler won't vectorize | The variable, and the one-line fix (tested) |
| Pointers that might overlap | Which ones, and whether `restrict` fixes it (tested) |
| A loop that is fast only behind a run-time check | The check guarding the fast path |
| A matrix walked column by column | The loop swap that fixes it, and whether the swap is safe |
| Function calls inside the loop | Which call is blocking, and why |
| A value that depends on the previous iteration | What kind of dependence it is, and what to do about it |
| Code that is already vectorized | Recognized and left alone |

---

#### How it works

Compilers make number-crunching loops fast by vectorizing them, which means handling 4, 8 or 16 values per instruction instead of one. When that doesn't happen, the compiler rarely says anything you can act on. The tool fills in the rest.

**1. Read the optimized program**

The code is compiled with clang as usual. The tool then reads the optimized program, along with clang's own record of which loops it vectorized and which it gave up on.

**2. Match loops back to the source**

When a compiler optimizes a loop, it often splits it into several copies, such as a fast version and a leftover version for the last few elements. The tool groups these back together, so you get one report per loop you wrote, not one per copy.

**3. Pinpoint the cause**

The compiler's remark usually names a general kind of problem, not the thing in your code that caused it. The tool runs LLVM's own analyses on the loop, the same ones the compiler uses to make its decision, and traces that decision back to a specific variable, pointer or function call, with file and line.

In the demo, the cause is the float `s`. Adding floats in a different order can change the result slightly, so the compiler isn't allowed to reorder the additions, and vectorizing the loop would reorder them.

**4. Check the fix**

Before suggesting a fix, the tool makes a copy of the program, applies the fix to the copy, and reruns LLVM's vectorizer on it. If the loop now vectorizes, the fix is reported as checked. If it doesn't, the report says so instead of giving advice that wouldn't help.

---

#### GPU kernels

On a GPU, thousands of threads run the same function in groups of 32. What makes it slow is how the threads in a group interact, so the tool checks different things.

| Check | Why it matters |
|---|---|
| Do neighbouring threads read neighbouring memory? | If not, much of each memory transfer is wasted |
| Do threads collide in shared memory? | Colliding accesses are served one at a time |
| Do threads in a group take different branches? | The group has to run both sides, one after the other |
| Does every thread reach `__syncthreads()`? | If some skip it, the program can hang |

---

#### Run it

Needs LLVM 15, CMake and a C++17 compiler.

**1. Get the code**

```bash
git clone https://github.com/AneeshGidda/llvm-optimization-analyzer.git
cd llvm-optimization-analyzer
```

**2. Build it**

```bash
# on macOS    brew install llvm@15
# on Ubuntu   sudo apt-get install llvm-15-dev clang-15
cmake -S . -B build -DLLVM_DIR=$(llvm-config --cmakedir)
cmake --build build
```

**3. Analyze a loop**

```bash
./scripts/generate_ir.sh kernel.c kernel.ll
./build/analyzer --remarks kernel.opt.yaml kernel.ll
```

The first command compiles `kernel.c` and saves what the tool needs. The second prints the report. Add `--json` for machine-readable output, or `-f NAME` to look at one function.

GPU kernels work the same way.

```bash
./scripts/generate_ir.sh kernel.cu kernel.ll -x cuda --cuda-device-only --cuda-gpu-arch=sm_80
./build/analyzer kernel.ll
```

**4. Run the tests**

```bash
ctest --test-dir build
```
