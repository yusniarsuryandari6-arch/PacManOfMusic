# 🍒 PAC-MAN: Petualangan Eksplorasi Bunyi

Game pembelajaran interaktif berbasis web untuk **Seni Budaya (Musik) Kelas X / Fase F**, materi **Eksplorasi Bunyi dalam Musik**. Dibuat dalam satu file HTML (HTML + CSS + JavaScript), tanpa library, tanpa aset eksternal, dan bisa dimainkan offline.

## Tujuan Pembelajaran

Peserta didik dapat mengeksplorasi berbagai bunyi dalam musik melalui pengenalan, pengamatan, percobaan, dan pemanfaatan bunyi dari berbagai sumber untuk menciptakan pengalaman musikal.

## Fitur

- Gaya arcade Pac-Man: labirin, ceri, monster, bom, dan batu bata yang bisa dihancurkan
- 5 level dengan kesulitan bertahap (1 sampai 5 monster, 10 sampai 30 ceri)
- Tantangan belajar setelah tiap level (pilih jawaban, mencocokkan, menyusun pola ritme)
- Galeri Bunyi dengan 9 bunyi sintetis (Web Audio API, bukan rekaman instrumen asli)
- HUD: level, skor, ceri, nyawa, bom, timer, progress bar
- Halaman hasil akhir dengan gelar pemain dan 3 pertanyaan refleksi
- Kontrol keyboard dan layar sentuh (D-Pad virtual)

## Materi per Level

| Level | Tema | Materi |
|---|---|---|
| 1 | Mengenal Sumber Bunyi | Suara manusia, tepukan, benda sekitar, alat musik, alam |
| 2 | Eksplorasi Bunyi Tubuh | Body percussion |
| 3 | Eksplorasi Benda di Sekitar | Benda sehari-hari dan cara memainkannya |
| 4 | Unsur dan Karakter Bunyi | Pitch, dinamika, durasi, timbre |
| 5 | Kreasi Musik | Menggabungkan bunyi menjadi pola ritme |

## Cara Bermain

| Kontrol | Fungsi |
|---|---|
| Tombol panah / D-Pad | Bergerak |
| Spasi / tombol 💣 | Pasang bom (meledak 1,5 detik, radius 2 petak) |
| P / tombol ⏸ | Jeda dan lanjutkan |
| R | Ulang level |

Sistem skor: ceri +10, item bintang +50, musuh kena bom +100, tantangan belajar +200, level tanpa kehilangan nyawa +100.

Gelar: 0–999 Penjelajah Bunyi, 1000–1999 Petualang Musik, 2000–2999 Ahli Eksplorasi Bunyi, 3000+ Maestro Bunyi.

## Menjalankan Secara Lokal

Buka `index.html` langsung di Chrome, Edge, atau Firefox. Tidak perlu server atau internet.

## Deploy ke GitHub Pages

1. Buat repositori baru di GitHub, lalu unggah `index.html` dan `README.md` ke cabang `main`.
2. Buka **Settings → Pages**.
3. Pada **Build and deployment**, pilih **Deploy from a branch**, cabang `main`, folder `/ (root)`, lalu **Save**.
4. Tunggu sekitar 1 menit. Game bisa dibuka di `https://USERNAME.github.io/NAMA-REPO/`.

## Catatan

- Bunyi pada game adalah ilustrasi audio sintetis.
- Untuk HP, buka tautan GitHub Pages lewat browser. Audio baru aktif setelah pemain menyentuh layar pertama kali (aturan browser).

## Struktur File

```
.
├── index.html   # seluruh game (HTML, CSS, JS)
└── README.md
```
