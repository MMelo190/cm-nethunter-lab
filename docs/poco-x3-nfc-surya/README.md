# POCO X3 NFC (`surya`)

**English summary.** A recovered ADB inventory records Android 16, a `4.14.357-openela-Stormbreaker` kernel string, Magisk 30.7, root process output, Kali 2026.2 and a NetHunter app/module. This supports a historical environment record, not a current-device certification. PixelOS build identity, installation sequence, boot state and external wireless functions remain unresolved.

| Item | Classification | Basis and limit |
|---|---|---|
| Device and architecture | COMPROVADO in recovered inventory | POCO X3 NFC / surya; ARM64 inventory. No new inspection. |
| Original firmware, backup, unlock and MIUI → PixelOS migration | RELATADO | Retrospective academic account; original firmware, backup image and complete command sequence were not recovered for this release. |
| Android 16 and Stormbreaker kernel string | COMPROVADO in recovered output | December inventory; exact installed package and kernel provenance are not independently established. |
| PixelOS exact build | NÃO COMPROVADO | Historical description and artifact names; version property empty in inventory. |
| Magisk 30.7 and root output | COMPROVADO in recovered output | Does not prove persistence after reboot or current status. |
| NetHunter Full, chroot, KeX, SSH | PARCIALMENTE COMPROVADO | App/module and Kali version appear in inventory; Full edition and working services are mainly historical reports. |
| Wireless kernel options | COMPROVADO as compiled configuration only | `CONFIG_MT76x2U=y` and mac80211-related options reported in inventory review; no functional adapter validation follows. |
| External ALFA monitor mode | RELATADO | Derived passive-scan report lacks primary CSV/log and chipset/driver identification. |
| Packet injection | NÃO COMPROVADO | No successful test output. |

Boot properties were reported as `green/locked` alongside a custom kernel string and root. This divergence prevents a firm conclusion about physical bootloader state. A historical `kali-fixed` shell file describes chroot mounts, but file presence alone does not prove successful execution or a safe recovery procedure.

**Defensive diagnostic method for a future authorized session:** record a dated device/build identity, kernel string and configuration, root result, NetHunter edition, Kali release, chroot mount state and service status separately; then preserve redacted output and hashes. Firmware matching, verified backups and recovery paths must be established before any device modification. This document is not a flashing guide.

Source identifiers: `INVENTARIO-POCO-20261210-230055`, `INVENTARIO--20261210-225353`, `CODEX-NETHUNTER-001/002/003`, `CLAUDE-NETHUNTER-001`, and the retrospective `01_POCO_X3_NetHunter.pdf` in the private archive. See [method](../../evidence/sanitized/README.md) and [comparison](../comparative-analysis/ESTADO-E-COMPARACAO.md).
