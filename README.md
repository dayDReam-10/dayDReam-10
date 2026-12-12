# dayDReam-10

CTF player · Android internals · Reverse engineering / Pwn

> Read the source. Follow the trace. Write it down.

CS student working the seam between the Android runtime and binary exploitation — Binder transactions, ELF loading, and the checks that decide whether a process is allowed to run. The notes are experiments and debugging sessions, recorded so the same question doesn't get answered twice.

## Scope

```text
current   ART internals · OLLVM devirtualization · anti-instrumentation
reading   binder transaction path · linker and .so load · PMU side channels
```

**Android runtime & IPC** — Binder C/S without the Java wrapper: hand-built `Parcel` payloads straight at `system_server`. Inline `svc` where libc gets in the way, `ioctl` as the physical convergence point. JNI dynamic and static registration, `ArtMethod` layout, `ClassLoader` and `InMemoryDexClassLoader`.

**Static analysis** — ELF structure, dynamic linking, GOT/PLT hijack, `.so` load and process memory maps. Unicorn emulation plus graph BFS to rebuild OLLVM flattened control flow.

**Instrumentation** — Frida down to `ArtMethod` replacement; ptrace, zygote injection, ELF infection through `DT_NEEDED`.

**Anti-instrumentation** — R^X paging, VT-x, shadow PFN. On the detection side: PMU counter anomalies, TLB shootdown latency, `mprotect` permission perturbation.

**Integrity & risk control** — APK Signature V1/V2/V3 block layout, anti-repacking, Janus; `readlinkat` and `fstat` against IO redirection. Fingerprinting across cloud handsets, multi-open sandboxes via path redirection, emulators via sensor and battery noise floor; decoy Java APIs against native-side collection. TEE boundary and Binder hijack.

**Vulnerability research** — Reproduced `CVE-2024-31317` (Zygote deserialization privesc) and `CVE-2026-43499`. LLM-agent assisted sample triage with zero-trust preprocessing against prompt injection.

## Stack

```text
languages   C/C++ · Python · ARM64 asm · Java · Go
tools       IDA Pro · Ghidra · Frida · Unicorn · GDB · x32dbg · D810
systems     Linux · Docker
```

## Repositories

| Repo | Contents |
| --- | --- |
| [CTF](https://github.com/dayDReam-10/CTF) | RE/Pwn writeups, Android notes, experiments with ELF loading and injection. |
| [Blog](https://github.com/dayDReam-10/Blog) | Source of dr-blog.top — technical notes and the occasional essay. |

## Notes

- [GhostLock: CVE-2026-43499](https://dr-blog.top/article.html?id=20260922) — Android kernel vulnerability analysis.
- [Unreal Engine 4 reverse engineering](https://dr-blog.top/article.html?id=20260923-ue4) — notes from an Android CTF challenge.
- [Environment detection & countermeasures](https://dr-blog.top/article.html?id=20260930-env-detection) — Frida, Root, Magisk, KernelSU.
- [ELF format & loading](https://dr-blog.top/article.html?id=20261005-elf-basics) — following the path from file to process.

---

[Blog ↗](https://dr-blog.top/) · [GitHub ↗](https://github.com/dayDReam-10)

两处配套清理：一是 `assets/terminal.svg` 现在已无引用，可以删除；二是原来的 3D 贡献日历由 `.github/workflows` 里的 `github-profile-3d-contrib` 定时生成，必须停用对应的 workflow，否则 `profile-3d-contrib/` 目录仍会每天提交。你只要让这个 commit 不停掉，仓库就会继续被自动向该目录提交内容。
