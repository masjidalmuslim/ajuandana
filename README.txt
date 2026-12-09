# Ajuandana YMTAM — Paket PWA

## Isi paket
- `index.html`: aplikasi HTML asal yang sudah ditambahkan dukungan PWA.
- `manifest.json`: identitas dan konfigurasi instalasi aplikasi.
- `service-worker.js`: cache untuk membuka aplikasi saat offline.
- `icons/`: ikon aplikasi.

## Uji coba di komputer
PWA dan Service Worker harus dijalankan melalui HTTPS atau localhost, bukan dibuka dengan klik-ganda file HTML.

Cara mudah:
1. Pasang Visual Studio Code.
2. Buka folder ini di VS Code.
3. Pasang ekstensi **Live Server**.
4. Klik kanan `index.html` → **Open with Live Server**.
5. Buka alamat localhost yang tampil di browser Chrome/Edge.
6. Setelah halaman terbuka sekali saat online, coba putuskan internet dan muat ulang halaman.

## Memasang di Android
1. Upload seluruh isi folder ke hosting yang mendukung HTTPS.
2. Buka URL aplikasi melalui Chrome Android.
3. Pilih menu ⋮ → **Tambahkan ke layar utama** atau **Install app**.

## Penyimpanan dan batasan penting
- Paket ini menyimpan data pengguna dan pengajuan pada `localStorage` perangkat/browser yang sedang digunakan. Data dapat bertahan setelah browser ditutup dan aplikasi dibuka kembali.
- Data TIDAK otomatis tersinkron antar-HP/komputer. Untuk penggunaan bersama banyak orang dan perangkat, dibutuhkan backend/database online (misalnya Firebase atau Supabase) serta aturan akses yang aman.
- Saat offline, aplikasi dan data lokal pada perangkat dapat digunakan; fitur yang membutuhkan layanan luar seperti membuka WhatsApp tetap membutuhkan internet.
- File HTML asal memuat akun contoh dan password dalam JavaScript, serta autentikasi yang berjalan di browser. Ini bukan keamanan yang layak untuk data keuangan/organisasi pada penggunaan publik. Sebelum dipakai sungguhan, pindahkan autentikasi dan data ke backend yang aman, gunakan password hashing, dan jangan publikasikan akun/password contoh.
- Google Fonts memerlukan internet; saat offline aplikasi memakai font cadangan sistem.

## Pembaruan aplikasi
Jika mengubah file aplikasi, naikkan nilai `CACHE_NAME` di `service-worker.js` (contoh `ajuandana-ymtam-v2`) agar cache lama diganti.
