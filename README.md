<div align="center">

<img src="https://i.pinimg.com/originals/c6/df/9c/c6df9cc5056e5973f03c9a45b337c472.gif" width="100%" alt="FuxVoid OS Header">

# FUXVOID OS - SERVER EDITION

### Sistem Operasi Server Ringan Berbasis Linux | Arsitektur x86_64

<br>

<a href="https://github.com/rizaldivradiano-design/Fuxvoid/releases/download/untagged-fdf16c8b86d8d85551b2/Fuxvoid-OS.zip">
<img src="https://listedby.nl/wp-content/uploads/2026/08/download-button.gif" width="250" alt="Download Now">
</a>

**Download Now - [Fuxvoid-OS.zip](https://github.com/rizaldivradiano-design/Fuxvoid/releases/download/untagged-fdf16c8b86d8d85551b2/Fuxvoid-OS.zip) (38 MB)**

</div>

<br>

<div style="background-color:#8b0000; border:2px solid #ff0000; border-radius:8px; padding:16px; color:#ffffff;">

<h3>⛔ DILARANG FLASH DI STB BOX</h3>
<p>STB (ZTE / HG680P / IndiHome) menggunakan arsitektur ARM. FuxVoid OS menggunakan arsitektur x86_64. Melakukan flash pada STB dapat menyebabkan perangkat brick / mati total.</p>

<h3>⛔ HANYA UNTUK x86_64</h3>
<p>Hanya untuk Mini PC Server / PC Server / Homelab Intel / AMD. Bukan untuk ARM, bukan untuk HP, bukan untuk STB.</p>

<h3>⛔ WAJIB UNZIP DULU</h3>
<p>File .zip tidak dapat langsung di-flash. Ekstrak terlebih dahulu hingga menjadi file .img (512 MB).</p>

</div>

<br>

## 📦 Instalasi

1. **Download** [Fuxvoid-OS.zip](https://github.com/rizaldivradiano-design/Fuxvoid/releases/download/untagged-fdf16c8b86d8d85551b2/Fuxvoid-OS.zip) (38 MB).
2. **Unzip terlebih dahulu (wajib).**
   - HP: gunakan **ZArchiver**.
   - Laptop: gunakan **File Manager / 7-Zip / WinRAR**.
   - Hasil ekstraksi: **Fuxvoid-OS.img** (512 MB).
3. **Flash** Fuxvoid-OS.img ke Flashdisk / SSD menggunakan **Balena Etcher / Rufus**.
4. **Boot:** colokkan media hasil flash ke Mini PC, kemudian hidupkan perangkat.

<br>

## 🌐 Panduan Koneksi Server

**Langkah 1:** Colokkan kabel LAN dari WiFi / Router ke Mini PC.

**Langkah 2:** Hidupkan Mini PC dan tunggu proses booting selesai.

**Langkah 3:** Cari alamat IP Mini PC melalui halaman admin router atau aplikasi network scanner. Contoh IP: `192.168.1.100`

**Langkah 4:** Buka browser di HP / Laptop yang berada dalam satu jaringan, lalu akses:

`http://{IP Mini PC}:7681`

✅ **Contoh benar:** `http://192.168.1.100:7681`

❌ **Contoh salah:** `http://192.168.1.100`

❌ **Contoh salah:** `http://192.168.1.100:80`

<br>

<div style="background-color:#fff3cd; border:2px solid #ffc107; border-radius:8px; padding:16px; color:#000000;">

<h3>⚠️ PERHATIAN</h3>
<ul>
<li><b>:7681 WAJIB ADA.</b> Tanpa :7681 halaman tidak akan terbuka.</li>
<li>Format harus <code>http://IP:7681</code>.</li>
<li>Harus menggunakan <code>http://</code>, bukan <code>https://</code>.</li>
<li>Harus berada dalam satu jaringan dengan Mini PC.</li>
</ul>

</div>

<br>

## 🔑 Login Server

**Langkah 5:** Setelah halaman terminal terbuka di `http://{IP Mini PC}:7681`, masuk dengan akun root:

| Keterangan | Isi |
|---|---|
| **Username** | `root` |
| **Password** | `root` |

1. Ketik `root` pada kolom login, lalu tekan **Enter**.
2. Ketik password root, lalu tekan **Enter**. Password tidak tampil saat diketik, itu normal.
3. Kalau berhasil, tampilan berubah menjadi `root@...#`.

<div style="background-color:#fff3cd; border:2px solid #ffc107; border-radius:8px; padding:16px; color:#000000;">

<h3>🔒 KEAMANAN</h3>
<ul>
<li>Segera ganti password setelah login pertama dengan perintah <code>passwd</code>.</li>
<li>Jangan buka port <code>7681</code> ke internet (jangan port forward). Akses hanya dari jaringan lokal.</li>
<li>Jangan bagikan password root kepada siapa pun.</li>
</ul>

</div>

<br>

---

<div align="center">

### 📺 YouTube
**[@MrRall_2jt](https://www.youtube.com/@MrRall_2jt)**

### 👨‍💻 Developer
**RDev**

</div>
