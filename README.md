# CM NetHunter Lab

Independent mobile security research by **Marcelo de Melo — CM CyberOps**. This initial research release documents recovered evidence for the POCO X3 NFC (`surya`) and Motorola Moto G30 (`caprip`), with explicit limits on what was actually observed. It is not an official Kali Linux or Kali NetHunter distribution, certification, or institutional partnership.

The work concerns devices and networks owned by the researcher or used with explicit authorization. No phone or network was tested for this release. Original device captures, installers, firmware, ROMs, boot images, and private research records are excluded.

## Read the studies

| Topic | English technical summary and detailed record |
|---|---|
| POCO X3 NFC | [Device study](docs/poco-x3-nfc-surya/README.md) |
| Moto G30 | [Device study](docs/moto-g30-caprip/README.md) |
| Cross-device comparison | [Evidence matrix](docs/comparative-analysis/ESTADO-E-COMPARACAO.md) |
| Installer variant | [FIX analysis](research/INSTALLER-FIX.md) |
| Wireless | [Compatibility assessment](docs/hardware/WIRELESS.md) |
| Evidence method | [Classification and provenance](evidence/sanitized/README.md) |
| Troubleshooting | [Bounded diagnostic checklist](docs/troubleshooting/README.md) |

[Português brasileiro](README.pt-BR.md) · [References and upstream attribution](docs/references/REFERENCIAS.md) · [Known limitations and roadmap](CHANGELOG.md) · [Security](SECURITY.md)

**Evidence terms:** COMPROVADO means supported by an identified recovered record, not newly reproduced; PARCIALMENTE COMPROVADO means only some elements are supported; RELATADO is a historical assertion without sufficient primary output; HIPÓTESE is an interpretation to test; NÃO COMPROVADO lacks evidence; NÃO TESTADO was outside this release. Kernel configuration, packaged files, detected interfaces, and experimentally demonstrated functions are separate claims.

The original CM CyberOps prose has the limited rights statement in [LICENSE](LICENSE). Third-party components remain under their own terms; none is redistributed here.
