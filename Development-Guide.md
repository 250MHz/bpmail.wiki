This article explains how to set up a development environment and coding guidelines for bpmail's code base and wiki.

# Development environment
## EditorConfig
The [`.editorconfig`](https://github.com/250MHz/bpmail/blob/main/.editorconfig) file is available in the root of the source tree is an [EditorConfig](https://editorconfig.org/) file which helps the project maintain a consistent style.

## Language server
`meson setup` generates a [compilation database](https://clang.llvm.org/docs/JSONCompilationDatabase.html) in the build directory. The generated `compile_commands.json` is used by language servers (e.g., clangd and ccls) to interpret source code.

For example, if the build directory is `build` from `meson setup build`, then we can make clangd find the compilation database with a `.clangd` file in the root of the source tree with the following contents:
```
CompileFlags:
  CompilationDatabase: build/
```

[//]: # (TODO: add configuration instructions for ccls)

## C

## Python

## Bash