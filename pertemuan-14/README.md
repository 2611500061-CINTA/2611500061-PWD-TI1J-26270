# pertemuan 14

- menyalin artefak pertemuan-13 untuk dijadikan baseline pertemuan-14
- topik: CRUD - UPDATE II: Validasi dan Penyimpanan Perubahan Data

## A. Pemeriksaan Baseline

**Hasil pemeriksaan struktur direktori:**

- `index.php`: [Sesuai/Belum sesuai]
- `fungsi.php`: [Tersedia/Tidak tersedia]
- `koneksi.php`: [Tersedia/Tidak tersedia]
- `script.js`: [Tersedia/Tidak tersedia]
- `style.css`: [Tersedia/Tidak tersedia]
- `README.md`: [Tersedia/Tidak tersedia]
- `db_pwd_2611500061.sql`: [Tersedia/Tidak tersedia]
- Direktori `img/` dan berkas `foto-profil.jpg`: [Tersedia/Tidak tersedia]

**Hasil pemeriksaan layanan:**

- Apache: [Berjalan/Tidak berjalan]
- MySQL: [Berjalan/Tidak berjalan]

**Alamat aplikasi P14:**
`http://localhost/pwd/<isi sesuai direktori Anda>/pertemuan-14/`

**Hasil pemeriksaan baseline P13:**

- Halaman utama: [Dapat diakses/Tidak dapat diakses]
- Tautan Edit dan prefill formulir edit: [Sesuai/Tidak sesuai]
- Formulir tambah (Create): [Sesuai/Tidak sesuai]

**Status pemeriksaan:** [Berhasil/Belum berhasil]
**Catatan kendala:** [isi atau "Tidak ada"]

## B. Alur UPDATE Tahap Kedua

Formulir edit → POST → validasi → normalisasi/sanitasi → prepared UPDATE → PRG/flash message → READ.

| Tahap | Implementasi pada `index.php` |
| --- | --- |
| Formulir edit | Formulir memuat `<input type="hidden" name="id">` berisi kunci utama record. Tombol: **Simpan Perubahan** dan **Batal** (tautan ke `index.php#contact`). |
| Pemeriksaan metode | Pemrosesan hanya berjalan di dalam `$_SERVER["REQUEST_METHOD"] === "POST"`. POST yang memuat `id` dianggap proses UPDATE (`$modeUpdate`). |
| Validasi kunci utama | `id` harus berupa string bilangan bulat dengan `filter_var(..., FILTER_VALIDATE_INT, min_range 1)`. Jika tidak valid: `ID data tidak valid.` |
| Normalisasi/sanitasi | `trim()` pada semua masukan, spasi berulang pada nama dijadikan satu spasi, email diubah ke huruf kecil. Keluaran HTML tetap diamankan dengan `bersihkan()`. |
| Validasi data | Aturan sama dengan P12 (nama, email, semester, tanggal, jenis pesan, minat, program studi, pesan). |
| Kueri UPDATE | `UPDATE tbl_kontak_2611500061 SET ... WHERE id = ?` dengan MySQLi prepared statement, tipe parameter `ssisssssi`. |
| PRG + flash message | Hasil disimpan di `$_SESSION` lalu `header("Location: ...")` dan `exit`. Pesan hanya tampil satu kali. |
| Mempertahankan masukan | Jika validasi atau UPDATE gagal, `old_input` disimpan di session dan redirect kembali ke `index.php?id=<ID>#contact`. Nilai `old_input` diprioritaskan di atas data database. |
| Verifikasi hasil | Setelah berhasil, pengguna diarahkan ke `index.php#contact` dan data terbaru tampil pada daftar READ. |

**Pesan aplikasi pada proses UPDATE:**

| Kondisi | Pesan |
| --- | --- |
| ID tidak valid | ID data tidak valid. |
| Validasi data gagal | (daftar pesan validasi P12) |
| Persiapan statement gagal | Kueri pembaruan data gagal disiapkan. |
| Eksekusi UPDATE gagal | Data gagal diperbarui di database. |
| UPDATE berhasil (ada baris berubah) | Data berhasil diperbarui. |
| UPDATE berhasil, data sama dengan sebelumnya | Tidak ada perubahan data. |
| ID tidak ditemukan | Data dengan ID tersebut tidak ditemukan. |

## C. Hasil Pengujian

### 1. Pengujian UPDATE berhasil

- ID record yang diuji: [isi]
- Data sebelum diubah: [isi]
- Data sesudah diubah: [isi]

| Pemeriksaan | Hasil |
| --- | --- |
| Formulir edit menampilkan data lama | [Sesuai/Tidak sesuai] |
| Pesan "Data berhasil diperbarui." tampil | [Sesuai/Tidak sesuai] |
| Pengguna diarahkan ke `index.php#contact` | [Sesuai/Tidak sesuai] |
| Data terbaru tampil pada daftar READ | [Sesuai/Tidak sesuai] |
| Pesan tidak muncul lagi setelah halaman dimuat ulang | [Sesuai/Tidak sesuai] |

### 2. Pengujian validasi dan kegagalan

| Skenario | Hasil yang diharapkan | Hasil aktual |
| --- | --- | --- |
| Nama dikosongkan / kurang dari 3 karakter | Pesan validasi nama, nilai lain tetap terisi | [isi] |
| Email tidak valid | Pesan validasi email | [isi] |
| Semester `0` atau `15` | Pesan validasi semester | [isi] |
| Tidak memilih minat | Pesan validasi minat | [isi] |
| Pesan lebih dari 300 karakter | Pesan validasi pesan | [isi] |
| Nilai `id` hidden diubah menjadi `abc` (DevTools) | ID data tidak valid. | [isi] |
| Nilai `id` hidden diubah ke ID yang tidak ada | Data dengan ID tersebut tidak ditemukan. | [isi] |
| Simpan tanpa mengubah data | Tidak ada perubahan data. | [isi] |
| Buka `index.php?id=abc` | Tombol Simpan tidak ditampilkan | [isi] |

### 3. Pengujian siklus Create dan Read setelah penambahan UPDATE

- Formulir tambah (tanpa `id`) tetap menyimpan data baru: [Sesuai/Tidak sesuai]
- Tombol Kirim dan Batal pada mode tambah: [Sesuai/Tidak sesuai]

**Catatan hasil pengujian:**
[isi]

**Status pengujian:** [Berhasil/Belum berhasil]
**Catatan kendala:** [isi atau "Tidak ada"]

## D. Batas Implementasi P14

- Operasi DELETE belum dibuat. Operasi tersebut dikembangkan pada P15.

## E. Git/GitHub

- Commit bertahap: [isi daftar commit]
- URL repositori: [isi]
