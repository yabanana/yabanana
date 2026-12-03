<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/yabanana/yabanana/main/assets/banner-layers-anim-dark.svg" />
  <img src="https://raw.githubusercontent.com/yabanana/yabanana/main/assets/banner-layers-anim-light.svg" alt="Daniele Giovane, systems and backend developer. C, C++, Rust, Go." width="100%" />
</picture>

**I like the layer underneath:** which instructions run, who owns the memory, where the time goes.

I'm Daniele, a systems and backend developer in Italy. I port software to platforms it wasn't written for, write compilers and renderers, and build backends that have to keep running. The method is always the same: understand the problem, build a correct version, measure it, then improve it.

## <img src="https://raw.githubusercontent.com/yabanana/yabanana/main/assets/icon-snx-rs.svg" width="22" height="22" align="absmiddle" alt="" /> snx-rs: a VPN client, ported to macOS

[snx-rs](https://github.com/ancwrd1/snx-rs) is an open-source Check Point VPN client for Linux and Windows. In July 2026 I added macOS: backend, hardening, GUI and packaging, merged within a week and verified against a live gateway.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/yabanana/yabanana/main/assets/snx-rs-anim-dark.svg" />
  <img src="https://raw.githubusercontent.com/yabanana/yabanana/main/assets/snx-rs-anim-light.svg" alt="snx-rs on macOS: menu-bar GUI, command socket with peer credential checks, root daemon, and a utun tunnel carrying ESP in userspace to the Check Point gateway." width="100%" />
</picture>

[#227 backend](https://github.com/ancwrd1/snx-rs/pull/227) · [#229 hardening](https://github.com/ancwrd1/snx-rs/pull/229) · [#230 GUI](https://github.com/ancwrd1/snx-rs/pull/230) · [#231 packaging](https://github.com/ancwrd1/snx-rs/pull/231)

## <img src="https://raw.githubusercontent.com/yabanana/yabanana/main/assets/icon-libc.svg" width="22" height="22" align="absmiddle" alt="" /> rust-lang/libc: the ioctl numbers Apple targets were missing

The port sets up its tunnel interface with `ioctl` requests such as `SIOCAIFADDR`. The `libc` crate didn't define them for Apple targets, so I added the public set from `<sys/sockio.h>` upstream. An ioctl number is not an arbitrary ID: it packs a direction, a struct size, a group and a command into 32 bits.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/yabanana/yabanana/main/assets/ioctl-anim-dark.svg" />
  <img src="https://raw.githubusercontent.com/yabanana/yabanana/main/assets/ioctl-anim-light.svg" alt="Bit layout of SIOCAIFADDR: direction IN, size of struct ifaliasreq (64), group 'i', command 26, giving 0x8040691a." width="100%" />
</picture>

That is why the PR also adds the header to `libc-test`: every constant is now compared with the value in Apple's SDK. Merged in a day as [#5263](https://github.com/rust-lang/libc/pull/5263).

## <img src="https://raw.githubusercontent.com/yabanana/yabanana/main/assets/icon-anyps5.svg" width="22" height="22" align="absmiddle" alt="" /> AnyPS5: x86-64 programs, compiled to ARM64 ahead of time

For [AnyPS5](https://github.com/boykopovar/AnyPS5) I'm building an offline compiler from x86-64 ELF to native ARM64. The rule that shapes it: every function either meets a checked contract and becomes native code, or the build fails. Nothing is translated at run time.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/yabanana/yabanana/main/assets/aot-anim-dark.svg" />
  <img src="https://raw.githubusercontent.com/yabanana/yabanana/main/assets/aot-anim-light.svg" alt="Pipeline: x86-64 ELF, instruction semantics, LLVM IR, ARM64 code plus native providers, native binary. A function whose contract is not met fails the build." width="100%" />
</picture>

So far it compiles the SDK's `gpu_cube` sample and a PS5 homebrew port of DOOM, and compares their frames pixel for pixel against reference captures. It is experimental and not merged: discussion in [#1835](https://github.com/boykopovar/AnyPS5/pull/1835), implementation in [#5021](https://github.com/boykopovar/AnyPS5/pull/5021). Separately, 11 smaller PRs of mine are merged there: libkernel syscalls, shader recompiler fixes, macOS unwind contexts.

## <img src="https://raw.githubusercontent.com/yabanana/yabanana/main/assets/icon-phosphor.svg" width="22" height="22" align="absmiddle" alt="" /> Phosphor: a Metal 4 renderer for Apple silicon

[Phosphor](https://github.com/yabanana/phosphor) is my renderer, in C++20 and Metal Shading Language: GPU-built draw lists, mesh shaders, a visibility buffer, ReSTIR lighting, ray-traced reflections, volumetric clouds. A scene with 1,024 lights takes about 8.5 ms of GPU time per frame at 720p on an M5 Max.

Every change has to show up in a reproducible bench. One example is the lighting denoiser, where neighbouring GPU threads were fetching almost the same inputs:

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/yabanana/yabanana/main/assets/denoiser-anim-dark.svg" />
  <img src="https://raw.githubusercontent.com/yabanana/yabanana/main/assets/denoiser-anim-light.svg" alt="A 16 by 8 thread group with a 5 by 5 stencil needs a 20 by 12 input footprint. Loading it once into threadgroup memory replaces 3,200 fetches with 240." width="100%" />
</picture>

## <img src="https://raw.githubusercontent.com/yabanana/yabanana/main/assets/icon-lenia.svg" width="22" height="22" align="absmiddle" alt="" /> LENIA-3D: artificial life, in three dimensions

[LENIA-3D](https://github.com/yabanana/LENIA-3D) is my C++17 engine for Lenia, a continuous cellular automaton where each cell reacts to a whole neighbourhood instead of its eight neighbours. In 3D that neighbourhood is a thick shell of cells, so the engine computes it in frequency space with FFTW and OpenMP.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/yabanana/yabanana/main/assets/lenia-anim-dark.svg" />
  <img src="https://raw.githubusercontent.com/yabanana/yabanana/main/assets/lenia-anim-light.svg" alt="One Lenia step: FFT of the field, multiply by each kernel in frequency space, inverse FFT, growth function, clip. The cost does not depend on the kernel radius." width="100%" />
</picture>

## <img src="https://raw.githubusercontent.com/yabanana/yabanana/main/assets/icon-also.svg" width="22" height="22" align="absmiddle" alt="" /> Also

- **[Fildem](https://github.com/yabanana/Fildem):** my rewrite of the GNOME global menu for GNOME 48+. C/GObject core, session daemon, versioned D-Bus contracts, Shell extension, GTK4 HUD.
- **[ParallelWatorCA](https://github.com/yabanana/ParallelWatorCA):** a predator–prey cellular automaton on hybrid MPI + OpenMP.
- **Not on GitHub:** a Go/PostgreSQL platform that runs sim-racing venues, live race telemetry over UDP and WebSocket, and an AI-assisted compliance tool in development.

---

[Repositories](https://github.com/yabanana?tab=repositories) · [All upstream PRs](https://github.com/pulls?q=is%3Apr+author%3Ayabanana+-user%3Ayabanana)
