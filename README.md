# bisnis-ai-detak

Penjadwal cadangan berbiaya Rp0: tiap 5 menit memanggil `/api/cron/tick` aplikasi (detak + antrean tugas) dan memeriksa `/api/health`.
Repo ini sengaja publik dan tidak berisi kode bisnis — hanya alur kerja ini. Alamat & rahasia disimpan sebagai GitHub Secrets terenkripsi.
Bila `/api/health` tidak 200, alur kerja gagal dan GitHub mengirim email kegagalan ke pemilik (pemantau luar gratis).
