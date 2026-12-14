# Riwayat Perubahan — Dokumentasi / Template Disparpora

Dokumen ini merinci semua yang sudah dilakukan pada aplikasi ini, supaya siapa pun
(termasuk Feo) bisa melihat perubahan apa saja yang pernah dibuat, keputusan apa
yang diambil, dan apa yang belum selesai. Terakhir diperbarui: 14 Desember 2026.

> Catatan jujur soal isi repo: repo GitHub ini **hanya berisi workflow build**
> (`.github/workflows/build-apk.yml`). Kode sumber aplikasi tidak disimpan di repo,
> melainkan di ZIP proyek yang diunduh workflow saat build. Rincian kode di bawah
> berasal dari folder proyek lokal dan catatan pengerjaan, bukan dari isi repo.

## Ringkasan aplikasi

- Nama awal: **Dokumentasi Disparpora**. Nama baru sejak rencana v2: **Template Disparpora**
  (nama hanya label; package tetap `com.disparpora.dokumentasi` supaya data lama tidak hilang).
- Aplikasi Android native: Kotlin + Jetpack Compose, Material 3, pola MVVM + StateFlow.
- compileSdk 34, targetSdk 34, minSdk 26.
- Fungsi: membuat postingan kolase foto kegiatan dinas, canvas 1080 x 1350 (rasio 4:5),
  ekspor PNG atau JPG kualitas 100.
- Tanpa internet di dalam aplikasi, tanpa root, tanpa ADB. Foto dibaca lewat Photo Picker.

## Versi 1 — kolase dasar (sebelum 5 Desember 2026)

Yang sudah ada dan terbukti jalan:

- 1 template kolase foto 1080x1350 dengan 5 slot foto tetap.
- Tulisan "Dokumentasi", judul kegiatan, tanggal (DatePicker bahasa Indonesia), lokasi.
- Tap slot untuk memilih foto dari galeri, zoom dan drag foto di dalam slot.
- Bottom sheet untuk edit teks, tombol Simpan, Bagikan, Reset.
- Draft tersimpan otomatis (DataStore). Kalau foto dihapus dari galeri, slot kembali ke placeholder.
- Satu renderer Canvas untuk preview DAN ekspor, jadi hasil preview identik dengan hasil ekspor.
- Posisi/ukuran semua elemen diatur dari satu file konfigurasi (`TemplateConfig.kt`).
- Aset terpasang: `background_template.png` 1080x1350 (background + header + footer +
  ikon kalender/lokasi), placeholder slot, dan font Amsterdam One, Raleway Bold,
  Raleway ExtraBold, Raleway Regular, Source Code Pro.
- Struktur kode: `MainActivity.kt` (UI), `EditorViewModel.kt` (logika + draft),
  `TemplateRenderer.kt` (render), `ProjectStore.kt` (data proyek), `TemplateConfig.kt` (konfigurasi).

Kelemahan v1 yang ditemukan saat audit 5 Desember 2026:

- Kontras emas `#F5B820` di atas putih hanya 1,79:1 (gagal standar 4,5:1).
- Tombol +/- slider hanya 40dp (di bawah standar sentuh 44-48dp).
- Hanya portrait, belum ada layout landscape/tablet.
- Tes otomatis 0, tidak ada pelaporan crash.
- Auto-save/render tiap perubahan tanpa debounce.
- `background_template.png` 1,2 MB belum dikonversi ke WebP.

## 26 Oktober 2026 — repo dan workflow build dibuat

Commit di repo ini (semua di hari yang sama):

1. `Create build-apk.yml` — workflow GitHub Actions pertama.
2. Lima commit `Update build-apk.yml` — perbaikan bertahap sampai workflow jalan.

Cara build yang dipakai sejak itu (karena build Gradle lokal tidak jalan di komputer Voyager):

1. Workflow dijalankan manual dari tab Actions (workflow_dispatch).
2. Workflow mengunduh ZIP proyek dari URL yang tertulis di workflow, lalu mengekstraknya.
3. Pasang JDK 17 (Temurin) dan Android SDK manual (platform android-34, build-tools 34.0.0).
4. Jalankan `./gradlew assembleDebug` di folder proyek.
5. APK diunggah sebagai artifact `dokumentasi-apk`, tersimpan 7 hari.

## 3-4 Desember 2026 — PRD v2 dirancang

Adit meminta aplikasi diperbaiki dan diganti nama jadi **Template Disparpora**, dengan
dua fungsi utama. PRD v2 ditulis dan disetujui Adit ("Setuju, lanjut ke desain UI").

Isi rencana v2:

1. **Template Video** — ekspor MP4 langsung dari aplikasi (bukan hanya frame PNG untuk CapCut).
   - Awalnya dua format: Video Rapat 16:9 (1920x1080) dan Story 9:16 (1080x1920).
     **Keputusan berikutnya: 16:9 dibuang, cukup 9:16 saja.**
   - 1080p 30fps H.264/AAC, maksimal 60 detik, opsi 720p di tahap akhir.
   - Template dari file PNG transparan yang diimpor Adit.
   - Timeline ala CapCut versi sederhana, 3 track: video/foto, musik, frame/teks.
     Geser urutan, tarik ujung untuk trim, Split/Hapus/Duplikat, playhead, zoom timeline.
     Tanpa keyframe, kurva kecepatan, atau efek per klip.
   - Auto Best Cut: jujur bukan AI — potong bagian hitam/diam di awal-akhir, potong klip
     2-4 detik mengikuti ketukan musik, buang kelebihan atau tahan foto terakhir. Ada on/off.
   - Musik 5 genre bebas lisensi: Corporate, Motivational/Upbeat, Cinematic/Epic,
     Upacara/Khidmat, Chill/Acoustic. Adit juga bisa pilih MP3 sendiri dari HP.
   - Transisi hanya Match-Cut (zoom + samakan posisi objek di tengah + fade cepat 0,3 detik,
     bukan morph AI).
   - Subtitle otomatis dari suara, 2 mode: full dari awal sampai akhir, atau hanya klip
     yang dipilih di timeline. Plus fitur ekstrak suara dari video, juga 2 mode
     (full atau bagian timeline saja).
2. **Template Foto Kolase** — canvas tetap 1080x1350.
   - Template Apel Pagi, Rapat, dan Kegiatan Event.
   - Drag dengan magnet/snap (jarak 8 px ke grid/tepi).
   - Atur kolom sendiri, lebar tiap kolom bebas (ada kolom lebih besar, ada lebih kecil).
   - Panel layer: Bawa ke Depan / ke Belakang / Naik 1 / Turun 1.
     Urutan default: background → foto → frame → teks.
   - Frame bawaan v1 tetap dipakai, di versi baru bisa diganti manual.
     Frame custom PNG transparan tersimpan sebagai "Frame Saya", bisa digeser,
     diperbesar, diputar, ada Kunci dan Reset.
   - Font teks tetap font v1 saja, tidak tambah font baru: Amsterdam One, Raleway Bold,
     Raleway ExtraBold, Raleway Regular, Source Code Pro.
3. **Landscape dan tablet 12 inch** — portrait dan landscape bisa diganti
   (putar perangkat + pilihan kunci Otomatis/Portrait/Landscape di Pengaturan).
   Landscape: preview kiri, kontrol kanan, timeline memanjang di bawah.
   Tablet: layout 2 panel. Orientasi layar tidak mengubah ukuran ekspor.

Keputusan arsitektur di PRD:

- Render video memakai MediaCodec + MediaMuxer bawaan Android, **tanpa FFmpeg**
  (APK ringan, build GitHub Actions tetap). FFmpeg hanya cadangan.
- Tahapan build: V2-1 video inti → V2-2 kolase baru → V2-3 pelengkap
  (genre musik lain + Auto Best Cut + 720p).

Jalur lain yang sempat dipertimbangkan: membangun lewat template Starter Mobile (Expo).
Batasan jujurnya: template Expo tidak bisa render MP4 di dalam HP seperti MediaCodec native,
jadi jalur native Kotlin tetap yang dipakai untuk aplikasi ini.

## 5 Desember 2026 — desain UI, dua versi pembanding, audit

### Pratinjau desain UI (web)

- Dibuat pratinjau desain sebagai web artifact: Beranda 2 mode + dock Beranda/Video/Kolase,
  Editor Video dengan timeline 3 track, Editor Kolase, mode landscape dan tablet.
- Permintaan Adit yang diterapkan di pratinjau:
  - Preview statis, dikunci di atas (portrait) atau kiri (landscape/tablet), tidak ikut scroll.
  - Panel alat minimalis: ikon + nama tools saja, tidak besar-besar.
  - Model panel seperti Canva mobile: dock bawah yang bisa digeser, toolbar kontekstual
    muncul setelah elemen ditekan, bottom sheet, gesture sentuh
    (tap pilih, tap 2x teks langsung edit, drag pindah, tarik sudut resize, cubit zoom).
  - Timeline video panjang dan lebar, ada tombol Perbesar, Zoom, dan Geser kiri-kanan.
- Pratinjau selesai dan lolos audit (tanpa console error, tanpa overflow di HP).
  Yang belum terverifikasi langsung di pratinjau: modal ekspor, drag-swap foto, bunyi musik.

### Dua versi pembanding

Adit memutuskan membuat dua versi untuk dibandingkan:

1. **Versi Voyager** — dilanjutkan dari kode v1, build via GitHub Actions.
2. **Versi Google AI Studio** — dibuat dari nol di AI Studio.

Hasil versi Google AI Studio (5 Desember 2026):

- Build berhasil: 30 menit, 34 file, 7 langkah, status "Built", tanpa error build.
  Tidak ada yang dipublish atau dipasang ke HP.
- Beranda tampil: tema navy gelap + emas, kartu Template Video 9:16, kartu Template Foto
  Kolase dengan 3 preset, Proyek Lokal masih 0.
- Editor Video dan Kolase **tidak pernah berhasil dibuka/dites**: preview emulator stuck
  di "Connecting to device..." sekitar 20 menit. Itu masalah aliran tampilan emulator
  ke browser, bukan aplikasi crash. Tombol Install hanya membuka pemasangan via USB,
  tidak ada pilihan unduh APK, jadi versi ini belum bisa dicoba di HP.
- Penyederhanaan jujur versi Google Studio dibanding PRD:
  - Font Amsterdam One tidak terpasang (font komersial, tidak ada di Google Fonts),
    diganti Great Vibes, ada tombol import `amsterdam_one.ttf` berlisensi.
  - Musik 5 genre hanya nada sintetis buatan HP, bukan rekaman asli.
  - Package sumber masih `com.example` (applicationId sudah benar `com.disparpora.dokumentasi`).
  - Ekspor MP4 hanya copy langsung bila input sudah H.264/AAC, selain itu jalur fallback tidak jelas.
  - Subtitle AI butuh koneksi Firebase AI Logic / Gemini diaktifkan saat build.

### Audit kedua versi (skill app-quality-standard)

Adit memilih "Audit keduanya". Hasilnya:

- **Versi Google AI Studio: BELUM SIAP.** Checklist lolos 1, sebagian 4, belum bisa dinilai 10.
  Inti aplikasi belum pernah dibuktikan jalan; ekspor MP4/JPG belum pernah dijalankan sampai selesai.
- **Versi Voyager: v2 BELUM SIAP, v1 SIAP DENGAN CATATAN.** Checklist lolos 3, sebagian 6,
  gagal 2, belum dinilai 4. Saat audit, fitur v2 belum ada satu baris kode pun;
  yang ada baru PRD dan pratinjau desain. Fondasi v1 dinilai kuat: arsitektur bersih,
  satu renderer untuk preview dan ekspor, tanpa izin internet, tanpa secret/API key,
  izin minimal, nama file disanitasi.

## 5 Desember 2026 sore — V2-2 kolase ditulis dan di-build

Adit memilih "Build versi Voyager". Prototipe mesin video (MediaCodec MP4 9:16) terhenti
di tengah pengerjaan dan tidak dilanjutkan, jadi **mesin video dijeda dulu** dan kolase
V2-2 dikerjakan lebih dulu karena fondasi v1 sudah terbukti.

Yang ditulis di V2-2 (di atas kode v1, jalur Klasik v1 tetap jalan, proyek lama tetap bisa dibuka):

- File baru: `CollageTemplates.kt` dan `KolaseRenderer.kt`.
  File yang diubah: `MainActivity.kt`, `EditorViewModel.kt`, `ProjectStore.kt`, `TemplateRenderer.kt`.
- 4 template kolase:
  - Klasik: 5 slot (template v1).
  - Apel Pagi: pembina lebar + grid 6.
  - Rapat: 1 besar + 3 kecil.
  - Kegiatan Event: grid 12.
- Drag magnet snap 8px di alat Atur.
- Kolom 3/4 dengan lebar per kolom diatur lewat slider 0,5x-2x + tombol "Samakan lebar".
  Catatan jujur: lebar kolom pakai slider, bukan geser garis pembatas di preview,
  supaya tidak bentrok dengan drag foto. Ini calon perbaikan berikutnya.
- Panel layer: Background terkunci, Foto 1-12, Frame, 4 teks;
  tombol Depan/Belakang/Naik/Turun; urutan layer dipakai saat ekspor.
- Frame bawaan tetap `background_template.png` v1. "Ganti Frame" dari galeri tersimpan
  di "Frame Saya" (maksimal 10), bisa digeser/diperbesar/diputar, ada Kunci dan Reset.
  Catatan jujur: frame bawaan v1 tidak transparan, jadi digambar sebagai background
  di bawah foto seperti v1; hanya frame custom transparan yang digambar di atas foto.
- Ekspor tetap PNG/JPG kualitas 100, nama file dari judul.
- Dua perbaikan audit ikut dikerjakan: tombol +/- slider 40dp → 48dp;
  emas tema terang `#F5B820` → emas gelap `#8A6500` (kontras di atas putih sekitar 5,3:1).
- versionCode naik 1 → 2, versionName tetap "1.0".

Proses build V2-2:

- ZIP proyek dibuat (1,66 MB, seluruh folder proyek tanpa build/.gradle) dan diverifikasi
  berisi file baru dan versionCode 2.
- Commit di repo hari itu:
  1. `Test write access from Muse` lalu `Remove write-access test file` — uji akses tulis.
  2. `Build V2-2 kolase: update project ZIP URL` — URL ZIP di workflow diganti.
  3. `Build V2-2 kolase: update project ZIP URL (fixed ZIP)` — ZIP diperbaiki.
- Run #8 gagal dalam 4 detik: ZIP tidak punya folder atas `dokumentasi-app-proyek`.
  ZIP dibuat ulang dengan folder atas, lalu diunggah ulang.
- **Run #9 berhasil 5 Desember 2026 pukul 16:36 WITA (3 menit 30 detik).**
  APK `app-debug.apk` 21 MB terunduh, diganti nama jadi `Template-Disparpora-v2-2-kolase.apk`,
  dan dikirim ke Adit untuk diinstal dan dites di HP.

## Status terakhir (14 Desember 2026)

- APK V2-2 kolase: 21 MB, versionCode 2, versionName "1.0".
  **Hasil tes di HP belum dilaporkan** — belum terverifikasi apakah semua fitur kolase
  baru jalan baik di HP Adit.
- Mesin video (Template Video, timeline, MP4 MediaCodec, subtitle, ekstrak suara,
  Auto Best Cut, musik) **belum ditulis kodenya sama sekali** di versi Voyager.
  Yang ada baru PRD dan pratinjau desain web.
- Versi Google AI Studio berhenti di status "Built", belum pernah dites di HP.
- URL ZIP proyek di workflow adalah tautan penyimpanan sementara yang masa aktifnya
  tercatat sampai 7 Desember 2026. Artinya build berikutnya kemungkinan gagal di langkah
  unduh ZIP sampai URL-nya diganti dengan ZIP yang baru diunggah.
- Kode sumber belum disimpan di repo ini; repo hanya berisi workflow build.

## Yang belum selesai / langkah berikutnya yang masuk akal

1. Adit tes APK V2-2 di HP dan laporkan hasilnya (template, magnet, kolom, layer, frame, ekspor).
2. Simpan kode sumber ke repo (atau unggah ZIP baru) supaya build tidak bergantung
   pada tautan sementara.
3. Perbaikan kolase berikutnya: geser garis pembatas kolom langsung di preview.
4. Mesin video: mulai dari prototipe kecil MediaCodec ekspor MP4 9:16 beberapa detik
   untuk membuktikan mesinnya, baru bangun UI lengkapnya.
5. Layout landscape dan tablet 12 inch di aplikasi native.
6. Perbaikan audit yang tersisa: debounce auto-save, tes unit minimal,
   pelaporan crash, background ke WebP, verifikasi lisensi font Amsterdam One.
