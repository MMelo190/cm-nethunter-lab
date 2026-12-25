# Bounded diagnostics / Diagnóstico limitado

**English summary.** Recovered records describe Android/root/chroot/package issues, but the release does not include a reproducible repair sequence. A future authorized session must first establish a matching backup and recovery path, then record each layer independently. Do not treat a script found in history as a validated procedure.

| Layer | Evidence to preserve in a future authorized session | Current limit |
|---|---|---|
| Android and boot | Build identity, reported boot properties and independent bootloader confirmation | POCO properties conflict with root/custom kernel narrative; Moto unlock is reported. |
| Root | Exact binary/path, exit status, persistence after reboot | POCO has historical root output; Moto alternate path is reported only. |
| Kali chroot | Release, mount table, entry/exit status and cleanup | Historical chroot descriptions are not a current successful test. |
| Package management | `dpkg --audit` and update logs before/after any intervention | Moto repair/update results lack primary output in the reviewed inventory. |
| Graphical/services | Service start status and authenticated local connection | KeX/SSH functionality is not homologated here. |
| Kernel modules | `uname -r`, exact versioned module tree, dependency metadata and load result | Installer synthetic copy tests do not prove Android module loading. |

No command in this checklist was executed for v0.1.0. See the [POCO study](../poco-x3-nfc-surya/README.md), [Moto study](../moto-g30-caprip/README.md) and [FIX analysis](../../research/INSTALLER-FIX.md).
