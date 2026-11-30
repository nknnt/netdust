# NetDust
netdust descends from legacy revit<br>
.nd to write, ndr to run a small scripting language.<br>
from entry point to architecture.<br>
[official website](https://netdust.nknnt.com)

## Official Libraries
 + std/: The official standard library. It is stable with no major or breaking changes.
 + ntd/: The official extension library. It is unstable and undergoes frequent updates.

## Community Libraries
+ lib/: An assortment of third party libraries developed and distributed directly by users.

## Official NetDust Engines
| Engine | Codename | Platform | Based | Status |
| :--- | :--- | :---: | :--- | :---: |
| **NetDust Runtime (ndr)** | egus | macOS, Linux | C++ (Obj-C++ for macOS UI) | Stable |
| **NetDust Runtime (ndr)** | wayfear | macOS, Linux | C++ (Obj-C++ for macOS UI) | Deprecated |
| **Noctura** | Solstice | Windows | C# .NET + ndr (via CLI) | Stable |
| **Noctura** | Aurora | Windows | C# .NET | Legacy |

Both ndr engines ship in a single binary. egus is the default since ndr 2.0.0; wayfear stays available with `ndr config set runtime.engine wayfear` until ndr 3.0.<br>
See [NetDust Runtime Engines](/Docs/runtime/engines.md) and [egus Compatibility](/Docs/runtime/egus-compatibility.md).

There are other engines, but they have all been discontinued.

> [!WARNING]
>
> **NetDust is currently under active development, so its syntax may change and some features may not work as expected.**
