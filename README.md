# Library Book

Aplikasi web pencarian buku berbasis Flask. Pengguna mengetik judul/kata kunci, aplikasi mengambil metadata buku (judul, penulis, penerbit, tahun, jumlah halaman, sinopsis, sampul) dari Google Books API, dengan Open Library sebagai sumber pendukung dan Gemini untuk fitur AI.

Live: https://library-book-sigma.vercel.app

## Fitur

- Pencarian buku dengan hasil metadata lengkap dan sampul
- Riwayat pencarian terakhir
- Statistik pemakaian API sederhana
- Fitur AI berbasis Google Gemini (opsional, butuh API key)

## Teknologi

- Python + Flask, `requests`, `python-dotenv`
- Google Books API, Open Library API, Google Gemini
- Deploy: Vercel (`vercel.json`, runtime Python)

## Menjalankan lokal

```bash
pip install -r requirements.txt
cp .env.example .env   # isi API key bila ada
python app.py
```

Tanpa API key aplikasi tetap jalan memakai kuota publik Google Books; fitur Gemini nonaktif bila `GEMINI_API_KEY` kosong.

## Variabel lingkungan

| Variabel | Keterangan |
| --- | --- |
| `GOOGLE_BOOKS_API_KEY` | API key Google Books (opsional) |
| `GEMINI_API_KEY` | API key Google Gemini (opsional) |
| `EXTERNAL_API_URL` | Endpoint Google Books (ada nilai default) |
| `OPENLIBRARY_API_URL` | Endpoint Open Library (ada nilai default) |
| `APP_ENV` | `development` / `production` |

Jangan commit file `.env` berisi API key.
