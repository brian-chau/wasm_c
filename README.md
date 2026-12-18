# C Interpreter in Browser

A pure HTML/JavaScript website that interprets and runs C programs directly in your browser using WebAssembly (via browsercc).

## Features

- **No server required**: Pure static website that runs entirely in the browser
- **Real C compilation**: Uses the browsercc library (Clang/LLVM compiled to WebAssembly)
- **WASI runtime**: Executes compiled C programs using the WASI system interface
- **Interactive interface**: Write, compile, and run C code with a simple click

## How It Works

1. **Write C code** in the source editor
2. **Click "Compile"** - The browser loads the WASM-compiled Clang compiler and compiles your code to a WebAssembly module
3. **Click "Run"** - The WASI runtime executes the compiled module

## Usage

### Local Development

```bash
cd /path/to/repos/index/exe
python3 -m http.server 8000
# Open http://localhost:8000 in your browser
```

Or use any static file server:
```bash
# Using serve (npm)
npx serve exe/

# Using http-server (npm)
npx http-server exe/
```

### Production

1. Copy `index.html` to your web server
2. No additional files or server-side components needed
3. The website loads all dependencies from CDN

## Controls

- **Compile** button: Compiles the C source code to WebAssembly
- **Run** button: Executes the compiled program
- **Clear** button: Clears output and resets the compiled module
- **Ctrl+Enter** in source editor: Compiles the code
- **Ctrl+Return** in stdin editor: Runs the program

## Example Programs

Several example programs are available:
- **Hello World**: Simple output demonstration
- **Fibonacci**: Calculates Fibonacci sequence with user input
- **Prime Check**: Checks if a number is prime

Click any example button to load that program into the editor.

## Technical Details

### Dependencies (loaded from CDN)

- **browsercc**: C/C++ compiler compiled to WebAssembly
- **@bjorn3/browser_wasi_shim**: WASI runtime shim for WebAssembly
- **std-lib resources**: C standard library and precompiled headers

### Compile Flags

Default flags: `-O2 -Wall -Wextra -std=c11 -DONLINE_JUDGE`

## Browser Requirements

- Modern browser with WebAssembly support
- ES Modules support
- Fetch API support

## Source Code

The main file is `index.html`. All functionality is contained within:
- HTML structure
- CSS styling
- JavaScript module (inline)

No external dependencies are bundled - all libraries are loaded from:
- `https://cdn.jsdelivr.net/npm/browsercc@0.1.1/dist/`
- `https://esm.sh/@bjorn3/browser_wasi_shim`

## License

MIT License - See browsercc for license details on the underlying compiler.

## Credits

- [browsercc](https://github.com/BertalanD/browsercc) - The underlying C/C++ to WebAssembly compiler
- [@bjorn3/browser_wasi_shim](https://github.com/bjorn3/browser_wasi_shim) - WASI runtime for browser