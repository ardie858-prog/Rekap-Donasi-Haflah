# 💧 Rekap Otomatis Iyuran & Donasi Haflah — PP AL-AS'ADY

Aplikasi web berbasis **Smart Text Parser** dengan antarmuka **Liquid Glass 3D**, animasi partikel air interaktif, serta efek suara tetesan air untuk memudahkan panitia **Haflah Pondok Pesantren AL-AS'ADY** (Planggiran, Blega, Bangkalan) dalam merekap data pembayaran santri per kelas maupun sumbangan alumni & donatur luar.

---

## ✨ Fitur Utama

1. **Smart Text Parser (Otomatis dari WhatsApp)**
   - Cukup salin-tempel daftar dari grup WhatsApp (meskipun format penulisan tidak seragam seperti `1nama:salman`, `2 nama :`, dll.), sistem otomatis merapikan huruf kapital, kelas, nama orang tua, alamat, serta nominal pembayaran.
   - Mendukung pengelompokan otomatis per kelas (**Sanawiyah 1, 2, 3**, Kelas 1–6, Aliyah, dll.).
2. **Menu Sumbangan Alumni & Donatur Luar**
   - Pencatatan terpisah untuk sumbangan dari **Alumni** maupun **Donatur Luar**, yang otomatis digabungkan dalam perhitungan total keseluruhan dana (*Grand Total*).
3. **Cetak Laporan Resmi / Simpan PDF & Salin WA**
   - **Cetak / PDF**: Mengubah tampilan secara otomatis menjadi Kop Surat Resmi Panitia Haflah PP AL-AS'ADY lengkap dengan ringkasan saldo dan kolom tanda tangan Ketua & Bendahara.
   - **Salin WA**: Menyalin seluruh rekapitulasi santri per kelas dan daftar donatur ke format pesan WhatsApp yang rapi.
4. **Logo Pondok Adaptif & Aura Partikel**
   - Mendukung unggah logo pondok secara langsung (tersimpan otomatis di browser) atau meletakkan file `logo-pp.png` di dalam repositori GitHub. Warna bingkai dan semburan partikel di sekitar logo otomatis menyesuaikan warna dominan logo.
5. **Keamanan Data & Navigasi Cepat**
   - **Auto-Save (`localStorage`)**, **Undo / Redo**, **Backup & Import (`.json`)**, **Ekspor Excel (`.csv`)**, serta konfirmasi geser (*Swipe Actions*) di ponsel agar data tidak terhapus atau berubah secara tidak sengaja.

---

## 🚀 Cara Mengaktifkan di GitHub Pages

1. Buat repositori baru di GitHub (misalnya: `rekap-haflah-alasady`).
2. Unggah file **`index.html`** dan **`README.md`** (opsional: tambahkan file gambar logo dengan nama **`logo-pp.png`** dan file kosong **`.nojekyll`**).
3. Masuk ke menu **Settings** → **Pages** pada repositori GitHub Anda.
4. Pada bagian **Build and deployment** → **Branch**, pilih `main` dan folder `/ (root)`, lalu klik **Save**.
5. Tunggu 1–2 menit hingga tautan website aktif dan siap dibagikan ke seluruh panitia.
