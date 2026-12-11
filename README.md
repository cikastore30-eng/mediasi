# MediaFire APK Center (GitHub Pages)

Admin tambah link lewat web -> tersimpan ke repo GitHub -> tampil untuk publik. Tanpa edit kode.

## 1. Pasang di GitHub
1. Buat repo PUBLIC baru di GitHub (gunakan repo milikmu sendiri).
2. Upload `index.html` dan `links.json` ke root repo.
3. Repo -> Settings -> Pages -> Source: "Deploy from a branch" -> Branch: main, folder: / (root) -> Save.
4. Tunggu 1-2 menit. Web aktif di https://mediaas.site.web.id/

## 2. Buat token admin (sekali saja)
GitHub -> foto profil -> Settings -> Developer settings -> Personal access tokens
-> Fine-grained tokens -> Generate new token
- Repository access: Only select repositories -> pilih repo milikmu sendiri
- Permissions -> Repository permissions -> Contents: Read and write
- Generate, lalu salin token (github_pat_...). Simpan di tempat aman.

## 3. Setup admin (sekali saja, langsung dari web)
Buka web -> klik "Admin" -> ikuti petunjuk:
1. Masukkan alamat repo saat diminta, lalu tempel token GitHub.
2. Buat password admin (minimal 12 karakter, panjang dan unik).
Web otomatis menyimpan token TERENKRIPSI ke file database.json di repo. Tidak perlu upload manual.

## 4. Pakai sehari-hari
Klik "Admin" -> masukkan PASSWORD (bukan token) -> isi link MediaFire -> Simpan.
Publik melihat link baru dalam +-1 menit.
Tombol "Ganti Password Admin" ada di panel admin.
Jika token kedaluwarsa, web akan menawarkan token baru saat login.

PENTING: database.json dapat dibaca publik. Token di dalamnya dienkripsi, tetapi metadata repo dan seluruh kode situs statis tetap dapat diperiksa. Password panjang dan unik wajib digunakan. Jangan pernah memasukkan token ke file HTML/JavaScript.

CATATAN KEAMANAN: GitHub Pages adalah hosting statis. Selama browser mengakses GitHub API secara langsung untuk menulis data, pemilik/nama repo dapat terlihat melalui permintaan jaringan dan konfigurasi. Metadata repo pada database.json hanya disamarkan dengan Base64, bukan dienkripsi; orang yang memeriksa file atau permintaan jaringan masih dapat mengetahuinya. Menghilangkan teks nama repo dari source tidak dapat menyembunyikannya secara mutlak. Untuk benar-benar menyembunyikan identitas repo dan melindungi token, pindahkan operasi admin ke backend/serverless function dengan secret tersimpan di server.

## 5. SEO (agar mudah ditemukan)
1. Ganti `https://GANTI-USERNAME.github.io/apk-center/` dengan alamat web kamu di 3 file:
   `index.html`, `robots.txt`, `sitemap.xml` (pakai Find & Replace).
2. Upload semua file ke repo: index.html, links.json, robots.txt, sitemap.xml, og-image.png.
3. Daftarkan di Google Search Console (search.google.com/search-console):
   tambah properti URL prefix -> verifikasi (pilih "HTML tag", tempel meta tag ke <head> index.html)
   -> menu Sitemaps -> isi `sitemap.xml` -> Submit. Lalu "URL Inspection" -> "Request indexing".
4. Lakukan hal yang sama di Bing Webmaster Tools (bing.com/webmasters).
5. Bagikan link web di sosial media/grup agar ada backlink.

## 6. Update v8
- Alamat tiap menu: /Smart-Link, /Produk, /Download-TikTok, /Waktu-Sholat, /Anti-Rip, /Sensor-Foto,
  /Statistik, /Beri-Dukungan, /Group, /Tutor-VIP, /Admin. Halaman-halaman tersebut dirender oleh `app.js` (bukan folder terpisah). Upload `index.html`, `app.js`, `styles.css`, `404.html`, dan aset terkait bersama-sama.
- Beri Dukungan: ganti file `qris.jpg` di folder utama dengan QRIS milikmu (nama file harus sama).
- Bahasa ID/EN: tombol globe di header dan di dalam menu garis tiga.
