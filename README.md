# MSF EduSport

Website statis untuk informasi program, pendaftaran, dan demo portal absensi MSF EduSport.

## Menjalankan secara lokal

1. Unduh atau clone repository ini.
2. Jalankan server lokal dari folder repository:

   ```bash
   python -m http.server 8000
   ```

3. Buka `http://localhost:8000/msf_edusport_official_website_portal_absensi.html`.

Alternatifnya, buka file HTML langsung di browser atau gunakan ekstensi Live Server di VS Code. Koneksi internet diperlukan untuk memuat Tailwind CSS dan ikon dari CDN.

## Catatan

- Pendaftaran, data siswa, dan absensi hanya disimpan di `localStorage` browser tersebut; data belum tersinkron ke perangkat lain atau server.
- Form pendaftaran membuka WhatsApp admin dengan pesan yang sudah diisi. Pengguna tetap perlu menekan **Kirim** di WhatsApp.
- Portal coach menggunakan PIN demo `1234` dan bukan autentikasi yang aman untuk penggunaan publik.
