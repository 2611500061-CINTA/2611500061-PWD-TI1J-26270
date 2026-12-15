# Pertemuan 15

- Baseline: salinan artefak P14 pada direktori `pertemuan-15/`.
- Topik: CRUD - DELETE melalui POST dan Persiapan UAS.

## A. Pemeriksaan Baseline

### Hasil pemeriksaan struktur berkas

- `index.php`: Sesuai sebagai baseline P14; berisi alur Create, Read, dan Update.
- `fungsi.php`: Tersedia.
- `koneksi.php`: Tersedia.
- `script.js`: Tersedia.
- `style.css`: Tersedia.
- `README.md`: Tersedia.
- `db_pwd_2611500061.sql`: Tersedia.
- Direktori `img/` dan berkas `foto-profil.jpg`: Tersedia.

### Hasil pemeriksaan layanan

- Apache: Belum diperiksa.
- MySQL: Belum diperiksa.

### Alamat aplikasi P15

`http://localhost/pwd/<nama-direktori-proyek>/pertemuan-15/`

Ganti `<nama-direktori-proyek>` sesuai lokasi proyek di `htdocs`.

### Hasil pemeriksaan baseline P14

Pemeriksaan kode statis pada salinan P14 menemukan perintah INSERT dan UPDATE, penayangan daftar SELECT, serta formulir edit. Aplikasi belum dijalankan untuk memeriksa perilaku di peramban.

- Create (formulir tambah): Kodenya tersedia; hasil berjalan belum diuji.
- Read (daftar data): Kodenya tersedia; hasil berjalan belum diuji.
- Update (edit dan simpan perubahan): Kodenya tersedia; hasil berjalan belum diuji.
- Status pemeriksaan: Belum selesai; perlu pengujian langsung dengan Apache dan MySQL.
- Catatan kendala: ZIP P14 berisi dump SQL yang tidak sama dengan data pada tangkapan layar phpMyAdmin sebelumnya. Dump ZIP memuat ID 1 dan 6, sedangkan tangkapan layar menunjukkan ID 1, 6, 7, dan 8. Verifikasi dan ekspor ulang basis data sebelum digunakan.

## B. Alur DELETE

Alur yang akan diterapkan: READ → tombol Delete → konfirmasi → POST → validasi ID → prepared DELETE → PRG/flash message → READ.

Pemeriksaan kode baseline P14 menunjukkan fitur DELETE belum diimplementasikan. Baris berikut menjelaskan pekerjaan yang perlu dibuat pada P15, bukan hasil implementasi atau pengujian yang sudah selesai.

| Tahap                 | Target implementasi P15                                                                                    | Status pada baseline        |
| --------------------- | ---------------------------------------------------------------------------------------------------------- | --------------------------- |
| Tombol Delete         | Setiap record mempunyai formulir `method="post"`, input tersembunyi `hapus_id`, dan tombol Delete.         | Belum tersedia              |
| Konfirmasi            | `script.js` menangani atribut `data-konfirmasi` dengan `confirm()`; pembatalan mencegah pengiriman.        | Belum tersedia              |
| Pemeriksaan metode    | Hapus hanya diproses untuk POST dengan `hapus_id`; GET tidak menghapus data.                               | Belum tersedia              |
| Validasi kunci utama  | Validasi ID dengan `FILTER_VALIDATE_INT` dan `min_range` 1.                                                | Belum tersedia untuk DELETE |
| Kueri DELETE          | `DELETE FROM tbl_kontak_2611500061 WHERE id = ?` memakai MySQLi prepared statement dan tipe parameter `i`. | Belum tersedia              |
| PRG dan flash message | Simpan status di session, redirect ke `index.php#contact`, tampilkan pesan satu kali.                      | Belum tersedia untuk DELETE |

### Pesan yang ditargetkan

Pesan berikut adalah rancangan yang perlu dipastikan di kode P15 dan belum diverifikasi sebagai perilaku aplikasi:

| Kondisi                   | Pesan target                               |
| ------------------------- | ------------------------------------------ |
| ID tidak valid            | `ID data tidak valid.`                     |
| Persiapan statement gagal | `Kueri penghapusan data gagal disiapkan.`  |
| Eksekusi DELETE gagal     | `Data gagal dihapus dari database.`        |
| DELETE berhasil           | `Data berhasil dihapus.`                   |
| ID tidak ditemukan        | `Data dengan ID tersebut tidak ditemukan.` |

## C. Hasil Pengujian

Pengujian P15 belum dijalankan. Lengkapi hasil aktual setelah fitur DELETE selesai dibuat dan aplikasi dijalankan.

### 1. Pengujian DELETE

| Skenario                                 | Hasil yang diharapkan                                             | Hasil aktual |
| ---------------------------------------- | ----------------------------------------------------------------- | ------------ |
| Klik Delete lalu pilih Batal             | Data tetap ada dan formulir tidak dikirim                         | Belum diuji  |
| Klik Delete lalu pilih OK                | Data hilang dari daftar dan pesan `Data berhasil dihapus.` tampil | Belum diuji  |
| Muat ulang halaman setelah DELETE        | Pesan tidak tampil kembali                                        | Belum diuji  |
| Kirim `hapus_id=abc`                     | `ID data tidak valid.`                                            | Belum diuji  |
| Kirim ID yang tidak ada                  | `Data dengan ID tersebut tidak ditemukan.`                        | Belum diuji  |
| Akses `index.php?hapus_id=1` melalui GET | Data tidak terhapus                                               | Belum diuji  |

### 2. Pengujian siklus CRUD

| Langkah                                             | Hasil aktual                        |
| --------------------------------------------------- | ----------------------------------- |
| Create: tambah data baru                            | Belum diuji                         |
| Read: data tampil pada daftar                       | Belum diuji                         |
| Update: ubah data melalui Edit dan Simpan Perubahan | Belum diuji                         |
| Read: perubahan tampil pada daftar                  | Belum diuji                         |
| Delete: hapus data tersebut                         | Belum diuji; fitur P15 belum dibuat |
| Read: data tidak tampil lagi                        | Belum diuji                         |

- Catatan hasil pengujian: Belum dilakukan.
- Status pengujian: Belum berhasil diselesaikan.
- Catatan kendala: Apache, MySQL, dan aplikasi belum diperiksa langsung; fitur DELETE belum diimplementasikan.

## D. Persiapan UAS

- Ruang lingkup: aplikasi web CRUD satu tabel (Create, Read, Update, Delete).
- Kesiapan lingkungan pengembangan (Apache, MySQL, editor): Belum diverifikasi.
- Kesiapan berkas SQL, README.md, dan Git/GitHub: Berkas proyek dan README tersedia; dump SQL perlu diverifikasi/diekspor ulang. Status Git/GitHub belum diketahui.

## E. Git/GitHub

- Commit bertahap: Belum dapat dicatat; arsip ZIP tidak memuat riwayat Git.
- URL repositori: Belum tersedia.
