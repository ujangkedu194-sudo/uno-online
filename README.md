# UNO Online — Multiplayer 2 Pemain

Game web UNO untuk dua pemain jarak jauh. Dibuat dengan HTML/CSS/JavaScript dan Firebase Authentication + Cloud Firestore. UI responsif untuk laptop dan HP.

## Isi folder
- `index.html` — seluruh antarmuka dan logika game.
- `firestore.rules` — aturan Firestore awal.
- `README.md` — panduan konfigurasi dan deploy.

## 1. Buat project Firebase
1. Buka https://console.firebase.google.com/ lalu buat project baru.
2. Tambahkan aplikasi Web (`</>`), lalu salin konfigurasi Firebase.
3. Di **Authentication → Sign-in method**, aktifkan **Anonymous**.
4. Di **Firestore Database**, buat database (mode production).
5. Buka **Project settings → General → Your apps → SDK setup and configuration → Config**.

## 2. Isi konfigurasi
Buka `index.html`, cari `const firebaseConfig = { ... }`, lalu ganti semua nilai `GANTI_...` dengan konfigurasi aplikasi web milikmu. Jangan mengunggah private service-account key ke browser. Firebase Web API key memang digunakan di sisi client; keamanan data harus diatur melalui Firestore Rules.

## 3. Pasang Firestore Rules
Di Firebase Console → Firestore Database → Rules, salin isi `firestore.rules`, lalu klik **Publish**.

Catatan keamanan: rules ini sengaja dibuat sederhana untuk prototipe privat. Room documents dapat dibaca/ditulis oleh pengguna yang sudah login. Jangan gunakan untuk turnamen atau aplikasi publik yang membutuhkan anti-cheat. Untuk produksi, validasi seluruh aksi (kartu yang dimainkan, giliran, draw, kemenangan) di Cloud Functions/server dan batasi akses room berdasarkan keanggotaan. Jangan simpan data sensitif.

## 4. Jalankan lokal
Cara paling mudah:
- Buka folder project di VS Code.
- Pasang ekstensi **Live Server**.
- Klik kanan `index.html` → **Open with Live Server**.

Atau gunakan Python:
```bash
python -m http.server 5500
```
Kemudian buka `http://localhost:5500`.

Firebase Authentication/Firestore berjalan dari browser selama konfigurasi dan domain diizinkan. Untuk pengujian dua pemain, gunakan dua browser/perangkat berbeda.

## 5. Deploy agar punya link online
1. Install Node.js LTS dari https://nodejs.org/.
2. Buka terminal pada folder project.
3. Jalankan:
```bash
npm install -g firebase-tools
firebase login
firebase init hosting
```
4. Saat ditanya public directory, isi `.` (titik). Pilih **Configure as a single-page app: No**. Jika diminta menimpa `index.html`, pilih **No**.
5. Jalankan:
```bash
firebase deploy --only hosting
```
Firebase akan memberikan URL seperti `https://NAMA-PROJECT.web.app`. Bagikan URL tersebut ke teman.

Di Firebase Console → Authentication → Settings → Authorized domains, pastikan domain Hosting milikmu terdaftar.

## Cara bermain
1. Pemain pertama isi nama lalu klik **Buat Room**.
2. Klik **Salin undangan** dan kirim link/kode room kepada teman.
3. Pemain kedua buka link, isi nama, lalu klik **Gabung Room**.
4. Host klik **Mulai permainan** setelah pemain kedua masuk.
5. Pemain bergantian memainkan kartu dengan warna/angka/simbol yang cocok. Kartu Wild meminta pemain memilih warna.

## Batasan versi awal
- Mendukung dua pemain dalam satu room.
- Sinkronisasi room dan tangan pemain memakai Firestore listener.
- Draw mengambil satu kartu dan langsung mengakhiri giliran.
- Kartu Skip/Reverse pada permainan dua pemain membuat pemain yang sama mendapat giliran lagi; +2/+4 membuat lawan mengambil kartu dan melewatkan giliran.
- Tombol UNO adalah panggilan sederhana; penalti otomatis jika lupa UNO belum diterapkan.
- Belum ada sistem reconnect/resume room yang lengkap, chat, atau leaderboard.
- Aturan resmi UNO dapat berbeda menurut edisi/house rules. Versi ini adalah implementasi kasual.
