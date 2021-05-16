## Compiling
Minecraft wasm runtime uses [wasmtime](https://github.com/bytecodealliance/wasmtime) to run webassembly, so you're welcome to enable any features supported by it. You can see those here: [https://webassembly.org/roadmap/](https://webassembly.org/roadmap/)

You also want to compile with WASI as the target.

To say what language you're compiling from, export an i32 called `language`. Then assign it to whatever the id of the language your using is. If you don't specify a language, it'll assume assemblyscript by default.

#### Language IDs
AssemblyScript - 0

### AssemblyScript
To compile with WASI in AssemblyScript, have `import "wasi"` at the top of the file.
You also want to compile with `exportRuntime` set to true.

Example:
```ts
import "wasi"

export const language: i32 = 0;
```