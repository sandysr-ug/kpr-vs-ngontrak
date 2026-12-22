# Simulasi KPR vs Ngontrak

Kalkulator interaktif dari video **KPR vs Ngontrak** (Science and Run · Money and Math). Kevin membeli rumah dengan KPR, Nando mengontrak dan menabung sisanya. Ubah angkanya dan lihat siapa yang lebih kaya di tahun ke-15.

Seluruh halaman ada di satu file, `index.html`. Tidak ada server, login, atau data yang dikirim ke luar. Angka terakhir pengunjung hanya tersimpan di browsernya sendiri.

## Menerbitkan di GitHub Pages

1. Unggah `index.html` dan `README.md` ke repo (**Add file > Upload files > Commit changes**).
2. Buka **Settings > Pages**.
3. Pada **Branch**, pilih `main` dan `/ (root)`, lalu klik **Save**.
4. Setelah beberapa menit, halaman tampil di `https://USERNAME.github.io/kpr-vs-ngontrak/`.

## Rumus

- Cicilan: anuitas, tenor 15 tahun, tanpa uang muka.
- Nilai rumah: harga × (1 + kenaikan rumah)^tahun.
- Tabungan Nando: saldo × (1 + imbal hasil / 12) + setoran, dengan setoran = cicilan + pajak dan perawatan − sewa.
- Sewa naik sekali setahun.
- Titik impas: (tabungan akhir / harga rumah)^(1/15) − 1.

Contoh bawaan: bunga 8% membuat Kevin unggul Rp 8,4 juta, bunga 9% membuat Nando unggul Rp 70,0 juta.

Tidak dihitung: biaya jual rumah, pajak bunga tabungan, renovasi besar, dan biaya pindah kontrakan.

Simulasi ini untuk edukasi, bukan saran keuangan. Font Poppins memakai lisensi SIL Open Font License 1.1.
