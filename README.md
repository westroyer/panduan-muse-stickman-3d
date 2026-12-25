# Muse: Animasi 2D dan Stickman di Latar 3D

Satu prompt lengkap supaya agen AI Muse bisa membuat video animasi vertikal untuk TikTok, Reels, atau Shorts, dalam dua gaya: animasi 2D biasa, atau stickman 2D di atas latar 3D. Semua alat yang dipakai gratis dan bisa jalan tanpa GPU.

Disusun 25 Desember 2026.

## Isi repo

- **[PROMPT-MUSE.md](PROMPT-MUSE.md):** prompt siap tempel untuk Muse, sudah termasuk larangan dan peringatan keamanan.
- **[PROMPT-MUSE-2.5D.md](PROMPT-MUSE-2.5D.md):** prompt siap tempel untuk stickman di atas latar 2,5D, tanpa 3D penuh atau WebGL.
- **README.md:** file ini, berisi ringkasan alat, hasil pemeriksaan keamanan, dan cara pakai.

## Cara pakai

1. Buka [PROMPT-MUSE.md](PROMPT-MUSE.md) dan salin isi kotaknya.
2. Isi topik video dan pilih gaya: "2D biasa" atau "stickman 2D di atas latar 3D".
3. Tempel ke Muse.
4. Muse mengecek komputernya dulu dan melapor.
5. Muse mengirim rencana (naskah, storyboard, contoh gambar). Setujui atau minta ubah.
6. Setelah kamu setuju, Muse merender MP4 9:16.

## Alat yang dipakai

### Untuk animasi 2D

| Repo | Fungsinya | Lisensi |
|------|-----------|---------|
| [iart-ai/motion-skills](https://github.com/iart-ai/motion-skills) | Buku aturan gerak dan alur video explainer | MIT |
| [Remotion](https://github.com/remotion-dev/remotion) | Mesin video dari kode | Gratis untuk perorangan dan usaha sampai 3 karyawan |
| [HyperFrames](https://github.com/heygen-com/hyperframes) | Mesin video dari HTML (cadangan) | Apache-2.0 |
| [Manim](https://github.com/ManimCommunity/manim) | Adegan angka, grafik, diagram, peta | MIT |
| [Rough.js](https://github.com/rough-stuff/rough) | Gaya sketsa tangan | MIT |

### Untuk stickman di atas latar 3D

| Repo | Fungsinya | Lisensi |
|------|-----------|---------|
| [remotion-dev/template-three](https://github.com/remotion-dev/template-three) | Template Remotion untuk adegan 3D | MIT |
| [CloudAI-X/threejs-skills](https://github.com/CloudAI-X/threejs-skills) | Panduan Three.js untuk agen AI | MIT |
| [pmndrs/drei](https://github.com/pmndrs/drei) | Komponen 3D siap pakai, termasuk Billboard | MIT |
| [iart-ai/webgl-animation-skills](https://github.com/iart-ai/webgl-animation-skills) | Panduan gerak kamera 3D dan partikel | MIT |
| [boytchev/mannequin.js](https://github.com/boytchev/mannequin.js) | Badan 3D yang bisa diatur posenya (cadangan) | GPL-3.0 |

Belum ada library stickman yang masih diurus, jadi prompt menyuruh Muse menggambar stickman sendiri dengan garis 2D.

## Pilihan ringan: stickman di atas latar 2,5D

Kalau render 3D terlalu berat, pakai [PROMPT-MUSE-2.5D.md](PROMPT-MUSE-2.5D.md). Latarnya dibuat dari lapisan datar yang diberi kedalaman lewat CSS, jadi tidak butuh WebGL. Render-nya tetap butuh Chrome headless.

| Repo | Fungsinya | Lisensi |
|------|-----------|---------|
| [Vincentwei1021/video-shotcraft](https://github.com/Vincentwei1021/video-shotcraft) | Sekitar 150 resep shot Remotion, termasuk kamera 2,5D dan paralaks | Apache-2.0 |
| [metafizzy/zdog](https://github.com/metafizzy/zdog) | Pseudo-3D bergaya kartun di canvas atau SVG | MIT |
| [jdan/isomer](https://github.com/jdan/isomer) | Latar isometrik di canvas | MIT |
| `@remotion/lottie` (bagian dari [Remotion](https://github.com/remotion-dev/remotion)) | Memutar animasi Lottie di Remotion | Lisensi Remotion |

Hasil pemeriksaan keamanan (25 Desember 2026, hanya dibaca, tidak ada yang dijalankan):

- **video-shotcraft:** resep shot, kode contoh dan template-nya aman. Hindari folder `workbench/` (ada skrip yang jalan otomatis saat paket dipasang), `publish/` (unggah ke media sosial lewat layanan pihak ketiga dengan API key), `jianying-export/`, dan skrip efek suara. Banyak repo tiruan dengan bintang sedikit, jadi pakai yang asli.
- **Zdog, Isomer, @remotion/lottie:** tidak ada dependensi aneh, tidak ada skrip yang jalan otomatis saat dipasang, dan tidak ada panggilan ke server luar.
- Tidak ditemukan perintah tersembunyi untuk agen atau kode yang disamarkan.

Alternatif lain: [Lemo-Opuscar](https://github.com/lemomo-ai/lemo-opuscar), plugin berisi 99 gaya film dari kode, termasuk gaya stickman dan isometrik. Repo ini belum diperiksa keamanannya.

## Hasil pemeriksaan keamanan

Empat repo yang lebih kecil sudah diperiksa pada 25 Desember 2026. Semua skrip dan file konfigurasi dibaca langsung. File panduan dipindai dengan pencarian pola, tidak dibaca baris per baris.

- **threejs-skills:** hanya berisi file panduan teks. Aman.
- **webgl-animation-skills:** panduan teks dan 3 skrip kecil untuk mengecek video. Aman.
- **mannequin.js:** library JavaScript biasa, tidak mengirim data ke mana pun. Aman. Lisensinya GPL-3.0, jadi kalau kodenya dibagikan ulang, kodenya harus ikut terbuka.
- **motion-skills:** panduan dan skrip ceknya aman. Hindari studio lokalnya (folder `packages/iart-local`), karena studio itu menjalankan agen AI dalam mode otomatis dan bisa memakai layanan berbayar dengan API key. Prompt di repo ini sudah melarang Muse memasangnya.

Tidak ditemukan perintah tersembunyi untuk agen, perintah unduh-lalu-jalankan, skrip yang jalan otomatis saat dipasang, atau kode yang disamarkan.

Catatan: isi skill di motion-skills diperbarui otomatis setiap hari dari repo lain, jadi yang diperiksa adalah versi 25 Desember 2026. Proyek besar (Remotion, drei, Manim, Rough.js, Three.js) tidak diaudit kodenya.

## Yang belum dipastikan

- Apakah komputer cloud Muse bisa memasang Node.js, Python, dan Chrome headless. Prompt menyuruh Muse mengecek dulu.
- Seberapa cepat render 3D tanpa GPU di komputer Muse. Prompt menyuruh Muse membuat klip uji 3 detik dulu.
- Alat-alat ini belum dicoba dijalankan langsung. Informasinya dari halaman dan README tiap repo.
