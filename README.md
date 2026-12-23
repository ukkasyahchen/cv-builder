# Kuis CV Profesional

Lembar isian interaktif 9 bagian untuk membangun CV profesional — dijawab lewat browser, tersimpan otomatis (localStorage), lalu dirangkum jadi satu draft CV yang bisa disalin, diunduh (.txt), atau dikirim via WhatsApp.

Isi mengikuti *Pertanyaan Dasar Membangun CV Profesional* (Desember 2026):

1. Target lamaran
2. Data diri dan kontak
3. Tentang saya
4. Pendidikan (blok berulang per jenjang)
5. Pengalaman kerja/magang/freelance (blok berulang per posisi)
6. Organisasi, kepanitiaan, relawan (berulang)
7. Keahlian (hard skill, aplikasi, soft skill, bahasa)
8. Sertifikat, prestasi, dan karya
9. Periksa sebelum dikirim (ceklis + nama file PDF otomatis)

## Menjalankan

Buka `index.html` langsung di browser, atau jalankan server statis apa pun di folder ini:

```bash
python3 -m http.server 8000
```

Satu file HTML, tanpa dependensi build, tanpa backend — semua isian tetap di browser pengguna.
