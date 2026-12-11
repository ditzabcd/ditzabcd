<p align="center">
  <img src="./assets/header.svg" width="100%" alt="ditz — Systems, shells, and everything underneath. Linux / Android / C. Minimal by design." />
</p>

<p align="center">
  <strong>Linux &amp; Android systems developer</strong><br />
  <sub>Kernel internals · VFS · Native tools · A smaller, quieter daily system</sub>
</p>

<p align="center">
  <a href="#selected-work">Selected work</a> &nbsp; / &nbsp;
  <a href="#daily-environment">Daily environment</a> &nbsp; / &nbsp;
  <a href="https://github.com/ditzabcd?tab=repositories">All repositories</a> &nbsp; / &nbsp;
  <a href="https://t.me/ditzkrx6886">Telegram</a>
</p>

---

I build close to the system: Linux VFS components, hardware-focused kernels,
Android tools, and a command shell of my own. My daily setup is Arch Linux with
Sway and Voish. I care about small dependencies, predictable behavior, and tools
that run when I need them.

## Selected work

<table>
  <tr>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/ditzabcd/voishshell">01 / Voish Shell</a></h3>
      <p>A lightweight C11 shell for Linux with interactive editing, pipelines, job control, and scripting.</p>
      <p><code>C11</code> <code>Linux</code> <code>CLI</code></p>
      <sub>Source builds. No bundled daemon or telemetry.</sub>
    </td>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/ditzabcd/VoidZMount">02 / VoidZMount</a></h3>
      <p>Kernel-level VFS path redirection for KernelSU and APatch, with a native command-line interface.</p>
      <p><code>C</code> <code>Linux VFS</code> <code>Android</code></p>
      <sub>Working underneath the filesystem view.</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/ditzabcd/VoidX-Arch">03 / VoidX-Arch</a></h3>
      <p>A custom Arch Linux kernel focused on AMD hardware and a lean daily environment.</p>
      <p><code>Linux kernel</code> <code>Arch Linux</code> <code>AMD</code></p>
      <sub>A kernel shaped around the machine.</sub>
    </td>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/ditzabcd/YinTerminal">04 / YinTerminal</a></h3>
      <p>A native Android terminal emulator and persistent shell client built with Kotlin and Jetpack Compose.</p>
      <p><code>Kotlin</code> <code>Compose</code> <code>Android</code></p>
      <sub>Terminal tools, on a smaller screen.</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/ditzabcd/YinZero-Universal">05 / YinZero Universal</a></h3>
      <p>A native Android root module for verbose log reduction and wakelock optimization.</p>
      <p><code>C11</code> <code>KernelSU</code> <code>APatch</code> <code>Magisk</code></p>
      <sub>Focused on Android system behavior.</sub>
    </td>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/ditzabcd/VoidX-Tune">06 / VoidX-Tune</a></h3>
      <p>An Arch Linux power-tuning and undervolting tool for AMD Stoney hardware.</p>
      <p><code>C</code> <code>AMD Stoney</code> <code>Power tuning</code></p>
      <sub>Hardware-specific work for the daily setup.</sub>
    </td>
  </tr>
</table>

## Daily environment

| Layer | What I use |
| :--- | :--- |
| System | Arch Linux · custom VoidX kernel · systemd · LZ4 zram |
| Desktop | Sway · Wayland · Foot |
| Shell | [Voish](https://github.com/ditzabcd/voishshell) |
| Languages | C · shell scripting · Kotlin · Python |
| Build tools | GCC · GNU Make · Clang/LLVM · Zig CC for kernel and native projects |
| Development | Git · GitHub CLI · OpenCode · Bun · Deno |
| Systems work | Linux VFS · Kbuild · kernel modules · Android root tooling |

## How I like to build

- Keep dependencies small and behavior explicit.
- Measure resource use before claiming an improvement.
- Prefer manual tools over unnecessary autostart and background services.
- Document the limits alongside the features.

---

<p align="center">
  <a href="https://t.me/ditzkrx6886">Kernel releases &amp; development updates ↗</a><br />
  <sub>Built close to the system. Kept intentionally small.</sub>
</p>
