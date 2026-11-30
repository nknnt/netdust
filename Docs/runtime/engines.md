# NetDust Runtime Engines

`ndr` 2.0.0 ships with two execution engines in a single binary. This document explains what each engine is, how to switch between them, and what changes when you do.

| Engine | Engine Version | Model | Status |
| :--- | :---: | :--- | :---: |
| **wayfear** | 1.6.0 | Line based interpreter | Stable (default) |
| **egus** | 2.0.0 | AST interpreter with an explicit call stack | Beta |

Each codename marks an execution architecture. A new codename means a new architecture; releases within a codename keep the same behavior.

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
- A room can read and write the global variables of its own file. See [File-scope Global Variables](#file-scope-global-variables-egus).

Rough speedup over wayfear, measured with `tests/bench/bench.nd` (11 areas, each timed inside the script):

| Area | Speedup |
| :--- | :---: |
| Loops and arithmetic | ~11-20x |
| Conditions (`while` + `if`) | ~20-30x |
| Room calls / recursion | ~6-9x |
| `try` / `catch` | ~15x (Linux), ~95x (macOS) |
| **Total** | **~15x** |

```bash
ndr --engine wayfear tests/bench/bench.nd
ndr --engine egus    tests/bench/bench.nd
```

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

## Checking a Script — `ndr --check`

`ndr --check` reports every problem in a script **without running it**:

```bash
ndr --check main.nd
```
```
─── main.nd  check

─── ✗  3 problems

error[0x5SYN0020]: Unknown function 'str_len' — rooms are called with 'call', native functions with '_native.': 'str_len(name)'.
error[0x5SYN0013]: Room 'helper' must be called with 'call': write 'call helper(3)'.
error[0x5RUN0001]: Room 'nope' not found.
```

- It always uses the egus parser, even when wayfear is the selected engine. Use it before switching a project to egus.
- It finds syntax errors, rooms called without `call`, unknown functions and methods, blocks without `end;`, and calls to rooms that do not exist — including inside rooms that never run.
- A file without `room main()` is checked as a library.
- Brought libraries are checked too. Feature binaries are not started.
- Exit code is `0` when there are no problems and `1` otherwise. `--json` prints the usual result object with `"mode": "check"`.

---

## File-scope Global Variables (egus)

On egus, a room can use the global variables declared at the top of **its own file**:

```nd
var calls = 0
slot log = []

room hit(tag):
    calls = calls + 1     // writes the file's global
    log.push(tag)
end;

room count():
    return calls
end;
```

- Reading and writing both work. A `var` / `num` / `bool` / `slot` declaration inside a room creates a local variable that hides the global.
- Each file has its own globals. A library's `calls` and the main script's `calls` are different variables, and rooms in one file cannot see the globals of another file.
- `main` still sees the globals of brought libraries, as on wayfear.
- On wayfear, only `main` can see global variables. A library that depends on file-scope globals should require egus:

```nd
revit:
    engine egus >= 2.0
end;
```

---

## Versions

There are two kinds of version:

| Version | Example | Meaning |
|---|---|---|
| **Runtime version** | `2.0.0` | The `ndr` binary itself. The same for every engine. |
| **Engine version** | `wayfear 1.6.0`, `egus 2.0.0` | The engine that executes the script. |

```bash
$ ndr --version
ndr (NetDust 26) 2.0.0 (Linux)
Engine: wayfear 1.6.0

$ ndr --engine egus --version
ndr (NetDust 26) 2.0.0 (Linux)
Engine: egus 2.0.0
```

| Where | What it shows |
|---|---|
| `ndr -v` / `--version` | Runtime version, then the selected engine on the `Engine:` line |
| `ndr -i` / `--info` | `Engine` and `Execution` for the selected engine, `Engines` for every engine in the binary |
| `ndr --json` | `"version"` (runtime), `"engine"` and `"engineVersion"` in every result |

Include the `Engine:` line when you report a bug, since the same script can behave differently on each engine.

---

## Revit Header

### Runtime version — `engine ndr`

`engine ndr` checks the **runtime** version. It is `2.0.0` on both engines.

```nd
revit:
    engine ndr >= 1.5.0
end;
```

### Requiring an engine — `engine wayfear` / `engine egus`

Use the engine name to require a specific engine, with an optional version:

```nd
revit:
    engine egus >= 2.0
end;
```

- If the selected engine is not listed, the script stops before it runs:
  ```
  error[0x5RVT0001]: this script requires the egus engine, but the wayfear engine is selected (run with --engine egus)
  ```
- Listing both engines means either one is accepted. Each line only applies to its own engine.
  ```nd
  revit:
      engine wayfear >= 1.6
      engine egus >= 2.0
  end;
  ```

| Header | wayfear 1.6.0 | egus 2.0.0 |
|---|:---:|:---:|
| `engine ndr >= 1.5.0` | runs | runs |
| `engine ndr >= 2.0` | runs | runs |
| `engine ndr < 2.0` | rejected | rejected |
| `engine egus` | rejected | runs |
| `engine egus >= 2.1` | rejected | rejected |
| `engine wayfear >= 1.6` | runs | rejected |
| `engine wayfear >= 1.6` + `engine egus >= 2.0` | runs | runs |

> [!TIP]
> - Prefer lower bounds (`>=`). Exact matches and upper bounds break on the next release.
> - Only require an engine when the script really depends on it (for example the `\"` escape, which only egus supports). Libraries should usually stay engine neutral.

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

Last checked against ndr 1.6.0 (wayfear) and 2.0.0 (egus) (Linux, macOS).
