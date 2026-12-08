# UPACARA — Lagu-lagu Upacara Bendera

> *"Satu nada, sejuta rasa cinta tanah air."*

Aplikasi web pemutar lagu upacara bendera dan lagu wajib nasional Indonesia lengkap dengan sinkronisasi lirik bertimestamp (`.lrc`).

## Fitur Utama

- **Pemutar Audio + Lirik Tersinkronisasi (`.lrc`)**: Lirik otomatis mengikuti jalannya audio dan baris aktif disorot.
- **Daftar Lagu & Pencarian**: 15 lagu kebangsaan dan wajib nasional dengan fitur pencarian cepat berdasarkan judul atau pencipta.
- **Kontrol Tampilan Lirik**:
  - Ubah ukuran teks lirik (perbesar / perkecil).
  - Atur perataan teks (rata kiri, tengah, atau kanan).
- **Putar Otomatis (Autoplay)**: Opsi untuk melanjutkan ke lagu berikutnya secara otomatis.
- **Mode Layar Penuh (Fullscreen)** & **Toggle Playlist** (responsif untuk desktop maupun mobile).
- **Menu About**: Informasi aplikasi, kalkulator traktiran, rekening donasi, dan kontak.

## Daftar Lagu

1. **Indonesia Raya** — WR Supratman
2. **Mengheningkan Cipta** — Truno Prawit
3. **Bendera Merah Putih** — Ibu Sud
4. **Berkibarlah Benderaku** — Ibu Sud
5. **Bagimu Negeri** — Kusbini
6. **Bangun Pemudi Pemuda** — A. Simanjuntak
7. **Garuda Pancasila** — Sudharnoto
8. **Gugur Bunga** — Ismail Marzuki
9. **Indonesia Tumpah Darahku** — C. Simanjuntak
10. **Hari Merdeka** — H. Mutahar
11. **Ibu Kita Kartini** — WR Supratman
12. **Indonesia Raya (3 Stanza)** — WR Supratman
13. **Pahlawan Tanpa Tanda Jasa** — Sartono
14. **Rayuan Pulau Kelapa** — Ismail Marzuki
15. **Maju Tak Gentar** — C. Simanjutak

## Struktur Proyek

```text
upacara/
├── index.html      # Halaman utama aplikasi (HTML, CSS, JS)
├── fonts/          # Font kustom (_salt.otf)
├── lagu/           # Berkas audio (.mp3) dan lirik (.lrc)
└── README.md
```

## Cara Menjalankan

Karena aplikasi ini menggunakan `fetch()` untuk memuat berkas `.lrc`, jalankan melalui web server lokal (bukan langsung membuka file `file://`):

- **XAMPP / LAMPP / Apache**: Letakkan folder di `htdocs/upacara`, lalu buka `http://localhost/upacara/`.
- **Python**:
  ```bash
  python3 -m http.server 8000
  ```
  Lalu buka `http://localhost:8000/`.
- **GitHub Pages**: Dapat langsung di-deploy sebagai situs statis dari branch `main`.

## Kontak

- **WhatsApp / Telp**: [+62 819-4613-5363](https://wa.me/6281946135363)
- **Email**: [agusw.com@gmail.com](mailto:agusw.com@gmail.com)
