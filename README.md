# kernel_6.12 — POCO M5 (rock) / MT6789

Bring-up 6.12 kernel untuk Xiaomi POCO M5 (codename `rock`, MT6789 / Helio G99),
berbasis tree MT6789 yang sudah ada di 6.12 GKI.

## Status

- [x] Repo + CI bootstrap
- [ ] Dump DTB + modules.load dari vendor_boot stok POCO M5
- [ ] Rebuild DTS rock (dtc 0 warning)
- [ ] Ganti DTS/dtsi + rename target di tree
- [ ] Build boot.img (Image.gz) + vendor_boot
- [ ] Vendor modules 6.12 (Wi-Fi, kamera, audio, charger)

## Basis

Tree acuan: `mmetem55/android_kernel_infinix_X6837`, branch `android16-6.12`.
Prosesor sama (MT6789), asal sama-sama dari 5.10, dan repo itu punya
`docs/PORTING.md` yang ditulis untuk board MT6789 lain.

Fork tree itu ke akun ini, lalu ubah input `tree_url` di workflow ke fork sendiri.

## Build

GitHub Actions: tab **Actions** → `build-6.12` → **Run workflow**.

Runner 16 GB memang di bawah plafon build ini (pahole/BTF peak ~14.4 GiB),
karena itu workflow menambah 16 GB swap dan membatasi job/RAM.
Build penuh tetap lebih cepat di mesin lokal dengan >= 18 GiB RAM.

## Jebakan yang sudah diketahui

| Hal | Kenapa penting |
|---|---|
| Clang 19.1.4 | versi lain = CRC symbol beda, semua modul menolak load tanpa pesan jelas |
| `Image.gz` | loader MTK menolak `Image` mentah diam-diam: layar hitam, tanpa pstore |
| Output di disk | build tree di tmpfs berebut RAM dengan ThinLTO linker |
| `LTO_CLANG_THIN` | sudah default di tree acuan; jangan diganti Full LTO |
| `--thinlto-jobs=4` | kalau `vmlinux.o` link kena OOM |

## Catatan penting

Kernel ini **tidak** kompatibel dengan vendor module 5.10. ROM yang mau memakainya
butuh sisi vendor 6.12 juga (driver MTK dibangun dari source) plus device tree ROM.
Tanpa itu kernel bisa boot tapi Wi-Fi, kamera, audio, dan charging tidak ada.
