# Okedeh SIPLAH

Toko Online ATK dan Sarpras Sekolah.

Okedeh SIPLAH bukan sistem SIPLah Kemendikdasmen, bukan mitra resmi
Kemendikdasmen, dan belum terdaftar sebagai penyedia di PPMSE SIPLah
mana pun. Transaksi jalur SIPLah resmi diselesaikan sekolah di mitra
PPMSE resmi.

Hasil `buat-etalase.py` per 2026-12-15: katalog publik 93 item
(88 item katalog + 5 paket) dalam satu berkas `index.html` 1,358,008 byte.
CSS sama dengan `static/style.css` aplikasi dan sprite ikon sama dengan
`templates.py`. Foto WebP disimpan sekali per produk.

## Peran katalog publik

Halaman ini katalog pengarah untuk sekolah: cari dan saring katalog,
detail produk, bandingkan maksimal 4 produk, daftar simpan, daftar
kebutuhan, dan ringkasan pengajuan penawaran yang diunduh, dicetak,
atau disalin untuk dikirim ke operator Okedeh SIPLAH. Daftar kebutuhan
dan daftar simpan tersimpan di perangkat pengguna.

Pengajuan dari katalog ini belum pesanan dan belum pembayaran. Operator
membalas penawaran tertulis berisi stok, harga pasti, dan ongkir.
Transaksi, surat pesanan, pengiriman, pemeriksaan per item, BAST,
invoice, pembayaran, dan kuitansi berjalan bersama operator sesudah
penawaran disepakati. Bayar sesudah barang diterima, diperiksa, dan
BAST. Invoice memakai nilai barang yang lulus BAST.

Ongkir belum ditetapkan di katalog, bukan nol. Ongkir pasti dinyatakan
pada penawaran sebelum sepakat. Rekening pembayaran dinyatakan pada
invoice, tidak ditampilkan di katalog publik.

## Kelengkapan katalog

Bisa keranjang: 53 item. Minta penawaran:
19 item. Informasi saja: 21 item
(buku menunggu identitas lengkap, materai jalur resmi, satu item
digabung ke produk pengganti). Stok yang tampil hanya stok terverifikasi
operator; stok lain dikonfirmasi sebelum penawaran disepakati.

| Kelompok | Mode | Jumlah |
|---|---|---|
| ATK | informasi | 1 |
| ATK | keranjang | 27 |
| ATK | penawaran | 3 |
| Buku pelajaran | informasi | 19 |
| Elektronik dan peralatan | keranjang | 5 |
| Elektronik dan peralatan | penawaran | 1 |
| Jasa cetak custom | penawaran | 5 |
| Kebersihan dan pertamanan | keranjang | 11 |
| Kebersihan dan pertamanan | penawaran | 4 |
| Materai (khusus) | informasi | 1 |
| Mebel dan perlengkapan ruang | keranjang | 3 |
| Mebel dan perlengkapan ruang | penawaran | 2 |
| Olahraga | keranjang | 3 |
| Olahraga | penawaran | 3 |
| Paket | keranjang | 4 |
| Paket | penawaran | 1 |

Kredit foto tersedia di halaman Kredit Foto Produk.
Regenerasi: `~/venv/bin/python buat-etalase.py` dari folder app.
Skrip generator tidak mempublish apa pun.
