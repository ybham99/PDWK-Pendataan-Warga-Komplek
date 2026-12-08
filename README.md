# PDWK — Sistem Pendataan Warga Komplek

Platform aplikasi web untuk mendigitalisasi proses pencatatan, pembaruan, dan verifikasi data kependudukan rumah tangga secara berkala (triwulanan) di lingkungan komplek perumahan / tingkat RW.

![React](https://img.shields.io/badge/React-19-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-v4-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express.js-000000?style=flat-square&logo=express&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)
![Deployed on Hostinger VPS](https://img.shields.io/badge/Deployed_on-Hostinger_VPS-673DE6?style=flat-square&logo=hostinger&logoColor=white)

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

## Arsitektur Basis Data

Struktur basis data relasional (`pendataan_warga`) terdiri dari 5 tabel utama:

1. **`pengguna`** — Menyimpan kredensial akun dan peran akses (*role*) warga maupun admin/pengurus.
2. **`keluarga`** — Menyimpan informasi induk rumah tangga, nomor KK, dan alamat unit komplek.
3. **`anggota_keluarga`** — Menyimpan rincian individu yang terhubung dengan tabel `keluarga`.
4. **`periode_pendataan`** — Mengatur jadwal aktif pelaporan triwulanan RW.
5. **`pengajuan_verifikasi`** — Mencatat log pengajuan pembaruan data dari warga beserta status validasinya.

## Struktur Direktori

```text
PDWK-Pendataan-Warga-Komplek/
├── backend-warga/     # REST API Server (Node.js, Express, MySQL)
├── frontend-warga/    # Antarmuka Pengguna (React, Vite, Tailwind CSS v4)
└── README.md
```

## Cara Menjalankan di Lokal

### Prasyarat
* Node.js (v18 atau lebih baru)
* MySQL Server


## Kontributor
* **Moch Ilham Elsauma Putra Pratama** — *Full-Stack Web Developer*
