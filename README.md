<p align="center">
  <strong>Senior Software Engineer</strong><br>
  Systems · Android internals · Rust · Mobile
</p>

<p align="center">
  <a href="https://github.com/Samidarex/bolide">Bolide</a> ·
  <a href="https://www.linkedin.com/in/marcel-prodan-926054224/">LinkedIn</a>
</p>

---

I build mobile apps and the low-level tooling underneath them. I like going below the framework: how the build pipeline, the runtime and the OS actually work, and where the time goes. My language of choice for that is **Rust**.

## Low-level focus

- **Android internals:** ART and Dalvik bytecode, DEX layout, D8/R8, APK and AAB structure, v2/v3 signing, ART class redefinition, zygote and app startup
- **Linux and the kernel side:** cgroups v2, namespaces and sandboxing, ELF and the 16 KB page-size change, page cache and I/O behaviour
- **Performance engineering:** profiling down to per-thread CPU, JIT warm-up cost, memory budgets for 4 GiB machines, reproducible benchmarks
- **Build systems:** Gradle and AGP internals, content-addressed caching, incremental compilation, byte-for-byte reproducibility

## Building now: Bolide

**Develop more. Build faster.**

Android developers spend minutes waiting for builds after one-line changes. [Bolide](https://github.com/Samidarex/bolide) is a Rust build engine that rebuilds only what you changed, proves the output is byte-identical to Gradle, and hands back to Gradle whenever it can't prove that.

- **Early pilot:** one string changed, signed release APK in **1.4 s instead of 135 s**
- **Debug edits:** 0.3 s instead of 1.8 s, with about 27x less CPU
- **Covers** Kotlin, React Native, Flutter and .NET MAUI, with tools for AI coding agents

*Research preview, open source soon. Every number comes from a reproducible benchmark.*

## What I've used in production

| Area | Stack |
| :--- | :--- |
| **Mobile** | Android · Xamarin / Xamarin Native · .NET for iOS |
| **Web** | TypeScript · React · Vue |
| **Backend & data** | .NET · MongoDB · Realm |
| **Cloud & infrastructure** | Azure Functions · Terraform |
