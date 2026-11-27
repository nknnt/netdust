# NetDust Runtime Engines

`ndr` ships with two execution engines in a single binary. This document explains what each engine is, how to switch between them, and what changes when you do.

| Engine | Version | Model | Status |
| :--- | :---: | :--- | :---: |
| **wayfear** | 1.6.0 | Line based interpreter | Stable (default) |
| **egus** | 2.0.0 | AST interpreter with an explicit call stack | Beta |

Both engines run the same `.nd` language, use the same standard and extension libraries (`std/`, `ntd/`), and share the same native bridge, revit header, feature (NDFP) and module systems. Only the part that actually executes your script is different.

---

## wayfear

wayfear is the engine `ndr` has always used.

- The script is kept as a list of text lines.
- Every time a line runs, it is parsed again from the raw text. A loop body that runs 100,000 times is parsed 100,000 times.
- Control flow moves a line pointer forward and backward.
- Values are stored as text and converted to numbers whenever arithmetic needs them.

wayfear is the reference behavior for NetDust 26. If a script works on wayfear, that is the expected result.

## egus

egus is a new engine built for speed and predictable parsing.

- The whole script is parsed **once** into a syntax tree (AST) before it runs. Nothing is parsed again during execution.
- Rooms and loops are tracked on an explicit stack of frames instead of a line pointer.
- Numbers stay numbers during arithmetic and are only formatted when printed. The original spelling of numeric literals is kept (`007` prints as `007`).
- Operator precedence and string literals are handled by a real expression parser, so text like `"a = b"` or `"1 + 1"` inside a string is never mistaken for code.

Rough speedup over wayfear on the bundled benchmarks:

| Benchmark | What it measures | Speedup |
| :--- | :--- | :---: |
| `tests/bench/loop.nd` | 200,000 loop iterations with arithmetic | ~15x |
| `tests/bench/fib.nd` | Recursive `fib(20)`, about 20,000 room calls | ~7x |

> [!WARNING]
> egus is **stricter** than wayfear about malformed expressions. Some code that silently produced text on wayfear is reported as an error on egus.
> Read [egus Compatibility](/Docs/runtime/egus-compatibility.md) before switching existing projects.

---

## Selecting an Engine

The engine is controlled by the `runtime.engine` setting. The value is either `wayfear` or `egus`.

### 1. Save it in the global config (recommended)
```bash
ndr config set runtime.engine egus
```
Switch back with:
```bash
ndr config set runtime.engine wayfear
# or
ndr config unset runtime.engine
```

### 2. For a single run
```bash
ndr --engine egus main.nd
ndr --set runtime.engine=egus main.nd
```

### 3. With an environment variable
```bash
NDR_RUNTIME_ENGINE=egus ndr main.nd
```

The usual config precedence applies:

```
default < global file < NDR_RUNTIME_ENGINE < --set / --engine
```

> [!NOTE]
> - The engine is chosen once, when the interpreter starts. It cannot change in the middle of a run.
> - Check the current value and where it comes from with `ndr config describe runtime.engine`.

---

## Checking Which Engine Is Running

The reported `ndr` version follows the selected engine.

```bash
$ ndr --version
ndr (NetDust 26) 1.6.0 (Linux)

$ ndr --engine egus --version
ndr (NetDust 26) 2.0.0 (Linux)
```

| Where | What it shows |
|---|---|
| `ndr -v` / `--version` | Version of the selected engine |
| `ndr -i` / `--info` | `Code Name` is the selected engine. `Engines` lists every engine in the binary |
| `ndr --json` | `"engine"` and `"engineVersion"` fields in every result |

Include this information when you report a bug, since the same script can behave differently on each engine.

---

## Revit Header

The `engine ndr` check in a revit header compares against the version of the **selected engine**.

```nd
revit:
    engine ndr >= 1.5.0
end;
```

| Header | wayfear (1.6.0) | egus (2.0.0) |
|---|:---:|:---:|
| `engine ndr >= 1.5.0` | runs | runs |
| `engine ndr >= 2.0` | rejected | runs |
| `engine ndr < 2.0` | runs | rejected |
| `engine ndr = 1.6.0` | runs | rejected |

> [!TIP]
> Prefer lower bounds (`>=`) in library headers. Exact matches and upper bounds lock a library to one engine.

---

## Embedding (Hosts)

Programs that embed the runtime (for example through `NetDustInterpreter`) get the engine from `RuntimeOptions::Process().engine` when the interpreter object is constructed. The public API is identical for both engines, so host code does not change.

```cpp
auto ro = Noctura::NetDust::RuntimeOptions::Process();
ro.engine = "egus";
Noctura::NetDust::RuntimeOptions::SetProcess(ro);

Noctura::NetDust::NetDustInterpreter interpreter;   // runs on egus
```

`interpreter.EngineName()` returns `"wayfear"` or `"egus"`.

---

## Building

Both engines are always compiled in. Add the engine folders to your build:

```bash
# Linux
g++ -std=c++17 -O2 *.cpp egus/*.cpp wayfear/*.cpp -lcurl -lpthread -o ndr

# macOS (with the ntd.ui module)
clang++ -std=c++17 -arch x86_64 -arch arm64 -mmacosx-version-min=13.3 -O2 \
    -DNETDUST_ENABLE_UI_MODULE \
    *.cpp egus/*.cpp wayfear/*.cpp \
    -fobjc-arc *.mm -framework Cocoa -lcurl -o ndr
```

---

Last checked against ndr 1.6.0 (wayfear) and 2.0.0 (egus) (Linux).
