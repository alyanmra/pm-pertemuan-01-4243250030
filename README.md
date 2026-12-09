# Pertemuan 1 - Setup Flutter dan Hello World

# Identitas
- Nama  : Alya Namira
- NIM   : 4243250030
- Kelas : PSIK24D

# Keluaran flutter --version
```
Flutter 3.47.7 • channel stable • https://github.com/flutter/flutter.git
Framework • revision abaf9c5237 (4 weeks ago) • 2026-10-08 09:51:21 -0700
Engine • hash d8a2d6c768c334d53e16277f837970ffa1e2de81 (revision deb287481e) (30 days ago) •
2026-10-07 17:09:12.000Z
Tools • Dart 3.13.5 • DevTools 2.60.0
```

# Tangkapan layar flutter doctor
![flutter doctor](screenshots/flutter-doctor.png)

# Tangkapan layar aplikasi berjalan
![aplikasi](screenshots/aplikasi.png)

# Kendala dan solusi
1. KENDALA 1: Path drive D: tidak ditemukan saat menjalankan Flutter, solusinya memakai folder yang benar dan menambahkan ke PATH.
2. KENDALA 2: flutter doctor menampilkan cmdline-tools component is missing, solusinya memasang Command-line Tools lewat SDK Manager.

# Pernyataan penggunaan AI
Menggunakan AI untuk membantu dalam masalah Eror dan juga Instalasi. Sera membantu merapikan isi README.

# Esai: Native, Hybrid, dan Cross-platform
Ada tiga pendekatan utama dalam membuat aplikasi mobile. Pendekatan native menulis aplikasi khusus untuk satu platform memakai bahasa dan toolkit resminya, yaitu Kotlin atau Java untuk Android dan Swift untuk iOS. Hasilnya memiliki performa paling tinggi dan akses penuh ke fitur perangkat, tetapi tim harus memelihara dua basis kode sehingga biaya dan waktunya paling besar. Pendekatan ini cocok untuk aplikasi mobile banking sebuah bank daerah yang membutuhkan biometrik dan keamanan tinggi.

Pendekatan hybrid membangun aplikasi dengan teknologi web (HTML, CSS, JavaScript) yang dibungkus dalam WebView, misalnya dengan Ionic atau Cordova. Biayanya paling kecil dan mudah bagi pengembang web, tetapi performa dan nuansa antarmukanya sering terasa seperti situs web. Pendekatan ini cocok untuk prototipe cepat atau aplikasi informasi sederhana, misalnya aplikasi pengumuman kegiatan sebuah komunitas.

Pendekatan cross-platform memakai satu basis kode untuk beberapa platform dengan performa mendekati native, misalnya Flutter yang menggambar sendiri antarmukanya. Biayanya berada di tengah. Pendekatan ini cocok untuk aplikasi UMKM kuliner di Medan yang harus tersedia di Android dan iOS dengan anggaran terbatas. Menurut saya, tidak ada pendekatan yang selalu terbaik, pilihannya bergantung pada kebutuhan, anggaran, dan keterampilan tim.