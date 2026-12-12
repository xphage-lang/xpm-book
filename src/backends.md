# Choosing a backend

XPhage compiles through several backends, and XPM passes your choice
through to the compiler:

```sh
xpm build --backend=llvm
xpm run --backend=xil
xpm check --backend=transpiler
```

| Backend | Character |
|---|---|
| `transpiler` | The default; portable C++ generation |
| `llvm` | LLVM code generation |
| `xil` | The XIL intermediate representation and its native code generator |

The flag is accepted by `build`, `run`, `check` and `publish` (which
compiles the package as part of its checks). Without it, the compiler's
own default applies. Because XPM is a driver, not a compiler, backend
behaviour — optimisation, target support, diagnostics — is exactly the
compiler's; XPM adds dependency resolution and verification around it.
