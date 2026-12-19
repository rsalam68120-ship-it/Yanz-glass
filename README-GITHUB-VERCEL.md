# Yanz Glass Clock

Aplikasi jam bergaya glassmorphism. Frontend statis, siap dipublikasikan melalui GitHub + Vercel.

## Isi fitur
- Jam digital dan analog real-time
- Alarm lokal
- Stopwatch dengan putaran
- Timer hitung mundur
- Jam dunia
- Tema terang/gelap
- PWA: bisa ditambahkan ke layar utama dan memiliki cache offline dasar

## Deploy melalui GitHub dan Vercel
1. Ekstrak ZIP ini.
2. Buat repository baru di GitHub, misalnya `yanz-glass-clock`.
3. Unggah seluruh isi folder proyek ke repository (pastikan `vercel.json` berada di root repository).
4. Masuk ke Vercel dan pilih **Add New → Project**.
5. Hubungkan akun GitHub, lalu pilih repository `yanz-glass-clock`.
6. Framework Preset: **Other**.
7. Set **Root Directory** ke `www` jika ingin folder `www` menjadi root deployment. Jika memakai pengaturan ini, pindahkan `vercel.json` ke dalam folder `www` terlebih dahulu atau biarkan root project sebagai root dan atur Output Directory ke `www`.
8. Cara paling mudah: atur **Output Directory** = `www`, biarkan Root Directory kosong, dan simpan `vercel.json` di root. Klik Deploy.
9. Setelah selesai, Vercel memberikan alamat `*.vercel.app`.

## Pasang di Android
Buka alamat Vercel melalui Chrome Android → menu ⋮ → **Tambahkan ke layar utama** atau **Install app** jika tersedia.

## Catatan penting
- Versi ini adalah PWA/web app, bukan APK native.
- Alarm browser dapat dibatasi ketika aplikasi ditutup atau perangkat masuk mode hemat daya. Untuk alarm yang benar-benar andal di latar belakang, diperlukan aplikasi Android native dan izin sistem yang sesuai.
- Jangan memasukkan rahasia/API key ke kode frontend.
- Setelah perubahan di GitHub, Vercel akan membuat deployment baru secara otomatis jika integrasi aktif.
