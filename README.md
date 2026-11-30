# Portofolio Adhitya Arya Putra

Website portofolio satu halaman. HTML, CSS, dan JavaScript biasa, tanpa build tool.

Alamat web: https://aaappss-source.github.io/Adhitya-Arya-Putra/

Demo proyek di repo yang sama:

- Nexus TopUp: https://aaappss-source.github.io/Adhitya-Arya-Putra/nexus-topup/ (kode di folder `nexus-topup/`)
- MealMate: https://aaappss-source.github.io/Adhitya-Arya-Putra/mealmate/ (kode di folder `mealmate/`)

## Struktur folder

```
index.html                  semua isi halaman portofolio
nexus-topup/                website demo Nexus TopUp (tugas kuliah)
mealmate/                   website demo MealMate (tugas kuliah)
assets/css/style.css        tampilan (warna dan ukuran huruf ada di bagian "Token")
assets/js/main.js           menu HP, penanda menu aktif, animasi, tahun di footer
assets/img/                 foto, favicon, screenshot proyek
```

## Mengubah isi

- Urutan halaman: hero (judul dan dua proyek teratas), layanan, proyek, tentang (dengan foto), tanya jawab, kontak.
- Kartu di hero (`<ul class="hero__work">`) menampilkan dua proyek utama dan menuju ke proyeknya (`#natasya-makeup`, `#pengelola-tugas`). Kartu depan dan belakang bertukar setiap 2 detik (`SWAP_MS` di `main.js`), berhenti saat disorot atau difokus, dan diam untuk pengguna "kurangi gerakan". Kalau urutan proyek berubah, ganti juga gambar, nama, dan tautan di hero.
- Proyek ada di bagian `<!-- PROYEK -->` di `index.html`. Dua proyek utama memakai `<article class="feature">` dan selalu tampil (di laptop: foto besar di kiri, judul dan deskripsi di kanan, lalu "Cocok untuk" dan "Fitur" berdampingan dan tombol di bawahnya; di HP bertumpuk). Proyek lain memakai `<article class="mini">` di dalam `<details class="more">`, jadi baru muncul setelah tombol "Lihat selengkapnya" diklik (tinggal salin bloknya).
- Alur kerja ada di pertanyaan pertama bagian Tanya jawab (`<ol class="faq__steps">`).
- Screenshot proyek disimpan di `assets/img/` dengan ukuran sekitar 1600x1000.

## Animasi

- Semua gerak ada di bagian "15. Gerak" di `assets/css/style.css` dan bagian "3. Animasi" di `assets/js/main.js`.
- Judul dengan atribut `data-split` naik kata demi kata. Elemen yang muncul saat discroll ditentukan di daftar `groups` di `main.js`.
- Efek yang terikat scroll (bingkai foto proyek, hero memudar, garis progres) memakai CSS scroll-driven animations. Browser yang belum mendukung memakai cadangan di `main.js`.
- Scroll halus memakai Lenis 1.3.27 (MIT) yang disimpan di `assets/vendor/lenis/` (tanpa CDN). Pengaturannya di bagian "Scroll halus (Lenis)" di `main.js`: `lerp` mengatur seberapa lama halaman meluncur (default 0.1), `duration` di klik menu mengatur lama perjalanan ke section. Di HP/tablet geser jari tetap bawaan perangkat.
- Pengunjung yang memilih "kurangi gerakan" di HP/laptopnya melihat halaman diam dan utuh. Tanpa JavaScript, semua konten tetap tampil.

## Setelah mengubah CSS atau JS

Di `index.html`, file `style.css` dan `main.js` dimuat dengan `?v=...` (misalnya `style.css?v=2026113002`). Setiap kali salah satunya diubah, naikkan angka itu: tanggal hari ini ditambah urutan perubahan hari itu (01, 02, ...). Tanpa itu, browser pengunjung bisa tetap memakai CSS lama yang tersimpan, sementara HTML-nya sudah baru, sehingga tampilan berantakan.

## Tombol WhatsApp melayang

- Ada di akhir `index.html` (`<a class="wa-float">`) dan bagian "16. Tombol WhatsApp melayang" di `style.css`.
- Logo `assets/img/whatsapp-logo-putih.png` (versi putih, di atas lingkaran hijau #25D366) berasal dari WhatsApp Brand Resources (Meta), hanya diperkecil. Sesuai aturan Meta, jangan ubah warna atau bentuknya.

## Mengaktifkan GitHub Pages

Settings > Pages, pilih Source: Deploy from a branch, Branch: `main`, folder `/ (root)`, lalu Save. Tunggu 1 sampai 2 menit.
