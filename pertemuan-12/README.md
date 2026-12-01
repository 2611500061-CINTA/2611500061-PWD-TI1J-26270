# pertemuan-12

- menyalin artefak p11 untuk dijadikan baseline p12
- memeriksa kembali tampilan localhost dan kelengkapan berkas
- memeriksa basis data dan kesiapan tabel kontak p12
- Contoh kueri yang berisiko adalah menggabungkan nilai masukan langsung
  ke dalam teks SQL, seperti contoh $sql pada modul. Jika masukan berisi
  karakter khusus SQL, susunan kueri dapat terpengaruh.
- Nilai masukan diikat ke parameter secara terpisah dari struktur
  perintah SQL sebelum kueri dijalankan.
- Jumlah, urutan, dan tipe parameter harus sesuai dengan kolom dan
  placeholder pada kueri.
- menambahkan require_once("fungsi.php"); dan memeriksa apakah masih berfungsi
  require_once("koneksi.php");
- Hasil pengujian:
- Halaman dibuka: Request Method GET.
- Formulir dikirim: Request Method POST.
- Tidak muncul galat PHP.
- Kode pengambilan dan normalisasi sudah ditambahkan ke index.php.
- Pengujian spasi akan diperiksa pada tahap pengujian berikutnya.
- Hasil pemeriksaan:
- Halaman P12 dibuka di browser tanpa galat PHP.
- Pengujian setiap aturan validasi: belum dilakukan.
