# District Wear ⛓️

Website katalog dan pemesanan produk **District Wear** berbasis **HTML, CSS, dan JavaScript murni**. Proyek ini dibuat sebagai landing page sekaligus katalog interaktif yang menampilkan produk streetwear, keranjang belanja, form pemesanan, pilihan pembayaran, dan pengiriman konfirmasi pesanan melalui WhatsApp.

## Ringkasan

Website ini menampilkan identitas brand District Wear dengan tampilan modern bernuansa streetwear. Semua data utama disimpan langsung di `index.html`.

## Fitur 🛒🔍🗒️📦💳

- Katalog produk interaktif dengan **13 item ready stock**
- Filter kategori produk di sidebar
- Pencarian produk berdasarkan nama dan kategori
- Hero slider untuk produk unggulan
- Modal detail produk
- Keranjang belanja dengan update jumlah item
- Form pemesanan langsung di halaman
- Pilihan pengiriman `Take` dan `Delivery`
- Pilihan pembayaran `Cash`, `QRIS`, `SeaBank`, `DANA`, dan `GoPay`
- Alur pembayaran bertahap melalui modal
- Kode promo `districtwear06` dengan diskon `Rp 15.000`
- Tombol kirim pesanan otomatis ke WhatsApp admin
- Desain responsif untuk desktop dan mobile

## Data brand DistrictWear ⛓️

Data berikut sudah diambil dari file `index.html` saat ini:

| Item | Nilai |
|---|---|
| Nama brand | `District Wear` |
| Tagline footer | `SETIAP DISTRIK PUNYA CERITA` |
| Alamat | `Jl. Cihapit No.06` |
| WhatsApp | `0814-6080-9441` |
| Link WhatsApp | `https://wa.me/6281460809441` |
| Instagram | `@K.risnapurty` |
| Link Instagram | `https://instagram.com/K.risnapurty` |
| Email | `krisnapurwaningtyas@gmail.com` |

## Kategori produk 👖👜👔

Website ini memakai 4 kategori utama:

- `Keychain`
- `Apparel`
- `Slayer`
- `Aksesoris & Lifestyle`

## Daftar produk 🛍️🛒

| No | Produk | Kategori | Harga | File gambar |
|---|---|---|---:|---|
| 1 | Keychain Streetwear | Keychain | Rp 15.000 | `keychainstreetwear.webp` |
| 2 | Keychain Streetwear + Lonceng | Keychain | Rp 17.000 | `keychainlonceng.webp` |
| 3 | T-Shirt Boxy Polos | Apparel | Rp 40.000 | `T-shirtboxy.webp` |
| 4 | Longsleeve Boxy Streetwear | Apparel | Rp 110.000 | `Longsleeveboxy.jpg` |
| 5 | Barrel Pants | Apparel | Rp 100.000 | `barrelpants.jpg` |
| 6 | Pants Strip Standar | Apparel | Rp 90.000 | `stripepants.webp` |
| 7 | Slayer Hitam Motif | Slayer | Rp 15.000 | `slayerhitam.jpg` |
| 8 | Slayer Leopard | Slayer | Rp 20.000 | `slayerleopardnew.jpg` |
| 9 | Tumbler Retro | Lifestyle | Rp 40.000 | `tumblerkalcer.webp` |
| 10 | Cincin Streetwear 1 Set | Lifestyle | Rp 50.000 | `paketancincin.jpg` |
| 11 | Stiker Band 1 Set | Lifestyle | Rp 30.000 | `paketanstikerband.webp` |
| 12 | Tas Slimbag / Selempang Streetwear | Lifestyle | Rp 60.000 | `taskalcer.webp` |
| 13 | Tas Ransel Streetwear | Lifestyle | Rp 80.000 | `ranselhitam.jpg` |

## Produk unggulan 📈

Bagian hero slider saat ini memakai 4 produk unggulan berikut:

- `Longsleeve Boxy Streetwear`
- `Keychain Streetwear + Lonceng`
- `Tumbler Retro`
- `Tas Slimbag / Selempang Streetwear`

## Metode pembayaran 💳💵 

Metode pembayaran yang tersedia di website:

- `Cash`
- `QRIS`
- `SeaBank`
- `DANA`
- `GoPay`

Data rekening / akun transfer yang saat ini dipakai:

| Metode | Nomor | Atas Nama |
|---|---|---|
| SeaBank | `9015-7739-6502` | `Krisna Purwwaning Tyas` |
| DANA | `0814-6080-9441` | `Purwantini` |
| GoPay | `0814-6080-9441` | `Krisna Purwaning Tyas` |

Catatan:
- Pembayaran `QRIS` memakai file gambar `QRISDISTRICTWEAR.jpeg`

## Promo 🏷️ 

Promo yang aktif di script saat ini:

| Item | Nilai |
|---|---|
| Kode promo | `districtwear06` |
| Potongan | `Rp 15.000` |

## Struktur file yang digunakan :

```text
.📂
├─ index.html
├─ README.md
├─ JavaScriptWEB
├─ CSSWEB
├─ QRISDISTRICTWEAR.jpeg
├─ keychainstreetwear.webp
├─ keychainlonceng.webp
├─ T-shirtboxy.webp
├─ Longsleeveboxy.jpg
├─ barrelpants.jpg
├─ stripepants.webp
├─ slayerhitam.jpg
├─ slayerleopardnew.jpg
├─ tumblerkalcer.webp
├─ paketancincin.jpg
├─ paketanstikerband.webp
├─ taskalcer.webp
└─ ranselhitam.jpg
```

## Bagian bagian pada WEB DistrictWear :

- `const products` untuk daftar produk
- `const heroFeatured` untuk slider produk unggulan
- `const paymentMethods` untuk daftar metode pembayaran
- `const rekMap` untuk nomor rekening / akun pembayaran
- `PROMO_CODE` untuk kode promo
- `PROMO_DISCOUNT` untuk nilai diskon
- link WhatsApp, Instagram, email, dan alamat di bagian sidebar dan kontak

## Alur pemesanan di website 〰️

1. Pengunjung memilih produk dari katalog
2. Produk masuk ke keranjang
3. Pengunjung mengisi form pemesanan
4. Pengunjung memilih metode pengiriman
5. Pengunjung memilih metode pembayaran
6. Pengunjung lanjut ke modal pembayaran
7. Pengunjung dapat memakai kode promo jika ada
8. Setelah selesai, sistem menyiapkan pesan pesanan
9. Konfirmasi dikirim melalui WhatsApp admin

## Catatan penting pada web 📝

- Website ini adalah **frontend-only** dan belum memakai database
- Semua data tersimpan langsung di file HTML
- Konfirmasi akhir pesanan dilakukan lewat WhatsApp
- Dapat menghubungi Nomor Telfon atau akun Instagram resmi WEB DistrictWear
- Memiliki Kode untuk Promo Produk
# DistrictWear.Merchendise.
