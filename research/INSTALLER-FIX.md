# Installer variant and module layout / Variante FIX

**English summary.** Static comparison of a recovered original `update-magisk` script and a local variant called FIX identified one effective change in `push_modules()`. A GNU `cp` synthetic test showed that the changed copy can pass a shallow directory check while placing modules at a path without the kernel-version layer. This does not establish behavior on Android or authorship of the variant.

The original and variant files remain in the private archive. Original copies match one another (SHA-256 `D6FC3C050683F75E802E0F3C3ED2354E60A6B2D051192F5AB406ED4ECFFA2828`); FIX SHA-256 is `084EF7578EF8128A1260783D37A97CC60596A9EB7D3DF4FFE882D41B941681D3`. These hashes identify the analyzed bytes, not their origin or right to redistribute them. No code or diff is included here.

The original copy attempts to read a `lib` child beneath `$NHMODULES_DIR`; the recovered package inventory instead lists module files directly beneath the version directory. The FIX creates a parent `lib` directory and copies the version directory toward a `modules` destination. With an **absent** destination, the synthetic GNU `cp` result placed files immediately inside `modules/`, without `modules/<kernel-version>/`; with a **pre-existing** destination, the version layer appeared. The script's directory-existence check alone could accept the first layout. Prior removal of its module path makes that case plausible, but the actual Magisk/BusyBox environment was not reproduced.

| Claim | Status |
|---|---|
| Two originals identical and one effective variant change | COMPROVADO by static comparison and hashes |
| Two GNU `cp` destination cases | COMPROVADO as prior synthetic test, not Android test |
| Correct installed module tree and successful module loading | NÃO COMPROVADO |
| FIX independently solved the original installation problem | NÃO COMPROVADO |
| FIX authorship | NÃO COMPROVADO |

Other limits: `$NHMODULES_DIR` selection may be ambiguous, existing destination files may remain, individual copy status is not established as a robust install check, and no test demonstrates `vermagic`, driver compatibility, `modprobe`, chroot behavior or persistence. The variant is neither universal nor upstream endorsed. Sources: private `CODEX-NETHUNTER-003/ANALISE-TECNICA-FIX-003.md`, `CLAUDE-NETHUNTER-002/REVISAO-INDEPENDENTE-FIX-002.md`, original and variant hashes; [Magisk guides](https://topjohnwu.github.io/Magisk/guides.html) and [Linux external modules](https://www.kernel.org/doc/html/latest/kbuild/modules.html). Diff publication awaits separate provenance and license review.
