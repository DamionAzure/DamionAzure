![I build developer tools and low-level systems](./assets/raycaster.svg)

[**Portfolio**](https://portfolio-site-gilt-psi-36.vercel.app/) · [**LinkedIn**](https://www.linkedin.com/in/ezekiel-johan-baloloy-0a88932a4/)

Mostly Rust and C: slide editors, graphics libraries, shared-memory messaging and the tools around them. The banner is a loop of the raycaster on my portfolio, where you can drive it yourself.

## About Me

I'm a programmer who likes to experiment and explore things that are weird, less trodden, or otherwise general but made specific. I enjoy learning about new approaches in tech, and I often build things simply because something piqued my interest.

- Most of my recent work is in **Rust** and **C**, with **TypeScript** for web and app front ends
- I like building the pieces underneath things: IPC, storage, parsers, renderers
- I care about tests, documented ABIs, and being upfront about what works and what doesn't
- Side projects include a terminal raycasting engine

## Tech Stack

![Rust](https://img.shields.io/badge/Rust-000000?style=flat-square&logo=rust&logoColor=white)
![C](https://img.shields.io/badge/C-A8B9CC?style=flat-square&logo=c&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![C#](https://img.shields.io/badge/C%23-512BD4?style=flat-square&logo=dotnet&logoColor=white)
![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![Tauri](https://img.shields.io/badge/Tauri-24C8D8?style=flat-square&logo=tauri&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)
![CMake](https://img.shields.io/badge/CMake-064F8C?style=flat-square&logo=cmake&logoColor=white)
![Vercel](https://img.shields.io/badge/Vercel-000000?style=flat-square&logo=vercel&logoColor=white)

## Projects

### ITSD

<sub><b>Stack:</b> Tauri, TypeScript · <b>Runs on:</b> Desktop, offline · <b>Status:</b> Released, signed updates</sub>

<img src="./assets/itsd.svg" width="640" alt="A text deck on the left becomes a slide with live code output on the right">

Interactive Tauri Slide Decks. A slide editor built around a plain text file. You write Markdown, the slide appears beside it, and anything that can be run or clicked stays live while you present.

- Each deck is one `.itsd` file, so it works in any editor and diffs cleanly in git.
- Code blocks run on your machine and show their output on the slide.

<details>
<summary>More details</summary>

- Runs can become trace slides: bars, grids, trees or step lists.
- Presenter view, a visual editor that writes positions back to the text, and a built-in wiki.
- Works offline, with no account.

</details>

[**Download and release notes**](https://itsd-updates-gamma.vercel.app/) · [Full README](https://github.com/DamionAzure/ITSD#readme) · [Source](https://github.com/DamionAzure/ITSD)

### lo-suite

<sub><b>Stack:</b> Rust, wgpu, Ratatui, QuickJS · <b>Runs on:</b> Terminal, and GPU via Vulkan, Metal or DX12 · <b>Licence:</b> Apache-2.0 · <b>Status:</b> Released, tested. Not actively maintained, but one of my major projects</sub>

<img src="./assets/lo-suite.svg" width="640" alt="Diagram: vexlo depends on weblo-js, stolo and cstlo; weblo-js depends on weblo; texlo stands alone">

A family of small, mostly dependency-light Rust libraries for graphics and app making, from terminal apps to GPU-drawn apps and the pieces underneath them. Each project has its own tests.

- **vexlo** draws Ratatui on the GPU, with an overlay for mixed font sizes, alpha and smooth motion.
- **weblo** is a from-scratch HTML and CSS parser with a JS lexer, in pure Rust. **weblo-js** adds QuickJS to run a page's scripts without a browser.

<details>
<summary>More details</summary>

- **cstlo** is a Wolfenstein 3D-style raycasting engine for the terminal, with demo games and a sprite editor.
- **texlo** is a terminal shell that hosts plugins and shares live state across terminals.
- **stolo** is a tiny persistent key-value store shaped like `localStorage`.

</details>

[**Source**](https://github.com/DamionAzure/lo-suite) · [Full README](https://github.com/DamionAzure/lo-suite#readme)

> Paired projects: Wakebouy is the monitor and test tool for ADS, and needs it to run

### ADS

<sub><b>Stack:</b> C, Python bindings, CMake · <b>Runs on:</b> Linux tested, Windows partly · <b>ABI:</b> Version 4, checked on attach · <b>Status:</b> Works, tested, not my current focus</sub>

<img src="./assets/ads.svg" width="640" alt="Two programs, one in C and one in Python, exchange messages through a grid of shared-memory addresses">

Agnostic Data Space. A message-passing library over shared memory, so programs written in different languages can talk to each other on one machine with no server in between. Any language that can load a shared library can use it.

- Every message goes to one of 65,536 addresses, each with a one-byte status flag.
- Median C-to-C round trip is about 2.2 µs on a 2-core VM.

<details>
<summary>More details</summary>

- Regions refuse to attach if the other side's ABI version or struct layout differs.
- Tested with gcc and clang builds, ASan, UBSan and TSan in CI.

</details>

[**Source**](https://github.com/DamionAzure/ADS) · [Full README](https://github.com/DamionAzure/ADS#readme)

### Wakebouy

<sub><b>Stack:</b> C, Python, HTML and JavaScript · <b>Depends on:</b> ADS (libads and its header) · <b>Status:</b> In development, follows ADS changes</sub>

<img src="./assets/wakebouy.svg" width="640" alt="A bar chart of events per second next to a scrolling log of message events">

The monitoring and testing companion for ADS. It reads the real event records ADS writes, so you can watch traffic, check it and benchmark it, with nothing simulated.

- A live browser dashboard with events per second, a scrolling event log and a region picker.
- A terminal capture tool, "tcpdump for ADS", that attaches to one region.

<details>
<summary>More details</summary>

- Hash-chained logs and a verifier script that make accidental corruption detectable.
- Traffic generators and benchmark scripts for concurrency sweeps.

</details>

[**Source**](https://github.com/DamionAzure/Wakebouy) · [Full README](https://github.com/DamionAzure/Wakebouy#readme) · [Needs ADS](https://github.com/DamionAzure/ADS)

### SINEV

<sub><b>Stack:</b> Rust, C client · <b>Depends on:</b> ADS (ABI 4) · <b>Runs on:</b> Linux and Windows, tested in CI · <b>Status:</b> Works, not actively maintained</sub>

<img src="./assets/sinev.svg" width="640" alt="SINEV reads an encrypted store and serves environment groups over ADS to a program holding a token">

SINEV Is Not Environment Variables. Encrypted groups of environment variables, served over ADS to token holders. A small application built to explore what ADS can do.

- `sinev run` starts a program with variables from one or more groups, and starts nothing unless every group is granted.
- It trusts every process running under the same OS user, and requests cross shared memory unencrypted.

<details>
<summary>More details</summary>

- Three previous versions of each group are kept, with a command to undo the last change.
- A C client is included.

</details>

[**Source**](https://github.com/DamionAzure/SINEV) · [Full README](https://github.com/DamionAzure/SINEV#readme)

### VarLed

<sub><b>Stack:</b> C, Python bindings, CMake · <b>Runs on:</b> Linux tested, Windows partly · <b>Status:</b> Works, not actively developed</sub>

<img src="./assets/varled.svg" width="640" alt="Programs in C, Python and Rust read and write the same table of named variables">

Variable Ledger. A shared-memory variable store with no background daemon. Processes written in different languages register named variables and read and write each other's values.

- 65,536 variables, each in a 64-byte slot, with lock-free reads and compare-and-swap writes.
- Strings and bytes live in a shared arena, 1 GB reserved by default.

<details>
<summary>More details</summary>

- Storage only. Messaging is ADS's job, and an optional bridge connects the two.
- Clients in C and Python, with Rust and Java also described in its README.

</details>

[**Source**](https://github.com/DamionAzure/VarLed) · [Full README](https://github.com/DamionAzure/VarLed#readme)

### Huk

<sub><b>Stack:</b> Rust · <b>Runs on:</b> Windows command line · <b>Licence:</b> Apache-2.0 · <b>Status:</b> Released, tested. Not actively maintained, but one of my major projects</sub>

<img src="./assets/huk.svg" width="640" alt="Tools from several toolchain folders gather into one shims folder, which is the only entry on PATH">

Collects executables from separate toolchain folders such as MSYS2, LLVM and MSVC into one shim directory, so you add one folder to your `PATH` instead of many.

- Namespaced shims keep same-named tools from different toolchains from colliding.
- `huk get` installs tools from winget, scoop, cargo, npm and others into its own folder.
- A `doctor` command checks and repairs the setup.

[**Source**](https://github.com/DamionAzure/Huk) · [Full README](https://github.com/DamionAzure/Huk#readme)

---

<div align="center">

*Thanks for stopping by. Feel free to explore my repos.*

</div>
