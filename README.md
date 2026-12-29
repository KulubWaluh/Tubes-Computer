# Ruang3D - Kamar Gaming

Proyek Tugas 3 Komputer Grafik (IF38022). Simulasi kamar gaming 3D berbasis web menggunakan Three.js.

## Pembagian Tugas Kelompok

- **Andika Julianto** (`5520125063`) — Tampilan antarmuka dan kontrol interaksi (`index.html`, `style.css`, `app.js`, `.gitignore`)
- **Muhammad Zaky Ramadhon Al - Qodari** (`5520125081`) — Pembuatan ruangan 3D, objek, pencahayaan, aset foto, dan bundle Three.js (`room.js`, `assets/foto.js`, `vendor/`)
- **Yaqi Ahmad Nawawi** (`5520125091`) — Dokumentasi dan berkas laporan (`README.md`, `laporan/`)

## Cara Menjalankan

Cukup buka file `index.html` langsung di browser yang mendukung WebGL 2. Tidak perlu install dependency atau koneksi internet karena library Three.js sudah ada di folder `vendor/`.

## Kontrol & Fitur

- **Kamera:** klik dan geser untuk memutar sudut pandang (*orbit*), scroll untuk *zoom*, atau pilih preset kamera (Perspektif, Depan, Atas).
- **Edit Objek:** klik objek langsung di ruangan atau pilih dari daftar di tab **Objek** untuk geser posisi (X, Y, Z), putar rotasi, dan ubah skala.
- **Pencahayaan:** tersedia mode **Siang** dan **Malam**, serta pengaturan intensitas, warna, dan efek glow LED di tab **Cahaya**.
- **Reset:** semua perubahan posisi objek dan lampu akan kembali ke awal kalau halaman di-refresh.

## Ganti Foto di Bingkai

1. Klik **Foto kelompok**, lalu pilih foto dari perangkat (tersimpan sementara di browser).
2. Klik **Unduh foto.js**, lalu timpa file `assets/foto.js` yang ada di folder proyek dengan file baru tersebut supaya fotonya ikut tersimpan di proyek.

## Struktur Folder

- `index.html`, `style.css`, `app.js` — tampilan antarmuka dan kontrol interaksi.
- `room.js` — pembuatan ruangan 3D, objek, tekstur, dan pencahayaan.
- `vendor/` — library Three.js r169 beserta lisensinya.
- `assets/` — aset foto untuk bingkai di rak buku.
- `laporan/` — file gambar pendukung untuk laporan.
