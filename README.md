# Add-on Epuding V2 for Nurse — Notifikasi KMKB Connect

Userscript Tampermonkey untuk **perawat** di SmartPlus: memberi **notifikasi bersuara** bila ada pesan
**KMKB Connect** baru untuk pasien di **ruangan yang dipilih**.

## Fitur

- 🏥 **Pilih ruangan** yang dipantau (bisa lebih dari satu), opsional dipersempit ke **nomor kamar**.
- 🔔 **Lonceng di header hijau** SmartPlus (di kiri kartu "Smartplus v2.6") dengan angka pesan belum dibaca.
- 📥 **Hanya pesan dari luar ruangan** (Casemix / unit lain) yang dibunyikan. Chat dari Anda & rekan ruangan (Permintaan ACC, Coding Ulang, H-1) masuk tab **📤 Chat Keluar** lengkap dengan status *Menunggu balasan*.
- 🔴 **Terus berbunyi sampai pesan DIBACA** oleh akun yang login (thread dibuka di pop-up KMKB Connect / e-Ranap; membuka panel saja tidak cukup): lonceng berkedip, pop-up tidak hilang, suara berulang (tiap 1 detik s.d. 5 menit, atau terus tanpa jeda) selama pesan belum dibaca di KMKB Connect — dengan tombol 🔕 Senyap 10 menit.
- 📱 **Pop-up ala notifikasi HP** di bawah lonceng: nama pasien, ruang · kamar · bed, pesan terakhir, tombol **Buka KMKB** — geser ke atas atau × untuk menutup.
- 🔊 **Notifikasi suara** saat ada pesan baru — pilih jenis (Lonceng, Chime, Ding-dong, Nurse call, Alarm monitor pasien, Pager, Dering telepon, Alarm, Sirene, Cuit singkat) dan volume, ada tombol **Tes**.
- 🔁 **Pengingat berulang**: suara diulang tiap 30 dtk – 5 menit sampai notifikasi dilihat.
- 🪟 **Notifikasi desktop** (opsional) — tetap muncul walau browser diminimize.
- 💬 **Pop-up KMKB Connect langsung di halaman** (tanpa pindah ke e-Ranap): klik notifikasi → thread terbuka, baca & balas pesan (Ctrl+Enter), buka topic / chat bebas baru. Pesan otomatis tertanda dibaca.
- 📋 Panel daftar pesan: dikelompokkan per ruangan, ada kotak cari bila daftar panjang; nama pasien, ruang · kamar · bed, topik, pesan terakhir.
- Banyak tab SmartPlus terbuka? Hanya satu tab yang berbunyi.

## Pasang (sekali saja)

1. Pasang ekstensi **Tampermonkey** di browser (Chrome / Edge).
2. Buka tautan berikut, lalu klik **Install**:

   <https://raw.githubusercontent.com/almunawarfikri/add-on-epuding-v2-for-nurse/main/add-on-epuding-v2-for-nurse.user.js>

3. Buka SmartPlus → klik ikon lonceng di header hijau (kiri kartu Smartplus) → **⚙ Pengaturan** → centang ruangan Anda.
4. **Klik sekali di mana saja pada halaman** setelah dibuka — browser baru mengizinkan suara setelah ada interaksi.

## Catatan

- Biarkan minimal satu tab SmartPlus tetap terbuka (boleh di belakang) agar notifikasi berjalan.
- Hanya pasien **ranap aktif** di halaman **Nurse Station → Dashboard** (Cost Control Ranap) yang dipantau; daftar diperbarui tiap menit, pasien yang sudah pulang otomatis tidak dipantau lagi.
- **Riwayat pesan masuk**: tombol *🕘 Riwayat* di samping *Cek sekarang* — daftar pesan dari Casemix/unit lain yang sudah dibaca, untuk pasien yang masih dirawat di ruangan Anda.
- **Akun Casemix** diisi di ⚙ Pengaturan (satu per baris, Nama atau Username SmartPlus) — cocok untuk RS mana pun. Pesan dari akun itu (atau yang nama/username-nya mengandung "casemix") = Pesan Masuk berbunyi; akun lain = rekan ruangan → Chat Keluar.
- Tabel di halaman Dashboard otomatis menampilkan **semua pasien (Show All)**.
- Tombol **ACC** dan **H-1** di bawah Kamar/Bed setiap pasien: sekali klik langsung membuat (atau membuka bila sudah ada) topic *Permintaan ACC* / *Pasien H-1 / Siap Pulang Esok*, lalu pop-up KMKB Connect terbuka dengan kolom pesan siap diketik — tanpa pindah ke e-Ranap / KMKB SmartView.
- Tanda KMKB di baris Dashboard (angka belum dibaca & *Unread total*) ikut diperbarui otomatis setelah pesan dibaca lewat pop-up add-on atau ada pesan baru — tanpa perlu reload.
- Jumlah "belum dibaca" mengikuti user yang sedang login — membuka thread di KMKB Connect akan menghapusnya dari daftar.

## Update otomatis

Tampermonkey memeriksa versi baru secara berkala. Untuk memaksa: menu Tampermonkey → **Check for userscript updates**.

> Kode pada file di repo ini sengaja di-obfuscate. Sumber asli dikelola privat oleh Tim Casemix.
