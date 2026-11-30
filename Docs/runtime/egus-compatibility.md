# egus Compatibility

This document lists every known difference between the **wayfear** (1.6.0) and **egus** (2.0.0) engines, and how to update scripts that are affected.
egus is the default engine since ndr 2.0.0, and wayfear will be removed in ndr 3.0.
For what the engines are and how to switch, see [NetDust Runtime Engines](/Docs/runtime/engines.md).

> [!NOTE]
> - Most scripts run the same on both engines. Every module in `std/` and `ntd/` produces identical output on wayfear and egus.
> - The differences fall into four groups: **breaking changes**, **changed error codes**, **behavior that now works**, and **wayfear issues fixed in egus**.

---

## 1. Breaking Changes

These are scripts that run on wayfear but stop with an error on egus.

### Unknown function calls are errors

wayfear treated a name followed by parentheses that is neither a room call nor a native call as plain text. The script kept running with a wrong value. egus reports it.

```nd
var n = str_len(name)        // wayfear: n is the text "str_len(name)"
```
```
error[0x5SYN0020]: Unknown function 'str_len' — rooms are called with 'call', native functions with '_native.': 'str_len(name)'.
```

The same applies to methods that do not exist on a value, such as `s.upper()`:

```
error[0x5SYN0020]: Unknown method 'upper' on 's': 's.upper()'.
```

**Fix:** call rooms with `call` and native functions with the `_native.` prefix.

```nd
var n = _native.str_len(name)
var u = call std.string.upper(s)
```

### Adjacent string literals are errors

```nd
var s = "a" "b"              // wayfear: s is the text  a" "b
```
```
error[0x5SYN0020]: Cannot parse expression '"a" "b"': unexpected '"b"'
```

**Fix:** join strings with `+`.

```nd
var s = "a" + "b"
```

> [!NOTE]
> The runtime version is `2.0.0` on both engines, so a revit header that pins `engine ndr = 1.6.0` or `engine ndr < 2.0` stops on **both** engines.
> This is a runtime release change, not an egus difference. See [Revit Header](/Docs/runtime/engines.md#revit-header).

---

## 2. Changed Error Codes

The script fails on both engines, but egus reports a different code or a more accurate message.
Update anything that matches on these codes (tests, tooling, documentation).

| Code | wayfear | egus |
|---|---|---|
| `1 2` | `0x5SYN0008` | `0x5SYN0020` Cannot parse expression '1 2': unexpected '2' |
| `hello world` (unquoted text) | `0x5SYN0008` | `0x5SYN0020` Cannot parse expression 'hello world': unexpected 'world' |
| `'abc'` (single quotes) | `0x5SYN0008` | `0x5SYN0020` unexpected character ''' |
| `[1, 2]` outside `slot` | `0x5SYN0008` | `0x5SYN0020` Cannot parse expression '[1, 2]': unexpected '[' |
| `3 +` (missing operand) | `0x5SYN0013` | `0x5SYN0020` Cannot parse expression '3 +': unexpected 'end of expression' |
| `var a = 1 # note` (`#` after code) | `0x5SYN0008` | `0x5SYN0020` unexpected character '#' |
| `"abc" - 1` | `0x5SYN0008` Unterminated string literal | `0x5RUN0011` Cannot do arithmetic on a non-numeric operand |
| `10px` (letters after a number) | `0x5SYN0008` String literal missing double quotes or undefined identifier | `0x5SYN0020` Invalid number literal '10px' |
| `else:` with no `if` before it | no error | `0x5SYN0019` 'else' without a matching 'if' right before it. |

> [!TIP]
> `#` comments still work on their own line. Only `#` after code on the same line is rejected — use `//` there.

The message of `0x5RUN0004` also changed on egus, because rooms can now see their file's globals:
`Undefined variable 'x' in room 'r' (a room sees its own variables and the global variables of its file).`

---

## 3. Behavior That Now Works

These were errors or wrong output on wayfear and run as expected on egus.

| Code | wayfear | egus |
|---|---|---|
| `var r = 1 < 2` | `0x5SYN0008` | `r` is `true` — comparisons can be used as values |
| `"say \"hi\""` | prints `say \"hi\"` | prints `say "hi"` — `\"` escape is supported |
| `"v={a + 1}"` | error | prints `v={a + 1}` as written. Interpolation only replaces `{name}` |
| `_native.io_println("a=" + b)` | the line is read as an assignment | prints normally — `=` inside a string is never an assignment |
| One-line `match` case with `call` (`"start": call f(); end;`) | the next case fails with `0x5RUN0006` case label outside of a match block | every case runs |
| A room reads or writes a global variable of its own file | `0x5RUN0004` (only `main` sees globals) | works — see [File-scope Global Variables](/Docs/runtime/engines.md#file-scope-global-variables-egus) |

---

## 4. wayfear Issues Fixed in egus

| Issue | wayfear | egus |
|---|---|---|
| Multiple errors in one run | messages are joined on one line, `note:` text sticks to the message | one error per line, notes stay separate |
| Line number of an error inside a room | sometimes points at the line that called the room | points at the line that failed |
| Errors without a line number (`0x5RUN0003` missing field, module and range errors) | no location | the failing line is reported |
| Failed arithmetic in a declaration | the variable is still assigned and extra warnings follow | the variable is left unchanged, only the error is reported |

### UI callbacks

Errors inside an `ntd.ui` callback room (for example from `ui.button_onclick`) behave differently:

| | wayfear | egus |
|---|---|---|
| After an error | keeps running the rest of the callback | stops the callback, like any other room |
| Callback runs after `main` has finished (macOS event loop) | errors are only printed with `ndr -d` | errors are printed to stderr: `ndr: callback 'on_click': error[0x5RUN0011]: ...` |

---

## Writing Scripts for Both Engines

These rules are true on both engines. Following them keeps a script portable:

- Call rooms with `call` and native functions with `_native.`.
- Close every `if` / `else` branch with its own `end;`.
- `+` **adds** when every operand looks like a number (`"1" + "2"` is `3`). To join text that may contain only digits, put a string literal in the chain: `"" + a + b`.
- On wayfear, rooms cannot see global variables (only `main` can). On egus, a room sees the globals of its own file. For code that must run on both, pass values as arguments or return them; a library that uses file-scope globals should declare `engine egus >= 2.0`.
- Use `>=` in revit `engine` checks.

Before switching, list every problem egus would report without running anything:

```bash
ndr --check main.nd
```

Checking a project on both engines:

```bash
ndr --engine wayfear main.nd > wayfear.txt 2>&1
ndr --engine egus    main.nd > egus.txt    2>&1
diff wayfear.txt egus.txt
```

---

Report any difference not listed here as a bug, with the output of `ndr --version`.

Last checked against ndr 1.6.0 (wayfear) and 2.0.0 (egus) (Linux).
