<div align="center">

<pre>
   _ _ _              _         _ 
  | (_) |_ ______ __ | |__  ___| |
  | | |  _|_ / _ / _|| '_ \/ _| |
  |_|_|\__/__\___\__||_.__/\__|_|
</pre>

**pure C · linux kernel internals · arch linux**

![C](https://img.shields.io/badge/C-GNU11%20%2F%20Freestanding-A8B9CC?style=flat-square&logo=c&logoColor=black)
![Linux Kernel](https://img.shields.io/badge/Kernel-Linux%20VFS%20%2F%20LKM-FCC624?style=flat-square&logo=linux&logoColor=black)
![Arch Linux](https://img.shields.io/badge/OS-Arch%20Linux%20(VoidX)-1793D1?style=flat-square&logo=archlinux&logoColor=white)
![Toolchain](https://img.shields.io/badge/Toolchain-Clang%20%2B%20Zig%20CC-F7A41D?style=flat-square&logo=zig&logoColor=black)
![Sway](https://img.shields.io/badge/WM-Sway%20Wayland-303446?style=flat-square&logo=wayland&logoColor=white)
[![Telegram](https://img.shields.io/badge/Channel-@ditzkrx6886-24A1DE?style=flat-square&logo=telegram&logoColor=white)](https://t.me/ditzkrx6886)

</div>

---

### `$ cat ~/.profile`

Writing low-level **C**, stripping down Linux kernels to the bare essentials, and hooking VFS internals. Daily driving a minimal **Arch Linux + Sway** setup running my own custom kernel build.

---

### `$ ls -la ~/projects`

#### **[VoidZMount](https://github.com/ditzabcd/VoidZMount)** — `C` · `Linux VFS` · `Zig`
Kernel-level VFS path redirection, whiteout, and opaque directory subsystem for KernelSU & APatch—zero OverlayFS, zero bind mounts, nothing leaked into `/proc/mounts`.
- **Kernel (`voidzmount.ko`):** Hooks `i_op`, `f_op`, `d_op`, `s_op`, and `xattr` handlers directly with lock-free RCU lookups and a 1024-bit Bloom filter for per-UID isolation.
- **Userspace (`vzm`):** Page-aligned 4 KB payload over `SYS_add_key` (no `/dev` nodes or `ioctl`), compiled as a freestanding static binary with `zig cc -Oz -flto` + `sstrip`.

#### **[VoidX-Arch](https://github.com/ditzabcd/VoidX-Arch)** — `C` · `Kbuild` · `Clang/LLVM`
Minimal Arch Linux kernel derived from upstream `linux` stable and scoped strictly to local hardware via `localmodconfig`.
- Fast boot with `LZ4` kernel compression, `ZSTD` modules, and `PREEMPT` at `1000 Hz`.
- Stripped of `BTF`, `FTRACE`, `KPROBES`, and debug symbols to cut RAM footprint and compile time.

---

### `$ cat /etc/stack`

```text
lang       : C (GNU11, freestanding userspace), POSIX sh
kernel     : Linux VFS, RCU, Kbuild, out-of-tree LKM (5.10 -> 6.19+)
compilers  : Clang/LLVM, zig cc, GCC, sstrip, ccache
system     : Arch Linux (systemd-boot, zram lz4, Sway Wayland)
