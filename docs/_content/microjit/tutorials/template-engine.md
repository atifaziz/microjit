---
title: Liquid Template Engine (Fluid)
description: Tutorial on compiling Fluid Liquid template ASTs directly to native UTF-16 Span writers using hoisted WindowStoreI64 and a pure-native integer formatter.
---

This tutorial walks through `samples/MicroJit.Sample.Fluid`, which lowers [Fluid](https://github.com/sebastienros/fluid) Liquid templates into native machine code writing UTF-16 directly into a caller-supplied `Span<char>` buffer — achieving up to **23.8× faster** rendering with zero allocations in the hot loop.

## Design Highlights

1. **Caller-owned output buffer**: The caller passes a stack-allocated or pooled `Span<char>` as `BufferId(0)` via `MemoryMarshal.AsBytes(output)`. The compiled `render` function returns the exact number of characters written.
2. **Packed 64-bit static text writes**: Each `TextSpanStatement` (like `<div class="order"><h2>Hello `) is lowered to a single writable `CheckBufWindow` followed by `WindowStoreI64` instructions writing **4 UTF-16 characters per store**:

```csharp
private static void EmitCopyLiteralText(LoweringContext ctx, string text)
{
    var fn = ctx.Fn;
    var pos = fn.LoadLocal(ctx.LocPos);
    var win = fn.CheckBufWindow(ctx.BufOut, fn.Shl(pos, fn.ConstI32(1)), text.Length * 2, writable: true);

    int i = 0;
    while (i + 4 <= text.Length)
    {
        long packed = (long)text[i]
            | ((long)text[i + 1] << 16)
            | ((long)text[i + 2] << 32)
            | ((long)text[i + 3] << 48);
        fn.WindowStoreI64(win, i * 2, fn.ConstI64(packed));
        i += 4;
    }
    // Trailing 2-char (WindowStoreI32) and 1-char (WindowStoreU16) stores...
    fn.StoreLocal(ctx.LocPos, fn.Add(pos, fn.ConstI32(text.Length)));
}
```

3. **Pure-native `write_i32` local helper**: Instead of crossing back into C# for `int.ToString()` inside a `{% for i in (1..50) %}` loop, the module emits a reusable local MicroJit function `write_i32(pos, value) -> newPos` that formats signed 32-bit integers straight into `BufferId(0)` with zero GC allocations and zero managed transitions.
4. **Liquid control flow & filters**:
   - `{% assign x = qty | times: price %}` lowers to typed local arithmetic (`Mul`, `Add`, `Sub`, `DivS`, `RemS`).
   - `{% if %}` / `{% elsif %}` / `{% else %}` lowers to chained branch labels with short-circuit `and`/`or`.
   - `{% for i in (1..50) %}` lowers to `fn.While(..., fuelPerIteration: 1)`:

```csharp
var locIter = fn.DeclareLocalI32();
fn.StoreLocal(locIter, startVal);
fn.While(
    () => fn.LeS(fn.LoadLocal(locIter), endVal),
    () =>
    {
        EmitStatements(forStmt.Statements);
        fn.StoreLocal(locIter, fn.Add(fn.LoadLocal(locIter), fn.ConstI32(1)));
    },
    fuelPerIteration: 1);
```

   - Dynamic string variables (`{{ name | upcase }}`) fetch 4 UTF-16 chars per host call via a `HostHelperRegistry` helper.

## Usage

```csharp
var parser = new FluidParser();
parser.TryParse(
    """<table>{% for i in (1..50) %}<tr><td>#{{ i }}</td><td>{{ i | times: price }}</td></tr>{% endfor %}</table>""",
    out var template,
    out _);

using var compiled = FluidMicroJitCompiler.Compile(template, intParamNames: ["price"]);

Span<char> output = stackalloc char[4096];
int charsWritten = compiled.RenderToSpan(output, intArgs: [17]);
```

## Results (Scalar + Helper Callback Compiler)

| Template | Output Chars | Fluid Render | MicroJit (`Span<char>`) | Speedup |
|---|---:|---:|---:|---:|
| `OrderCard` | 89 | 12.87 µs | **0.54 µs** | **23.8×** |
| `HtmlTable50` | 1,651 | 46.29 µs | **4.95 µs** | **9.3×** |
| `StatusBanner` | 36 | 1.77 µs | **0.62 µs** | **2.8×** |

## Direct .NET Class, String, Array & Polymorphic GDV Rendering (`FluidDirectObjectCompiler`)

`samples/MicroJit.Sample.Fluid` also includes **`FluidDirectObjectCompiler`** — a 100% safe-C# (`AllowUnsafeBlocks=false`), NativeAOT-compatible compiler that renders templates directly against live .NET domain models (`OrderCardModel`, `InvoiceModel`, and polymorphic `ICatalogLine[]` collections) with **zero host-helper callbacks** and **zero allocations**:

1. **Zero-reflection model schemas (`JitField.Class` + `[UnsafeAccessor]`)**: Model properties (including C# auto-property backing fields) are bound once to `JitField` descriptors and traversed directly via cooperative `IrType.ObjPtr` loads (`ObjLoad*`, `ObjLoadObj`) with dominator GVN collapsing repeated `CheckNotNull` checks.
2. **Zero-copy string & array slices (`ObjSliceWindow`)**: String properties copy 4 UTF-16 chars at a time straight from the managed `string` object into the caller's output `Span<char>` (`WindowLoadI64` → `WindowStoreI64`) with inline ASCII `upcase`/`downcase` filters, while `{% for item in lines %}` lowers directly over `T[]` via `ObjSliceWindow`.
3. **Polymorphic interface dispatch with Tier-1 inline caches (`GuardTypeToken` + `ProfileTypeToken`)**: For heterogeneous `ICatalogLine[]` arrays containing 4 concrete classes with different layouts, `FluidDirectObjectCompiler` emits a `MethodTable*` guard chain with Tier-0 profiling. After `HotThreshold` calls, `TieringController` promotes to `O2` and hoists the dominant concrete variant first (`Monomorphic` IC) — or keeps a compact 4-way guard chain (`Megamorphic`) — without managed interface dispatch.

```csharp
using var mj = FluidDirectObjectCompiler.Compile<CatalogReportModel>(
    fluidTemplate, catalogSchema, JitBackendKind.NativeJit, tieringOptions);

Span<char> output = stackalloc char[4096];
using var session = mj.CreateSession();
int charsWritten = (int)session.InvokeWithCharsAndObject(output, catalogModel);
```

### Direct Object & Polymorphic GDV Results (exact char-for-char parity vs. Fluid 3.0.1)

| Template | Model / Dispatch | Out Chars | Fluid 3.0.1 | MicroJit Direct `ObjPtr` / GDV | Speedup |
|---|---|---:|---:|---:|---:|
| `OrderCard(Obj)` | Class + `string` (`upcase`) | 89 | 4.22 µs | **0.08 µs** | **55.2×** |
| `StatusBanner(Obj)` | Class + `string` (`downcase`) | 36 | 3.44 µs | **0.13 µs** | **25.6×** |
| `Invoice12(Obj[])` | Nested class + `InvoiceLineItem[12]` | 471 | 23.72 µs | **1.01 µs** | **23.4×** |
| `Catalog12(MonoIC)` | Polymorphic `ICatalogLine[12]` (Tier-1 `O2 Monomorphic` IC) | 456 | 15.38 µs | **1.08 µs** | **14.2×** |
| `Catalog12(Poly4)` | Polymorphic `ICatalogLine[12]` (Tier-1 `O2 Megamorphic` 4-way) | 450 | 28.45 µs | **0.95 µs** | **30.0×** |

See the complete source in [`samples/MicroJit.Sample.Fluid`](https://github.com/sebastienros/microjit/tree/main/samples/MicroJit.Sample.Fluid).
