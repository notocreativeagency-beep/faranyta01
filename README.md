# Faranyta Indonesia — Website Editable

Website ini sudah dipisahkan menjadi HTML, CSS, dan JavaScript agar lebih mudah diedit.

## Struktur folder

- `index.html` — kerangka halaman, SEO, navigasi, dan pemanggilan file.
- `css/style.css` — warna, font, layout, komponen, dan responsive design.
- `js/data.js` — data toko, teks, produk, harga, ukuran, spesifikasi, dan artikel.
- `js/script.js` — fungsi navigasi, katalog, detail produk, keranjang, dan checkout WhatsApp.
- `assets/` — gambar/logo yang sebelumnya tertanam langsung di HTML.

## Cara menjalankan

1. Ekstrak ZIP ini ke satu folder.
2. Buka folder `faranyta-indonesia`.
3. Klik dua kali `index.html` untuk membuka website di browser.
4. Untuk pengalaman pengembangan yang lebih nyaman, buka folder dengan Visual Studio Code dan gunakan ekstensi Live Server.

Website ini menggunakan Google Fonts dari internet. Jika offline, font akan kembali ke font cadangan sistem.

## Bagian yang paling sering diedit

### 1. Informasi toko dan WhatsApp
Buka `js/data.js`, cari `const KONFIG`.

- `wa`: nomor WhatsApp format internasional tanpa tanda `+` (contoh `62812...`).
- `waTampil`: format nomor yang terlihat di halaman.
- `alamat`, `email`, `jamBuka`, `instagram`, `website`: informasi toko.

### 2. Teks halaman
Di `js/data.js`, edit `const TEKS`, `KEUNGGULAN`, dan `NILAI_BRAND`.

### 3. Produk
Di `js/data.js`, edit daftar `const PRODUK`.

Setiap produk memiliki `id`, `nama`, `kategori`, `harga`, `tone`, `label`, `ukuran`, dan `deskripsi`.
Harga ditulis sebagai angka tanpa titik, misalnya `329000`.

Untuk menambahkan foto produk:
- Simpan foto ke folder `assets/`, misalnya `assets/gamis-baru.jpg`.
- Tambahkan properti `foto: "assets/gamis-baru.jpg"` pada objek produk.
- Jika tidak ada properti `foto`, website menampilkan ilustrasi siluet.

### 4. Artikel
Edit daftar `const ARTIKEL` di `js/data.js`.

### 5. Tampilan
Buka `css/style.css`. Warna utama berada di bagian `:root` paling atas, misalnya `--bg`, `--ink`, `--accent`, dan `--btn`.

## Catatan sebelum dipublikasikan

- Nomor WhatsApp, alamat, email, dan beberapa detail kontak di file sumber terlihat seperti data contoh. Periksa dan ganti dengan data resmi.
- Dua produk pertama memiliki foto dan spesifikasi pada sumber. Produk lain diberi komentar sebagai produk dummy/contoh; verifikasi nama, harga, bahan, dan stoknya.
- Keranjang disimpan di browser pengunjung (`localStorage`).
- Checkout hanya menyusun pesan dan mengarahkan pelanggan ke WhatsApp. Website ini belum terhubung ke payment gateway, sistem stok, ongkir otomatis, atau database pesanan.
- Informasi toko di structured data/SEO pada `index.html` juga perlu disesuaikan dengan data resmi.

## File yang boleh diedit

Kamu bisa mengedit semua file dengan editor teks seperti Visual Studio Code. Jangan mengubah nama file/folder tanpa ikut memperbarui jalur pemanggilannya di `index.html` atau `js/data.js`.
