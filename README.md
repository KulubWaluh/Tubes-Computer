# Ruang3D · Kamar Gaming

Tugas 3 Komputer Grafik IF38022. Ekstrak seluruh folder, lalu buka `index.html` di browser dengan WebGL 2. Tidak perlu instalasi atau jaringan. Three.js r169, OrbitControls, RoundedBoxGeometry dan utilitas penggabungan geometri sudah dibundel dalam `vendor/three.js`. Lisensi MIT ada di folder yang sama.

## Menggunakan simulasi

- Seret untuk mengorbit, gulir atau cubit untuk zoom. Pilih Perspektif, Depan atau Atas untuk berpindah sudut pandang.
- Klik benda atau pilih satu dari 14 grup di tab Objek. Slider X, Y, Z dan rotasi menunjukkan selisih terhadap kondisi awal. Skala 100% adalah ukuran asli. Perubahan posisi bebas dan bisa membuat objek saling menembus.
- Mode Siang dan Malam mengatur ulang pencahayaan ke nilai bawaan masing-masing. Tab Cahaya menyediakan intensitas, pendar LED, rona dan pemilih warna.
- Posisi benda dan pengaturan lampu kembali ke nilai awal saat halaman dimuat ulang.

## Memasang foto anggota

1. Pilih **Foto kelompok**, lalu pilih foto anggota yang diizinkan untuk dibagikan. Gambar tampil di bingkai pada rak buku. Salinan ini tersimpan di browser lokal.
2. Klik **Unduh foto.js**. Gunakan berkas yang dihasilkan aplikasi ini untuk menggantikan `assets/foto.js` di folder proyek.
3. Coba buka lagi di browser lain atau tekan **Hapus foto lokal** untuk melihat foto bawaan proyek. Foto kini disertakan di berkas proyek dan dapat diakses oleh pengunjung jika situs diterbitkan.
4. Perbarui tangkapan layar laporan setelah memasang foto. Jika memakai ZIP, buat arsip baru setelah mengubah berkas.

## Isi proyek

- `index.html` dan `style.css` memuat antarmuka responsif.
- `room.js` membangun ruangan, objek, tekstur prosedural dan sumber cahaya.
- `app.js` menangani kamera, pemilihan objek, transformasi, pencahayaan dan impor foto.
- `laporan/laporan.html` adalah sumber draf laporan yang bisa diedit. Buka lalu cetak ke PDF ukuran A4, skala 100%, tanpa header dan footer browser. Gambar JPG di folder yang sama digunakan oleh laporan.

## Sebelum pengumpulan

- Pastikan tema berbeda dari kelompok lain. Lengkapi foto anggota dan identitas kelompok, maksimal tiga orang.
- Masukkan berkas situs ke repositori kelompok. Gunakan riwayat kontribusi masing-masing anggota dan tambahkan dosen sebagai kolaborator sesuai instruksi tugas. Hindari mengunggah halaman Pinterest yang tersimpan karena dapat memuat informasi akun.
- Untuk hosting statis, pertahankan susunan `index.html`, `style.css`, `app.js`, `room.js`, `vendor/` dan `assets/`. Laporan dapat dikumpulkan terpisah agar identitas anggota tidak ikut tampil di situs.
- Isi tautan situs, repositori dan bukti commit di laporan. Hapus baris yang tidak terpakai serta catatan draf sebelum mencetak laporan akhir.

Tema terinspirasi tag kamar gaming minimalis dan kamar tidur bernuansa hitam dari metadata referensi Pinterest lokal. Seluruh model dan tekstur ilustratif dibuat dalam kode.
