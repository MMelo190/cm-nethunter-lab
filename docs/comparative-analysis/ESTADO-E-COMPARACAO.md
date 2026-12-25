# Cross-device evidence matrix / Matriz comparativa

**English summary.** The two recovered configurations differ in Android and kernel strings, but neither dataset establishes a complete current-device capability profile. The POCO has stronger historical root/Kali output; the Moto has app-presence output and reported chroot use. No external wireless feature is homologated by this release.

| Aspecto / Aspect | POCO X3 NFC (`surya`) | Moto G30 (`caprip`) |
|---|---|---|
| Arquitetura / architecture | ARM64, inventário / inventory | ARM64, inventário / inventory |
| Android | 16, COMPROVADO em registro | 12, COMPROVADO em registro |
| ROM | PixelOS RELATADO; versão exata NÃO COMPROVADA | Motorola original RELATADO |
| Kernel | `4.14.357-openela-Stormbreaker` observado | `4.19.157-perf+` observado; origem stock RELATADA |
| Root | saída de processo root e Magisk 30.7 observadas | app Magisk 30.7 observado; root alternativo RELATADO |
| NetHunter | app/módulo observados; Full RELATADO | app observado; Lite PARCIALMENTE COMPROVADO |
| Kali/chroot | Kali 2026.2 observado; chroot funcional histórico RELATADO | Kali 2026.3, Full ARM64 rootfs e chroot RELATADOS |
| Ambiente gráfico / desktop | KeX RELATADO | serviço gráfico NÃO COMPROVADO |
| USB/wireless | opções de kernel compiladas; ALFA monitor RELATADO; MT7612U não validado funcionalmente | adaptadores e monitor NÃO TESTADOS |
| Packet injection | NÃO COMPROVADO | NÃO TESTADO |
| Limite principal / main limit | ROM/boot e teste de adaptador sem validação independente | root/chroot e edição sem saída primária correspondente |

`CONFIG_*=y` is a **compiled capability**, a packaged driver is an **artifact**, an interface listing is **detection**, and a controlled successful test is an **experimental result**. None implies the next. A Full rootfs is userland content, distinct from the NetHunter Full device/kernel edition. Findings are historical; current device state is unknown. See [POCO](../poco-x3-nfc-surya/README.md), [Moto](../moto-g30-caprip/README.md), [wireless](../hardware/WIRELESS.md), and [method](../../evidence/sanitized/README.md).
