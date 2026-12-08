# Rekap Dana

Pencatat hutang cicilan bulanan (Borneo-Tech). Web app di `www/index.html`, dibungkus jadi APK dengan Capacitor.

## Cara pakai
1. Buat repo GitHub (branch `main`). Buat file `.github/workflows/build.yml` lewat Add file > Create new file (isi dari build.yml).
2. Upload zip proyek ke folder `upload/` lalu commit. Satu workflow mengekstrak zip lalu membangun APK.
3. APK ada di Releases > "Rekap Dana (build terbaru)", atau Actions > run terbaru > Artifacts.

Update aplikasi: ganti `www/index.html` atau upload zip baru ke `upload/`.
Folder `ci/` berisi keystore debug tetap supaya APK baru bisa menimpa yang lama tanpa uninstall.
