# Buku Kas PHBI — Masjid Jami Al-Ishlah

Paket ini berisi halaman `buku-kas-phbi.html` untuk pencatatan keuangan kegiatan PHBI Isra Mi'raj 1448 H.

## Fitur
- Ringkasan pemasukan, pengeluaran, saldo, target Rp7.950.000 dan progres.
- Input pemasukan, pengeluaran, serta donasi barang (dipisahkan dari saldo kas).
- Kategori donasi khusus, swadaya RT 19–22, proposal pra-usaha, dan donasi lain.
- RAB 15 item dengan total Rp7.950.000 dan realisasi.
- Cetak / Simpan PDF, unduh CSV, cadangkan dan pulihkan JSON.

## Catatan penting
Versi ini menyimpan data di browser perangkat yang dipakai (localStorage). Data tidak otomatis tersinkron antarperangkat, tidak memiliki login/otorisasi, dan belum terhubung ke Supabase. Jangan gunakan sebagai sistem kas bersama/produksi sebelum database online, autentikasi, dan pembatasan hak akses dipasang.

## Integrasi ke website yang sudah ada
Letakkan `buku-kas-phbi.html` di folder root repository website. Untuk menampilkannya di navigasi utama, tambahkan tautan:
`<a href="buku-kas-phbi.html">Buku Kas PHBI</a>`

Halaman ini dibuat sebagai modul tambahan; tidak mengganti `index.html`, `admin.html`, atau file website yang sudah ada.
