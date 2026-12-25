# Wireless compatibility / Compatibilidade wireless

**English summary.** A historical ALFA report describes a passive scan, but the primary CSV/log and the adapter chipset/driver identification were unavailable in the reviewed archive. This is derived evidence of a reported session, not independent validation of monitor mode or packet injection. No third-party network identifiers are published.

| Observation | Classification | Limit |
|---|---|---|
| POCO `CONFIG_MT76x2U=y` | COMPROVADO as reviewed kernel configuration | Compiled support does not show an attached MT7612U adapter working. |
| ALFA passive scan | RELATADO in a derived PDF | Primary CSV/log absent; adapter model/driver not established. |
| Internal vs external interface behavior | NÃO COMPROVADO | No paired interface/driver outputs in the public evidence. |
| Monitor mode | PARCIALMENTE COMPROVADO as historical report | No repeatable, redacted primary session for this release. |
| Packet injection or credential capture | NÃO COMPROVADO | Manuals and commands are not results. |
| Moto G30 wireless adapters | NÃO TESTADO | No validation included. |

An earlier compatibility note claiming no MT76x2U support is superseded **only as a statement about compiled configuration** by the later inventory review. This does not prove functional compatibility. The historical PDF contains third-party network details and stays private. Its aggregate channel counts were reviewed previously; they are omitted here to minimize contextual reidentification. Future work requires an owned/authorized lab, adapter and driver identification, redacted primary output, and separate recording of detection, monitor mode and any further capability. Source identifiers: `CODEX-NETHUNTER-003/ANALISE-WIRELESS-SANITIZADA-003.md`, `MATRIZ-CAPACIDADES-003.csv`, and private ALFA report. See [evidence method](../../evidence/sanitized/README.md).
