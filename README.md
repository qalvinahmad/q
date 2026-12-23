<p align="center"><img src="assets/icon.png" width="128" alt="Q"></p>

<h1 align="center">Q</h1>
<p align="center">A small, expression-oriented programming language, written in Rust.</p>

<p align="center"><img src="promo.gif" width="800" alt="Tour of the Q website and documentation"></p>

## What it gives you

- Pipes (`>>`) so code reads left to right, with indentation instead of braces
- Pattern matching, records and first-class functions
- `Result` values with `?` to pass errors up
- A built-in HTTP server with routes and path parameters, and JSON
- Parallel tasks, a REPL, a type checker (`q --check`), a language server and a standard library

## Screenshots

| | |
|---|---|
| ![Home page](assets/previews/preview-1.png) | ![Language features](assets/previews/preview-2.png) |
| ![Examples](assets/previews/preview-3.png) | ![Built-in functions](assets/previews/preview-4.png) |
| ![Documentation](assets/previews/preview-5.png) | ![Types](assets/previews/preview-6.png) |

## Current limits

- The HTTP client speaks plain `http://` only.
- The HTTP server handles one request at a time.
- Packages can be installed from a local folder only.

The source code lives in a private repository; this repository presents the project.
