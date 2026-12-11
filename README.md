# HypeTix

**Website Informasi dan Pemesanan Tiket Konser serta Event Musik**

Tugas Ujian Akhir Semester (UAS) mata kuliah Desain Web, Kelas A.

## Kelompok 1

Program Studi Teknik Informatika, Fakultas Teknik, Universitas Pancasila
Tahun Akademik 2026/2027. Dosen pengampu: Ari Wibowo, S.Kom., M.Kom.

## Anggota

| No  | Nama                     | NPM        |
| --- | ------------------------ | ---------- |
| 1   | Muhammad Rasha Zein      | 4525210042 |
| 2   | Mochammad Jihan Isfalana | 4525210110 |
| 3   | Nur Wahyu Muhtiin Haniv  | 4525210078 |
| 4   | Ilham Baihaqi            | 4525210029 |
| 5   | Muzaki Arifin            | 4525210051 |

## Tech

| Teknologi             | Penggunaan                                                                                                          |
| --------------------- | ------------------------------------------------------------------------------------------------------------------- |
| HTML5                 | Struktur halaman dengan elemen semantik: `header`, `nav`, `main`, `section`, `article`, `aside`, `footer`           |
| CSS3                  | Berkas eksternal `assets/css/style.css` dengan CSS variable, bayangan offset, dan dukungan `prefers-reduced-motion` |
| Bootstrap 5.3.3       | Grid, navbar, card, modal, alert, accordion, dan komponen form; disertakan secara lokal di `assets/vendor/`         |
| Google Fonts          | Righteous untuk judul dan Poppins untuk isi                                                                         |
| Validasi form         | Atribut HTML5 (`required`, `minlength`, `type="email"`, `min`, `max`) dan CSS `:user-invalid`                       |

### Cara menjalankan

Buka `UAS_DesainWeb_HypeTix (1)/HypeTix/index.html` di browser. Tidak diperlukan server atau instalasi. Koneksi internet diperlukan untuk memuat font Google, Bootstrap sudah tersedia secara lokal.

### Struktur folder

```
UAS_DesainWeb_HypeTix (1)/HypeTix/
├── index.html          Beranda
├── konser.html         Katalog 6 konser dengan modal detail
├── tiket.html          Form pemesanan dan daftar harga
├── terima-kasih.html   Konfirmasi setelah form lolos validasi
├── tentang.html        Alur pemesanan, FAQ, dan tim pembuat
└── assets/
    ├── css/style.css   Gaya kustom
    ├── img/            Poster konser (SVG dan JPEG)
    └── vendor/         Bootstrap 5.3.3 (lokal)
shots/                  Screenshot hasil uji responsif dan UX
```

## Studi Kasus

Minat anak muda terhadap konser dan festival musik terus meningkat, tetapi informasi jadwal, harga, dan proses pembelian tiket sering tersebar di banyak tempat. Calon penonton harus berpindah halaman dan tidak jarang kehabisan tiket. HypeTix dirancang sebagai satu website yang menyatukan informasi konser dan pemesanan tiket dalam alur yang singkat dan jelas.

**Tujuan**

- Menyediakan katalog konser dan event musik yang mudah dijelajahi, lengkap dengan detail tiap konser.
- Menyediakan form pemesanan tiket dengan validasi HTML5 dan daftar harga yang jelas.
- Menerapkan HTML5 semantik, CSS eksternal, dan Bootstrap 5 pada tampilan yang responsif serta memiliki identitas visual sendiri.

**Target pengguna**: pelajar, mahasiswa, dan pekerja muda usia sekitar 17 sampai 30 tahun yang aktif mencari hiburan musik. Pengguna umumnya mengakses lewat smartphone, sehingga tampilan dirancang _mobile-first_ dan tetap nyaman di tablet maupun desktop.

**Identitas visual**: gaya _vibrant_ dan _block-based_ dalam mode gelap, dengan latar `#020617`, aksen hijau `#22C55E`, dan bayangan offset ungu `#A78BFA`.

**Halaman**: Beranda, Konser, Pesan Tiket, dan Tentang, yang terhubung lewat navbar, ditambah halaman konfirmasi `terima-kasih.html`.

## Hasil Screenshot Tampilan

Tangkapan layar bagian atas tiap halaman pada tiga ukuran layar: desktop (1366 px), tablet (768 px), dan smartphone (375 px). Versi halaman penuh (_full page_) tersedia di folder `shots/`.

<table>
  <tr>
    <th align="left">Halaman</th>
    <th>Desktop (1366 px)</th>
    <th>Tablet (768 px)</th>
    <th>Smartphone (375 px)</th>
  </tr>
  <tr valign="top">
    <td><b>Beranda</b><br>index.html</td>
    <td><img src="shots/index_desktop.png" width="420" alt="Beranda desktop"></td>
    <td><img src="shots/index_tablet.png" width="220" alt="Beranda tablet"></td>
    <td><img src="shots/index_hp.png" width="140" alt="Beranda smartphone"></td>
  </tr>
  <tr valign="top">
    <td><b>Konser</b><br>konser.html</td>
    <td><img src="shots/konser_desktop.png" width="420" alt="Konser desktop"></td>
    <td><img src="shots/konser_tablet.png" width="220" alt="Konser tablet"></td>
    <td><img src="shots/konser_hp.png" width="140" alt="Konser smartphone"></td>
  </tr>
  <tr valign="top">
    <td><b>Pesan Tiket</b><br>tiket.html</td>
    <td><img src="shots/tiket_desktop.png" width="420" alt="Pesan tiket desktop"></td>
    <td><img src="shots/tiket_tablet.png" width="220" alt="Pesan tiket tablet"></td>
    <td><img src="shots/tiket_hp.png" width="140" alt="Pesan tiket smartphone"></td>
  </tr>
  <tr valign="top">
    <td><b>Tentang</b><br>tentang.html</td>
    <td><img src="shots/tentang_desktop.png" width="420" alt="Tentang desktop"></td>
    <td><img src="shots/tentang_tablet.png" width="220" alt="Tentang tablet"></td>
    <td><img src="shots/tentang_hp.png" width="140" alt="Tentang smartphone"></td>
  </tr>
</table>

## Hasil Uji UX

### Pop-up dan komponen interaktif

- **Modal Cara Memesan Tiket** di Beranda dibuka dari tombol Cara Pesan dan ditutup dengan tombol Tutup, ikon ×, atau tombol Escape.

  <img src="shots/impl_modal_cara.png" width="600" alt="Modal Cara Memesan Tiket">

- **Modal detail konser** (6 modal di halaman Konser) dibuka dari tombol Detail.

  <img src="shots/impl_modal_detail.png" width="600" alt="Modal detail konser">

- **Alert** muncul di tiga tempat: promo early bird di Beranda, info form di Pesan Tiket, dan notifikasi sukses di halaman konfirmasi.
- **Accordion FAQ** di halaman Tentang membuka dan menutup panelnya.
- **Navbar** berubah menjadi menu hamburger di layar di bawah 992 px.

### Form dan validasi

- Submit form kosong diblokir oleh browser, dan field wajib ditandai.
- Field yang salah, misalnya email tidak valid, diberi border merah lewat CSS `:user-invalid`.

  <img src="shots/impl_form_invalid.png" width="600" alt="Form dengan field email tidak valid">

- Form yang terisi lengkap dan lolos validasi dikirim dengan metode GET ke `terima-kasih.html`.

  <img src="shots/impl_form_terisi.png" width="600" alt="Form terisi lengkap">
  <img src="shots/impl_form_sukses.png" width="600" alt="Halaman konfirmasi setelah form dikirim">

### Hasil uji otomatis

Pengujian diulang pada 11 Desember 2026 dengan Playwright dan Chromium (headless). Halaman dimuat dari berkas lokal pada viewport 375×812, 768×1024, dan 1366×768. Font Google diblokir selama pengujian, sehingga font cadangan dipakai.

| Aspek yang diuji                                                                                           | Cakupan                    | Hasil            |
| ---------------------------------------------------------------------------------------------------------- | -------------------------- | ---------------- |
| Tanpa scroll horizontal                                                                                    | 5 halaman × 3 ukuran layar | 15 dari 15 lulus |
| Tanpa error JavaScript                                                                                     | 5 halaman × 3 ukuran layar | 15 dari 15 lulus |
| Footer copyright tampil                                                                                    | 5 halaman × 3 ukuran layar | 15 dari 15 lulus |
| Navbar hamburger di bawah 992 px, menu penuh di atasnya                                                    | 5 halaman × 3 ukuran layar | 15 dari 15 lulus |
| Jumlah kolom card: 1, 2, 3 untuk konser dan event; 1, 2, 4 untuk fitur                                     | Beranda dan Konser         | 9 dari 9 lulus   |
| Modal Cara Pesan dibuka dan ditutup dengan Escape                                                          | Beranda                    | Lulus            |
| Modal detail konser dibuka dan ditutup                                                                     | Konser                     | Lulus (6 modal)  |
| Accordion FAQ membuka item yang tertutup                                                                   | Tentang                    | Lulus (4 item)   |
| Alert promo tampil                                                                                         | Beranda                    | Lulus            |
| Submit kosong diblokir; nama kurang dari 3 karakter, email tidak valid, dan jumlah lebih dari 6 terdeteksi | Pesan Tiket                | Lulus            |
| Field salah ditandai `:user-invalid`                                                                       | Pesan Tiket                | Lulus            |
| Form valid berpindah ke `terima-kasih.html` dengan data GET                                                | Pesan Tiket                | Lulus            |

Total: 86 cek fungsi lulus dan 1 temuan (lihat Keterbatasan).

### Keterbatasan

- Data konser, harga, dan promo bersifat fiktif.
- Tidak ada JavaScript buatan sendiri, sehingga filter genre, perhitungan total otomatis, dan penyimpanan pesanan ke server belum tersedia. Halaman konfirmasi bersifat statis dan tidak menampilkan isi pesanan.
- Tautan "Beli Tiket" membawa parameter `?event=...`, tetapi halaman Pesan Tiket belum membacanya, sehingga konser harus dipilih manual. _(Temuan uji.)_
- Pengujian dilakukan lewat emulasi browser, bukan perangkat fisik.

---

© 2026 HypeTix. UAS Desain Web, Teknik Informatika, Universitas Pancasila. Kelompok 1.
Data konser, harga, dan promo dalam proyek ini bersifat fiktif dan hanya untuk keperluan tugas akademik.
