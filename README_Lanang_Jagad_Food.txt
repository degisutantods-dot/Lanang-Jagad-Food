LANANG JAGAD FOOD - PROTOTIPE V1

Isi paket:
- app.py: aplikasi Streamlit
- requirements.txt: dependensi

Menjalankan secara lokal:
1. Instal Python.
2. Buka terminal pada folder aplikasi.
3. Jalankan: pip install -r requirements.txt
4. Jalankan: streamlit run app.py

Admin:
- Buka menu Admin.
- Kata sandi awal prototipe: ljf-admin-ganti
- Segera ganti mekanisme kata sandi sebelum aplikasi dipublikasikan.

QRIS manual:
1. Masuk Admin > Pengaturan QRIS.
2. Unggah gambar QRIS merchant.
3. Simpan QRIS.
4. Pembeli akan melihat QRIS saat checkout dan mengunggah bukti pembayaran.
5. Admin memeriksa bukti lalu memperbarui status pesanan.

Penting:
- Ini prototipe; belum memakai payment gateway dan tidak memverifikasi transaksi bank secara otomatis.
- Gunakan QRIS merchant resmi yang disetujui pemilik usaha.
- Sebelum dipakai sungguhan, tambahkan autentikasi admin yang aman, HTTPS, backup database,
  kebijakan privasi, serta prosedur verifikasi pembayaran dan pengantaran.
- Untuk deployment Streamlit Community Cloud, unggah app.py dan requirements.txt ke repository.
