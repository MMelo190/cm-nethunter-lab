# Motorola Moto G30 (`caprip`)

**English summary.** A recovered ADB inventory shows Android 12, kernel string `4.19.157-perf+`, Magisk app 30.7 and NetHunter app 2026.2. Root through an alternate path, Kali 2026.3, chroot operation and a Full ARM64 rootfs are historical reports without the corresponding primary output in the reviewed inventory. The stock-kernel / NetHunter Lite distinction remains essential.

| Item | Classification | Basis and limit |
|---|---|---|
| Device, Android 12, kernel string | COMPROVADO in recovered output | `INVENTARIO-MOTO-G30-20261210-230700`; no new inspection. |
| Original Motorola firmware and unlocked bootloader | RELATADO | Retrospective account; original image and independent unlock proof absent here. |
| Magisk 30.7 | COMPROVADO for app presence | Automatic `su` through PATH returned 127; alternate root path was reported but output was not in the reviewed package. |
| Original kernel retained | PARCIALMENTE COMPROVADO | `4.19.157-perf+` observed; exact binary provenance unverified. |
| NetHunter Lite | PARCIALMENTE COMPROVADO | NetHunter app observed; installation edition and end-to-end operation not independently captured. |
| Full ARM64 rootfs / Kali 2026.3 / chroot | RELATADO | No corresponding primary command output in the reviewed inventory. |
| Package-manager repair/update, graphical session and services | RELATADO or NÃO COMPROVADO | Prior narratives mention them; no reproducible before/after log or service test is included. |
| External wireless functions | NÃO TESTADO | No adapter validation in this release. |

The NetHunter **Lite** edition is a rooted Android deployment without a NetHunter-specific kernel. A **Full rootfs** or `kali-nethunter-full` metapackage describes Kali userland contents; it does not turn a stock kernel into NetHunter Full or prove wireless capabilities. [Upstream edition definitions](https://www.kali.org/docs/nethunter/).

For future authorized diagnosis, capture separately the root method and exit code, `uname -r`, Kali release inside the chroot, `dpkg --audit` output, mount state, graphical service status and restart behavior. No such session was performed here.

Source identifiers: `INVENTARIO-MOTO-G30-20261210-230700`, `CODEX-NETHUNTER-001/002/003`, `CLAUDE-NETHUNTER-001`, and the retrospective `02_Moto_G30_NetHunter.pdf` in the private archive. See [method](../../evidence/sanitized/README.md) and [comparison](../comparative-analysis/ESTADO-E-COMPARACAO.md).
