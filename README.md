SIMPEMA
Sistem Informasi Manajemen Mahasiswa

Aplikasi berbasis website yang dibangun menggunakan Laravel 10 dan TailwindCSS untuk mengelola data mahasiswa, dosen, dan kelas secara terstruktur, efisien, dan terintegrasi.

📘 Deskripsi Singkat

SIMPEMA dirancang untuk mempermudah proses pendataan dan pengelolaan informasi akademik di lingkungan institusi pendidikan. Aplikasi ini mendukung pengolahan data mahasiswa, dosen, penjadwalan kelas, serta pengelompokan mahasiswa dengan alur yang rapi dan jelas.

Sistem membantu menyederhanakan tugas administratif seperti:

Pengelolaan data mahasiswa

Pengaturan kelas

Penentuan dosen wali

Persetujuan perubahan data mahasiswa

👥 Role & Akses Pengguna
🔹 1. Kaprodi

Kaprodi memiliki akses utama untuk:

Melakukan CRUD data dosen

Melakukan CRUD data kelas

Menetapkan dosen ke kelas

Mengatur penempatan mahasiswa per kelas

Menentukan kapasitas kelas dan memastikan jumlah mahasiswa sesuai

Catatan: Kaprodi tidak memiliki akses untuk mengubah data mahasiswa secara langsung.

🔹 2. Dosen (Wali Kelas)

Dosen memiliki akses penuh untuk:

Melihat dan mengelola data mahasiswa di kelas yang dibimbingnya

Memproses permintaan perubahan data dari mahasiswa (setujui atau tolak)

Setelah diproses, permintaan perubahan data otomatis terhapus untuk menjaga integritas sistem

Dosen tidak dapat mengakses mahasiswa dari kelas lain.

🔹 3. Mahasiswa

Mahasiswa dapat:

Melihat data pribadi masing-masing

Mengajukan permintaan perubahan data kepada dosen wali jika terdapat kesalahan

Setelah permintaan diproses dan data diperbarui, akses untuk mengajukan perubahan dinonaktifkan untuk mencegah permintaan berulang

🛠️ Teknologi yang Digunakan

Laravel 10

TailwindCSS

PHP 8+

MySQL / MariaDB

Laravel Breeze (opsional, jika dipakai)
