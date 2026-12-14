# Administrasi Guru Kelas 5B

Aplikasi administrasi guru kelas (perencanaan, pelaksanaan, penilaian, rapor, kokurikuler) untuk SDN Cibeber II, Kelas 5B (Wali Kelas: Yanuar Aulia, S.Pd.).
Satu berkas `index.html`, tanpa server, tanpa instalasi.

## Cara memasang di GitHub Pages
1. Buka github.com, klik **New repository**, beri nama, misalnya `administrasi-guru-5b`.
2. Pilih **Public** (GitHub Pages gratis memerlukan repositori publik) dan centang **Add a README file**.
3. Klik **Add file > Upload files**, unggah `index.html` dan `.nojekyll`, lalu **Commit changes**.
4. Buka **Settings > Pages**. Pada **Build and deployment**, pilih **Deploy from a branch**, branch **main**, folder **/ (root)**, lalu **Save**.
5. Tunggu 1 sampai 2 menit. Alamatnya: `https://NAMA-AKUN.github.io/administrasi-guru-5b/`

## Penyimpanan data
- Data murid dan nilai **tidak** ikut diunggah ke GitHub. Data tersimpan di peramban (Chrome) pada perangkat yang dipakai.
- Pakai selalu peramban dan perangkat yang sama, jangan membuka mode penyamaran.
- Buat cadangan rutin: **Pengaturan > Cadangan lewat Berkas > Cadangkan ke Berkas (.json)**.
- Pindah perangkat: buka aplikasi di perangkat baru, lalu **Pulihkan dari Berkas**.
- Jangan menghapus data situs di peramban sebelum membuat cadangan.

## Cetak rapor
Menu **Rapor** mengunduh berkas HTML. Buka berkasnya di Chrome, tekan Ctrl+P, ukuran A4 Portrait, matikan Header dan footer, hidupkan Grafik latar.

## Catatan
Paket ini memakai penyimpanan data tersendiri (kunci `adm-guru-5b`), sehingga tidak bertabrakan dengan aplikasi Kelas 5A walaupun keduanya dibuka di peramban yang sama.
