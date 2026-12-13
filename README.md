<div align="center">

# 📂 BerbagiFile untuk macOS

**Kirim dan terima file antar HP & Mac langsung lewat Wi-Fi / hotspot — tanpa internet.**

Pasangan resmi aplikasi **BerbagiFile Android**.

<a href="https://github.com/USERNAME/REPO/releases/latest/download/BerbagiFile-macOS.zip">
  <img src="https://img.shields.io/badge/Download-BerbagiFile%20macOS-000000?style=for-the-badge&logo=apple&logoColor=white" alt="Download BerbagiFile macOS" height="48">
</a>

![Platform](https://img.shields.io/badge/Platform-macOS%20Apple%20Silicon-000000?style=flat-square&logo=apple&logoColor=white)
![Versi](https://img.shields.io/badge/Versi-2.5-orange?style=flat-square)
![Tanpa Internet](https://img.shields.io/badge/Tanpa-Internet-success?style=flat-square)

</div>

---

## 📑 Daftar Isi

1. [Fitur](#-fitur)
2. [Persyaratan Sistem](#-persyaratan-sistem)
3. [Download](#-download)
4. [Cara Instalasi](#-cara-instalasi)
5. [Membuka Aplikasi untuk Pertama Kali](#-membuka-aplikasi-untuk-pertama-kali)
6. [Izin yang Diperlukan](#-izin-yang-diperlukan)
7. [Panduan Penggunaan](#-panduan-penggunaan)
8. [Pengaturan Aplikasi](#-pengaturan-aplikasi)
9. [Mengatasi Masalah](#-mengatasi-masalah)
10. [Menghapus Aplikasi](#-menghapus-aplikasi)
11. [Mac Intel / Menjalankan dari Kode Sumber](#-mac-intel--menjalankan-dari-kode-sumber)
12. [Tentang](#-tentang)

---

## ✨ Fitur

- 📡 **Radar perangkat** — perangkat di jaringan yang sama muncul otomatis
- 📤 **Kirim & terima banyak file sekaligus**
- ✅ **Persetujuan penerima** — penerima dapat menekan *Terima* atau *Tolak*
- 📊 **Progres transfer** lengkap dengan kecepatan dan perkiraan sisa waktu
- ⏯️ **Jeda / Lanjut / Batal** saat transfer berjalan
- 🕘 **Riwayat transfer** — buka file atau folder langsung dari riwayat
- 🔢 **PIN 4 digit** untuk menyambung ke perangkat tujuan
- 🔳 **QR Code** — HP memindai QR yang tampil di Mac
- 🌐 **Sambung manual lewat alamat IP**
- 🖱️ **Seret-lepas (drag & drop)** file ke jendela aplikasi
- 🌗 **Tema terang / gelap / ikuti sistem**

---

## 💻 Persyaratan Sistem

| Kebutuhan | Keterangan |
|---|---|
| Chip | **Apple Silicon** (M1, M2, M3, dan seterusnya) |
| macOS | macOS 11 (Big Sur) atau lebih baru |
| Jaringan | Mac dan HP berada di jaringan Wi-Fi yang sama, atau salah satunya menjadi hotspot |
| Internet | **Tidak diperlukan** |
| Aplikasi pasangan | BerbagiFile untuk Android (versi 2.5) |

> ⚠️ Paket ini dibuat untuk **Apple Silicon (arm64)**. Pengguna **Mac Intel** silakan lihat bagian [Mac Intel / Menjalankan dari Kode Sumber](#-mac-intel--menjalankan-dari-kode-sumber).

Cara cek chip Mac Anda: menu **Apple () → About This Mac**, lihat baris **Chip**. Jika tertulis *Apple M…*, paket ini cocok.

---

## ⬇️ Download

Klik tombol di bawah untuk langsung mengunduh paket macOS (`.zip`):

<p align="center">
  <a href="https://github.com/USERNAME/REPO/releases/latest/download/BerbagiFile-macOS.zip">
    <img src="https://img.shields.io/badge/Download-BerbagiFile%20macOS%20(.zip)-000000?style=for-the-badge&logo=apple&logoColor=white" alt="Download BerbagiFile macOS" height="56">
  </a>
</p>

Isi paket: `BerbagiFile.app` (aplikasi macOS, tidak perlu diinstal lewat installer).

---

## 🛠️ Cara Instalasi

### Langkah 1 — Unduh paket

Klik tombol **Download** di atas. File `BerbagiFile-macOS.zip` akan tersimpan di folder **Downloads**.

### Langkah 2 — Ekstrak file ZIP

Klik dua kali `BerbagiFile-macOS.zip` di Finder. Akan muncul **BerbagiFile.app**.

### Langkah 3 — Pindahkan ke folder Applications

Seret **BerbagiFile.app** ke folder **Applications** (Aplikasi) di sidebar Finder.

### Langkah 4 — Buka aplikasi

Lanjut ke bagian berikut, karena aplikasi ini **belum diberi tanda tangan / notarisasi Apple**, sehingga macOS akan meminta konfirmasi saat pertama kali dibuka.

---

## 🔓 Membuka Aplikasi untuk Pertama Kali

Pilih **salah satu** cara di bawah ini.

### Cara A — Lewat Privacy & Security (paling aman, semua versi macOS)

1. Buka **BerbagiFile** dari Applications. Muncul peringatan bahwa aplikasi tidak dapat dibuka — klik **Done / OK**.
2. Buka **System Settings → Privacy & Security**.
3. Gulir ke bagian **Security**, lalu klik **Open Anyway** di samping pesan tentang BerbagiFile.
4. Masukkan kata sandi Mac atau Touch ID, lalu klik **Open**.

### Cara B — Klik kanan → Open

1. Di folder Applications, **klik kanan** (atau Control + klik) pada **BerbagiFile**.
2. Pilih **Open**, lalu klik **Open** pada dialog yang muncul.

> ℹ️ Pada macOS terbaru (Sequoia 15 ke atas), Cara B mungkin tidak cukup. Jika begitu, gunakan Cara A atau Cara C.

### Cara C — Hapus tanda karantina lewat Terminal

```bash
xattr -dr com.apple.quarantine /Applications/BerbagiFile.app
```

Setelah itu buka aplikasi seperti biasa.

> Langkah ini hanya diperlukan **sekali** saja.

---

## 🔐 Izin yang Diperlukan

### Jaringan Lokal (Local Network)

Saat pertama kali dibuka, macOS akan menampilkan izin dengan pesan:

> *"BerbagiFile mencari dan mengirim file ke perangkat di jaringan lokal Anda."*

Klik **Allow (Izinkan)**. Jika sudah terlanjur menolak, aktifkan di:

**System Settings → Privacy & Security → Local Network → BerbagiFile → ON**

### Firewall macOS

Jika **Firewall** macOS aktif, akan muncul pertanyaan:

> *"Do you want the application "BerbagiFile" to accept incoming network connections?"*

Klik **Allow**.

Pengaturan manual: **System Settings → Network → Firewall → Options…**, lalu pastikan BerbagiFile diatur ke **Allow incoming connections**.

Port yang digunakan:

| Port | Protokol | Fungsi |
|---|---|---|
| `45454` | UDP | Radar / penemuan perangkat |
| `45455` | TCP | Transfer file |

---

## 📖 Panduan Penggunaan

### 1. Hubungkan Mac dan HP ke jaringan yang sama

Pilih salah satu cara:

- **Wi-Fi yang sama** — Mac dan HP tersambung ke router/Wi-Fi yang sama.
- **Mac ke hotspot HP** — aktifkan hotspot di HP, lalu sambungkan Mac ke hotspot tersebut.
- **HP ke Internet Sharing Mac** — aktifkan di **System Settings → General → Sharing → Internet Sharing**, lalu sambungkan HP.

> Internet tidak diperlukan; yang penting keduanya berada di jaringan lokal yang sama.

### 2. Buka BerbagiFile di kedua perangkat

Jalankan BerbagiFile di Mac dan di HP (Android). Dalam beberapa detik, perangkat akan saling muncul di **radar**.

### 3. Mengirim file dari Mac ke HP

1. Pilih perangkat tujuan di radar, **atau** seret-lepas file ke jendela aplikasi.
2. Pilih satu atau beberapa file yang ingin dikirim.
3. Tunggu penerima menekan **Terima** pada perangkatnya.
4. Pantau progres, kecepatan, dan sisa waktu. Gunakan **Jeda**, **Lanjut**, atau **Batal** bila perlu.

### 4. Menerima file dari HP ke Mac

1. Biarkan BerbagiFile terbuka di Mac.
2. Di HP, pilih perangkat Mac Anda di radar lalu kirim file.
3. Di Mac akan muncul permintaan persetujuan — klik **Terima** (atau **Tolak**).
4. File yang diterima tersimpan di folder `Downloads/BerbagiFile` (lokasi dapat diubah di Setting).

### 5. Jika perangkat tidak muncul di radar

Gunakan salah satu cara sambung alternatif:

| Cara | Langkah |
|---|---|
| 🔢 **PIN** | Ketik PIN 4 digit dari perangkat tujuan |
| 🔳 **QR Code** | Tampilkan QR di Mac, lalu pindai dengan HP |
| 🌐 **IP manual** | Ketik alamat IP perangkat tujuan (mis. `192.168.43.1`) |

Untuk mengetahui alamat IP Mac Anda: **System Settings → Network → Wi-Fi → Details**, atau jalankan `ipconfig getifaddr en0` di Terminal.

### 6. Melihat riwayat

Buka **Riwayat** untuk melihat daftar transfer. Dari sana Anda bisa memilih **Buka** (membuka file) atau **Folder** (menampilkan lokasi file di Finder).

---

## ⚙️ Pengaturan Aplikasi

Buka menu **Setting** untuk mengatur:

- **Nama perangkat** — nama yang tampil di radar perangkat lain
- **Tema** — terang, gelap, atau ikuti sistem
- **Folder penerimaan** — lokasi penyimpanan file yang diterima
- **PIN** — PIN 4 digit untuk penyambungan

---

## 🧯 Mengatasi Masalah

| Masalah | Solusi |
|---|---|
| "BerbagiFile cannot be opened because Apple cannot check it for malicious software" | Ikuti [Membuka Aplikasi untuk Pertama Kali](#-membuka-aplikasi-untuk-pertama-kali) |
| "BerbagiFile is damaged and can't be opened" | Jalankan `xattr -dr com.apple.quarantine /Applications/BerbagiFile.app` di Terminal |
| Aplikasi tidak mau terbuka di Mac Intel | Paket ini khusus Apple Silicon; gunakan [kode sumber](#-mac-intel--menjalankan-dari-kode-sumber) |
| Perangkat tidak muncul di radar | Pastikan satu jaringan, izin **Local Network** aktif, firewall mengizinkan BerbagiFile, atau gunakan **PIN / QR / IP manual** |
| Izin Local Network tidak muncul | Pastikan aplikasi sudah dipindah ke **Applications**, lalu buka kembali |
| Transfer tidak mau mulai | Pastikan penerima menekan **Terima** dan port `45455/TCP` tidak diblokir |
| Jaringan kantor/kampus memblokir | Gunakan hotspot HP sebagai jaringan penghubung |

---

## 🗑️ Menghapus Aplikasi

1. Tutup BerbagiFile.
2. Seret **BerbagiFile.app** dari folder Applications ke **Trash**.
3. File yang pernah diterima tetap ada di `Downloads/BerbagiFile` dan tidak ikut terhapus.

---

## 🧑‍💻 Mac Intel / Menjalankan dari Kode Sumber

Untuk Mac Intel atau pengembang:

```bash
pip install -r requirements.txt
python run.py
```

Build sendiri menjadi `.app`:

```bash
pip install -r requirements.txt pyinstaller
pyinstaller --noconfirm --windowed --name BerbagiFile --icon assets/icon.icns --add-data "assets:assets" run.py
```

---

## ℹ️ Tentang

| | |
|---|---|
| **Aplikasi** | BerbagiFile |
| **Versi** | 2.5 |
| **Bundle ID** | `id.berbagifile.app` |
| **Developer** | Jany Loji |
| **Deskripsi** | Aplikasi ini digunakan untuk berbagi file dengan menerapkan transfer dan receive menggunakan sinyal Wi-Fi AP & Client |

<div align="center">

Dibuat dengan ❤️ oleh **Jany Loji** · RSUD Kwaingga

</div>
