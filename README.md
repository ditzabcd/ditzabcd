## ditzabcd

**Pure C · Linux Kernel Internals · Minimal Arch Linux**

![C](https://img.shields.io/badge/C-GNU11%20%2F%20Freestanding-A8B9CC?style=flat-square&logo=c&logoColor=black)
![Linux Kernel](https://img.shields.io/badge/Kernel-Linux%20VFS%20%2F%20LKM-FCC624?style=flat-square&logo=linux&logoColor=black)
![Arch Linux](https://img.shields.io/badge/OS-Arch%20Linux%20(VoidX)-1793D1?style=flat-square&logo=archlinux&logoColor=white)
![Toolchain](https://img.shields.io/badge/Toolchain-Clang%20%2B%20Zig%20CC-F7A41D?style=flat-square&logo=zig&logoColor=black)
![Wayland](https://img.shields.io/badge/WM-Sway-303446?style=flat-square&logo=wayland&logoColor=white)
[![Telegram](https://img.shields.io/badge/Channel-@ditzkrx6886-24A1DE?style=flat-square&logo=telegram&logoColor=white)](https://t.me/ditzkrx6886)

---

Low-level systems developer writing pure C, stripping Linux kernels down to hardware-specific essentials, and working directly inside the Linux VFS layer. Daily driving a minimal Arch Linux + Sway environment powered by custom kernel builds.

---

### Projects

#### [VoidZMount](https://github.com/ditzabcd/VoidZMount)
`C` · `Linux VFS` · `Zig`

Kernel-level VFS path redirection, whiteout, and opaque directory subsystem for KernelSU and APatch. Operates entirely inside VFS callbacks—without OverlayFS mounts, bind mounts, or entries leaked into `/proc/mounts`.

- **Kernel Subsystem (`voidzmount.ko` / `CONFIG_VOIDZMOUNT`):** Dynamically interposes `inode_operations`, `file_operations`, `dentry_operations`, `super_operations`, and `xattr_handler` vectors on target superblocks across Linux `4.x` and GKI `5.10`–`6.19+` (`arm64` & `x86_64`).
- **Lock-Free Read Path:** Uses RCU-protected bucketed child arrays alongside a 1024-bit Bloom filter (`vzm_uid_array`) for $O(1)$ per-UID exclusion checks and isolated UID blocking (`90000–99999`).
- **Keyring Control Plane:** Userspace communicates with the kernel via `SYS_add_key` (`type = "voidzmount"`) using a page-aligned `4096`-byte `struct vzm_payload`—requiring zero `/dev` nodes, `/proc` files, or `ioctl` handlers.
- **Freestanding Userspace (`vzm`):** Compiled as a static freestanding C binary via `zig cc -Oz -flto` and stripped with `sstrip`, paired with `boot_id` semaphore bootloop protection.

---

#### [VoidX-Arch](https://github.com/ditzabcd/VoidX-Arch)
`C` · `Kbuild` · `Clang/LLVM`

Hardware-scoped Arch Linux kernel derived from upstream `linux` stable, stripped of unused drivers and runtime debugging overhead.

- **Boot & Runtime Tuning:** `CONFIG_KERNEL_LZ4=y` decompression, `ZSTD`-compressed modules, `CONFIG_PREEMPT=y` with `1000 Hz` timer ticks, and `NR_CPUS=4` / `NUMA=n` / `HIBERNATION=n` for a compact static memory footprint.
- **Zero Debug Bloat:** Built with `DEBUG_INFO_NONE=y`, `DEBUG_INFO_BTF=n`, `FTRACE=n`, `PROFILING=n`, and `KPROBES=n` using `LLVM=1 LLVM_IAS=1` (`-O2 -march=x86-64-v3`).
- **Automated Build Pipeline:** Containerized `archlinux:base-devel` builds accelerated by `ccache`, publishing `.pkg.tar.zst` artifacts to GitHub Releases with live build telemetry streamed to Telegram.

---

### Environment & Tooling

| Domain | Stack & Configuration |
| :--- | :--- |
| **Languages** | C (GNU11, freestanding userspace), POSIX `sh`, Python (CI tooling) |
| **Kernel & VFS** | Linux VFS internals, RCU synchronization, Kbuild, out-of-tree LKM |
| **Compilers & Binary** | Clang/LLVM, `zig cc`, GCC, `ld.lld`, `sstrip`, `ccache` |
| **Daily System** | Arch Linux (`linux-voidx`), `systemd-boot`, LZ4 `zram`, Sway (Wayland) |

---

<sub>Live CI build logs & kernel release feeds: <a href="https://t.me/ditzkrx6886">@ditzkrx6886</a></sub>
