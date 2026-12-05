# Pink Little Things — Enchanted Sparkle Portal

## Membuka website

Ekstrak paket, lalu buka **Pink_Little_Things_The_Enchanted_Sparkle_Portal.html**. Biarkan folder **portal-assets** berada di sebelah HTML. Struktur yang sama berlaku untuk hosting statis. Sajikan MP4 sebagai **video/mp4** dan WebP sebagai **image/webp**. Folder **backup** memuat salinan HTML anotasi dan video asli.

## Pengalaman pembuka

Poster memakai frame awal film. Tombol **Buka Kejutanmu, Bayiii! 🎀** memutar video sekali dengan audio aslinya dan tanpa kontrol pemutar bawaan. Komposisi 9:16 dipertahankan, dengan latar pastel untuk layar yang lebih lebar. Tombol **Skip Intro** dan kontrol bisu tetap tersedia selama intro. Halaman yang dibuka ulang dari awal menampilkan poster lagi. Tautan langsung ke chapter membuka chapter itu dengan segera.

| Waktu outro | Efek |
| --- | --- |
| 0–350 ms | Cahaya hangat tumbuh dari area lilin di frame Babyland. Whoosh sintetis masuk di awal bila audio aktif. |
| 350–850 ms | Halo melebar. Sparkle, kelopak, dan garis cahaya bergerak keluar dari sumber cahaya. |
| 850–1.300 ms | Frame Babyland melebur ke latar halaman. Lagu Suno mulai setelah audio video berhenti, dengan kenaikan volume 1.050 ms bila browser mendukungnya. |
| 1.300–1.800 ms | Lapisan portal menghilang. Judul, foto, chibi, ucapan, stiker, dan navigasi tampil bertahap. Rangkaian reveal berlangsung sekitar 950 ms dan dimulai saat outro masih berjalan. |

## Performa dan aset

| Ukuran | Hasil |
| --- | --- |
| Video asli | 25.134.181 byte, 1.440 × 2.560, 30 fps |
| Video untuk website | 4.697.660 byte, 720 × 1.280, 30 fps, H.264 High dan AAC-LC, 9,94 detik |
| Pengurangan ukuran video | 81,3% |
| Audio video | Trek AAC asli disalin tanpa enkode ulang. Hash audio terkompresi sama pada kedua file. |
| Kualitas gambar | SSIM 0,9876 terhadap video sumber yang diskalakan ke 720 × 1.280. Seluruh 298 frame hasil enkode bisa didekode. |
| Fast start | Kotak metadata MP4 **moov** berada sebelum **mdat**. |
| Gambar portal | Poster WebP 56 KB dan frame akhir WebP 127 KB. Film diminta setelah tombol pembuka ditekan. |
| Efek adaptif | 10, 23, atau 40 partikel. Mode ringan mengurangi halo dan bayangan. Mode reduced motion memakai crossfade 220 ms. |
| Pembersihan | Video dijeda, sumbernya dilepas, callback frame dan timer intro dihentikan, canvas dikosongkan, serta dialog dihapus. Lazy loading bawaan chapter dipertahankan. |

## Verifikasi

| Pemeriksaan | Hasil |
| --- | --- |
| HTML dan JavaScript | Skrip inline lolos pemeriksaan sintaks. Referensi ke ketiga aset portal mengarah ke file yang tersedia. |
| Keutuhan konten | Keenam chapter identik setelah atribut reveal yang baru dikeluarkan dari perbandingan. Data Suno, stiker, konfigurasi personal, dan kode Little Diaper Garden cocok byte demi byte. Salinan HTML sebelumnya dan video asli juga cocok dengan sumbernya. |
| Alur standar | Uji otomatis pada kode produksi dengan waktu dan event media simulasi mencakup akhir video, frame terakhir, outro 1.800 ms, satu kali transisi, urutan audio, tiga tingkat partikel, dan pelepasan sumber video. |
| Jalur alternatif | Uji otomatis lulus untuk fallback timeupdate, Skip Intro 650 ms, mute, format tidak didukung, video gagal, startup macet 6,5 detik, reduced motion, autoplay terblokir, perubahan visibilitas tab, serta tautan langsung dan pembukaan ulang. |
| Browser dan perangkat | Pemeriksaan interaktif Edge terhenti karena sesi tidak dapat memverifikasi URL aktif. Edge headless berhenti saat membuka fixture uji. Pengujian visual dan audio end-to-end pada Edge dan Chrome desktop, Android Chrome, iPhone Safari, tablet, layar kecil, portrait, serta landscape belum terverifikasi. Gameplay dan animasi chapter juga belum diuji melalui browser. |
| Batas verifikasi | Pengukuran frame rate, layout shift, flicker, dan penggunaan memori pada perangkat asli belum tersedia. Uji otomatis memeriksa pelepasan sumber dan timer intro. |

## Jika video atau audio tidak dapat diputar

Video yang gagal dimuat atau macet melewati batas waktu membuka website lewat crossfade singkat. Tombol **Skip Intro** juga bisa dipakai saat menunggu. Jika browser memblokir lagu Suno, kontrol **Putar musik** tetap tersedia di navigasi. Kontrol bisu intro mengikuti pengaturan suara halaman.

