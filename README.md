# Pocketwave — Local Music PWA

Aplikasi pemutar musik lokal untuk Android. Lagu dan playlist disimpan di IndexedDB browser pada perangkat, bukan di server.

## Cara menjalankan dan memasang
PWA membutuhkan alamat HTTPS (atau localhost). Cara termudah:
1. Ekstrak ZIP ini.
2. Upload seluruh isi folder ke repository GitHub.
3. Buka **Settings → Pages** pada repository, aktifkan deploy dari branch utama dan folder root.
4. Buka alamat GitHub Pages yang diberikan melalui Chrome Android.
5. Pilih menu Chrome **⋮ → Install app** atau **Add to Home screen**.

Bisa juga di-host di layanan static hosting HTTPS lain. Setelah terpasang, aplikasi shell dapat dibuka offline.

## Menggunakan
- Tekan **Tambahkan musik**, lalu pilih satu atau beberapa file audio dari penyimpanan HP.
- Buat playlist melalui tab **Playlist**.
- Ketuk lagu untuk memutar. Kontrol tersedia di bagian bawah.
- Data lagu/playlist tersimpan lokal pada data situs browser.

## Catatan
- Browser Android umumnya tidak memberikan akses otomatis ke seluruh folder musik. Pilih file secara manual melalui file picker.
- Jangan hapus data situs / browser jika ingin mempertahankan library. Backup file MP3 asli tetap disarankan.
- Format yang dapat dipilih mengikuti dukungan pemutar audio browser dan perangkat.
- Judul lagu diambil dari nama file (tanpa membaca tag ID3 pada versi ini).
- File audio disimpan di IndexedDB; ruang penyimpanan bergantung pada kebijakan browser/perangkat.
