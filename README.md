**I like the layer underneath:** which instructions run, who owns the memory, where the time goes.

I'm Daniele, a systems and backend developer in Italy. I port software to platforms it wasn't written for, write compilers and renderers, and build backend platforms that have to keep running. Mostly **C, C++, Rust and Go**.

## A Linux VPN client, now on macOS

[snx-rs](https://github.com/ancwrd1/snx-rs) is an open-source client for Check Point VPNs. It ran on Linux and Windows. In July 2026 I added macOS: four pull requests, merged within a week.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/yabanana/yabanana/main/assets/snx-rs-dark.svg" />
  <img src="https://raw.githubusercontent.com/yabanana/yabanana/main/assets/snx-rs-light.svg" alt="The snx-rs macOS port: menu-bar GUI, root daemon, native macOS APIs, and a utun tunnel to the Check Point gateway." width="100%" />
</picture>

macOS has no kernel IPsec, so the tunnel runs in userspace: a utun device carrying ESP over UDP or TCPT. Everything goes through native APIs instead of shelling out to external tools: `PF_ROUTE` sockets for routing, `SCDynamicStore` for split DNS, the Keychain for the password. I verified it against a live Check Point gateway.

The follow-ups were the less visible part. The root daemon now checks the credentials of whoever connects to its command socket, and after a crash it cleans up the DNS keys and routes the previous run left behind. Then came the menu-bar GUI with a WebKit login view, and DMG/PKG packaging with a launchd daemon.

[#227 backend](https://github.com/ancwrd1/snx-rs/pull/227) · [#229 hardening](https://github.com/ancwrd1/snx-rs/pull/229) · [#230 GUI](https://github.com/ancwrd1/snx-rs/pull/230) · [#231 packaging](https://github.com/ancwrd1/snx-rs/pull/231) · and the Apple `SIOC*` ioctl constants that were missing from the `libc` crate: [rust-lang/libc #5263](https://github.com/rust-lang/libc/pull/5263)

## x86-64 programs, compiled to ARM64 ahead of time

For [AnyPS5](https://github.com/boykopovar/AnyPS5) I'm building an offline compiler that turns x86-64 ELF programs into native ARM64 ones. The output carries no x86 interpreter, no JIT and no Rosetta dependency. Whatever the compiler can't qualify is rejected: there is no silent fallback.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/yabanana/yabanana/main/assets/aot-dark.svg" />
  <img src="https://raw.githubusercontent.com/yabanana/yabanana/main/assets/aot-light.svg" alt="One instruction through the compiler: x86-64 lea becomes an LLVM add, then an ARM64 add. No interpreter, JIT or Rosetta at run time." width="100%" />
</picture>

So far it compiles the SDK's `gpu_cube` sample and a PS5 homebrew port of DOOM, and compares the rendered frames pixel for pixel against reference captures. It is experimental and not merged: the design discussion is in [#1835](https://github.com/boykopovar/AnyPS5/pull/1835), the implementation in [#5021](https://github.com/boykopovar/AnyPS5/pull/5021).

Separately, 11 smaller PRs of mine are merged in AnyPS5: libkernel syscalls, shader recompiler fixes, macOS unwind contexts.

## A Metal 4 renderer for Apple silicon

<a href="https://github.com/yabanana/phosphor"><img align="right" width="360" src="https://raw.githubusercontent.com/yabanana/phosphor/main/docs/img/phosphor-showcase.jpg" alt="Phosphor's material grid rendered under a volumetric sky" /></a>

[Phosphor](https://github.com/yabanana/phosphor) is my renderer, written in C++20 and Metal Shading Language: GPU-driven mesh submission with a visibility buffer, ray-traced lighting and reflections, volumetric clouds.

Its test scenes exist to make every rendering change measurable. Full Sponza at 1080p stays within 16.67 ms GPU p95 on an M5 Max. I measured native MetalFX too, rejected it on quality, and shipped my own denoiser.

<br clear="right" />

## Smaller projects

- **[LENIA-3D](https://github.com/yabanana/LENIA-3D):** continuous cellular automata in 2D and 3D. FFT convolution, OpenMP, marching-cubes isosurfaces, and an automatic search that classifies what each set of parameters grows into. How much complexity fits in a few simple rules?
- **[Fildem](https://github.com/yabanana/Fildem):** my rewrite of the GNOME global menu for GNOME 48+. C/GObject core, session daemon, versioned D-Bus contracts, Shell extension, GTK4 HUD.
- **[ParallelWatorCA](https://github.com/yabanana/ParallelWatorCA):** a predator–prey cellular automaton on hybrid MPI + OpenMP.

## Not on GitHub

- **Sim-racing operations:** a Go/PostgreSQL backend for bookings and events, shared by independently branded web and mobile clients, with tenant isolation and background jobs.
- **Live telemetry:** a Go desktop app and a UDP-to-WebSocket relay for concurrent race streams, with deterministic replay for tests.
- **AI-assisted compliance** (in development): every proposed action traces back to its sources and permissions.

## How I work

**Understand the problem. Build a correct version. Measure it. Then improve it.**

When performance matters I want a measurement, a hypothesis, and a comparison that says whether the change helped. When something breaks I reduce it to a case I can reproduce, fix the cause, and run the original case again.

---

[Repositories](https://github.com/yabanana?tab=repositories) · [All upstream PRs](https://github.com/pulls?q=is%3Apr+author%3Ayabanana+-user%3Ayabanana)
