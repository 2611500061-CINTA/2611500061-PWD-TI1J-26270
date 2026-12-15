# Pertemuan 14

- Baseline yang dimaksud: artefak P13, disalin ke direktori `pertemuan-14/`.
- Topik: CRUD - UPDATE II: Validasi dan Penyimpanan Perubahan Data.
- Sumber berkas: `kode-14.zip`.

## A. Pemeriksaan Baseline

### Hasil pemeriksaan struktur berkas ZIP

- `index.php`: Sesuai; tersedia dan memuat alur UPDATE P14.
- `fungsi.php`: Tersedia.
- `koneksi.php`: Tersedia.
- `script.js`: Tersedia.
- `style.css`: Tersedia.
- `README.md`: Tersedia.
- `db_pwd_2611500061.sql`: Tersedia.
- Direktori `img/` dan `foto-profil.jpg`: Tersedia.

### Hasil pemeriksaan layanan

- Apache: Belum diperiksa langsung.
- MySQL: Belum diperiksa langsung.

### Alamat aplikasi P14

`http://localhost/pwd/<nama-direktori-proyek>/pertemuan-14/`

Ganti `<nama-direktori-proyek>` sesuai lokasi proyek yang dipasang di `htdocs`.

### Hasil pemeriksaan aplikasi

- Halaman utama P14: Belum diuji langsung dari berkas ZIP.
- Tautan Edit dan prefill formulir edit: Kode tersedia; tampilan langsung belum diuji.
- Formulir tambah (Create): Kode tersedia; penyimpanan langsung belum diuji.
- Status pemeriksaan: Belum selesai; perlu menjalankan aplikasi dengan Apache dan MySQL.
- Catatan kendala: ZIP memuat kode P14, sehingga kondisi baseline P13 sebelum perubahan tidak dapat dipastikan hanya dari ZIP ini.

## B. Alur UPDATE Tahap Kedua

Alur yang diterapkan pada `index.php`: formulir edit → POST → validasi → normalisasi → prepared UPDATE → PRG/flash message → READ.

| Tahap                  | Hasil pemeriksaan kode                                                                                                       |
| ---------------------- | ---------------------------------------------------------------------------------------------------------------------------- |
| Formulir edit          | Memuat ID record tersembunyi; tombol Simpan Perubahan dan tautan Batal ke `index.php#contact` tersedia pada mode edit.       |
| Pemeriksaan metode     | Pemrosesan berada di dalam pemeriksaan `$_SERVER["REQUEST_METHOD"] === "POST"`; POST dengan `id` ditandai sebagai UPDATE.    |
| Validasi kunci utama   | ID divalidasi sebagai integer dengan batas minimum 1. ID tidak valid menghasilkan pesan `ID data tidak valid.`               |
| Normalisasi/sanitasi   | Masukan di-trim, spasi berulang nama dirapikan, email dinormalisasi ke huruf kecil; keluaran HTML menggunakan `bersihkan()`. |
| Validasi data          | Pemeriksaan sisi peladen mencakup nama, email, semester, tanggal, jenis pesan, minat, program studi, dan pesan.              |
| Kueri UPDATE           | Menggunakan prepared statement pada `tbl_kontak_2611500061`, dengan `WHERE id = ?` dan tipe parameter `ssisssssi`.           |
| PRG dan flash message  | Status disimpan di session, lalu diarahkan dengan `header()` dan `exit`; pesan dibaca dan dihapus setelah ditampilkan.       |
| Mempertahankan masukan | `old_input` disimpan pada session saat validasi atau proses gagal dan dipakai untuk mengisi ulang formulir.                  |
| Verifikasi hasil       | Kode mengarahkan hasil berhasil ke daftar READ; tampilan hasil aktual belum diuji langsung.                                  |

Pesan kondisi UPDATE yang terlihat pada kode mencakup ID tidak valid, data tidak ditemukan, kegagalan menyiapkan atau menjalankan kueri, data berhasil diperbarui, dan tidak ada perubahan data.

## C. Hasil Pengujian

Pengujian di bawah belum dijalankan pada aplikasi dari ZIP ini. Isi hasil aktual setelah menjalankan tiap skenario; jangan menandai berhasil hanya berdasarkan pemeriksaan kode.

### 1. Pengujian UPDATE berhasil

- ID record yang diuji: Belum diuji.
- Data sebelum diubah: Belum diuji.
- Data sesudah diubah: Belum diuji.

| Pemeriksaan                                          | Hasil aktual |
| ---------------------------------------------------- | ------------ |
| Formulir edit menampilkan data lama                  | Belum diuji  |
| Pesan `Data berhasil diperbarui.` tampil             | Belum diuji  |
| Pengguna diarahkan ke `index.php#contact`            | Belum diuji  |
| Data terbaru tampil pada daftar READ                 | Belum diuji  |
| Pesan tidak muncul lagi setelah halaman dimuat ulang | Belum diuji  |

### 2. Pengujian validasi dan kegagalan

| Skenario                                     | Hasil yang diharapkan                           | Hasil aktual |
| -------------------------------------------- | ----------------------------------------------- | ------------ |
| Nama dikosongkan atau kurang dari 3 karakter | Pesan validasi nama; masukan lain dipertahankan | Belum diuji  |
| Email tidak valid                            | Pesan validasi email                            | Belum diuji  |
| Semester `0` atau `15`                       | Pesan validasi semester                         | Belum diuji  |
| Tidak memilih minat                          | Pesan validasi minat                            | Belum diuji  |
| Pesan lebih dari 300 karakter                | Pesan validasi pesan                            | Belum diuji  |
| ID hidden diubah menjadi `abc`               | `ID data tidak valid.`                          | Belum diuji  |
| ID hidden diubah menjadi ID yang tidak ada   | `Data dengan ID tersebut tidak ditemukan.`      | Belum diuji  |
| Simpan tanpa mengubah data                   | `Tidak ada perubahan data.`                     | Belum diuji  |
| Buka `index.php?id=abc`                      | Tombol Simpan tidak ditampilkan                 | Belum diuji  |

### 3. Pengujian Create dan Read

- Formulir tambah tanpa `id` tetap menyimpan data baru: Belum diuji.
- Tombol Kirim dan Batal pada mode tambah: Belum diuji.
- Catatan hasil pengujian: Belum diuji langsung.
- Status pengujian: Belum selesai.
- Catatan kendala: Layanan lokal dan aplikasi belum dijalankan untuk pengujian.

### Pemeriksaan basis data berdasarkan bukti yang tersedia

- Tangkapan layar phpMyAdmin sebelumnya menunjukkan 4 record dengan ID `1`, `6`, `7`, dan `8`; tabel `tbl_kontak_2611500061` menggunakan `AUTO_INCREMENT` pada kolom `id`.
- Dump SQL yang terdapat di ZIP hanya memuat 2 record, yaitu ID `1` dan `6`, dengan nilai AUTO_INCREMENT `7`. Karena itu dump di ZIP tidak mewakili data pada tangkapan layar.
- Ekspor SQL terbaru harus dibuat dari basis data lokal setelah memastikan record terkini. Jangan menganggap dump ZIP sebagai ekspor terbaru.

## D. Batas Implementasi P14

- Operasi DELETE belum dibuat; sesuai lingkup tugas, operasi tersebut dikembangkan pada P15.

## E. Git/GitHub

- Commit bertahap: Belum dapat dicatat; ZIP tidak menyediakan riwayat Git.
- URL repositori: Belum tersedia pada berkas yang diberikan.
