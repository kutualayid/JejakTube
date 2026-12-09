# Release Instructions — JejakTube

Dokumen ini menjelaskan cara membuat rilis APK **JejakTube** melalui GitHub Actions (`build-release.yml`).

## Prasyarat
1. Secrets keystore berikut harus dikonfigurasi di **Settings → Secrets and variables → Actions** pada repo `kutualayid/JejakTube`:
   - `ANDROID_RELEASE_SIGNING_KEY`
   - `ANDROID_RELEASE_KEY_ALIAS`
   - `ANDROID_RELEASE_KEYSTORE_PASSWORD`
   - `ANDROID_RELEASE_KEY_PASSWORD`
2. Aktifkan izin **"Read and write permissions"** untuk `GITHUB_TOKEN` di pengaturan GitHub Actions.

## Langkah Rilis
1. Naikkan `versionCode` dan `versionName` di `app/build.gradle.kts`.
2. Tambahkan catatan rilis di `fastlane/metadata/android/en-US/changelogs/<versionCode>.txt`.
3. Commit perubahan ke branch `master`.
4. Buat tag versi (format `v*.*`, misalnya `git tag v1.0 && git push origin v1.0`) untuk memicu workflow **Build and release app** yang menghasilkan `JejakTube-release.apk`.

*(Untuk build harian/uji coba tanpa keystore, gunakan workflow **CI** yang menghasilkan artifact `JejakTube-debug-apk`.)*
