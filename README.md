![MicroJit](https://raw.githubusercontent.com/sebastienros/microjit/main/assets/banner.png)

# MicroJit

[![NuGet](https://img.shields.io/nuget/v/MicroJit.svg)](https://www.nuget.org/packages/MicroJit)
[![Feedz preview version](https://img.shields.io/endpoint?url=https%3A%2F%2Ff.feedz.io%2Fsebastienros%2Fmicrojit%2Fshield%2FMicroJit%2Flatest)](https://feedz.io/org/sebastienros/repository/microjit/packages/MicroJit)
[![MIT License](https://img.shields.io/github/license/sebastienros/microjit)](https://github.com/sebastienros/microjit/blob/main/LICENSE)
[![Build](https://github.com/sebastienros/microjit/actions/workflows/build.yml/badge.svg)](https://github.com/sebastienros/microjit/actions/workflows/build.yml)
[![Docs](https://img.shields.io/badge/docs-GitHub%20Pages-059669)](https://sebastienros.github.io/microjit/)

**A pure C#, memory-safe embeddable compiler backend for .NET, NativeAOT, and WebAssembly.**
Compiles a verified, target-independent IR into sandboxed **x86-64**, **ARM64**, and **WebAssembly 2.0** code at runtime — with zero external dependencies and a bit-identical IR interpreter fallback.

Think of MicroJit as a pure-C# counterpart to **Cranelift** (*Wasmtime*), **SLJIT** (*PCRE2*), and single-pass baseline compilers like **Winch** and **V8 Sparkplug** — built specifically for .NET expression evaluators, regex engines, template engines, query engines, and scripting runtimes, even when `RuntimeFeature.IsDynamicCodeCompiled == false` and `Reflection.Emit` / `Expression.Compile()` are unavailable.

**[Documentation](https://sebastienros.github.io/microjit/)** · **[Getting Started](https://sebastienros.github.io/microjit/guide/getting-started/)** · **[Tutorials](https://sebastienros.github.io/microjit/tutorials/expression-evaluator/)** · **[Benchmarks](https://sebastienros.github.io/microjit/benchmarks/)** · **[API Reference](https://sebastienros.github.io/microjit/api/)**

---

## Install

```bash
dotnet add package MicroJit
```

Preview builds from `main` are published to [Feedz.io](https://feedz.io/org/sebastienros/repository/microjit/packages/MicroJit):

```bash
dotnet add package MicroJit --prerelease --source https://f.feedz.io/sebastienros/microjit/nuget/index.json
```

## Quick Start

### High-Level Expression Trees (`MicroJit.Expressions`)

A familiar, reflection-free AST inspired by `System.Linq.Expressions` — compiles straight to verified native x64/ARM64 machine code with zero `Reflection.Emit`:

```csharp
using MicroJit.Expressions;

var x = JitExpression.Parameter(JitType.Double, "x");
var y = JitExpression.Parameter(JitType.Double, "y");

var expr = JitExpression.Func<double, double, double>(
    JitExpression.Floor(JitExpression.Sqrt(x * x + y * y)),
    x, y);

// Disposable handle with explicit lifetime + ExecutionSession for hot loops:
using var compiled = expr.Compile();
double a = compiled.Delegate(3.0, 4.0); // 5.0

// Or compile straight into a standard .NET Func<...> delegate:
Func<double, double, double> hypotFloor = expr.CompileDelegate();
double b = hypotFloor(5.0, 12.0); // 13.0
```

See the [Expression Trees API guide](https://sebastienros.github.io/microjit/guide/expressions/) for `Block`, `Condition`, `AndAlso`/`OrElse`, `For`/`While`/`Loop`, `Switch`, `UsingWindow`, SIMD scans, zero-reflection `.NET` struct/class/string/array accessors (`JitField.Struct`/`Class`/`ClassStruct`, `ForEachStruct`, `ForEachArray`, physical promotion), guarded devirtualization & Tier-1 inline caches (`GuardType`/`TypeDispatch`), GC write-barrier reference stores, `JitExpressionVisitor`, and multi-function `JitProgramBuilder`.

### Low-Level IR Builder (`MicroJit.Ir`)

For frontends that want zero-AST-allocation streaming emission straight into MicroJit IR:

```csharp
using MicroJit.Ir;
using MicroJit.Runtime;

// Build a strongly-typed IR module at runtime — no unsafe code required.
var mb = new IrModuleBuilder();
var fn = mb.DefineFunction("hypot_floor", IrType.F64, IrType.F64, IrType.F64);

var x = fn.ArgF64(0);
var y = fn.ArgF64(1);
fn.Return(fn.Floor(fn.Sqrt(fn.Add(fn.Mul(x, x), fn.Mul(y, y)))));

// Verify and emit native x64/ARM64 machine code (works identically in NativeAOT).
using var module = JitCompiler.Compile(mb.Build());
using var session = module.CreateSession("hypot_floor");

double result = session.InvokeF64(3.0, 4.0); // 5.0
```

## Why MicroJit?

| Feature | What you get |
|---|---|
| **NativeAOT-first** | `IsAotCompatible=true`, zero reflection, zero IL emit, zero trim/AOT warnings. Runs identically in NativeAOT and CoreCLR. |
| **Memory-safe public API** | Consumers compile with `AllowUnsafeBlocks=false`. `ref struct ExecutionSession` binds `scoped Span<T>` buffers and unmanaged structs to the call lifetime; `CompiledModule` ref-counts executable memory so concurrent `Dispose()` is always safe. |
| **Zero-reflection .NET interop** | Direct native reads/writes on `unmanaged` structs (`Span<T>`, `ForEachStruct`, RyuJIT-style physical promotion), managed classes, `string`, `T[]`, and embedded struct-in-class fields (`JitField.Class`/`ClassStruct`), `MethodTable*` guarded devirtualization & Tier-1 inline caches, and native GC write barriers + CLR array covariance checks — 100% NativeAOT-safe. |
| **Verified & sandboxed** | `IrVerifier` statically checks SSA types, labels, `CheckNotNull` dominance, and CFG dominance before codegen. Runtime execution enforces W^X code arenas, bounds checks, null/type-mismatch/division/overflow traps, fuel budgets, recursion limits, cooperative `IrType.ObjPtr` GC write barriers, and generational `HandleTable` object handles for managed callbacks. |
| **Hoisted buffer & object windows** | `CheckBufWindow` and `ObjSliceWindow` validate a buffer, `string`, or `T[]` slice once at runtime; `IrVerifier` proves constant offsets and dominance at compile time so `WindowLoad*` / `WindowStore*` emit single-instruction accesses with zero per-element bounds checks. |
| **Fast single-pass & optimizing codegen** | Winch/Sparkplug-style and LSRA backends for **x86-64** (SysV & Windows x64, register pinning, `[SuppressGCTransition]` Direct-ABI fast-path, AVX2 `VPSHUFB` / SSE2 scan stubs), **ARM64** (AAPCS64), and **WebAssembly 2.0** (`browser-wasm` / Blazor WASM + standalone `.wasm`), plus an exact **IR interpreter** fallback. |
| **Optimization levels & tiering** | Six named presets (**`O0`**, **`O1`** default, **`O2`**, **`O3`**, **`Os`**, **`Oz`**) with composable overrides — spanning ultra-fast streaming codegen, IR optimizations (inlining, local→SSA, GVN/CSE + null/exact-type folding, LICM, if-conversion, 4× loop unrolling), global linear-scan regalloc, compact code size, and opt-in RyuJIT-style per-function [tiered compilation & PGO inline caches](https://sebastienros.github.io/microjit/guide/optimization-levels/). |

### Structured Control Flow (`If`, `IfElse`, `While`)

No manual label management is needed for common conditionals and loops — `fn.While` also injects automatic fuel-budget checks so untrusted loops trap cleanly instead of hanging:

```csharp
var mb = new IrModuleBuilder();
var fn = mb.DefineFunction("sum_even_up_to", IrType.I32, IrType.I32);
var limit = fn.ArgI32(0);

var sum = fn.DeclareLocalI32();
var i = fn.DeclareLocalI32();
fn.StoreLocal(sum, fn.ConstI32(0));
fn.StoreLocal(i, fn.ConstI32(1));

fn.While(
    () => fn.LeS(fn.LoadLocal(i), limit),
    () =>
    {
        var cur = fn.LoadLocal(i);
        fn.If(fn.Eq(fn.And(cur, fn.ConstI32(1)), fn.ConstI32(0)), () =>
            fn.StoreLocal(sum, fn.Add(fn.LoadLocal(sum), cur)));
        fn.StoreLocal(i, fn.Add(cur, fn.ConstI32(1)));
    },
    fuelPerIteration: 1);

fn.Return(fn.LoadLocal(sum));
```

See the [Control Flow guide](https://sebastienros.github.io/microjit/guide/control-flow/) for `IfElse`, nested loops, `break`/`continue`, `Switch` jump tables, and local recursion.

### Hoisted Bounds-Checked Buffer Windows

```csharp
// Validate a 20-byte slice (10 UTF-16 chars) once, then read with zero per-char bounds checks.
var win = fn.CheckBufWindow(bufText, fn.Shl(candPos, fn.ConstI32(1)), 20);
var y0 = fn.WindowLoadU16(win, 0);
var dash = fn.WindowLoadU16(win, 8);
```

## How It Fits Into Your Library

MicroJit follows the standard compiler split between your **frontend** and MicroJit's **backend**:

```text
Your AST / Bytecode ──(lowering: your library)──► MicroJit IR ──(verify + codegen: MicroJit)──► x64 / ARM64 / Wasm
```

Your library **lowers** its domain AST or bytecode into `IrModuleBuilder` / `IrFunctionBuilder` (or `MicroJit.Expressions`). MicroJit handles static verification, optimization, register allocation, inline safety checks, W^X executable arenas, and native machine-code emission.

See the [Writing a Frontend](https://sebastienros.github.io/microjit/guide/writing-a-frontend/) guide and runnable tutorials for common lowering patterns:

- **Expressions & short-circuiting** ([NCalc tutorial](https://sebastienros.github.io/microjit/tutorials/expression-evaluator/)) — `IfElse`, typed locals, and managed `HostHelperRegistry` calls.
- **Regexes & SIMD prefilters** ([Regine tutorial](https://sebastienros.github.io/microjit/tutorials/regex-engine/)) — AVX2/SSE2 `FindChar*` / `FindCharBitmap*` / `SkipCharBitmap*` and hoisted `BufWindow` checks.
- **Zero-allocation template output** ([Fluid tutorial](https://sebastienros.github.io/microjit/tutorials/template-engine/)) — writing directly into a caller-owned `Span<char>` from both scalar models and live .NET domain objects (`ObjPtr` + polymorphic GDV inline caches).
- **Sandboxed script loops** ([Jint tutorial](https://sebastienros.github.io/microjit/tutorials/scripting-jit-tier/)) — `While(..., fuelPerIteration: 1)` trapping runaway loops with `TrapKind.FuelExhausted`.

## Performance at a Glance

Measured on Linux x64 (.NET 10) using the standalone NuGet-backed samples in [`samples/`](https://github.com/sebastienros/microjit/tree/main/samples) (`AllowUnsafeBlocks=false`):

| Sample | Workload | Baseline (AOT-safe) | MicroJit x64 | Speedup |
|---|---|---:|---:|---:|
| **[NCalc](https://github.com/sebastienros/microjit/tree/main/samples/MicroJit.Sample.NCalc)** | Polynomial expression | 2,408.7 ns *(interpreter)* | **14.1 ns** *(45 µs cold compile)* | **170×** |
| **[Regine](https://github.com/sebastienros/microjit/tree/main/samples/MicroJit.Sample.Regine)** | ISO date regex (52 KB text) | 214.2 µs *(AOT Tier-0)* | **38.3 µs** | **5.6×** |
| **[Fluid](https://github.com/sebastienros/microjit/tree/main/samples/MicroJit.Sample.Fluid)** | Liquid `OrderCard(Obj)` / `Catalog12(Poly4)` | 4.22 µs / 28.45 µs *(Fluid 3.0)* | **0.08 µs / 0.95 µs** *(`ObjPtr` + GDV)* | **55.2× / 30.0×** |
| **[Jint](https://github.com/sebastienros/microjit/tree/main/samples/MicroJit.Sample.Jint)** | JS `fib(20)` / `mandelbrot` | 10.51 ms / 181.9 µs *(Jint)* | **325 µs / 6.41 µs** | **32× / 28×** |

Full benchmark tables — including CoreCLR JIT comparisons (`NCalc.ToLambda`, `Regine.ILCompiler`, `RegexOptions.Compiled`) and the Phases 1–4 `.NET Interop` BenchmarkDotNet suite (up to **269×** over delegate callbacks, within **0.88×–1.39×** of RyuJIT at 0 B allocated) — are on the [Benchmarks page](https://sebastienros.github.io/microjit/benchmarks/).

## Building & Running Locally

Requires the .NET 11 SDK (plus the .NET 10 runtime to run `net10.0` tests and samples).

```bash
# Run the test suite (788 runs: 394 tests across net10.0 & net11.0 — parity, opt levels, tiering, interop, GDV, GC barriers, verifier, cross-arch)
dotnet test -c Release --solution MicroJit.slnx

# Run the authoritative BenchmarkDotNet suite (--pr for curated PR gate, --full for all 6 presets)
dotnet run -c Release --project benchmarks/MicroJit.Benchmarks/MicroJit.Benchmarks.csproj -- --pr

# Run any standalone ecosystem sample
dotnet run -c Release --project samples/MicroJit.Sample.NCalc/MicroJit.Sample.NCalc.csproj
dotnet run -c Release --project samples/MicroJit.Sample.Regine/MicroJit.Sample.Regine.csproj
dotnet run -c Release --project samples/MicroJit.Sample.Fluid/MicroJit.Sample.Fluid.csproj
dotnet run -c Release --project samples/MicroJit.Sample.Jint/MicroJit.Sample.Jint.csproj

# Publish & run the NativeAOT end-to-end smoke test (16 checks)
dotnet publish -c Release -r linux-x64 samples/MicroJit.NativeAotSmoke/MicroJit.NativeAotSmoke.csproj
./samples/MicroJit.NativeAotSmoke/bin/Release/net10.0/linux-x64/publish/MicroJit.NativeAotSmoke
```

## Architecture

```text
src/MicroJit/
├── Expressions/ # Reflection-free AST, JitField struct/class/embedded accessors, GDV/TypeDispatch, physical promotion
├── Ir/          # Flat 32-byte IR, strongly-typed handles (incl. ObjPtr/ValWindow), builder, IrVerifier, IrOptimizer
├── Runtime/     # W^X arenas, ref-counted modules, ClrObjectLayout, TypeProfiling, TieringController, ExecutionSession/Handle, HandleTable
└── Backends/
    ├── IrInterpreter.cs  # Exact reference interpreter
    ├── X64/              # x86-64 encoder, AVX2/SSE2 scan & GC write-barrier/covariance stubs, baseline + LSRA + BatchSimd
    ├── Arm64/            # ARMv8-A AArch64 encoder, NEON/write-barrier stubs, baseline + LSRA + BatchSimd
    └── Wasm/             # WebAssembly 2.0 binary compiler (browser-wasm & standalone .wasm)
```

For deep dives into each subsystem, see the [Architecture](https://sebastienros.github.io/microjit/guide/architecture/) and [Memory Safety](https://sebastienros.github.io/microjit/guide/memory-safety/) guides.

## License

MIT
