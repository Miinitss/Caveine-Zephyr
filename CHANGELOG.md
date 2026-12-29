# Changelog — Caveine Zephyr



## Seri 2.0
> Pembaruan seri 2.0.

### 2.0.0 · 30 Des 2026
Pembaruan v2.0.0 untuk peningkatan fitur dan stabilitas.

**✨ Fitur Baru (1)**
- Pengaturan filter media serta jadwal kunci channel otomatis kini dipusatkan di Zephyr, lengkap dengan dukungan pilihan hari dan jadwal lintas tengah malam.

**🐞 Perbaikan & Peningkatan (1)**
- Daftar channel di panel pengelolaan kini menampilkan nama asli sesuai akses Zephyr dan perubahan pengaturan langsung diterapkan.
## Seri 1.9
> Pembaruan seri 1.9.


### 1.9.1 · 29 Des 2026
Pembaruan v1.9.1 untuk peningkatan fitur dan stabilitas.

**🐞 Perbaikan & Peningkatan (2)**
- Menghadirkan pemrosesan langsung untuk penghapusan aturan, penyesuaian catatan pantauan, dan jeda pendinginan saluran dari halaman web
- Mempercepat pembukaan formulir perubahan pada panel pendamping agar langsung merespons tanpa menunggu lama
### 1.9.0 · 29 Des 2026
Pembaruan v1.9.0 untuk peningkatan fitur dan stabilitas.

**✨ Fitur Baru (4)**
- Menambahkan pilihan periode Semua Waktu, Bulanan, dan Mingguan pada menu `/lb` beserta tampilan kenaikan `+LVL` dan `+XP`.
- Mendukung aturan penggabungan bonus XP serta pengelompokan khusus tingkatan langganan YouTube agar tidak bertumpuk satu sama lain.
- Menyesuaikan siklus klasemen bulanan (reset tiap tanggal 10 pukul 00:00 WIB) dan mingguan (per 7 hari dari tanggal 10) serta menambahkan pengiriman otomatis sorotan peringkat setiap pukul 06:00 WIB ke channel pilihan.
- Label peringkat pada kartu `/level` kini memiliki tampilan khusus emas, perak, dan perunggu lengkap dengan lambang untuk peringkat #1, #2, dan #3.

**🐞 Perbaikan & Peningkatan (6)**
- Menyelaraskan tampilan kartu rank `/level` agar konsisten dengan pratinjau web dan mengarahkan tombol Edit Kartu Rank langsung ke halaman Rank.
- Memperbaiki pemuatan gambar latar Kartu Rank pada perintah `/level` agar latar pilihan server maupun unggahan pribadi warga tampil sebagaimana mestinya.
- Memperbaiki pemuatan gambar latar Kartu Rank pada perintah `/level` agar gambar berukuran penuh tampil utuh tanpa terpotong.
- Tampilan batas jalur progres dan nama server pada kartu `/level` kini jauh lebih jelas dan mudah dibaca pada berbagai gambar latar.
- Gaya huruf kartu `/level` kini seragam dengan tampilan web, dan warna teks label peringkat serta nama server otomatis menyesuaikan agar selalu mudah dibaca meski warna pilihan mirip.
- Sudut dan tepi bingkai kartu `/level` kini terlihat utuh dan halus di tampilan ponsel tanpa terpotong.


## Seri 1.8
> Pembaruan seri 1.8.

### 1.8.2 · 28 Des 2026
Pembaruan v1.8.2 untuk peningkatan fitur dan stabilitas.

**🐞 Perbaikan & Peningkatan (1)**
- Menyelaraskan warna tema bawaan kartu peringkat agar hasil di `/level` sesuai dengan pilihan di situs, sekaligus menyegarkan gambar latar segera setelah diubah.

### 1.8.1 · 27 Des 2026
Pembaruan v1.8.1 untuk peningkatan fitur dan stabilitas.

**🐞 Perbaikan & Peningkatan (2)**
- Menyelaraskan gambar latar dan tingkat transparansi kartu `/level` agar sesuai dengan pengaturan bawaan server.
- Memperbaiki tampilan gambar latar kartu bawaan server pada `/level` agar sesuai dengan yang disimpan di web.

### 1.8.0 · 26 Des 2026
Pembaruan v1.8.0 untuk peningkatan fitur dan stabilitas.

**✨ Fitur Baru (8)**
- Pengumuman naik level otomatis kini memakai pesan dan saluran pilihan serta otomatis memberikan hadiah role saat warga mencapai level tertentu
- Tampilan kartu `/level` kini mengikuti tema bawaan server dan tetap menghormati pengaturan pribadi warga beserta pintasan menuju halaman pengaturan kartu rank
- Menambahkan tampilan posisi peringkat warga (`#urutan / total`) pada perintah `/level`
- Tampilan baru `/lb` berupa kartu gambar klasemen modern dengan tombol menuju halaman peringkat dan pilihan kategori termasuk Voice Time
- Menyiapkan sinkronisasi pengaturan modul dari portal web secara otomatis.
- Memperbarui tampilan gambar `/lb` agar lebih besar, tajam, dan menampilkan foto profil warga serta mengganti balasan `/level` menjadi kartu gambar bergaya situs lengkap dengan tombol edit kartu.
- Menyambungkan aturan filter media, tautan, dan jadwal kunci channel dari situs agar langsung berlaku pada `Caveine Zephyr`.
- Mendesain ulang gambar klasemen `/lb` menjadi lebih besar, lebih jelas, dan bertema hijau sage lembut.

**🐞 Perbaikan & Peningkatan (8)**
- Perintah `/level` dan `/lb` kini otomatis mengikuti status pembukaan musim sehingga hanya dapat dibuka warga saat Season 6 sudah resmi dimulai
- Pemeriksaan format kalender pada `/xp launch` diperketat agar jadwal rilis otomatis tercatat akurat dan langsung diterapkan seketika
- Perhitungan penambahan dan pengurangan XP warga saat aktivitas berlangsung bersamaan kini lebih rapat serta penutupan bot lebih rapi
- Perbaikan perintah `/level` yang sempat gagal membaca tema kartu pribadi warga
- Perbaikan kesalahan tampilan pada perintah `/level` saat fitur musim belum dibuka
- Memulihkan perintah `/level`, `/lb`, dan `/xp` agar selalu aktif dengan tampilan klasemen adaptif
- Menonaktifkan pengiriman pengingat jadwal ganda agar seluruh pengingat terpusat melalui Caveine Support.
- Memperbaiki pengambilan foto profil pada klasemen `/lb` agar tidak tampil sebagai kotak kosong.


## Seri 1.7
> Pembaruan seri 1.7.

### 1.7.0 · 23 Des 2026
Pembaruan v1.7.0 untuk peningkatan fitur dan stabilitas.

**✨ Fitur Baru (1)**
- Penambahan perintah `/xp launch` untuk mengatur jadwal rilis publik Leveling Season 6 secara dinamis

**🐞 Perbaikan & Peningkatan (6)**
- Memperbaiki perhitungan penalti XP berganda agar tidak pernah berbalik menjadi bonus positif.
- Perbaikan klasemen bulanan dan mingguan pada `/lb` agar menampilkan peringkat sesuai periode aktif
- Pengaktifan pencatatan XP otomatis saat aktif mengobrol dan berada di ruang suara
- Perhitungan XP dan level saat `/xp add` serta `/xp remove` kini lebih akurat ketika ada aktivitas bersamaan
- Perbaikan pencatatan riwayat pengurangan XP serta pembersihan papan periode saat pergantian musim
- Pengamanan pembaruan status bot dan pembersihan tugas saat bot dimatikan


## Seri 1.6
> Pembaruan seri 1.6.

### 1.6.0 · 22 Des 2026
Pembaruan v1.6.0 untuk peningkatan fitur dan stabilitas.

**✨ Fitur Baru (1)**
- Menambahkan perintah `/level`, `/lb`, dan `/xp` untuk memantau progres level, klasemen berbagai periode, serta booster aktivitas warga.


## Seri 1.5
> Pembaruan seri 1.5.

### 1.5.0 · 19 Des 2026
Pembaruan v1.5.0 untuk peningkatan fitur dan stabilitas.

**✨ Fitur Baru (3)**
- Menambahkan pencatatan pesan yang diedit, lampiran yang dihapus saat edit, serta pesan yang dihapus atau dihapus massal lengkap dengan tombol menuju pesan asal untuk pesan yang diedit.
- Menambahkan perintah `/audit config` dan `/audit privacy` untuk mengatur tujuan log, jendela waktu 1–7 hari, serta pengecualian channel atau kategori secara terpisah.
- Memperbarui tampilan `/channel list` dengan urutan rapi (publik sebelum privat, lalu jenis channel dan abjad) serta dua pilihan filter sekaligus yang menampilkan status audit dan privasi.

**🐞 Perbaikan & Peningkatan (2)**
- Meningkatkan ketelitian penyaringan tautan dan lampiran serta menjaga penggunaan memori tetap ringan
- Merapikan perataan grafik batang pada `/heatmap view` agar seluruh baris sejajar di perangkat komputer maupun ponsel.


## Seri 1.4
> Pembaruan seri 1.4.

### 1.4.1 · 17 Des 2026
Pembaruan v1.4.1 untuk peningkatan fitur dan stabilitas.

**🐞 Perbaikan & Peningkatan (3)**
- Menjaga ketahanan antrean penghapusan pesan pelanggaran agar tetap berjalan stabil dan mengenali nama variabel koneksi Arbiter cadangan
- Memperluas konteks percakapan sekitar menjadi 18 pesan pada laporan radar otomatis dan menjaga keakuratan pemulihan antrean hapus pesan
- Mengurangi salah deteksi pada pengiriman gambar karya, GIF wajar, serta emoji dengan memperketat syarat deteksi lintas saluran

### 1.4.0 · 16 Des 2026
Pembaruan v1.4.0 untuk peningkatan fitur dan stabilitas.

**✨ Fitur Baru (2)**
- Menambahkan deteksi dini terhadap pola pesan akun diretas seperti tautan penipuan atau promosi perjudian agar segera ditinjau oleh `Caveine Arbiter`
- Menambahkan dukungan pemilihan kategori langsung pada `/channel set` agar seluruh saluran teks, forum, suara, dan panggung di dalamnya bisa diatur sekaligus

**🐞 Perbaikan & Peningkatan (1)**
- Memperbarui seluruh saluran dan kategori yang sebelumnya memakai masa simpan bawaan 7 hari menjadi 30 hari secara otomatis


## Seri 1.3
> Pembaruan seri 1.3.

### 1.3.0 · 15 Des 2026
Pembaruan v1.3.0 untuk peningkatan fitur dan stabilitas.

**✨ Fitur Baru (2)**
- Menambahkan pemantauan otomatis pada utas publik, forum diskusi, saluran suara, dan panggung siaran beserta perlindungan privasi ruang tertutup
- Menyatukan pengaturan jadwal buka-tutup saluran, penyaringan media dan tautan, pesan tempel bawah saluran, serta penghapusan pesan pelanggaran secara terpusat


## Seri 1.2
> Pembaruan seri 1.2.

### 1.2.1 · 14 Des 2026
Pembaruan v1.2.1 untuk peningkatan fitur dan stabilitas.

**🐞 Perbaikan & Peningkatan (3)**
- Memastikan pencatatan statistik keramaian kanal tetap utuh apabila penyimpanan mengalami gangguan sementara atau bot dimatikan
- Memastikan penyesuaian izin akses kanal yang sempat gagal akan dicoba ulang secara otomatis pada siklus berikutnya
- Memperbaiki jeda evaluasi radar dan slowmode otomatis agar langsung bekerja normal sejak bot baru dinyalakan

### 1.2.0 · 11 Des 2026
Pembaruan v1.2.0 untuk peningkatan fitur dan stabilitas.

**✨ Fitur Baru (7)**
- Menambahkan penyesuaian izin channel otomatis saat batas waktu transisi verifikasi usia tiba mengikuti jadwal dari Caveine Genesis
- Menambahkan pencatatan statistik aktivitas harian jangka panjang agar tren keramaian kanal tetap terjaga meski riwayat pesan lama sudah dibersihkan
- Menambahkan simulasi dampak aturan slowmode berbasis riwayat aktivitas nyata serta evaluasi rutin bulanan, kuartalan, dan tahunan pada `/rules trigger_review`
- Memperbarui `/heatmap view` dengan pilihan periode interaktif (hari ini, mingguan, bulanan, dan total) lengkap dengan persentase perubahan serta tombol muat ulang
- Memperkaya pemahaman konteks emoji, stiker, dan GIF pada evaluasi kanal serta pemantauan suasana obrolan agar candaan visual lebih tepat dibedakan dari konflik nyata
- Mengubah masa simpan bawaan catatan obrolan kanal dari 7 hari menjadi 30 hari
- Merapikan tampilan `/channel list` menjadi halaman ringkas dengan filter mode, pencarian nama saluran, dan tombol muat ulang


## Seri 1.1
> Pembaruan seri 1.1.

### 1.1.0 · 5 Des 2026
Pembaruan v1.1.0 untuk peningkatan fitur dan stabilitas.

**✨ Fitur Baru (6)**
- Menambahkan sistem Radar Deteksi Konflik dengan pilihan profil (standar, arena debat, atau nonaktif) untuk memantau eskalasi chat tanpa mengganggu obrolan santai
- Menambahkan mode pantau saja untuk pemantauan topik, heatmap jam sibuk, dan Radar tanpa memasang slowmode
- Menambahkan pengaturan akses CaveineAI per saluran (otomatis, anonim publik, terbatas, atau diblokir) via `/channel set` dan `/channel list`
- Menambahkan sistem Konsultan AI mingguan dengan persetujuan semi-otomatis maupun otomatis serta tombol reset aturan channel
- Menambahkan pengenalan otomatis channel baru agar CaveineAI langsung memahami daftar channel publik yang aktif
- Menambahkan perintah `/changelog` untuk melihat daftar pembaruan bot secara privat

**🐞 Perbaikan & Peningkatan (3)**
- Memperbaiki kurva auto-slowmode agar tidak terlalu agresif saat channel ramai normal oleh beberapa warga
- Mengoptimalkan penyimpanan sementara agar lebih ringan dan responsif di channel aktif
- Memastikan tampilan versi bot pada status dan log selalu terbarui secara otomatis


## Seri 1.0
> Rilis awal resmi.

### 1.0.0 · Jul – Sep 2026
Rilis awal v1.0.0.

**✨ Fitur Utama (3)**
- Menambahkan pengatur slowmode dinamis berbasis AI untuk channel ramai
- Menambahkan aturan moderasi channel semi-otomatis dan loop peninjauan berkala
- Menambahkan rotasi status aktivitas bot serta penyimpanan aturan channel

**🐞 Perbaikan & Peningkatan (2)**
- Mengoptimalkan penggunaan memori dengan menghapus izin pelacakan anggota yang tidak diperlukan
- Meningkatkan kestabilan bot dan performa layanan pada channel aktif
