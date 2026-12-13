# Undangan Pernikahan Digital — Franda & Cici

Undangan pernikahan digital untuk **Franda Teungku Mandella & Cici Oktaviani** (Minggu, 17 Januari 2027 di Hotel Horison Tasikmalaya).

## Cara Upload ke GitHub Pages
1. Ekstrak file ZIP ini.
2. Buat repository baru di GitHub (misalnya `undangan-franda-cici`, set ke **Public**).
3. Upload `index.html` dan folder `images/` ke root repository.
4. Buka **Settings → Pages → Build and deployment**, pilih branch `main` dan folder `/ (root)`, lalu klik **Save**.
5. Tunggu 1–2 menit hingga link aktif, misalnya `https://<username>.github.io/undangan-franda-cici/`.

## Tips Edit & Kustomisasi
- **Edit teks/jadwal/rekening langsung di GitHub**: Buka `index.html` di GitHub lalu klik ikon pensil (Edit). Semua foto sudah dipisahkan ke folder `images/`, sehingga file `index.html` ringan dan mudah dibaca.
- **Menggunakan lagu MP3 sendiri**: Upload file lagu (misalnya `musik.mp3`) sejajar dengan `index.html`, lalu isi `customAudioUrl: 'musik.mp3'` di bagian `defaultConfig` dalam `index.html` (atau atur lewat **Portal Admin**, PIN awal `170127`).
- **Link personal untuk tamu**: Tambahkan `?to=Nama+Tamu` di belakang URL GitHub Pages (atau gunakan tab **Daftar Tamu & WA** di Portal Admin).
