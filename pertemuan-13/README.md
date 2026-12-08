# pertemuan 13

- menyalin artefak pertemuan-12 untuk dijadikan baseline pertemuan-13
  **Hasil pemeriksaan struktur direktori:**
- `index.php`: [Sesuai]
- `fungsi.php`: [Tersedia]
- `koneksi.php`: [Tersedia]
- `script.js`: [Tersedia]
- `style.css`: [Tersedia]
- `README.md`: [Tersedia]
- `db_pwd_nim.sql`: [Tersedia]
- Direktori `img/` dan berkas `foto - profil.jpg`: [Tersedia]
  **Hasil pemeriksaan layanan:**
- Apache: [Berjalan]
- MySQL: [Berjalan]
  **Alamat aplikasi P13:**
  `http://localhost/pwd/0344300002 - PWD- TI1A - 2627O/pertemuan - 13/`
  **Hasil pengujian aplikasi:**
- Halaman utama: [Dapat diakses]
- Tampilan profil dan navigasi: [Sesuai]
- Formulir Kontak: [Dapat ditampilkan]
- Penyajian data kontak: [Data berhasil ditampilkan]
  **Catatan hasil pemeriksaan:**
  [semua yang di cek berhasil dan sesuai dengan pertemuan-12 tanpa kendala.]
  **Status pemeriksaan:** [Berhasil]
  **Catatan kendala:**
  ["Tidak ada".]
- Nama basis data: db_pwd_2611500061
- Nama tabel: tbl_kontak_2611500061
- Atribut primary key: id
- Tipe data id: INT
- AUTO_INCREMENT: Ya
- Jumlah record saat pemeriksaan: [3]
- Record yang tersedia untuk pengujian: [7]
  Hasil pemeriksaan:
- Basis data tersedia: Ya
- Tabel kontak tersedia: Ya
- Primary key dan AUTO_INCREMENT sesuai: Ya
- Record kontak tersedia: Ya
  Catatan: [tidak ada]
  **Hasil pemeriksaan tautan Edit:**
  | ID Record | Tautan Edit | Parameter ID pada URL | Hasil |
  | --- | --- | --- | --- |
  | 9 | Dipilih | `id=1` | [Sesuai] |
  | 10 | Dipilih | `id=7` | [Sesuai] |
  **Contoh URL yang dihasilkan:**
- Record ID 9: `index.php?id=9#contact`
- Record ID 10: `index.php?id=10#contact`
  **Catatan hasil pengujian:**
  [menampilkan tulisan edit pada setiap id dan record berjalan sesuai yang diperintahkan.]
  **Status pengujian:** [Berhasil]
  **Catatan kendala:**
  ["Tidak ada".]
  **Hasil pengujian:**
  | Parameter ID | Kondisi yang Diuji | Hasil Aktual |
  | ------------ | ------------------------ | ------------------------ |
  | `9` | Bilangan bulat positif | [Ditolak] |
  | `abc` | Bukan bilangan bulat | [Ditolak] |
  | `0` | Di bawah batas minimal 1 | [Ditolak] |
  **Contoh URL yang diuji:**
- ID valid: `index.php?id=9#contact`
- ID tidak valid: `index.php?id=abc#contact`
- ID tidak valid: `index.php?id=0#contact`
  **Catatan hasil pengujian:**
  [ nilai `abc` serta `0` menghasilkan pesan `ID data tidak valid.`.]
  **Status pengujian:** [Berhasil/Belum berhasil]
  **Catatan kendala:**
  [ "Tidak ada".]
