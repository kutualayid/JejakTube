# JejakTube

**JejakTube** adalah aplikasi Android open-source berlisensi **GNU GPL v3.0** (berbasis fork [LibreTube](https://github.com/libre-tube/LibreTube)) yang menghadirkan pengalaman menonton YouTube tanpa iklan, bebas tracker Google, dengan pengelolaan antrian pintar dan tampilan yang dirancang mendekati aplikasi YouTube resmi.

> **Status Proyek:** Lihat rencana pengembangan lengkap di [ROADMAP.md](./ROADMAP.md).

---

## Fitur Utama (v1)
- **Bebas Iklan & Privasi Tinggi:** Memutar video melalui NewPipeExtractor / Piped tanpa memerlukan layanan Google Play atau login akun Google.
- **Antrian Permanen (*Persistent Queue*):** Daftar antrian pemutaran otomatis disimpan secara lokal sehingga tidak hilang saat aplikasi ditutup, disertai chip **Resume queue** di Beranda.
- **Tombol Cepat 1-Tap Antrian:** Tambahkan video ke **Play Next** atau **Add to Queue** langsung dari kartu video maupun daftar rekomendasi.
- **Kontrol Mini-Player Lengkap:** Akses cepat tombol **Play/Pause**, **Next**, **Queue**, dan **Close** langsung dari mini-player.
- **Fitur Media Lengkap:** Pemutaran latar belakang, Picture-in-Picture (PiP), download video/audio offline, **SponsorBlock**, **ReturnYouTubeDislike**, **DeArrow**, subtitle, dan chapter.

---

## Cara Download & Install APK
Build APK otomatis dibuat melalui **GitHub Actions**:
1. Buka tab **[Actions](https://github.com/kutualayid/JejakTube/actions)** pada repositori ini.
2. Pilih workflow **CI** terbaru yang berstatus sukses (centang hijau).
3. Unduh artifact **`JejakTube-debug-apk`** di bagian bawah halaman run, ekstrak file `.apk`, lalu install di perangkat Android (Android 8.0+ / API 26+).

---

## Import Data dari Akun YouTube (Google Takeout)
JejakTube tidak menggunakan login OAuth Google. Untuk memindahkan **Subscriptions**, **Playlists**, atau **Watch History** dari akun YouTube Anda:
1. Ekspor data YouTube Anda melalui **Google Takeout**.
2. Di aplikasi JejakTube, buka **Settings → Backup & Restore / Import**, lalu pilih file ekspor yang sesuai.

---

## Lisensi & Atribusi
JejakTube dilisensikan di bawah **GNU General Public License v3.0** ([LICENSE](./LICENSE)).  
Aplikasi ini merupakan proyek turunan dari **[LibreTube](https://github.com/libre-tube/LibreTube)** dan menggunakan **[NewPipeExtractor](https://github.com/TeamNewPipe/NewPipeExtractor)** serta dukungan opsional **[Piped](https://github.com/TeamPiped/Piped)**.
