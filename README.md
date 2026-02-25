# TxtLiveChat

Aplikasi web chat sederhana berbasis PHP, MySQL, dan AJAX. Pengguna dapat bergabung dengan username, mengirim pesan, serta mengedit atau menghapus pesan milik sendiri secara real-time (dengan polling 5 detik).

## Fitur
- Masuk hanya dengan username (tanpa password)
- Satu ruang chat publik
- Kirim pesan (tekan Enter, Shift+Enter untuk baris baru)
- Edit dan hapus pesan sendiri
- Auto-refresh setiap 5 detik (AJAX polling)
- Desain responsif dengan Bootstrap 5

## Teknologi
- PHP 7.4+
- MySQL
- JavaScript (Vanilla)
- Bootstrap 5
- AJAX

## Instalasi
1. Clone repositori ini:
   ```bash
   git clone https://github.com/username/txtlivechat.git
2. Buat database MySQL bernama chat_app
3. Import tabel messages menggunakan SQL berikut:
   ```bash
   CREATE TABLE messages (
    id INT AUTO_INCREMENT PRIMARY KEY,
    username VARCHAR(50) NOT NULL,
    message TEXT NOT NULL,
    session_id VARCHAR(100) NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP NULL ON UPDATE CURRENT_TIMESTAMP,
    is_deleted BOOLEAN DEFAULT FALSE
   );
4. Sesuaikan konfigurasi database di config/database.php.
5. Jalankan di server lokal (XAMPP/WAMP/Laragon) dan akses http://localhost/txtlivechat.

## Struktur File
- index.php Halaman login (input username)
- chat.php Halaman utama chat
- send.php Proses kirim pesan (AJAX)
- get_messages.php Ambil pesan baru (AJAX)
- edit.php Edit pesan
- delete.php Hapus pesan
- logout.php Logout
- config/database.php Koneksi database
- css/style.css Styling tambahan
- js/chat.js Logika JavaScript dan AJAX
