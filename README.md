# Skills Video Ngaji Quran Terjemahan

Panduan dan skill siap tempel untuk agent AI agar bisa membantu membuat
video ngaji Quran dengan teks ayat Arab, nomor ayat, dan terjemahan
Bahasa Indonesia yang berganti mengikuti suara bacaan.

Cocok untuk video panjang 16:9 satu surah atau beberapa ayat, Shorts
9:16 satu sampai tiga ayat, dan seri harian ayat pilihan. Semua isi repo
ini ditulis orisinal dalam Bahasa Indonesia.

## Prinsip Utama

- Teks Arab dan terjemahan wajib diambil dari sumber resmi dan
  diverifikasi ayat demi ayat. Jangan mengarang ayat atau terjemahan.
- Audio qari, musik latar, foto, dan video latar hanya dipakai bila hak
  pakainya jelas. Jangan memakai audio qari tanpa izin atau lisensi.
- Hormati adab konten Quran: tampilan bersih, tidak ada iklan atau
  gambar yang mengganggu, dan tidak mengubah makna terjemahan.
- Agent wajib jujur membedakan yang sudah dilakukan, sudah diuji, belum
  diuji, dan yang masih rencana.

## Cara Pasang ke Agent

Salin prompt berikut lalu tempel ke agent AI pilihan Anda:

```text
Pasang dan terapkan skill dari https://github.com/qeykah/video-ngaji-quran-terjemahan-skills
Baca SKILL.md lebih dulu, lalu panduan yang relevan dengan video saya.
Jangan mengarang ayat atau terjemahan. Verifikasi dari sumber resmi.
Jangan memakai audio qari atau musik tanpa hak pakai yang jelas.
Minta persetujuan saya sebelum biaya, publikasi, atau akses akun.
Bedakan dengan jujur: sudah dilakukan, sudah diuji, belum diuji, rencana.
```

Jika agent tidak bisa membuka tautan, salin isi `SKILL.md` dan tempel
langsung sebagai instruksi agent. Mulai dari `template/brief-video-ngaji.md`
lalu isi `template/tabel-ayat.csv` sebelum mengedit video.

## Daftar Isi File

| File | Isi |
| --- | --- |
| `README.md` | Penjelasan repo dan cara pasang |
| `SKILL.md` | Skill siap tempel ke agent |
| `panduan/01-memilih-surah-ayat.md` | Memilih surah, rentang ayat, dan durasi |
| `panduan/02-sumber-teks-terjemahan-resmi.md` | Sumber teks Arab dan terjemahan resmi |
| `panduan/03-hak-pakai-audio-latar.md` | Hak pakai audio qari, musik, dan latar alam |
| `panduan/04-desain-teks-ayat.md` | Desain teks Arab, nomor ayat, terjemahan |
| `panduan/05-sinkronisasi-audio-per-ayat.md` | Sinkronisasi teks mengikuti suara per ayat |
| `panduan/06-alur-capcut-canva-vn.md` | Alur edit manual CapCut, Canva, VN |
| `panduan/07-alur-otomatis-ffmpeg-kode.md` | Alur otomatis FFmpeg dan kode |
| `panduan/08-format-shorts-long.md` | Format Shorts 9:16 dan Long 16:9 |
| `panduan/09-thumbnail-judul-deskripsi-hashtag.md` | Paket publikasi video |
| `panduan/10-adab-konten-quran.md` | Adab dan batasan konten Quran |
| `template/brief-video-ngaji.md` | Formulir brief video |
| `template/tabel-ayat.csv` | Tabel ayat, terjemahan, dan waktu tampil |
| `template/storyboard-ayat.md` | Storyboard per ayat |
| `contoh/contoh-naskah-ayat-pilihan.md` | Contoh naskah dan susunan scene |
| `contoh/contoh-paket-publikasi.md` | Contoh judul, deskripsi, hashtag |
| `prompt/prompt-siap-tempel-agent.md` | Prompt pasang dan prompt produksi |
| `qc/qc-ketepatan-ayat-terjemahan.md` | Cek mutu ketepatan ayat dan terjemahan |
| `seo/lima-teknik-seo.md` | Lima teknik SEO video dan artikel pendamping |
| `katalog/99-video-pemandangan-alam-free-license.md` | Katalog 99 video alam free license Pixabay Pexels Mixkit Coverr untuk latar ngaji |

## Alur Singkat

1. Isi brief: surah, rentang ayat, format, durasi, gaya latar.
2. Ambil teks Arab dan terjemahan dari sumber resmi, catat sumbernya.
3. Pastikan hak pakai audio qari dan latar alam jelas.
4. Isi tabel ayat: nomor, teks, terjemahan, waktu mulai dan selesai.
5. Desain teks ayat besar terbaca di HP dengan kontras kuat.
6. Sinkronkan pergantian teks dengan suara per ayat.
7. Render, lalu QC ketepatan ayat dan terjemahan ayat demi ayat.
8. Minta persetujuan pemilik sebelum publikasi.

## Catatan Jujur

Ini panduan kerja, bukan jaminan video lolos kebijakan platform, bukan
jaminan viral, dan bukan fatwa. Ketepatan ayat dan terjemahan tetap
wajib diperiksa manusia dari mushaf atau sumber resmi sebelum tayang.

## Pendukung animasi visual dan produksi video 3D

Repo ini sekarang punya `panduan/pendukung-animasi-visual-3d.md`.
Panduan itu adaptasi metode anime.js dan react-spring dan PixiJS dan p5.js dan D3 untuk latar tenang dan teks ayat yang tetap khusyuk terbaca.
Panduan membantu agent memilih library untuk gerakan halus dan partikel dan simulasi dan visual data dan lapisan kedalaman pseudo 3D.
Kode repo asing tidak dijalankan dan tidak disalin.
Lisensi tiap library wajib dicek ulang sebelum dipakai.
