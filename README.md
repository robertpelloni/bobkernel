# bobkernel

**bobkernel — the kernels — the kernel layer itself category library** of the b[lib] family.

Status: **STAGING (2026-12-18)** — repository created and reference submodules
pinned under Robert's Dec 18, 2026 direction. No combining work has been
done; it follows the stabilization gate (library/tooling/language first).

One category library per domain, each combining that category's major
libraries as pinned reference submodules — these become "the libs for the
other software eventually": the standard library layer the rest of the stack
(btk/bobui, blang, bobwm, bobos) builds on. Registry:
`~/workspace/explorer-os-split/SPLIT-REGISTRY.md`, §8. Build instructions:
[BUILDER-PROMPT.md](BUILDER-PROMPT.md).

## Reference submodules (`libs/`)

| Path | Source | Pin |
|---|---|---|
| libs/freertos-kernel | FreeRTOS/FreeRTOS-Kernel | c47de1b5fa835d94dca33d393ff0cd9a24fa4945 |
| libs/zephyr | zephyrproject-rtos/zephyr | d88c6c5eb88d7e9d1331e6f084a5980e4150615f |
| libs/riot | RIOT-OS/RIOT | 766adc70ec749f0bfb0f656fee129560967e66bf |

Boundary (registry §8.7): bobos holds WHOLE OS projects; bobkernel is the kernel layer itself. The two biggest kernel references — Linux (torvalds/linux) and seL4 — already sit in bobos (refs/linux, refs/sel4) and are cross-referenced here, NOT duplicated. Pinned here are the kernel-layer projects not in bobos: FreeRTOS-Kernel, Zephyr, RIOT.
