# Bakso Masjo — baksomasjo.my.id

Website warung Bakso Masjo (Sempu, Banyuwangi) dengan menu, harga, dan pemesanan WhatsApp.

- **Domain:** https://baksomasjo.my.id/
- **Status:** LIVE sejak 6 Des 2026 (GitHub Pages, custom domain + Enforce HTTPS aktif; DNS IndoWebsite ns01–ns04.indowebsite.net)
- **WhatsApp pemesanan:** 085156809210 (`wa.me/6285156809210`)
- **Alamat:** Jl. Raya Tegalyasan 4/4, Tegalarum, Sempu, Banyuwangi
- **Jam buka:** Setiap hari 10.00–21.00 WIB
- **Hosting:** GitHub Pages (branch `main`, folder root)
- **Repository:** https://github.com/yrbiz88-jofit/baksomasjo
- **URL Pages bawaan:** https://yrbiz88-jofit.github.io/baksomasjo/

## Cara mengubah menu & harga

Buka `index.html`, cari bagian `const MENU = [...]` di dalam `<script>`.
Ubah `price` (tanpa titik, contoh `12000` = Rp12.000), `name`, atau `desc`, lalu commit.
Website terbit ulang otomatis dalam 1–2 menit.

## Cara mengganti nomor WhatsApp

Di `index.html` ubah dua baris konfigurasi di awal `<script>`:
`WA_NUMBER` (format internasional, contoh `6281234567890`) dan `WA_DISPLAY` (contoh `081234567890`).
Semua tautan `wa.me` dan nomor tampil otomatis mengikuti. Untuk hasil pencarian Google, ganti juga nomor pada meta description, `og:description`, dan `telephone` di JSON-LD (cari teks nomor lama di file).

## Cara mengganti foto

Timpa file di folder `assets/` dengan nama yang sama:
`bakso-kasar.jpg`, `bakso-beranak.jpg`, `mie-ayam-bakso.jpg`, `suasana-warung.jpg`, `og-bakso-masjo.jpg`.
Gunakan foto JPG lebar ±1280px agar halaman tetap ringan.

## DNS untuk GitHub Pages

Di penyedia DNS domain `baksomasjo.my.id`:

| Type | Name | Value |
|---|---|---|
| A | @ | 185.199.108.153 |
| A | @ | 185.199.109.153 |
| A | @ | 185.199.110.153 |
| A | @ | 185.199.111.153 |
| AAAA | @ | 2606:50c0:8000::153 |
| AAAA | @ | 2606:50c0:8001::153 |
| AAAA | @ | 2606:50c0:8002::153 |
| AAAA | @ | 2606:50c0:8003::153 |
| CNAME | www | yrbiz88-jofit.github.io |

Lalu di GitHub: repo ini → Settings → Pages → Custom domain `baksomasjo.my.id` → Enforce HTTPS.
