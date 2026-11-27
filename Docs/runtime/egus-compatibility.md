# egus Compatibility

This document lists every known difference between the **wayfear** (1.6.0) and **egus** (2.0.0) engines, and how to update scripts that are affected.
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

### Exact engine versions in revit headers

`engine ndr` checks the version of the selected engine. Headers that pin an exact version or an upper bound fail on egus:

```nd
revit:
    engine ndr = 1.6.0        // rejected on egus (2.0.0)
    engine ndr < 2.0          // rejected on egus (2.0.0)
end;
```
```
error[0x5RVT0001]: this script requires ndr = 1.6.0, but this is ndr 2.0.0
```

**Fix:** use a lower bound, for example `engine ndr >= 1.5.0`.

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
| `else:` with no `if` before it | no error | `0x5SYN0019` 'else' without a matching 'if' right before it. |

> [!TIP]
> `#` comments still work on their own line. Only `#` after code on the same line is rejected — use `//` there.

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

---

## 4. wayfear Issues Fixed in egus

| Issue | wayfear | egus |
|---|---|---|
| Multiple errors in one run | messages are joined on one line, `note:` text sticks to the message | one error per line, notes stay separate |
| Line number of an error inside a room | sometimes points at the line that called the room | points at the line that failed |
| Failed arithmetic in a declaration | the variable is still assigned and extra warnings follow | the variable is left unchanged, only the error is reported |

### UI callbacks

Errors inside an `ntd.ui` callback room (for example from `ui.button_onclick`) behave slightly differently:

- wayfear keeps running the rest of the callback after an error.
- egus stops the callback at the first error, like any other room.

On both engines, callback errors are only printed in debug mode. Run UI scripts with `ndr -d` while developing them.

---

## Writing Scripts for Both Engines

These rules are true on both engines. Following them keeps a script portable:

- Call rooms with `call` and native functions with `_native.`.
- Close every `if` / `else` branch with its own `end;`.
- `+` **adds** when every operand looks like a number (`"1" + "2"` is `3`). To join text that may contain only digits, put a string literal in the chain: `"" + a + b`.
- Rooms cannot see variables declared at the top of a library file. Only `main` can see global variables. Pass values as arguments or return them.
- Use `>=` in revit `engine` checks.

Checking a project on both engines:

```bash
ndr --engine wayfear main.nd > wayfear.txt 2>&1
ndr --engine egus    main.nd > egus.txt    2>&1
diff wayfear.txt egus.txt
```

---

Differences may be added or removed while egus is in beta.

Last checked against ndr 1.6.0 (wayfear) and 2.0.0 (egus) (Linux).
