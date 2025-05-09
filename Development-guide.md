This article explains how to set up a development environment and coding guidelines for bpmail's code base and wiki.

## Contents
* [Development environment](#development-environment)
  * [Dependencies](#dependencies)
  * [EditorConfig](#editorconfig)
  * [Language server](#language-server)
* [Coding](#coding)
  * [C](#c)
  * [Python](#python)
  * [Meson](#meson)
  * [Shell scripts](#shell-scripts)
  * [Man pages](#man-pages)

## Development environment
### Dependencies
See the [[Getting started|Getting-started]] page for information about dependencies and how to install them.

### EditorConfig
The [`.editorconfig`](https://github.com/250MHz/bpmail/blob/main/.editorconfig) file available in the root of the source tree is an [EditorConfig](https://editorconfig.org/) file which helps the project maintain a consistent style. All files that Git normalizes should appear to have been created by an editor using this EditorConfig file.

### Language server
`meson setup` generates a [compilation database](https://clang.llvm.org/docs/JSONCompilationDatabase.html) in the build directory. The generated `compile_commands.json` is used by language servers (e.g., clangd and ccls) to interpret source code.

For example, if the build directory is `build` from `meson setup build`, then clangd can be configured to find the compilation database with a `.clangd` file in the root of the source tree with the following contents:
```
CompileFlags:
  CompilationDatabase: build/
```

[//]: # (TODO: add configuration instructions for ccls)

## Coding
### C
Most styling rules are handled by the [`.clang-format`](https://github.com/250MHz/bpmail/blob/main/.clang-format) file in the root of the source tree. The following documents rules that aren't handled by `clang-format`.

#### Guidelines
These rules only apply to code that the project maintains. If adding external code to the code base, strive to make as few changes as needed to integrate the code with bpmail. This makes it easier to update the integrated external code.

Several of these rules are taken or modified from JPL-D-60411. While following every rule from that document is admirable, bpmail is assumed to operate in environments less strict than those of mission critical flight software. Those rules are fairly strict and would make bpmail development a lot trickier (e.g., they forbid using malloc(3) after task initialization).

* Use snake_case for naming variables and functions.
* Use SCREAMING_SNAKE_CASE for constants and object-like macros.
* Multiline comments that are delimited with `/*` and `*/` should have `*` aligned with the first line empty:
  ```c
  /*
   * Multiline comment starting with /*. Make these real sentences. Fill them so
   * they look like real paragraphs.
   */
  ```
  Don't include leading and trailing empty lines when using `//`:
  ```c
  // Multiline comment starting with //. Make these real sentences. Fill them so
  // they look like real paragraphs.
  ```
* Include libc, POSIX, and system headers with angle brackets. Other libraries and bpmail headers should be included with quotes.
  * `clang-format` orders `#includes`. The `.clang-format` file should be written to order with the following format:
    1. The "main" include
    2. A blank line
    3. C / POSIX / system headers
    4. A blank line
    5. Other libraries' headers
    6. A blank line
    7. Other bpmail headers
* A function that is not single-use should be documented such that other developers can safely call the function.
* Code must conform to the ISO/IEC 9899:2018 standard for the C programming language, with no reliance on undefined or unspecified behavior.
* Meson should always compile with the `broad_warnings` option enabled. Code should only be merged into the `main` branch if it compiles with no errors or warnings.
* Avoid recursive function calls.
* Avoid `goto`, setjmp(3), and longjmp(3).
* The return value of non-void functions shall be checked or used by each calling function, or explicitly cast to `(void)` if irrelevant.
* The validity of function parameters shall be checked at the start of each public function. The validity of function parameters to other functions shall be checked by either the function called or by the calling function
* Use types from `<stdint.h>` in place of basic types.
  * This does not need to be followed when the variable is meant to store the return value for functions that return a basic type or for variables that are passed as arguments to functions that take basic types as their arguments.
* Test pointers against `NULL`:
  ```diff
  -!(p = f())
  +(p = f()) == NULL
  ```
* Do not use `!` for tests unless it is a boolean, e.g., use:
  ```diff
  -if (!*p)
  +if (*p == '\0')
  ```
* If a routine returns `void *`, do not cast their return value to any pointer types.
* Do not use typedefs unless you're trying to hide what an object is.
* In compound expressions with multiple sub-expressions the intended order of evaluation shall be made explicit with parentheses.
* Use of the C preprocessor shall be limited to file inclusion and simple macros.
* Macros shall not be `#define`'d within a function or a block.
* `#undef` shall not be used.
* All `#else`, `#elif`, and `#endif` preprocessor directives shall reside in the same file as the `#if` or `#ifdef` directive to which they are related.
* Pointer dereference operations should not be hidden in macro definitions or inside typedef declarations.
* `#include` directives in a file shall only be preceded by other preprocessor directives or comments.

### Python
Sort imports and format with single quoted strings with [Ruff](https://docs.astral.sh/ruff/):
```
$ ruff check --select I --fix [FILES]
$ ruff format --config "format.quote-style = 'single'" [FILES]
```

### Meson
Format `meson.build` files with `meson format` using the default configuration.

### Shell scripts
* Use `#!/bin/sh`.
* Do not use shell features not defined by POSIX (`[[`, `==`, etc.).

### Man pages
Man pages must be written with the mdoc(7) language.