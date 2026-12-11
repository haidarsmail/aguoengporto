# Personal Portfolio — Agung Aprian Syah

Website statis HTML, CSS, JavaScript, GSAP/ScrollTrigger, Lucide, QRCode.js dan CSS 3D. Tidak memerlukan PHP, MySQL, XAMPP, npm atau database.

## Menjalankan melalui VS Code
1. Ekstrak ZIP. Buka VS Code → File → Open Folder → pilih `personal-portfolio` (yang langsung berisi index.html).
2. Buka Extensions (Ctrl+Shift+X), instal **Live Server** (Ritwick Dey).
3. Klik kanan `index.html` → Open with Live Server. Browser membuka alamat seperti `http://127.0.0.1:5500/` (port dapat berbeda).
4. Simpan perubahan dengan Ctrl+S. Alternatif jika Python terinstal: `python -m http.server 5500` di terminal folder proyek, lalu buka `http://localhost:5500`.

## Struktur kode
- `index.html`: struktur halaman, SEO, antarmuka.
- `css/style.css`: desain, tema dan layout; `responsive.css`: ukuran layar; `animation.css`: efek visual.
- `js/data.js`: pusat semua data; `main.js`: render, filter, modal, tema, navigasi, kontak; `id-card.js`: physics kartu; `animation.js`: intro, typing, reveal dan counter.
- `assets/`: folder foto, proyek, sertifikat, dokumentasi, logo, video, CV.

## Mengganti konten
Buka `js/data.js`. Ubah `profile.name`, `initials`, `location`, `handle`, `role`, `roles`, `description`, `about`, `career` dan `education`. Set `available: false` untuk menyembunyikan status ketersediaan. Isi daftar pendidikan, keahlian dan pengalaman sesuai fakta. Statistik default menghitung entri yang ditampilkan, bukan pencapaian terverifikasi; angka manual dapat diisi di `stats`.

- Foto: masukkan `assets/images/profile/foto.jpg`, ubah `profile.photo` menjadi path tersebut.
- CV: masukkan CV asli `assets/documents/cv.pdf`, isi `profile.cv: 'assets/documents/cv.pdf'` (edit properti `cv` di dalam objek `profile`, bukan membuat properti baru).
- Video: masukkan MP4 `assets/videos/portfolio.mp4`, isi `profile.video` dengan path itu.
- Proyek: edit `projects`, isi `cover`, `gallery: ['assets/images/projects/screenshot-1.png']`, `demo`, `github`, `status`, `technologies`, `tags` dan deskripsi. Thumbnail SVG bawaan adalah ilustrasi, bukan screenshot proyek asli.
- Pendidikan: edit `education`, isi institusi, jurusan, periode, deskripsi, `logo` (simpan logo di assets/icons).
- Pengalaman: edit `experience`, isi kegiatan, tanggung jawab, periode, teknologi dan `gallery: ['assets/images/experience/magang-1.jpg']`.
- Sertifikat: tambahkan gambar asli di assets/images/certificates, lalu isi array `certificates`, misalnya:

```js
{ title: 'Nama sertifikat asli', issuer: 'Penerbit', date: '2026',
  image: 'assets/images/certificates/sertifikat.jpg', verify: '' }
```

- Media sosial: isi `username` dan `url` masing-masing di `socials`. Isi `profile.whatsapp` dengan nomor internasional tanpa tanda plus (628...), `profile.email` dengan email sendiri. Tautan kontak otomatis dibuat. Isi `profile.website` dengan URL publik lengkap setelah deploy, agar QR menuju situs publik.
- Logo: ubah `profile.initials` dan favicon.svg. Warna: edit variabel CSS di `:root` dan tema light di style.css.

Nama dan foto profil Agung Aprian Syah sudah dipasang pada kartu ID dan bagian Tentang Saya. CV, video, sertifikat dan dokumentasi asli tidak disertakan karena belum diberikan. Tombol CV/video membuka petunjuk bila belum diisi; tautan demo, repositori, sosial dan verifikasi hanya aktif jika ada URL. QR menggunakan QRCode.js; saat library gagal dimuat, label QR menjadi placeholder. QR localhost bukan alamat publik.

## Mengaktifkan formulir kontak
1. Buat akun dan form baru di https://formspree.io/ dengan email tujuan milikmu.
2. Salin endpoint `https://formspree.io/f/ID_FORM`, isi `contact.endpoint` pada data.js.
3. Uji kirim dan periksa email/dashboard Formspree. Sebelum konfigurasi, pesan tidak dikirim. Sukses hanya ditampilkan jika server mengembalikan respons HTTP sukses. Jangan menaruh password/API secret pada JavaScript publik.

## Deployment
**GitHub Pages:** buat repo publik, upload isi folder (index.html di root), buka Settings → Pages → Deploy from a branch → main / (root) → Save. Buka URL Pages, isi profile.website, commit ulang.

**Netlify:** login, pilih deploy manual/drag-and-drop, upload folder proyek yang sudah diekstrak. Buka URL situs, isi profile.website, deploy ulang setelah perubahan.

**Vercel:** upload proyek ke GitHub, import repo melalui New Project. Framework preset Other, tanpa build command, gunakan folder root sebagai output statis. Deploy, isi profile.website, commit ulang. Periksa semua URL dan formulir di situs publik.

## Animasi dan aksesibilitas
Kartu menggunakan CSS 3D, SVG lanyard dan spring physics. Tarik dengan mouse atau touch, gunakan tombol panah untuk menggerakkan saat fokus, Enter/Space/Escape atau Reset untuk kembali. Intro satu kali per sesi tab, dapat dilewati; persentase adalah progres intro visual, bukan progres transfer file. Reduced motion menonaktifkan sebagian besar animasi. Jika CDN GSAP gagal, native IntersectionObserver dan CSS menggantikan scroll reveal; ikon dan font menggunakan fallback. Keahlian menggunakan singkatan teknologi dan ikon kategori Lucide. Tidak ada pencapaian atau CV yang dibuat-buat. Sesuaikan placeholder sebelum publikasi.
