# Tugas Mandiri - Arsitektur Microservis Docker
**Nama:** AUTUMM ZEBTOTANEL
**Matkul:** Praktikum Virtualisasi Kemanan Jaringan 14-aprik-2026

#Cara Menjalankan
1. Masuk ke folder proyek
2. jalankan perintah: 'docker compose up -d'
3. akses aplikasi melalui browser di http kita

#Penjelasan
- **nginx (port 8080);** Sebagai reverse proxy
- **flask (port 5000):** web framework pyhton untuk login aplikasi
- **Redis (port 6379):** menyimpan jumlah kunjungan
