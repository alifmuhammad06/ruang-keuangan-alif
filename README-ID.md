# Ruang Keuangan Alif — Versi 5.0

Paket ini berisi website statis untuk GitHub Pages, login Google melalui Firebase Authentication, dan penyimpanan pribadi per akun melalui Cloud Firestore.

## Sebelum dipublikasikan

1. Buat project di https://console.firebase.google.com/ .
2. Di Firebase, tambahkan aplikasi Web dan salin konfigurasi SDK.
3. Buka `index.html`, cari `const firebaseConfig`, lalu ganti nilai `GANTI_DENGAN_...` dengan konfigurasi project Firebase milikmu. `apiKey`, `authDomain`, `projectId`, dan `appId` adalah konfigurasi publik untuk aplikasi web; jangan pernah menaruh private key/service-account key di file HTML.
4. Firebase Console → Authentication → Sign-in method → aktifkan Google.
5. Authentication → Settings → Authorized domains: tambahkan domain GitHub Pages yang akan dipakai, misalnya `USERNAME.github.io`.
6. Firebase Console → Firestore Database → Create database. Pilih lokasi yang sesuai dan terapkan isi file `firestore.rules` pada tab Rules. Jangan gunakan rules terbuka seperti `allow read, write: if true`.
7. Buat repository GitHub baru. Unggah `index.html` sebagai file `index.html` di root repository. Aktifkan Settings → Pages → Deploy from a branch → `main` → `/ (root)`. Tunggu GitHub menerbitkan alamat `https://USERNAME.github.io/NAMA-REPO/`.
8. Buka website melalui HTTPS dan login menggunakan akun Google Alif.
9. Untuk mengenali pemilik, buka Firebase Console → Authentication → Users, salin UID akun Google Alif. Masukkan UID tersebut ke `const OWNER_UID = "ISI_UID_GOOGLE_ALIF_DI_SINI"` di `index.html`, lalu commit perubahan. Jangan gunakan email sebagai satu-satunya penentu hak akses.

## Cara kerja data dan identitas

- Setiap akun Google memiliki dokumen sendiri di `users/{uid}/private/finance`.
- Firestore Rules membatasi akses agar pengguna hanya dapat membaca/menulis dokumen dengan UID miliknya sendiri.
- Nama sapaan berasal dari `displayName` profil Google setelah pengguna login dan menyetujui akses.
- Hanya UID yang disetel sebagai `OWNER_UID` yang mendapat teks “Website milikmu”. Pengunjung lain hanya melihat sapaan nama mereka.
- `OWNER_UID` hanya mengatur tampilan. Keamanan data tetap ditegakkan oleh Firestore Rules.

## Catatan migrasi data lama

Versi lokal sebelumnya menyimpan transaksi di localStorage. Versi cloud ini tidak mengunggah data lokal secara otomatis, supaya data Alif tidak tanpa sengaja masuk ke akun Google orang lain yang memakai browser yang sama. Ekspor cadangan JSON dari versi lama dan lakukan migrasi terkontrol setelah akun pemilik terkonfirmasi.

## Penting

- Jangan unggah file backup ke repository publik.
- Atur Firebase budget alerts/usage monitoring. Firestore memiliki kuota gratis tertentu dan biaya dapat muncul jika pemakaian melewati kuota.
- Google Sign-In bukan verifikasi bahwa pemilik perangkat adalah Alif; pemilik dikenali dari UID akun yang telah didaftarkan.
- Simpan backup berkala. Cloud sync bukan pengganti backup.
