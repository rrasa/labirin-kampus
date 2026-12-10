# LABIRIN-KAMPUS

**Visualisasi interaktif BFS dan DFS pada labirin 13 × 19 petak.** Gambar dinding, pindahkan titik awal dan tujuan, lalu amati petak yang dipilih oleh antrean BFS dan tumpukan DFS.

**[Buka demo di Vercel](https://labirin-kampus.vercel.app/)**

![Dua peta labirin dengan rute BFS 18 langkah melalui koridor bawah dan rute DFS 32 langkah melalui koridor atas](assets/perbandingan-rute.svg)

## Coba sendiri

1. Tekan **Labirin contoh** untuk memuat peta dengan dua rute.
2. Pilih **DFS (Stack)**, lalu tekan **Maju satu langkah**. Perhatikan koordinat yang keluar dari `TOP` dan penjelasannya di **Narator langkah**.
3. Pilih **Bandingkan keduanya** dan tekan **Langsung selesai**. Kedua algoritma bekerja pada peta yang sama.
4. Gunakan kuas **Dinding** dan **Hapus**, atau pindahkan **Start** dan **Tujuan** untuk mencoba skenario lain. Klik dan seret untuk menggambar atau menghapus beberapa petak.

**Putar otomatis** menjalankan pencarian dengan pilihan kecepatan lambat, normal, dan cepat. **Reset** mengembalikan pencarian ke langkah awal dan mempertahankan peta yang sedang diedit. Untuk maju satu langkah, gunakan **→** saat fokus di luar kanvas, atau **Spasi** saat fokus di halaman. Di dalam kanvas, tombol panah memilih petak dan **Enter** menerapkan kuas.

## Kenapa hasilnya berbeda?

| Algoritma | Kandidat berikutnya | Petak diperiksa | Panjang jalur |
| --- | --- | ---: | ---: |
| BFS | Ambil dari depan antrean (FIFO) | 43 | 18 langkah |
| DFS | Ambil dari puncak tumpukan (LIFO) | 33 | 32 langkah |

Angka di tabel berasal dari **Labirin contoh**. Metrik *petak diperiksa* menghitung setiap petak yang diambil dari antrean atau tumpukan, termasuk Start dan Tujuan. *Panjang jalur* menghitung perpindahan antarpetak.

BFS menjelajah menurut jarak dari Start sehingga menemukan jalur terpendek ketika setiap perpindahan bernilai sama. DFS mendalami satu cabang dan mengembalikan jalur pertama yang mencapai Tujuan. Pada contoh ini, DFS memeriksa lebih sedikit petak tetapi mengambil jalur yang lebih panjang. Urutan cek tetangga adalah atas, kanan, bawah, lalu kiri.

## Jalankan lokal

Unduh repositori melalui **Code → Download ZIP** atau klon dengan Git.

```bash
git clone https://github.com/rrasa/labirin-kampus.git
cd labirin-kampus
```

Buka `index.html` langsung di browser. Struktur folder perlu dipertahankan agar font dan ikon lokal ikut dimuat. Demo dapat dijalankan offline dan tidak memerlukan npm, proses build, backend, atau basis data.

## Struktur repositori

```text
labirin-kampus/
├── README.md
├── index.html                    # Antarmuka, gaya, animasi, dan algoritma
└── assets/
    ├── favicon.svg               # Ikon tab browser
    ├── perbandingan-rute.svg      # Diagram preset BFS dan DFS
    └── fonts/
        ├── jetbrains-mono.ttf
        ├── jetbrains-mono-OFL.txt
        ├── space-grotesk.ttf
        └── space-grotesk-OFL.txt
```

Aplikasi memakai HTML5, CSS Grid, animasi CSS, dan JavaScript tanpa framework. Font [Space Grotesk](https://github.com/floriankarsten/space-grotesk) dan [JetBrains Mono](https://github.com/JetBrains/JetBrainsMono) disertakan dengan lisensi SIL Open Font License 1.1 di [folder font](assets/fonts/).
