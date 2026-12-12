# Turnip — Mesa Turnip (Untuk Semua Adreno) yang mendukung, No Patch

Build otomatis driver Vulkan **Turnip** dari source Mesa **asli (tanpa patch)** untuk **Semua Adreno** yang mendukung,
memakai GitHub Actions. Mesa di-clone dari upstream, dikompilasi untuk Android ARM64 dengan Android NDK,
lalu dirilis otomatis ke tab **Releases**.

## Hasil build

| Item | Detail |
|---|---|
| File rilis | `turnip-v<versi>[-<tag>]-<commit>.zip` |
| Format | ZIP Adreno Tools (`libvulkan_freedreno.so` + `meta.json`) |
| Vulkan | 1.4 (patch versi dibaca dari header Mesa) |
| Android | API 35, minimal API 30 |
| Toolchain | Android NDK r29 (clang + lld), meson `release`, `-Dstrip=true` |
| Optimasi | `-O3 -march=armv8.2-a+crypto+fp16+dotprod -mtune=cortex-a78 -ffast-math` |

Bagian `<tag>` (mis. `devel`) diambil dari `VERSION` Mesa dan hanya muncul bila ada:
`27.0.0-devel` menjadi `turnip-v27.0.0-devel-25b1b40.zip`, sedangkan `26.1.2` menjadi
`turnip-v26.1.2-25b1b40.zip`.

## Cara build

1. Upload seluruh isi repo ini ke GitHub.
2. **Settings → Actions → General → Workflow permissions → Read and write**.
3. **Actions → Build Latest Mesa Turnip Driver (No Patch) → Run workflow**, lalu isi:
   - `mesa_ref`: branch, tag, atau commit Mesa (contoh: `main`, `26.0`, `mesa-26.0.0`). Default `main`.
4. Ambil file ZIP dari tab **Releases**.

## Cara pasang

Jangan diekstrak. Pasang file ZIP langsung lewat menu **GPU Driver** di emulator atau aplikasi
yang mendukung driver format Adreno Tools (Eden, Yuzu, Winlator Mod, dll).

## Catatan

- Tidak ada patch dan tidak ada paket `.tzst`; source Mesa dipakai apa adanya.
- Mesa harus sudah mendukung Adreno.
- Build ini eksperimental dan tidak didukung oleh Mesa upstream.
