# Etalase Satu Berkas Okedeh App — Siap SIPLAH

Nama utama tetap Okedeh App. Siap SIPLAH adalah nama tambahan atau deskriptor kesiapan tahapan belanja, bukan klaim resmi: Okedeh App bukan SIPLah, bukan mitra resmi Kemendikdasmen, dan belum terdaftar sebagai penyedia di PPMSE SIPLah mana pun.

Hasil `buat-etalase.py` per 2026-12-15: 93 item katalog
(88 item RKAS + 5 paket), satu berkas
`index.html` 1,466,882 byte. CSS sama dengan `static/style.css` aplikasi,
sprite ikon sama dengan `templates.py`, foto WebP 420px disimpan sekali per
produk. Katalog, komponen paket, pajak (PPN dari DPP nilai lain sesuai
konfigurasi aplikasi), identitas platform, dan kredit foto dibaca dari
aplikasi Flask. Bisa dibuka offline sesudah termuat penuh.

## Alur toko lokal

Beranda, kategori, pencarian sinonim dan saran, filter stok dan harga,
sortir, detail dan produk terkait, terakhir dilihat, daftar simpan,
bandingkan maksimal 4, keranjang paket terpecah komponen plus diskon,
impor daftar kebutuhan RKAS CSV, checkout 3 langkah, pengajuan bernomor
`OKD-YYYYMMDD-XXXXXX`, penawaran berversi, surat pesanan `PO/<kode>`,
panel simulasi platform, surat jalan `SJ/<kode>`, pemeriksaan per item,
komplain dan retur, BAST `BAST/<kode>` dari barang lulus, proforma
`PROFORMA/<kode>` bukan tagihan pembayaran, invoice `INV/<kode>` hanya
sesudah BAST, pembayaran sebagian atau penuh tercatat lokal dengan bukti,
kuitansi `KWT/<kode>` sesudah lunas lokal, bundel arsip cetak dan unduh,
Pesanan Saya, pesan ulang, ulasan pesanan selesai, akun lokal sekolah,
bantuan, dan panel simulasi. Semua persisten di localStorage peramban,
ekspor dan impor JSON, ekspor CSV keranjang, penawaran, dan pesanan.

Ongkir belum ditetapkan di katalog dan keranjang, bukan nol. Ongkir pasti
dinyatakan pada penawaran sebelum sepakat. Harga termasuk pajak dengan
rincian DPP, DPP nilai lain, dan PPN. Rekening, VA, dan QRIS tidak
ditampilkan dan tidak dikarang; rekening tujuan dikonfirmasi platform.

## Kelengkapan katalog

Bisa keranjang: 53 item. Minta penawaran: 19
item (harga pasar terendah bersumber bila di atas pagu, jasa cetak custom,
harga acuan loncat, paket tertahan komponen). Informasi saja:
21 item (buku identitas TIDAK DITEMUKAN dengan jalur
minta penawaran, materai jalur resmi, item digabung ke pengganti).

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

## Audit permukaan

Jalan lokal: katalog, cari, kategori, filter, sortir, detail, terkait,
terakhir dilihat, simpan, banding, keranjang, impor RKAS CSV, checkout,
pengajuan, penawaran, dokumen cetak A4, pemeriksaan, komplain dan retur,
BAST, proforma, invoice, pembayaran tercatat, kuitansi, arsip, akun lokal,
bantuan, ekspor dan impor.

Simulasi lokal berlabel: konfirmasi stok dan reservasi, pengiriman dan
surat jalan, verifikasi atau penolakan pembayaran, panel platform,
antrean, keuangan, laporan nilai BAST, stok menipis, dan funnel dari
pesanan lokal.

Butuh server atau platform nyata: pengiriman pengajuan ke operator, stok
dan harga yang disepakati, rekening dan rekonsiliasi dana nyata, faktur pajak, akun
bersama antarperangkat, notifikasi, wilayah dan ongkir yang disepakati, identitas
badan usaha dan PKP terverifikasi, integrasi SIPLah resmi, Dapodik, ARKAS,
serta impor XLSX langsung (simpan sebagai CSV untuk etalase statis).

Foto representasi jenis produk, kredit foto di halaman Bantuan.
Bukan SIPLah resmi. Regenerasi: `~/venv/bin/python buat-etalase.py` dari
folder app. Publish tidak dilakukan skrip ini.
