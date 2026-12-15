# pertemuan-14

## B.1 Pemeriksaan Artefak P13

- Direktori sumber: `pertemuan - 13/`
- Status aplikasi: [Dapat dijalankan]
- Tampilan profil dan navigasi: [Berfungsi]
- Fitur READ: [Data berhasil ditampilkan]
- Formulir edit: [Data record berhasil ditampilkan]
- Fitur CREATE: [Berhasil]
  **Catatan hasil pemeriksaan:**
  [Aplikasi P13 berjalan dengan baik. Daftar data tampil dengan benar, formulir edit dapat dibuka dan digunakan untuk memperbarui data, serta formulir tambah dapat digunakan untuk menambahkan data baru.]
  **Status pemeriksaan:** [Berhasil]
  **Catatan kendala:**
  ["Tidak ada".]
  ## B.2 Pemeriksaan Struktur Direktori dan Lingkungan Pengembangan
  **Lokasi direktori proyek:**
  `C: \ laragon \ www\ pwd\ [direktori - proyek] \ pertemuan - 14 \ `
  **Hasil pemeriksaan struktur direktori:**
- `index.php`: [Tersedia]
- `fungsi.php`: [Tersedia]
- `koneksi.php`: [Tersedia]
- `script.js`: [Tersedia]
- `style.css`: [Tersedia]
- `README.md`: [Tersedia]
- `database p13.sql`: [Tersedia]
- Direktori `img/` dan berkas `foto - profil.jpg`: [Tersedia]
  **Hasil pemeriksaan layanan:**
- Apache: [Berjalan]
- MySQL: [Berjalan]
  **Alamat aplikasi P14:**
  `http://localhost/pwd/[direktori - proyek]/pertemuan - 14/`
  **Hasil pengujian aplikasi:**
- Halaman utama: [Dapat diakses]
- Tampilan profil dan navigasi: [Sesuai]
- Penyajian data kontak: [Data berhasil ditampilkan]
  **Catatan hasil pemeriksaan:**
  [sesuai yang disuruh atau ditugaskan]
  **Status pemeriksaan:** [Berhasil]
  **Catatan kendala:**
  ["Tidak ada".]

## B.3 Pemeriksaan Basis Data dan Tabel Kontak

- Nama basis data: `db_pwd_nim`
- Nama tabel: `tbl_kontak_nim`
- Atribut primary key: `id`
- Tipe data `id`: `INT`
- `AUTO_INCREMENT`: [Ya]
- Jumlah record saat pemeriksaan: [4]
- Record yang tersedia untuk pengujian: [ID 1, 6, 7, dan 8]
  **Hasil pemeriksaan:**
- Basis data tersedia: [Ya]
- Tabel kontak tersedia: [Ya]
- Struktur atribut sesuai: [Ya]
- Primary key dan `AUTO_INCREMENT` sesuai: [Ya]
- Record kontak tersedia : [Ya]
  **Catatan hasil pemeriksaan:**
  [Basis data db_pwd_2611500061 memiliki tabel tbl_kontak_2611500061. Tabel berisi 9 kolom: id, nama, email, semester, tanggal, jenis_pesan, minat, prodi, dan pesan. Kolom id bertipe int, menjadi primary key, dan menggunakan AUTO_INCREMENT; kolom lainnya memiliki tipe sesuai tampilan struktur. Jumlah record yang tersedia belum dapat dipastikan dari tangkapan layar ini karena yang ditampilkan adalah struktur tabel, bukan daftar data.]
  **Status pemeriksaan:** [Berhasil]
  **Catatan kendala:**
  [tidak ada]
