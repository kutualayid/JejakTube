# Roadmap JejakTube

**JejakTube** adalah aplikasi Android open-source berbasis fork **LibreTube** (lisensi **GNU GPL v3.0**) yang difokuskan untuk menghadirkan pengalaman visual dan navigasi **setara aplikasi YouTube resmi**, bebas iklan, bebas pelacakan Google, serta dilengkapi pengelolaan antrian pemutaran yang cepat dan persisten.

---

## Fase 1 — Fondasi JejakTube v1 (`[x]` Selesai — Commit `6cd9bd7`)
- [x] Rebrand dasar aplikasi menjadi **JejakTube** (`JejakTube Debug` untuk debug build) dengan `applicationId = "com.jejaktube.app"` agar dapat di-install berdampingan dengan LibreTube asli.
- [x] Penyesuaian GitHub Actions (`ci.yml`) agar otomatis mengunggah artifact `JejakTube-debug-apk` di repositori fork.
- [x] Antrian pemutaran permanen (`PlayingQueue` → `jejaktube_playing_queue.json`) yang dipulihkan saat startup + perbaikan `addAsNext` saat antrian masih kosong.
- [x] Tombol cepat 1-tap **Play Next** & **Add to Queue** langsung di kartu video (`trending_row.xml`) dan baris video (`video_row.xml`).
- [x] Bar chip filter kategori + chip **Resume queue** di Beranda (`HomeFragment`).
- [x] Tombol **Next** & **Queue** langsung di Mini-Player (`PlayerFragment`).

---

## Fase 2 — Rombak Total Branding `LibreTube` → `JejakTube` (Aplikasi & GitHub) (`[x]` Selesai)

### A. Branding Dalam Aplikasi Android
- [x] Ganti seluruh teks `LibreTube` → `JejakTube` di `app/src/main/res/values/strings.xml` (layar Welcome, Audio Only Mode, External Downloader, Sync Server, dll.) serta terjemahan Bahasa Indonesia (`values-in`) bila tersedia.
- [x] Rombak `AboutActivity.kt` & `activity_about.xml`: arahkan tautan ke `https://github.com/kutualayid/JejakTube`, bersihkan tautan upstream (`libretube.dev`, Weblate, Donate), sambil tetap mempertahankan atribusi kredit ke upstream LibreTube sesuai syarat lisensi GPL-3.0.
- [x] Rombak ikon aplikasi, adaptive icon, splash screen, dan header logo (`AppIconHeader`) menggunakan identitas visual **JejakTube** (termasuk ikon adaptive dark/light & monochrome).
- [x] Sesuaikan nama proyek di `settings.gradle.kts`, prefix nama file export backup (`jejaktube-backup-*.json`), dan endpoint update ke `kutualayid/JejakTube`.

### B. Branding Repositori GitHub (`kutualayid/JejakTube`)
- [x] Tulis ulang `README.md`, `CONTRIBUTING.md`, `PRIVACY_POLICY.md`, `RELEASE.md`, dan `SCREEN_SHOT.md` khusus **JejakTube** (dengan kredit GPL-3.0 kepada LibreTube).
- [x] Bersihkan `.github/FUNDING.yml` upstream, perbarui `.github/ISSUE_TEMPLATE/` (`feature-request.yml`, `report_bug.yml`), serta rapikan `.github/workflows/ci.yml` dan `build-release.yml` (nama release & artifact `JejakTube`).
- [x] Perbarui metadata `fastlane/` (`title.txt`, `short_description.txt`, `full_description.txt`).

---

## Fase 3 — Rombak Total Tampilan UI Sama Persis dengan YouTube App Asli (`[ ]` Direncanakan)

### A. Tema & Palet Warna YouTube
- [ ] Perbarui `themes.xml`, `colors.xml`, dan `style.xml`:
  - Mode Gelap: latar `#0F0F0F`, surface/kartu `#272727`.
  - Mode Terang: latar `#FFFFFF`, surface/kartu `#F2F2F2`.
  - Aksen merah YouTube `#FF0000` untuk progress bar tontonan, seekbar video, badge **LIVE**, dan indikator aktif.

### B. Top App Bar & Bottom Navigation Bar
- [ ] Rombak `activity_main.xml`, `action_bar.xml`, dan `bottom_menu.xml`:
  - Logo **JejakTube** (ikon play merah + tipografi bold) di sisi kiri Top Bar, serta aksi cepat (Queue & Search) di sisi kanan.
  - Bottom Navigation bar ringkas bergaya YouTube dengan ikon *filled* saat aktif dan *outlined* saat tidak aktif.

### C. Beranda & Kartu Video Full-Width
- [ ] Rombak `fragment_home.xml`, `trending_row.xml`, dan `HomeFragment.kt`:
  - Feed utama vertikal dengan thumbnail 16:9 **edge-to-edge full-width**, badge durasi di kanan bawah, garis progress merah di dasar thumbnail, avatar channel `36dp` di kiri, judul 2 baris bold, metadata ringkas (`Channel · X ditonton · Y lalu`), serta tombol titik tiga dan akses cepat antrian yang rapi.
  - Chip bar kategori berbentuk pil kotak membulat (`8dp`) dengan warna kontras inversi saat aktif persis YouTube.
  - Seksi **"Untuk Anda" (Rekomendasi Lokal Privat)** yang dirangkai dari `relatedStreams` milik riwayat tontonan lokal (`WatchHistoryItem`).

### D. Halaman Player Video
- [ ] Rombak `fragment_player.xml`, `custom_exo_player_view.xml`, dan `exo_styled_player_control_view.xml`:
  - Overlay kontrol ala YouTube (Play/Pause tengah besar, Next/Prev, seekbar merah dengan penanda chapter, tombol cepat 1-tap kualitas, kecepatan, CC/subtitle, dan autoplay).
  - Susunan bawah player: Judul & statistik yang dapat diperluas → Baris Channel + tombol **Subscribe** pil kontras hitam/putih → Barisan **Action Pills** horizontal (*Like/Dislike, Share, Download, Save, Queue, Mode Audio*) → **Kartu Preview Komentar** membulat tepat di atas daftar video rekomendasi.
  - **Ambient Mode**: efek gradasi cahaya lembut di bawah video saat mode gelap mengikuti warna dominan thumbnail.

### E. Mini-Player & Panel Antrian
- [ ] Rombak `fragment_player.xml`, `player_scene.xml`, dan `PlayingQueueSheet.kt`:
  - Mini-player tipis `56dp` dengan judul + nama channel, kontrol Play/Pause/Next/Queue/Close, serta garis merah progress bar `2dp` di bagian bawah.
  - Peningkatan `PlayingQueueSheet`: tombol **Shuffle Queue**, **Save Queue ke Playlist Lokal**, dan ringkasan total sisa durasi antrian.

---

## Fase 4 — Optimasi, Signing & Rilis Stabil (`[ ]` Direncanakan)
- [ ] Konfigurasi keystore signing di GitHub Secrets untuk build **Release APK** (`assembleRelease` dengan R8 minify + resource shrinking).
- [ ] Pengujian lintas mode & ukuran layar (portrait, landscape, fullscreen, Picture-in-Picture, audio background, dark/light theme).
- [ ] Sinkronisasi berkala `NewPipeExtractor` dari repositori upstream agar parsing stream YouTube tetap lancar.

---

## Batasan / Di Luar Cakupan
- **Login OAuth Google / sinkronisasi 2-arah real-time** ke akun YouTube resmi tidak didukung karena arsitektur aplikasi bebas layanan Google. Pengguna tetap dapat memindahkan data menggunakan fitur **Import Google Takeout** (Subscriptions, Playlists, Watch History) atau sinkronisasi opsional via server **Piped**.
