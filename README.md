Portofolio Subakara

Website portofolio sederhana yang dibuat sebagai bagian dari percobaan atau pembelajaran mata kuliah Pengolahan Web. Proyek ini menampilkan profil Surya Bagaskara, informasi singkat, daftar keahlian, link media sosial, serta form kontak sederhana. Tampilan dibuat dengan HTML dan CSS, dan menggunakan ikon dari Font Awesome.

Demo Lokal

Cukup buka file berikut di browser:
index.html
Pastikan file gambar merah.jpeg berada di folder yang sama dengan index.html karena digunakan sebagai foto profil.

Struktur Proyek

index.html → Halaman utama portofolio
style.css → Styling utama (layout, sidebar, form, dll)
merah.jpeg → Foto profil
README.md → Dokumentasi proyek

Fitur

Header/topbar dengan judul “Portofolio Subakara 💻”

Section “About Me” yang menjelaskan profil singkat

Sidebar berisi keahlian (HTML, CSS, JavaScript dasar, UI/UX dasar, Pixel Art, Game Dev Dasar) dan media sosial

Form kontak dengan input nama, email, telepon, kota, dan pesan

Footer sederhana

Warna dan layout responsif untuk perangkat kecil

Menggunakan Font Awesome untuk ikon

Teknologi yang Digunakan

HTML5
CSS3
Font Awesome (CDN)

Cara Menjalankan

Clone repository GitHub:
git clone https://github.com/USERNAME/NAMA-REPO.git

Masuk ke folder proyek:
cd NAMA-REPO

Pastikan file index.html, style.css, dan merah.jpeg tersedia.

Buka index.html di browser.

Workflow Git

Inisialisasi Git untuk project portfolio:
git init
git add index.html style.css merah.jpeg
git commit -m "init: menambahkan struktur awal portofolio"

Commit bertahap untuk setiap section:
git add index.html style.css
git commit -m "feat: menambahkan section About Me"
git add index.html style.css
git commit -m "feat: menambahkan sidebar dan media sosial"
git add index.html style.css
git commit -m "feat: menambahkan form kontak"

Membuat branch eksperimen styling:
git branch css-ganti-warna
git checkout css-ganti-warna
(Lakukan perubahan warna dan layout)
git add style.css
git commit -m "style: mengganti warna aksen dan memperbaiki layout"

Merge branch setelah styling selesai:
git checkout master
git merge css-ganti-warna -m "merge: menggabungkan styling baru dari css-ganti-warna"

Push ke GitHub:
git remote add origin https://github.com/USERNAME/NAMA-REPO.git

git push -u origin master

Screenshot hasil perintah git log --graph --oneline dan sertakan di laporan tugas.

Contoh Output Git Log

620bd68 Menambahkan Ganti warna doang hehe

05a9743 Menambahkan index.html, merah.jpg, dan style.css

Catatan

Pastikan repository GitHub bersifat public sebelum dikumpulkan.

Gunakan branch “master” sebagai branch utama agar konsisten dengan workflow.

Jika menambah file lain, perbarui bagian “Struktur Proyek”.
