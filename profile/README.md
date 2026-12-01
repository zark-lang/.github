<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/zark-lang/.github/main/profile/zark-logo-dark-bg.svg">
    <img src="https://raw.githubusercontent.com/zark-lang/.github/main/profile/zark-logo-light-bg.svg" alt="Zark" width="320">
  </picture>
</p>

Zark is a small self-hosted systems language: C-like control, safety checks by default, and builds in a fraction of a second. The compiler is written in Zark, has its own x86-64 backend for debug builds and uses LLVM for `--release`. C and C++ headers are imported directly (`import "raylib.h" as rl;`).

Zark is alpha. The language and the standard library can still change between releases.

- [zark](https://github.com/zark-lang/zark): the compiler, standard library and tests
- [zark-samples](https://github.com/zark-lang/zark-samples): small real programs against SQLite, zlib, libcurl, raylib and Dear ImGui
- [Guide](https://zark-lang.github.io/zark-guide/): tour, lessons, reference and C/C++ interop
- [Install](https://github.com/zark-lang/zark/blob/main/INSTALL.md) or take a binary from [Releases](https://github.com/zark-lang/zark/releases)
- [Discussions](https://github.com/zark-lang/zark/discussions) for questions, [issues](https://github.com/zark-lang/zark/issues) for bugs
