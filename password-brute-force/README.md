# Password Brute Force Simulator

Website edukasi interaktif untuk memahami probabilitas dan kompleksitas password melalui simulasi lokal.

## Fitur
- Empat kategori karakter: huruf, angka, simbol, dan campuran.
- Pengaturan panjang password (1–20 karakter).
- Pengaturan asumsi kecepatan tebakan per detik.
- Input password contoh untuk analisis lokal: deteksi kategori karakter, ruang kombinasi, estimasi rata-rata, dan waktu terburuk.
- Perhitungan ruang kombinasi, entropi teoritis, estimasi waktu rata-rata dan waktu terburuk.
- Animasi kandidat acak untuk menjelaskan proses pencarian.
- Perbandingan kategori dalam satu panjang password.
- Responsif untuk desktop dan perangkat seluler.

## Rumus
- Jumlah kombinasi: **N = R^L**
- Entropi teoritis: **H = L × log₂(R)**
- Waktu rata-rata: **T ≈ N / (2 × v)**
- Waktu terburuk: **T = N / v**

Keterangan: R adalah jumlah karakter yang tersedia, L adalah panjang password, dan v adalah asumsi tebakan per detik. Estimasi ini model matematis sederhana; implementasi nyata dipengaruhi algoritma hashing, salt, rate limiting, perangkat, dan kebijakan sistem.

## Menjalankan
Buka `index.html` di browser. Tidak membutuhkan instalasi, server, API, atau dependensi eksternal.

## GitHub Pages
Folder ini dapat diakses sebagai subdirektori jika GitHub Pages repository induk aktif dan menerbitkan branch `main` dari root:
`https://andrewesgul.github.io/topics-in-programming/password-brute-force/`

## Batasan keamanan
Fitur input password diproses hanya di browser (client-side); nilai password tidak dikirim ke server atau disimpan oleh aplikasi. Ini adalah simulasi edukasi offline. Aplikasi tidak menerima atau menyimpan password nyata, tidak melakukan percobaan login, tidak mengakses jaringan, dan tidak membobol akun maupun sistem.
