# Dokumentasi / Template Disparpora

Aplikasi Android native (Kotlin + Jetpack Compose) untuk membuat postingan kolase
foto kegiatan dinas Disparpora, canvas 1080 x 1350 (rasio 4:5), ekspor PNG/JPG.

Nama awal aplikasi: **Dokumentasi Disparpora**. Nama baru: **Template Disparpora**
(package tetap `com.disparpora.dokumentasi`).

## Baca dulu

**[Riwayat perubahan lengkap](docs/RIWAYAT-PERUBAHAN.md)** — rincian semua yang sudah
dilakukan: versi 1, PRD v2, desain UI, dua versi pembanding (Voyager vs Google AI Studio),
audit, build V2-2 kolase, status terakhir, dan yang belum selesai.

## Isi repo ini

Repo ini hanya berisi workflow build GitHub Actions
(`.github/workflows/build-apk.yml`). Kode sumber aplikasi ada di ZIP proyek yang
diunduh workflow saat build, bukan di repo ini.

## Cara build APK

1. Pastikan URL ZIP proyek di `.github/workflows/build-apk.yml` masih aktif.
2. Buka tab **Actions** → **Build Dokumentasi APK** → **Run workflow**.
3. Workflow mengunduh ZIP proyek, memasang JDK 17 + Android SDK
   (platform android-34, build-tools 34.0.0), lalu menjalankan `./gradlew assembleDebug`.
4. Unduh artifact `dokumentasi-apk`, ekstrak, pasang `app-debug.apk` di HP.

## Status terakhir

- APK V2-2 kolase (21 MB, versionCode 2) berhasil di-build 5 Desember 2026,
  menunggu hasil tes di HP.
- Fitur video (MP4, timeline, subtitle) masih rencana di PRD, belum ditulis kodenya.
- Detail lengkap ada di [docs/RIWAYAT-PERUBAHAN.md](docs/RIWAYAT-PERUBAHAN.md).
