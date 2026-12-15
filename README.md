# Etalase Satu Berkas Okedeh App

Hasil `buat-etalase.py` per 2026-12-15: 53 produk tayang, satu berkas
`index.html` 943,477 byte. CSS sama persis dengan `static/style.css` aplikasi,
sprite ikon sama dengan `templates.py`, foto WebP 560px disimpan sekali per produk
dan dipakai kartu serta modal. Pencarian sinonim, filter kategori, daftar belanja
localStorage, salin ringkasan permintaan, dan bisa dibuka offline sesudah termuat penuh.

Harga penawaran belum termasuk ongkir; ongkir dinyatakan pada penawaran tertulis.
Foto representasi jenis produk. Bukan SIPLah resmi.

Regenerasi: `~/venv/bin/python buat-etalase.py` dari folder app.
Publish tidak dilakukan skrip ini; `index.html` dan `sitemap.xml` siap dipublish parent.
