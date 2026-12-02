73ML SAVE EDITOR — BUILD APK DARI HP ANDROID

Paket ini berisi proyek Android dan workflow GitHub Actions untuk membangun APK secara online.

LANGKAH DARI HP:
1. Ekstrak ZIP ini menggunakan pengelola file Android.
2. Buka Chrome dan masuk ke https://github.com
3. Buat akun / masuk, lalu buat repository baru (New repository).
   Nama contoh: 73ml-save-editor. Pilih Private agar source tidak publik.
4. Buka repository tersebut, pilih Add file > Upload files.
5. Unggah SEMUA isi folder proyek hasil ekstrak, termasuk folder tersembunyi .github.
   Pastikan file .github/workflows/build-apk.yml ikut terunggah.
   Jika upload melalui web HP menyulitkan folder, aktifkan "Situs desktop".
6. Setelah semua file masuk, buka tab Actions.
7. Pilih workflow "Build 73ML Editor APK", tekan Run workflow, lalu konfirmasi Run workflow.
8. Tunggu sampai status selesai (hijau). Buka hasil run, gulir ke Artifacts.
9. Unduh artifact "73ML-Save-Editor-APK". Ekstrak ZIP artifact, lalu instal app-debug.apk.
   Jika Android meminta izin, izinkan Chrome/pengelola file memasang aplikasi dari sumber tersebut.

CATATAN:
- File APK tidak dibangun di perangkat ini; GitHub Actions yang membangunnya secara online.
- Jangan unggah file save game pribadi (.imlsave) ke repository. Yang diunggah hanya source editor.
- Simpan backup save sebelum mengedit.
- APK debug untuk pemakaian pribadi; bukan rilis Play Store.
