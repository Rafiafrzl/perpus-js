# Perpustakaan JS

Aplikasi Sistem Informasi Perpustakaan berbasis Node.js, Express, dan MySQL. Aplikasi menyediakan halaman untuk mengelola data buku dan mencatat transaksi peminjaman atau pengembalian buku.

## Fitur

- CRUD data buku
- Pencarian buku berdasarkan judul atau pengarang
- Pemilihan anggota dan buku saat peminjaman
- Pencatatan peminjaman dan pengembalian
- Pengurangan dan penambahan stok buku secara otomatis
- Penyaringan transaksi berdasarkan status
- Perhitungan hari keterlambatan untuk buku yang belum dikembalikan

## Teknologi

- Node.js
- Express.js
- MySQL
- mysql2
- dotenv
- HTML, CSS, JavaScript, dan Bootstrap

## Struktur Direktori

```text
.
|-- public/
|   |-- css/
|   |-- js/
|   |-- index.html
|   `-- peminjaman.html
|-- src/
|   |-- db.js
|   `-- routes/
|       |-- anggota.js
|       |-- buku.js
|       `-- peminjaman.js
|-- .env
|-- package.json
`-- server.js
```

## Persyaratan

- Node.js
- npm
- Server MySQL atau MariaDB

## Instalasi

1. Masuk ke direktori proyek.

```bash
cd "perpus-js"
```

2. Instal dependensi.

```bash
npm install
```

3. Buat atau siapkan database MySQL beserta tabel `buku`, `anggota`, dan `peminjaman`.

4. Sesuaikan konfigurasi pada file `.env`.

```env
PORT=3000
DB_HOST=localhost
DB_USER=root
DB_PASSWORD=
DB_NAME=db_perpus_js
```

## Struktur Database yang Dibutuhkan

Kolom dan tabel minimal yang digunakan aplikasi adalah:

```sql
CREATE TABLE buku (
    id_buku VARCHAR(4) PRIMARY KEY,
    judul VARCHAR(100) NOT NULL,
    pengarang VARCHAR(50) NOT NULL,
    penerbit VARCHAR(50),
    tahun_terbit INT,
    stok INT NOT NULL DEFAULT 0
);

CREATE TABLE anggota (
    id_anggota INT PRIMARY KEY,
    nama VARCHAR(100) NOT NULL
);

CREATE TABLE peminjaman (
    id_pinjam INT PRIMARY KEY AUTO_INCREMENT,
    id_anggota INT NOT NULL,
    id_buku VARCHAR(4) NOT NULL,
    tgl_pinjam DATE NOT NULL,
    tgl_kembali DATE NULL,
    status ENUM('dipinjam', 'kembali') NOT NULL,
    FOREIGN KEY (id_anggota) REFERENCES anggota(id_anggota),
    FOREIGN KEY (id_buku) REFERENCES buku(id_buku)
);
```

ID buku wajib menggunakan format `Bxxx`, misalnya `B001`.

## Menjalankan Aplikasi

Jalankan server dengan:

```bash
npm start
```

Untuk menjalankan dengan mode pengawasan Node.js:

```bash
npm run dev
```

Buka aplikasi di browser:

- Halaman buku: `http://localhost:3000`
- Halaman peminjaman: `http://localhost:3000/peminjaman.html`

Port dapat diubah melalui variabel `PORT` pada file `.env`.

## Endpoint API

### Buku

| Method | Endpoint | Deskripsi |
|---|---|---|
| `GET` | `/api/buku?q=kata-kunci` | Menampilkan semua buku atau hasil pencarian |
| `GET` | `/api/buku/:id` | Menampilkan detail satu buku |
| `POST` | `/api/buku` | Menambahkan buku |
| `PUT` | `/api/buku/:id` | Memperbarui buku |
| `DELETE` | `/api/buku/:id` | Menghapus buku |

### Anggota

| Method | Endpoint | Deskripsi |
|---|---|---|
| `GET` | `/api/anggota` | Menampilkan daftar anggota |

### Peminjaman

| Method | Endpoint | Deskripsi |
|---|---|---|
| `GET` | `/api/peminjaman?status=dipinjam` | Menampilkan transaksi, dapat disaring dengan `dipinjam` atau `kembali` |
| `POST` | `/api/peminjaman` | Menambahkan peminjaman baru |
| `PATCH` | `/api/peminjaman/:id/kembali` | Memproses pengembalian buku |
| `DELETE` | `/api/peminjaman/:id` | Menghapus transaksi peminjaman |

## Contoh Data Buku

```json
{
  "id_buku": "B001",
  "judul": "Database Systems",
  "pengarang": "Thomas Connolly",
  "penerbit": "Pearson",
  "tahun_terbit": 2015,
  "stok": 5
}
```

## Contoh Data Peminjaman

```json
{
  "id_anggota": 1,
  "id_buku": "B001",
  "tgl_pinjam": "2026-12-03"
}
```
