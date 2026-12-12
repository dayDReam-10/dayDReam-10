# dayDReam-10

**Reverse Engineering · Android Internals · Pwn**

![Read the source. Follow the trace. Write it down.](https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=500&size=18&duration=2800&pause=1300&color=58A6FF&vCenter=true&width=640&height=36&lines=Read+the+source.;Follow+the+trace.;Write+it+down.)

I'm a university student studying binary security, with a focus on Android internals and native code. I follow execution across Java, JNI, native libraries, and system interfaces, then test my understanding through debugging, small tools, and reproducible experiments.

My notes document the evidence, failed assumptions, and details needed to reproduce the result.

## Research focus

- **Android internals** — Binder transactions and Parcel construction, JNI registration, ART method structures, ClassLoader behavior, and in-memory DEX loading.
- **Native binaries** — ARM64 assembly, ELF loading and relocation, dynamic linking, GOT/PLT, process memory mappings, and direct system calls.
- **Program analysis** — Static analysis, Frida instrumentation, Unicorn emulation, and OLLVM control-flow recovery.
- **Injection & runtime integrity** — Studying ptrace and Zygote injection paths, ART method redirection, APK signing structures, and environment detection.
- **Hook detection** — Exploring memory-permission checks, virtualization-assisted hooks, and microarchitectural signals; testing what each technique can actually observe.
- **Vulnerability research & tooling** — Android vulnerability reproduction, CTF RE/Pwn, and LLM-assisted binary analysis with explicit trust boundaries for untrusted input.

## Projects & notes

| Repository | Focus |
| --- | --- |
| [CTF](https://github.com/dayDReam-10/CTF) | RE/Pwn writeups, Android research notes, and experiments with ELF loading, injection, and runtime behavior. |
| [Blog](https://github.com/dayDReam-10/Blog) | Source for my personal blog and technical writing. |

## Selected writing

- [GhostLock: CVE-2026-43499](https://dr-blog.top/article.html?id=20260922) — Android kernel vulnerability analysis.
- [Unreal Engine 4 reverse engineering](https://dr-blog.top/article.html?id=20260923-ue4) — Notes from an Android CTF challenge.
- [Environment detection & countermeasures](https://dr-blog.top/article.html?id=20260930-env-detection) — Frida, Root, Magisk, and KernelSU.
- [ELF format & loading](https://dr-blog.top/article.html?id=20261005-elf-basics) — Following a binary from file layout to process memory.

## Toolkit

**Languages:** C/C++, Python, Java, Go, ARM64 assembly  
**Analysis & debugging:** IDA Pro, Ghidra, GDB, Frida, Unicorn, D810

## Activity

[![GitHub contribution calendar](https://ghchart.rshah.org/58a6ff/dayDReam-10)](https://github.com/dayDReam-10)

---

[Blog ↗](https://dr-blog.top/) · [GitHub ↗](https://github.com/dayDReam-10)
