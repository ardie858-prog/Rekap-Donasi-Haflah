# 💧 Rekap Otomatis Iyuran, Donasi & Pengeluaran Haflah — PP AL-AS'ADY

Aplikasi web berbasis **Smart Text Parser** dengan antarmuka **Liquid Glass 3D**, animasi partikel air interaktif, serta sinkronisasi **Cloud Database (Firebase Firestore)** untuk memudahkan panitia **Haflah Pondok Pesantren AL-AS'ADY** dalam merekap pembayaran santri per kelas, sumbangan alumni & donatur luar, serta rincian pengeluaran acara secara bersamaan antar perangkat (Android & iPhone).

---

## 🔥 Aktivasi Database Cloud (Agar Semua HP Panitia Sinkron Otomatis)

Aplikasi ini terhubung langsung ke proyek Firebase **`rekap-haflah-alasady`**. Agar status berubah dari *PERLU ATURAN FIRESTORE* menjadi **DATABASE AKTIF • SINKRON INSTAN** (hijau), publikasikan aturan berikut di [Firebase Console](https://console.firebase.google.com/):

1. Buka proyek **rekap-haflah-alasady** → **Build** → **Firestore Database** → tab **Rules**.
2. Ganti isi aturan dengan kode berikut lalu klik **Publish**:
   ```javascript
   rules_version = '2';
   service cloud.firestore {
     match /databases/{database}/documents {
       match /artifacts/{appId}/public/data/{document=**} {
         allow read, write: if true;
       }
     }
   }
   ```
3. Kembali ke aplikasi dan klik tombol **Sync DB** (atau klik badge status di atas judul). Seluruh data lokal akan otomatis tersinkron ke server.

---

## ✨ Fitur Utama

1. **Smart Text Parser (Otomatis dari WhatsApp)**
   - Cukup salin-tempel daftar dari grup WhatsApp, sistem otomatis merapikan huruf kapital, kelas, nama orang tua, alamat, serta nominal pembayaran (default otomatis **Rp 70.000**).
2. **Menu Sumbangan Alumni & Donatur Luar**
   - Pencatatan terpisah untuk sumbangan dari **Alumni** maupun **Donatur Luar** dengan tombol edit cepat pada setiap baris.
3. **Menu Detail Pengeluaran Lengkap**
   - Mencatat keperluan/item, bidang/kategori, tanggal, detail nota/PJ, serta total biaya yang otomatis memotong **Sisa Saldo Akhir**.
4. **Cetak Laporan Resmi / Simpan PDF & Salin WA**
   - **Cetak / PDF**: Mengubah tampilan menjadi Kop Surat Resmi Panitia Haflah PP AL-AS'ADY lengkap dengan tabel Santri, Donatur, Pengeluaran, ringkasan Sisa Saldo Akhir, dan kolom tanda tangan.
   - **Salin WA**: Menyalin seluruh rekapitulasi ke format pesan WhatsApp yang rapi.