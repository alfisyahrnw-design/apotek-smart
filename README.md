# 💊 Apotek Smart — Kasir Cross-Sell & Up-Sell

Website kasir apotek pintar dengan fitur cross-selling dan up-selling berbasis AI (Claude).

## ✨ Fitur

- **🤖 AI Powered** — Saran cross-sell & up-sell otomatis dari Claude AI berdasarkan produk yang dipilih
- **💬 Script Kasir** — Script penawaran siap pakai yang bisa langsung diucapkan kasir
- **🔍 Pencarian Cepat** — Cari 789+ produk dengan filter tipe (Obat, Umum, Alkes, Jasa)
- **📦 Manajemen Data** — Tambah, edit, hapus produk langsung dari browser
- **📂 Import / Export** — Import data JSON, export data ke file
- **📊 Dashboard Stok** — Pantau stok hampir habis dan stok habis sekaligus
- **💾 Auto-save** — Perubahan data tersimpan otomatis di browser (localStorage)

## 🚀 Deploy ke GitHub Pages

1. **Fork / Clone** repo ini
2. **Upload file ini** ke repo GitHub baru
3. **Aktifkan GitHub Pages** di Settings → Pages → Source: `main` branch, folder `/root`
4. Website langsung live di `https://username.github.io/nama-repo`

## 📁 Struktur File

```
apotek-kasir/
├── index.html        ← Aplikasi utama (single file)
├── products.json     ← Data 789 produk apotek
└── README.md
```

## 💡 Cara Pakai

### Kasir Mode
1. Buka halaman **Kasir** (default)
2. Cari / klik produk yang sedang dibeli pelanggan di sidebar kiri
3. AI otomatis memberi **saran produk tambahan** (cross-sell & up-sell)
4. Baca **script penawaran** yang sudah disiapkan — tinggal ucapkan ke pelanggan!

### Data Mode
1. Klik **Data Produk** di header
2. **Tambah produk** baru dengan klik tombol `+ Tambah Produk`
3. **Edit** atau **hapus** produk yang ada
4. **Import** data dari file JSON
5. **Export** semua data sebagai backup

## 🛠️ Teknologi

- **Vanilla HTML/CSS/JS** — Tidak butuh server, langsung buka di browser
- **Claude AI API** — Untuk saran cross-sell & up-sell cerdas
- **localStorage** — Penyimpanan perubahan data lokal
- **GitHub Pages** — Hosting gratis

## 📝 Update Data Produk

Untuk update data produk secara massal:
1. Export data dari sistem POS ke format JSON
2. Gunakan tombol **Import JSON** di halaman Data Produk
3. Atau edit langsung file `products.json` dan push ke GitHub

---
Made with 💊 for Apotek Indonesia
