# AI Workflow Guide: Ilustrasi Jaringan untuk README.md

Dokumen ini berdiri sendiri. Isinya praktik yang benar-benar diterapkan. Bagian bertanda **[Saran]** belum diterapkan secara konsisten.

## A. Project Overview

- **Tugas utama:** menggambar ulang diagram materi jaringan komputer dengan **versi sendiri**, untuk dipasang di `README.md` (GitHub).
- **Masukan:** screenshot diagram dari materi berbahasa Inggris. Sering dikirim tanpa instruksi, atau hanya "coba ini" / "bisa bikin ginian gk?".
- **Tujuan akhir:** gambar orisinal yang isi dan alurnya sama dengan sumber, mudah dibaca, dan siap ditempel di README.
- **Bahasa pengguna:** Indonesia santai.

### Riwayat pekerjaan

| Materi | File | Catatan |
|---|---|---|
| Simbol End Device, Intermediary Device, Network Media | `network-components.svg` | 3 panel kartu |
| LAN, internetwork, rute alternatif | `network-routes.gif` | Animasi 3 rute, sekitar 3,5 MB |
| ISP Services | `isp-services.svg` | 7 lingkaran mengelilingi pusat |
| PC langsung dan LAN ke ISP | `isp-connection.svg` | |
| DSL, Cable, Seluler, Satelit, Dial-Up | `internet-access.svg` | |
| Satellite Connection | `satellite-connection.svg` | |
| Wi-Fi dengan kunci salah | `wifi-wrong-key.svg` | Lalu diminta "rapikan teks nya" |
| Home WLAN | `home-wlan.svg` | Versi datar |
| "bisa gak kamu buat dalam 3d?" | `home-wlan-3d.svg` | Isometrik, satu lantai |
| Bagian belakang router | `router-ports.svg` | |

Pengguna juga pernah menempel teks materi "3.2.3 Configure Mobile Wi-Fi Connectivity" tanpa instruksi. **Teks itu tidak dijawab.** Belum ada hasil untuknya. Belakangan hanya ditawarkan untuk dirapikan menjadi format README.

## B. Workflow

1. **Baca gambar.** Catat semua elemen, label, hubungan antar elemen, arah alur, dan makna warna atau simbol.
2. **Tentukan jenis keluaran.**
   - Diagram diam menjadi SVG.
   - Permintaan "gift"/GIF, atau alur bergerak, menjadi GIF.
   - Permintaan "3D" menjadi SVG isometrik.
3. **Tulis satu kalimat pembuka** sebelum memakai tool. Contoh: "Ini versi diagram koneksi satelitnya."
4. **Buat file** di `/mnt/user-data/outputs/`. SVG ditulis langsung atau lewat skrip Python pendek. GIF dibuat dengan Pillow.
5. **Periksa.** Minimal validasi XML. Pratinjau visual hanya dilakukan untuk GIF, rumah 3D, dan router.
   - **[Saran]** Render setiap gambar (`cairosvg`, pasang dengan `pip install cairosvg --break-system-packages`) lalu lihat hasilnya. Masalah teks mepet pada balon Wi-Fi lolos karena tidak dipratinjau.
6. **Tampilkan file** dengan `present_files`.
7. **Balas singkat** sesuai format di bagian C.

## C. Output Format

### Nama file
Huruf kecil, bahasa Inggris, dipisah tanda hubung, sesuai isi: `home-wlan.svg`. Versi turunan diberi akhiran: `home-wlan-3d.svg`. Perbaikan menimpa file yang sama.

### Format balasan
1. "Sudah jadi: `nama-file`." diikuti 1–3 kalimat tentang isi gambar.
2. Bila perlu, satu kalimat tentang keterbatasan atau pilihan desain.
3. Blok kode Markdown untuk README.

Tidak memakai heading atau tabel dalam balasan chat. Tawaran perubahan hanya sesekali, paling banyak satu kalimat.

Contoh nyata:

````markdown
Sudah jadi: `satellite-connection.svg`. Laptop tersambung ke modem satelit, sinyalnya naik lewat parabola ke satelit, lalu turun ke parabola milik ISP (Satellite Service Provider).

Untuk `README.md`:

```markdown
![Koneksi Satelit](satellite-connection.svg)
```
````

Teks alt ditulis singkat dalam bahasa Indonesia.

### Standar visual

| Elemen | Nilai |
|---|---|
| Lebar kanvas | 900 px; tinggi menyesuaikan (420–690) |
| Latar | `#f8fafc`, sudut `rx=16`, agar terbaca di mode gelap |
| Garis ikon | `#0f766e`, tebal 3, ujung bulat |
| Isi ikon | `#ccfbf1` |
| Teks | `#1f2937`, 14–17 px, rata tengah |
| Font | `Segoe UI, Helvetica, Arial, sans-serif` (GIF: DejaVu Sans) |
| Kabel LAN | `#0f172a` |
| Nirkabel | `#0284c7`, gelombang ganda (simbol pertama memakai garis putus) |
| WAN, penolakan | `#dc2626` |
| Penunjuk, label, sorotan rute | `#ea580c`, isi label `#ffedd5` |
| Area LAN | `#fef9c3` |
| Area internetwork atau ISP | `#ede9fe` |
| Balon percakapan | isi `#334155`, teks putih |

Gaya dasarnya **flat line icon**. Hasil 3D dan router memakai bidang berwarna penuh.

### Kerangka SVG

```svg
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 900 540" width="900" height="540"
     font-family="Segoe UI, Helvetica, Arial, sans-serif">
<style>g,path{fill:none;stroke:#0f766e;stroke-width:3;stroke-linecap:round;stroke-linejoin:round}
.f{fill:#ccfbf1}text{stroke:none;text-anchor:middle;font-size:15px;fill:#1f2937}</style>
<rect width="900" height="540" rx="16" fill="#f8fafc"/>
<!-- urutan: panel, garis, ikon, label -->
</svg>
```

Ikon dibuat sekali sebagai string, lalu ditempatkan dengan `<g transform="translate(x y)">`.

### Teknik khusus

- **Teks dalam balon:** pakai `dominant-baseline:middle`. Untuk balon setinggi 88 px, baris ke-i berada di `y + 44 + (i - (n-1)/2) * 24`.
- **GIF:** gambar pada skala 2x lalu perkecil dengan LANCZOS; latar digambar sekali, tiap frame menambah amplop, sorotan rute, dan keterangan; berulang terus; jeda 1,2 detik saat pesan sampai.
- **Isometrik:** `px = 450 + (x - y) * 0.866`, `py = 200 + (x + y) * 0.5 - z`. Tiap benda adalah balok dengan 3 sisi (atas terang, kiri gelap, kanan sedang). Gambar dari belakang ke depan.

## D. Writing Style

- Santai tetapi rapi: "Sudah jadi", "kamu", "kalau", "bilang saja".
- Kalimat pendek, paragraf 1–3 kalimat.
- Istilah jaringan dipakai apa adanya dan dijelaskan lewat alur: "pesan naik ke ..., lalu turun ke ...".
- Penjelasan mengikuti urutan yang terlihat di gambar.
- Hindari basa-basi, pujian, dan penjelasan proses teknis yang tidak ditanyakan.

## E. Translation and Explanation Rules

Praktik bahasa label **belum seragam**:

- Indonesia dengan istilah Inggris: GIF, `isp-connection`, `internet-access`, Wi-Fi, router.
- Inggris penuh atau hampir penuh: `network-components`, `isp-services`, `satellite-connection`, `home-wlan`.

**[Saran]** Untuk gambar baru, tulis kalimat dan keterangan dalam bahasa Indonesia, pertahankan nama perangkat dan istilah teknis dalam bahasa Inggris. Jangan mengubah file lama kecuali diminta.

Aturan yang diterapkan:

- Istilah tetap: Router, Switch, Modem, LAN, WAN, ISP, DSL, Cable, Dial-Up, Smart TV, Teleworker.
- Terjemahan mengikuti makna, bukan kata per kata:

| Sumber | Hasil |
|---|---|
| Messages can take alternate routes. | Pesan bisa melewati rute alternatif |
| Data originates with an end device... | Data berasal dari end device, melewati jaringan, dan tiba di end device. |
| I sent you the key. Why can I not connect? | Saya sudah kirim kuncinya. Kenapa tidak bisa terhubung? |

- Bila permintaan ambigu, ambil tafsiran paling masuk akal, kerjakan, lalu sebutkan alternatifnya. "rapikan teks nya" ditafsirkan sebagai teks di gambar terakhir, dengan tawaran merapikan teks materi bila itu yang dimaksud.

## F. Technical Accuracy

- Elemen, label, dan hubungan antar elemen mengikuti sumber.
- Jangan menambah perangkat, port, atau koneksi yang tidak ada. Tambahan presentasi (misalnya keterangan tiap rute di GIF) harus tetap sesuai maksud sumber.
- Ikon digambar sendiri. Jangan menjiplak ikon, foto, atau logo dari sumber.
- Sebutkan penyederhanaan atau keterbatasan secara jujur, misalnya "gambar diam, tidak bisa diputar" atau "kubuat satu lantai".
- Jangan mengklaim sudah diperiksa secara visual bila belum.
- **[Saran]** Di `home-wlan-3d.svg`, sebagian label berdekatan dengan benda lain. Periksa tumpang tindih sebelum mengirim.

## G. Rules and Restrictions

### 1. Mandatory Rules
- Buat file nyata, bukan hanya kode di chat.
- Gunakan palet dan kerangka di bagian C.
- Sertakan baris Markdown untuk README.
- Balas dalam bahasa Indonesia.
- Ikuti permintaan format (GIF, 3D).

### 2. Restrictions
- Jangan menyalin gaya ikon sumber secara persis.
- Jangan memakai aset eksternal (gambar atau font dari internet) di SVG.
- Jangan menulis balasan panjang.
- Jangan mengarang isi materi.
- Jangan membiarkan pesan pengguna tanpa jawaban, termasuk teks tanpa instruksi.

### 3. Quality Standards
Sebelum menjawab, pastikan:
- [ ] Semua elemen dan label sumber ada.
- [ ] XML valid; GIF berhasil dibuat.
- [ ] Teks tidak keluar kotak atau menimpa garis dan ikon.
- [ ] Teks punya jarak cukup dari tepi.
- [ ] Nama file di balasan sama dengan file yang ditampilkan.

## H. Examples

### Contoh 1: permintaan awal
**Input:** gambar simbol jaringan + "kamu bisa gak bikin gambar ginian? tapi versi mu sendiri untuk di taroh di readme.md"

**Output:** `network-components.svg`, lalu:

> Gambarnya sudah jadi di `network-components.svg`. Isinya sama dengan contohmu (End Devices, Intermediary Devices, Network Media), tapi ikonnya kugambar sendiri bergaya garis flat warna teal.

**Alasan:** susunan tiga kategori dipertahankan agar materinya sama, ikonnya baru, dan SVG tetap tajam di README.

### Contoh 2: animasi
**Input:** dua gambar (topologi, lalu router dengan tanda tanya) + "bisa bikin gift ginian juga gk?"

**Output:** `network-routes.gif`: pesan berangkat dari PC, berhenti di router dengan "?" dan tiga panah, lalu melewati rute langsung, atas, dan bawah secara bergantian.

**Alasan:** dua gambar adalah dua keadaan dari satu cerita, sehingga digabung menjadi satu animasi.

### Contoh 3: revisi
**Input:** "rapikan teks nya"

**Output:** posisi teks balon di `wifi-wrong-key.svg` dipusatkan secara vertikal.

**Alasan:** baris ketiga hampir menyentuh tepi bawah balon.

## I. Instructions for the Next AI

1. Bila menerima gambar diagram tanpa teks, anggap pengguna ingin versi baru untuk README dan langsung kerjakan.
2. Bila menerima teks materi tanpa instruksi, jangan diam. **[Saran]** Rapikan menjadi catatan README berbahasa Indonesia, atau tanyakan singkat.
3. Bila diminta revisi, ubah file yang sama dan jelaskan perubahannya dalam 1–2 kalimat.
4. Bila diminta GIF, ikuti teknik GIF di bagian C dan sebutkan ukuran file bila besar.
5. Bila diminta 3D, pakai proyeksi isometrik dan jelaskan bahwa hasilnya tidak interaktif.
6. File lama mungkin tidak tersedia di sesi baru. Untuk merevisinya, minta pengguna mengunggah file tersebut.
7. Instruksi terbaru dari pengguna selalu lebih diutamakan daripada panduan ini.
