# PDWK — Sistem Pendataan Warga Komplek

Platform aplikasi web untuk mendigitalisasi proses pencatatan, pembaruan, dan verifikasi data kependudukan rumah tangga secara berkala (triwulanan) di lingkungan komplek perumahan / tingkat RW.

🌐 **Live Demo:** [pendataanwargiku.tech](https://pendataanwargiku.tech)

---

## Latar Belakang

Proses pendataan warga secara manual menggunakan formulir kertas atau pesan berantai sering menimbulkan kendala seperti duplikasi data, keterlambatan rekapitulasi triwulanan pengurus RW, hingga sulitnya melacak perubahan status anggota keluarga (pindah, kelahiran, atau perubahan domisili). 

Aplikasi **PDWK** dirancang menggunakan pendekatan *Design Thinking* untuk menghadirkan alur pelaporan mandiri yang mudah digunakan oleh warga sekaligus mempermudah pengurus RW dalam memvalidasi data secara terpusat.

## Fitur Utama

* **Autentikasi & Manajemen Peran Pengguna:** Pemisahan hak akses antara warga (kepala keluarga) dan pengurus RT/RW sebagai verifikator.
* **Manajemen Data Keluarga & Anggota Keluarga:** Pencatatan data Kartu Keluarga (KK), alamat blok/nomor rumah, serta detail masing-masing anggota keluarga.
* **Periode Pendataan Triwulanan:** Pengelolaan siklus pelaporan berkala sehingga riwayat perubahan data warga tiap triwulan terdokumentasi dengan rapi.
* **Pengajuan & Verifikasi Data:** Warga dapat mengajukan pembaruan data secara daring dan memantau status persetujuan (menunggu, disetujui, atau perlu revisi) dari pengurus RW.

## Teknologi yang Digunakan

* **Frontend:** React, Vite, Tailwind CSS v4
* **Backend:** Node.js, Express REST API
* **Database:** MySQL
* **Deployment:** Ubuntu VPS, Nginx, PM2

## Arsitektur Basis Data

Struktur basis data relasional (`pendataan_warga`) terdiri dari 5 tabel utama:

1. **`pengguna`** — Menyimpan kredensial akun dan peran akses (*role*) warga maupun admin/pengurus.
2. **`keluarga`** — Menyimpan informasi induk rumah tangga, nomor KK, dan alamat unit komplek.
3. **`anggota_keluarga`** — Menyimpan rincian individu yang terhubung dengan tabel `keluarga`.
4. **`periode_pendataan`** — Mengatur jadwal aktif pelaporan triwulanan RW.
5. **`pengajuan_verifikasi`** — Mencatat log pengajuan pembaruan data dari warga beserta status validasinya.

## Cara Menjalankan di Lokal

### Prasyarat
* Node.js (v18 atau lebih baru)
* MySQL Server
