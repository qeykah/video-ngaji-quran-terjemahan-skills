# Alur Otomatis FFmpeg dan Kode

- Simpan data ayat di tabel CSV: nomor, teks Arab, terjemahan, waktu mulai, waktu selesai.
- Buat gambar teks per ayat dengan program gambar yang mendukung huruf Arab dan arah kanan ke kiri, misalnya Pillow dengan arabic-reshaper dan python-bidi, atau render HTML ke gambar.
- Gabungkan latar, gambar teks per ayat, dan audio dengan FFmpeg memakai filter overlay dan enable between waktu tampil.
- Contoh pola perintah: ffmpeg -loop 1 -i latar.jpg -i audio.mp3 -filter_complex overlay teks per ayat -c:v libx264 -c:a aac -shortest hasil.mp4. Sesuaikan dengan jumlah ayat.
- Uji satu ayat dulu sampai huruf Arab tersambung benar dan tidak terbalik. Huruf Arab putus berarti alat render belum mendukung shaping.
- Render penuh, periksa durasi, suara, dan pergantian teks. Simpan skrip dan tabel ayat agar seri berikutnya konsisten.

## Catatan

Catat keputusan dan sumbernya di brief serta tabel ayat agar bisa diperiksa ulang saat QC.
