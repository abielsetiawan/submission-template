# TanbesuOps: Platform Web Manajemen Pembelian TBS, Timbangan Dua Tahap, dan Persediaan Sawit Terintegrasi pada Ramp Tanbesu
> AXIS 2026 | Frontend Development Competition | GALAKSI 2026

**Kategori:** Kategori A — Business & Enterprise Digitalization  
**Tim:** Tanbesu  
**Perguruan Tinggi:** UNIVERSITAS SULTAN SYARIF KASIM RIAU  
**Status proyek:** Selesai & Siap Uji 

## 1. Ringkasan Proyek

Usaha pengumpulan Tandan Buah Segar (TBS) kelapa sawit (*ramp*) di lapangan umumnya masih mengandalkan buku tulis untuk mencatat berat bruto–tara, potongan sortasi buah muda, stok penampungan, hingga pengiriman *Delivery Order* (DO) ke Pabrik Kelapa Sawit (PKS). Pencatatan manual ini rawan salah hitung pembayaran petani, selisih stok penampungan, dan lambatnya rekap margin harian.

**TanbesuOps (RAMP TANBESU)** hadir sebagai aplikasi web manajemen operasional internal berbasis *Role-Based Access Control* (**Kasir** & **Pimpinan**) yang mengintegrasikan penimbangan dua tahap, kalkulasi berat netto dan potongan sortasi otomatis, cetak nota thermal 80mm, pemantauan kartu stok ramp secara *real-time*, pencatatan pengiriman DO ke PKS, hingga laporan keuangan harian dan ekspor CSV.

## 2. Kategori Studi Kasus

- **A. Business & Enterprise Digitalization:** digitalisasi proses bisnis, produk, transaksi, dan persediaan.
- **B. Organizational Management & Governance:** pengajuan layanan, persetujuan, dan pemantauan administrasi organisasi.
- **C. Collaborative Digital Enterprise Platform:** manajemen proyek, kolaborasi, pembagian tugas, dan ringkasan aktivitas.

**Kategori terpilih:** **Kategori A — Business & Enterprise Digitalization.**  
**Alasan kesesuaian:** TanbesuOps secara langsung mendigitalisasi proses bisnis inti pada usaha pengumpulan TBS kelapa sawit (UKM sektor agribisnis), mencakup pengelolaan daftar harga TBS berdasarkan *grade* (Super, Standar, Buah Muda), pencatatan transaksi pembelian dari petani dan pengiriman DO ke PKS, serta pembaruan otomatis pergerakan persediaan (*inventory* kartu stok ramp) untuk meningkatkan efisiensi kerja dan menekan kesalahan hitung manual.

## 3. Fitur Utama

| No. | Fitur | Peran Pengguna | Keterangan |
| --- | --- | --- | --- |
| 1 | Navigasi & Kontrol Akses Peran (RBAC) | Kasir & Pimpinan | Navigasi sidebar responsif (7 modul terintegrasi) dengan pembatasan hak akses antar peran, tombol **Ganti Peran** cepat untuk simulasi, serta pemilih tipografi antarmuka (`Plus Jakarta Sans` / `Figtree`). |
| 2 | Pencarian & Penyaringan Data | Kasir & Pimpinan | Filter dan pencarian cepat pada direktori petani pemasok, riwayat transaksi penimbangan, kartu stok masuk–keluar, serta laporan pengiriman DO. |
| 3 | Penimbangan Dua Tahap & Nota Thermal 80mm | Kasir & Pimpinan | Pencatatan Tahap 01 (Bruto truk masuk & grade TBS) menuju antrean timbang, dilanjutkan Tahap 02 (Tara, potongan sortasi %, dan potongan kg) dengan kalkulasi netto serta total bayar otomatis dan pratinjau/cetak struk thermal 80mm. |
| 4 | Pengiriman DO ke PKS & Kartu Stok Real-Time | Kasir & Pimpinan | Pencatatan pengiriman TBS ke Pabrik Kelapa Sawit yang otomatis memotong saldo stok penampungan ramp, mencatat histori mutasi stok masuk/keluar, dan menampilkan visualisasi grafik harian. |
| 5 | Kendali Harga Harian, Laporan & Ekspor CSV | Pimpinan | Pembaruan harga beli TBS per *grade* yang langsung berlaku di transaksi baru, manajemen akun pengguna internal, rekap keuangan/margin operasional, serta ekspor data transaksi ke format CSV. |
| 6 | Data Contoh Persisten & Reset Demo | Kasir & Pimpinan | Seluruh data transaksi tersimpan di `localStorage` browser sehingga tidak hilang saat muat ulang halaman, lengkap dengan tombol **Reset Demo** untuk mengembalikan data awal kapan saja. |

## 4. Teknologi yang Digunakan

- **Teknologi frontend:** HTML5 semantik, CSS3 (variabel desain terstruktur, Flexbox & CSS Grid responsif, `@media print` untuk nota thermal 80mm), dan Vanilla JavaScript (ES6+) tanpa ketergantungan *build tool*.
- **Visualisasi & tipografi:** Chart.js `v4.4.3` (via jsDelivr CDN), Google Fonts (`Plus Jakarta Sans`, `Figtree`, dan `JetBrains Mono` khusus nota thermal), serta ikon antarmuka dan logo SVG kustom (`assets/logo-tanbesu.svg`).
- **Sumber data:** Data simulasi internal terstruktur yang disimpan secara persisten di penyimpanan lokal browser (`localStorage`) melalui modul `js/store.js`.
- **Hosting:** GitHub Pages.

## 5. Alur Pengguna

1. **Masuk ke Sistem:** Pengguna membuka halaman masuk, memilih peran (**Kasir** atau **Pimpinan**), lalu diarahkan ke **Dashboard Operasional** yang menampilkan strip harga harian, kartu KPI ringkas, grafik transaksi, dan status antrean timbang.
2. **Tahap 01 — Timbang Bruto (Masuk):** Kasir memilih petani pemasok, memasukkan nomor plat truk, *grade* TBS, dan berat bruto (kg). Sistem memvalidasi input dan memasukkan kendaraan ke daftar **Antrean Timbang**.
3. **Tahap 02 — Timbang Tara & Sortasi (Keluar):** Kasir memilih truk dari antrean, memasukkan berat tara (kg) serta potongan sortasi (% atau kg). Sistem menghitung berat kotor, potongan, berat netto, dan total pembayaran rupiah secara otomatis secara *real-time*.
4. **Simpan Transaksi, Update Stok & Cetak Nota:** Saat transaksi disimpan, stok ramp otomatis bertambah, riwayat transaksi tercatat, dan jendela **Nota Thermal 80mm** tampil siap dicetak.
5. **Pengiriman DO ke PKS:** Pengguna mencatat pengiriman TBS keluar ke PKS; sistem memvalidasi ketersediaan stok, mengurangi saldo stok ramp otomatis, dan mencatatnya di riwayat DO serta kartu stok.
6. **Kendali Manajerial (Peran Pimpinan):** Pimpinan beralih peran melalui tombol **Ganti Peran** (atau login Pimpinan) untuk memperbarui harga TBS harian, meninjau laporan margin/keuangan, mengelola akun operator, serta mengekspor laporan ke berkas `.csv`.

## 6. Menjalankan Karya

Aplikasi ini merupakan web frontend statis murni tanpa proses instalasi *dependency* atau *build* (`zero-build`).

**Opsi 1 — Akses Langsung (Live Deployment):**
Buka langsung tautan GitHub Pages pada Bagian 8 menggunakan browser modern (Chrome, Edge, Firefox, atau Safari) pada perangkat desktop maupun *smartphone*.

**Opsi 2 — Menjalankan Secara Lokal:**
1. *Clone* repositori ini atau unduh sebagai ZIP lalu ekstrak:
   ```bash
   git clone [https://github.com/agungsyhig-UR/submission-template.git](https://github.com/agungsyhig-UR/submission-template.git)
   cd submission-template
