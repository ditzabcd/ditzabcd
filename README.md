### ditzabcd

Writing pure C, stripping down Linux kernels, and messing around with VFS internals. Daily driving Arch Linux + Sway.

**Active projects:**
- **[VoidZMount](https://github.com/ditzabcd/VoidZMount)** — Kernel-level VFS path redirection and virtual file injection for KernelSU & APatch. Written in pure C (`add_key` control plane, lock-free RCU lookups, 1024-bit Bloom filter) with a freestanding static CLI compiled via `zig cc`. No OverlayFS, no bind mounts.
- **[VoidX-Arch](https://github.com/ditzabcd/VoidX-Arch)** — Minimal Arch Linux kernel built from upstream stable. Scoped via `localmodconfig`, LZ4 boot compression, ZSTD modules, and all debug/BTF/tracing bloat stripped out.

**Tools & environment:**
C (GNU11 / freestanding), Linux VFS & kernel internals, Clang/LLVM, `zig cc`, POSIX sh, Arch Linux (Sway).

**Contact:**
Telegram: [@ditzkrx6886](https://t.me/ditzkrx6886)
