FOCUS V3.0 — Integrated Work Management Platform

ISI PAKET
index.html: antarmuka website berbasis V2.0
config.js: pengaturan URL dan public/publishable key Supabase
schema.sql: database, kebijakan RLS, fungsi workspace/anggota, audit

MODE DEMO
Buka index.html di browser saat config.js masih kosong. Data lokal terpisah dari V2.0. Untuk demo sepenuhnya offline gunakan FOCUS_V3_Demo.html (file terpisah).

PUBLIKASI WEBSITE (perlu akun dan akses administrator Anda)
1. Buat proyek baru di https://supabase.com/dashboard. Di SQL Editor, buat query baru, tempel seluruh schema.sql dan Run sekali. Jangan menjalankan ulang pada proyek yang sudah berisi tabel ini.
2. Di pengaturan API proyek, salin Project URL dan publishable key (atau legacy anon key). Jangan gunakan service_role atau secret key. Edit config.js, misalnya:
window.FOCUS_CONFIG = { url: 'https://PROJECT.supabase.co', key: 'PUBLIC_KEY' };
3. Buat repository GitHub privat. Unggah index.html dan config.js ke root repository. Jangan unggah credential administrator atau data backup. Hubungkan repository ke Vercel (https://vercel.com/new), pilih preset Other/static, tanpa build command, dan deploy root folder. Alternatif: hosting statis HTTPS lain.
4. Di Supabase Authentication, aktifkan email/password. Atur Site URL ke alamat HTTPS yang diberikan hosting dan atur redirect URL sesuai alamat tersebut. Pastikan konfirmasi email aktif. Untuk penggunaan internal, pertimbangkan membatasi pendaftaran setelah kedua akun dibuat.
5. Kedua pengguna membuka alamat yang sama, klik Daftar, konfirmasi email, lalu Masuk. Jangan berbagi kata sandi. Owner klik + Workspace; pilih Tim untuk papan bersama, atau Pribadi untuk papan yang tidak dibagikan.
6. Owner membuka workspace Tim, klik Tambah anggota dan masukkan email akun kedua yang telah terkonfirmasi. Anggota klik Sinkronkan. Pilih workspace yang sama. Tambahkan pekerjaan, pilih PIC, lalu ubah status. Periksa pada akun kedua setelah 15 detik atau klik Sinkronkan.
7. Uji isolasi: buat satu workspace Pribadi dan pastikan akun kedua tidak dapat melihatnya. Uji perubahan kartu yang sama secara bersamaan; pembaruan yang basi semestinya ditolak. Lakukan pengujian ini sebelum menggunakan data penting.

MIGRASI V2
Di V2 ekspor Backup JSON. Di V3 pilih workspace yang dituju lalu Restore. Mode cloud menambahkan kartu dengan ID baru, tidak mengganti kartu lama. Target periode dan PIC tidak diimpor ke cloud. Jangan impor dua kali. Simpan salinan file V2 asli.

CATATAN
- Workspace pribadi hanya terlihat pemilik; seluruh anggota workspace tim dapat membuat, mengubah dan menghapus kartu bersama. Owner dapat menambah anggota. Tidak ada fitur mengeluarkan anggota dari antarmuka; admin database dapat menghapus baris membership sesuai kebijakan organisasi.
- Target tersimpan per akun/workspace, tetapi capaian dihitung dari seluruh kartu workspace. My Tasks menyaring Kanban berdasarkan PIC; bukan kontrol keamanan.
- Sinkronisasi polling tiap 15 detik saat tab aktif, tidak saat editor/target/riwayat terbuka. Tombol Sinkronkan tersedia. Bukan push real-time. Konflik kartu ditolak memakai revision; tidak ada merge otomatis. Impor beberapa kartu bukan transaksi atomik. Maks 1.000 kartu dalam satu tampilan; riwayat menampilkan 100 perubahan terakhir.
- Catatan diskusi adalah satu kolom bersama yang bisa diedit, bukan thread komentar. Lampiran berupa link eksternal; tidak ada upload file. Review merupakan status, bukan approval berbasis role. Tidak ada notifikasi di luar aplikasi.
- Mode cloud perlu internet. Backup lokal tidak otomatis menyinkronkan perubahan ketika offline. Jangan memasukkan data rahasia sebelum menguji keamanan dan akses dengan kedua akun.
- JavaScript diperiksa dengan Node. Uji browser otomatis terhalang kebijakan runtime; SQL dan deployment belum diuji pada akun Supabase nyata. Paket ini adalah fondasi/pilot, bukan layanan produksi yang sudah diaudit.
