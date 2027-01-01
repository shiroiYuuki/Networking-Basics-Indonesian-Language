# Basic Networking Notes

Catatan pembelajaran dasar jaringan komputer dalam bahasa Indonesia berdasarkan materi Cisco Networking Academy.

README ini merupakan dokumentasi belajar pribadi yang dapat digunakan sebagai referensi.

## Daftar Isi

- [1. Komunikasi di Dunia yang Terkoneksi](#1-komunikasi-di-dunia-yang-terkoneksi)
  - [1.1 Network Type](#11-network-type)
    - [1.1.1 Siapa yang Mempunyai Internet](#111-siapa-yang-mempunyai-internet)
    - [1.1.2 Jaringan Lokal](#112-jaringan-lokal)
    - [1.1.3 Mobile Devices](#113-mobile-devices)
    - [1.1.4 Connected Home Devices](#114-connected-home-devices)
    - [1.1.5 Other Connected Devices](#115-other-connected-devices)
  - [1.2 Data Transmission](#12-data-transmission)
    - [1.2.1 Types of Personal Data](#121-types-of-personal-data)
    - [1.2.2 Bit](#122-bit)
    - [1.2.3 Metode Umum Transmisi Data](#123-metode-umum-transmisi-data)
  - [1.3 Bandwidth and Throughput](#13-bandwidth-and-throughput)
    - [1.3.1 Bandwidth](#131-bandwidth)
    - [1.3.2 Throughput](#132-throughput)
- [2. Network Components, Types, and Connections](#2-network-components-types-and-connections)
  - [2.1 Clients and Servers](#21-clients-and-servers)
    - [2.1.1 Video - Clients and Servers](#211-video---clients-and-servers)
    - [2.1.2 Peran Client dan Server](#212-peran-client-dan-server)
    - [2.1.3 Jaringan Peer-to-Peer (P2P)](#213-jaringan-peer-to-peer-p2p)
    - [2.1.4 Aplikasi Peer-to-Peer](#214-aplikasi-peer-to-peer)
    - [2.1.5 Multiple Roles in the Network](#215-multiple-roles-in-the-network)
  - [2.2 Network Components](#22-network-components)
    - [2.2.1 Video - Network Infrastructure](#221-video---network-infrastructure)
    - [2.2.2 Infrastruktur Jaringan](#222-infrastruktur-jaringan)
    - [2.2.3 Perangkat Akhir (End Devices)](#223-perangkat-akhir-end-devices)
  - [2.3 ISP Connectivity Options](#23-isp-connectivity-options)
    - [2.3.1 ISP Services](#231-isp-services)
    - [2.3.2 Koneksi ISP](#232-koneksi-isp)
    - [2.3.3 Koneksi Kabel dan DSL](#233-koneksi-kabel-dan-dsl)
    - [2.3.4 Pilihan Koneksi Internet Tambahan](#234-pilihan-koneksi-internet-tambahan)
- [3. Wireless and Mobile Networks](#3-wireless-and-mobile-networks)
  - [3.1 Wireless Networks](#31-wireless-networks)
    - [3.1.1 Types of Wireless Networks](#311-types-of-wireless-networks)
    - [3.1.2 Cell Phone Interactions with Different Networks](#312-cell-phone-interactions-with-different-networks)
    - [3.1.3 Jaringan Nirkabel Lainnya](#313-jaringan-nirkabel-lainnya)
  - [3.2 Mobile Device Connectivity](#32-mobile-device-connectivity)
    - [3.2.1 Perangkat Seluler dan Wi-Fi](#321-perangkat-seluler-dan-wi-fi)
    - [3.2.2 Wi-Fi Settings](#322-wi-fi-settings)
    - [3.2.3 Configure Mobile Wi-Fi Connectivity](#323-configure-mobile-wi-fi-connectivity)
    - [3.2.4 Mengatur Data Seluler](#324-mengatur-data-seluler)
    - [3.2.6 Simple Connectivity with Bluetooth](#326-simple-connectivity-with-bluetooth)
    - [3.2.7 Bluetooth Pairing](#327-bluetooth-pairing)
- [4. Membangun Jaringan Rumahan](#4-membangun-jaringan-rumahan)
  - [4.1 Home Network Basics](#41-home-network-basics)
    - [4.1.1 Typical Home Network Setup](#411-typical-home-network-setup)
    - [4.1.2 Components of a Home Network](#412-components-of-a-home-network)
    - [4.1.3 Port pada Router Jaringan Rumah](#413-port-pada-router-jaringan-rumah)
  - [4.2 Network Technologies in the Home](#42-network-technologies-in-the-home)
    - [4.2.1 Frekuensi Nirkabel LAN](#421-frekuensi-nirkabel-lan)
    - [4.2.2 Wired Network Technologies](#422-wired-network-technologies)
  - [4.3.2 Wireless Settings](#432-wireless-settings)
  - [4.4 Set Up a Home Router](#44-set-up-a-home-router)
    - [4.4.1 First Time Setup](#441-first-time-setup)
    - [4.4.2 Design Considerations](#442-design-considerations)
- [5. Prinsip-Prinsip Komunikasi](#5-prinsip-prinsip-komunikasi)
  - [5.1 Communication Protocols](#51-communication-protocols)
    - [5.1.1 Protokol Komunikasi](#511-protokol-komunikasi)
    - [5.1.2 Mengapa Protokol Penting?](#512-mengapa-protokol-penting)
  - [5.2 Communication Standards](#52-communication-standards)
    - [5.2.1 Devices in a Bubble](#521-devices-in-a-bubble)
    - [5.2.2 Internet dan Standar](#522-internet-dan-standar)
    - [5.2.3 Organisasi Standar Jaringan](#523-organisasi-standar-jaringan)
  - [5.3 Network Communication Models](#53-network-communication-models)
    - [5.3.1 Network Protocols](#531-network-protocols)
    - [5.3.2 The Protocol Stack](#532-the-protocol-stack)
    - [5.3.3 Model TCP/IP](#533-model-tcpip)
    - [5.3.4 Model Referensi OSI](#534-model-referensi-osi)
    - [5.3.5 Perbandingan Model OSI dan TCP/IP](#535-perbandingan-model-osi-dan-tcpip)
- [6. Network Media](#6-network-media)
  - [6.1.1 Network Media Types](#611-network-media-types)
  - [6.1.2 Three Media Types](#612-three-media-types)
  - [6.1.3 Common Network Cables](#613-common-network-cables)
- [7. The Access Layer](#7-the-access-layer)
  - [7.1 Encapsulation and the Ethernet Frame](#71-encapsulation-and-the-ethernet-frame)
    - [7.1.1 The Fields of the Ethernet Frame](#711-the-fields-of-the-ethernet-frame)
    - [7.1.2 Encapsulation](#712-encapsulation)
  - [7.2 The Access Layer](#72-the-access-layer)
    - [7.2.1 Ethernet Switches](#721-ethernet-switches)
    - [7.2.2 MAC Address Tables](#722-mac-address-tables)

---

## 1. Komunikasi di Dunia yang Terkoneksi

### 1.1 Network Type

#### 1.1.1 Siapa yang Mempunyai Internet

Internet bukan milik individu atau kelompok tertentu, melainkan jaringan global yang menghubungkan berbagai jaringan untuk bertukar informasi melalui standar yang sama, melalui kabel telepon, kabel serat optik, transmisi nirkabel, dan tautan satelit.

Semua layanan online, seperti media sosial, game online, email, dan kursus daring, terhubung ke jaringan lokal yang mengirim dan menerima data melalui internet. Banyak aktivitas sehari-hari membutuhkan koneksi internet untuk berkomunikasi dan mengakses informasi.

Internet adalah **a network of networks**. “A network of networks” artinya jaringan dari berbagai jaringan yang saling terhubung. Istilah ini sering dipakai untuk menjelaskan internet: banyak jaringan kecil dan besar yang terhubung sehingga perangkat di dalamnya dapat berkomunikasi.

#### 1.1.2 Jaringan Lokal

Jaringan lokal memiliki berbagai ukuran, mulai dari dua komputer hingga ratusan ribu perangkat. Jaringan rumah dan kantor kecil (SOHO) memungkinkan pengguna berbagi printer, dokumen, gambar, dan musik.

Dalam bisnis, jaringan yang besar digunakan untuk menjual produk, memesan barang, berkomunikasi dengan pelanggan, dan berbagi informasi. Komunikasi melalui jaringan lebih cepat dan murah dibandingkan surat atau telepon jarak jauh. Jaringan juga menyediakan akses ke data yang tersimpan di server dan koneksi internet bersama.

Jenis jaringan berdasarkan skala penggunaannya:

- **Jaringan rumah kecil:** Menghubungkan beberapa komputer satu sama lain dan ke internet.
- **Jaringan SOHO:** Menghubungkan komputer di rumah atau kantor jarak jauh ke jaringan perusahaan dan sumber daya bersama.
- **Jaringan menengah hingga besar:** Digunakan oleh perusahaan dan sekolah untuk menghubungkan banyak perangkat di
  berbagai lokasi.
- **Jaringan global:** Internet yang menghubungkan ratusan juta komputer di seluruh dunia melalui berbagai jaringan.

#### 1.1.3 Mobile Devices

Internet menghubungkan berbagai perangkat selain komputer desktop dan laptop, termasuk perangkat yang sering digunakan sehari-hari.

- **Smartphone:** Menggabungkan fungsi telepon, kamera, GPS, pemutar media, dan komputer layar sentuh. Perangkat ini bisa terhubung ke internet hampir dari mana saja.
- **Tablet:** Memiliki fungsi seperti smartphone dengan layar lebih besar. Cocok untuk menonton video, membaca buku, mengirim email, dan menjelajahi internet.
- **Smartwatch:** Terhubung ke smartphone untuk menampilkan pesan dan notifikasi. Beberapa fitur lainnya adalah mengukur detak jantung dan menghitung langkah.
- **Smart Glasses:** Kacamata pintar yang memiliki layar kecil untuk menampilkan informasi. Pengguna bisa mengakses menu melalui touchpad tanpa harus melepas kacamata.

#### 1.1.4 Connected Home Devices

Banyak perangkat di rumah yang bisa terhubung ke internet sehingga dapat dipantau dan dikendalikan dari jarak jauh.

- **Security System:** Sistem keamanan, lampu, dan pengatur suhu rumah bisa dipantau atau dikendalikan melalui smartphone.
- **Appliances:** Peralatan rumah tangga seperti kulkas, oven, dan mesin pencuci piring bisa dikendalikan melalui internet. Pengguna juga bisa memantau kondisinya dan menerima pemberitahuan jika terjadi masalah.
- **Smart TV:** Televisi pintar dapat mengakses internet untuk menonton konten, membuka situs web, mengirim email, serta menampilkan foto, video, dan audio dari komputer.
- **Gaming Console:** Konsol game dapat terhubung ke internet untuk mengunduh permainan dan bermain bersama teman secara online.

#### 1.1.5 Other Connected Devices

Ada berbagai perangkat di luar rumah yang terhubung ke internet untuk memberikan kemudahan dan informasi penting.

- **Smart Cars:** Mobil pintar dapat mengakses peta, musik, video, dan informasi tujuan. Mobil juga bisa mengirim pesan saat terjadi pencurian atau meminta bantuan ketika terjadi kecelakaan.
- **RFID Tags:** Tag RFID dipasang pada benda untuk melacak keberadaan atau memantau kondisinya menggunakan teknologi gelombang radio.
- **Sensors and Actuators:** Sensor mengumpulkan data seperti suhu, kelembapan, dan kondisi tanah. Data tersebut digunakan untuk mengaktifkan perangkat secara otomatis, misalnya menyalakan penyiram tanaman saat tanah mulai kering.
- **Medical Devices:** Perangkat medis seperti alat pacu jantung, pompa insulin, dan monitor rumah sakit dapat memantau kondisi tubuh serta memberikan peringatan jika tanda vital mencapai batas tertentu.

### 1.2 Data Transmission

#### 1.2.1 Types of Personal Data

Data adalah informasi mentah yang kita masukkan, kirim, atau simpan melalui jaringan. Setiap kali mengirim pesan, membagikan sesuatu, atau mengunggah file, kita sedang mengirim data ke internet.

Ada tiga jenis data yang dikumpulkan dari aktivitas pengguna:

1. **Volunteer Data:** Data yang sengaja diberikan oleh pengguna, misalnya informasi yang dibagikan atau disimpan secara online dengan persetujuan sendiri.
2. **Inferred Data:** Data yang dikumpulkan dari aktivitas pengguna tanpa harus diberikan secara langsung. Contohnya, riwayat transaksi kartu kredit dapat menunjukkan kebiasaan belanja, tempat yang sering dikunjungi, dan perkiraan lokasi seseorang.
3. **Observed Data:** Data yang dikumpulkan melalui pengamatan perangkat terhadap aktivitas pengguna. Contohnya, ponsel yang merekam lokasi melalui fitur layanan lokasi dan mengirimkannya ke operator seluler.

Data dari berbagai aktivitas tersebut dapat dikumpulkan dan disimpan dalam jumlah besar (big data) di cloud. Karena itu, kita perlu memperhatikan ke mana data dikirim setiap kali menggunakan fitur berbagi atau penyimpanan di perangkat.

#### 1.2.2 Bit

Komputer dan jaringan menggunakan sistem biner yang terdiri dari angka 0 dan 1 untuk menyimpan serta mengirim data. Setiap angka disebut bit (binary digit), yaitu satuan data terkecil. Manusia memahami kata dan gambar, sedangkan komputer memproses pola bit.

Bit disimpan dan dikirim melalui dua kondisi fisik yang berbeda, seperti tegangan listrik tinggi dan rendah atau cahaya terang dan redup. Contoh sederhananya adalah sakelar lampu: kondisi ON mewakili angka 1, sedangkan OFF mewakili angka 0.

Perangkat input seperti mouse, keyboard, dan mikrofon mengubah perintah manusia menjadi kode biner agar bisa diproses komputer. Sebaliknya, perangkat output seperti monitor, printer, dan speaker mengubah data biner menjadi bentuk yang bisa dipahami manusia.

Komputer juga menggunakan kode biner untuk mewakili huruf, angka, dan simbol. Salah satu standar yang digunakan adalah ASCII, yang mewakili setiap karakter dengan 8 bit.

Contohnya:

- **Huruf A:** `01000001`
- **Angka 9:** `00111001`
- **Simbol #:** `00100011`

Kumpulan 8 bit disebut byte. Kode biner dapat digunakan untuk mewakili berbagai jenis data, seperti teks, gambar, foto, suara, video, dan musik.

#### 1.2.3 Metode Umum Transmisi Data

Setelah data diubah menjadi kumpulan bit, data tersebut perlu diubah menjadi sinyal agar bisa dikirim melalui media jaringan ke tujuan. Media jaringan adalah jalur yang digunakan untuk membawa sinyal, seperti kabel tembaga, kabel serat optik, dan gelombang elektromagnetik di udara.

Sinyal membawa data dalam bentuk pulsa listrik, cahaya, atau gelombang radio. Selama perjalanan, sinyal bisa mengalami perubahan bentuk menyesuaikan media yang digunakan.

Ada tiga metode umum pengiriman sinyal dalam jaringan:

- **Sinyal Listrik:** Mengirimkan data melalui pulsa listrik pada kabel tembaga.
- **Sinyal Optik:** Mengubah sinyal listrik menjadi pulsa cahaya untuk dikirim melalui kabel serat optik.
- **Sinyal Nirkabel:** Mengirimkan data menggunakan gelombang inframerah, mikro, atau radio melalui udara.

Pada jaringan rumah dan kantor kecil, pengiriman data biasanya menggunakan kabel tembaga atau Wi-Fi. Sementara itu, jaringan berskala besar lebih banyak menggunakan kabel serat optik karena mampu mengirimkan sinyal dengan baik dalam jarak jauh.

### 1.3 Bandwidth and Throughput

#### 1.3.1 Bandwidth

Bandwidth adalah kapasitas suatu media jaringan dalam mengirimkan data dalam waktu tertentu. Semakin besar bandwidth, semakin banyak data yang bisa dikirim setiap detiknya. Hal ini dibutuhkan untuk aktivitas seperti streaming film dan bermain game online.

Bandwidth biasanya diukur dalam satuan bit per second (bps) yang dapat dikirim melalui media jaringan setiap detiknya. Beberapa satuan yang umum digunakan:

| Satuan | Singkatan | Nilai |
|---|---|---|
| **Bits per second** | bps | 1 bit/detik |
| **Kilobits per second** | Kbps | 1.000 bps |
| **Megabits per second** | Mbps | 1.000.000 bps |
| **Gigabits per second** | Gbps | 1.000.000.000 bps |
| **Terabits per second** | Tbps | 1.000.000.000.000 bps |

Kecepatan transfer data dipengaruhi oleh jenis media fisik, teknologi yang digunakan, dan batasan hukum fisika.

#### 1.3.2 Throughput

Throughput adalah jumlah data yang berhasil dikirim melalui jaringan dalam waktu tertentu. Berbeda dengan bandwidth, throughput biasanya lebih rendah karena dipengaruhi beberapa faktor, seperti:

- Jumlah data yang dikirim dan diterima.
- Jenis data yang ditransmisikan.
- Latency atau waktu tunda saat data berpindah dari satu titik ke titik lain.

Throughput menghitung seluruh data yang melewati jaringan, termasuk pesan pengaturan jaringan dan perbaikan kesalahan yang tidak langsung digunakan oleh aplikasi pengguna.

Pada jaringan yang memiliki beberapa jalur penghubung, throughput tidak bisa melebihi kapasitas jalur paling lambat. Jadi, meskipun sebagian besar jalur memiliki bandwidth tinggi, satu jalur yang lambat dapat menurunkan kecepatan keseluruhan jaringan.

Throughput koneksi internet dapat diketahui menggunakan layanan tes kecepatan internet. Throughput dapat diukur menggunakan situs seperti Speedtest.net untuk mengetahui jumlah data yang bisa dikirim dan diterima melalui koneksi internet dalam waktu tertentu.

Hasil pengukuran biasanya ditampilkan dalam satuan Mbps (megabit per second), yang terdiri dari:

- **Download Speed:** Kecepatan menerima data dari internet.
- **Upload Speed:** Kecepatan mengirim data ke internet.

Dalam contoh pengujian, kecepatan download mencapai 35,70 Mbps, sedangkan upload sebesar 35,04 Mbps. Kecepatan download sedikit lebih tinggi daripada upload.

Tes kecepatan internet dapat digunakan untuk mengetahui performa jaringan dan koneksi dari penyedia layanan internet (ISP).

[↑ Kembali ke Daftar Isi](#daftar-isi) · [Materi 2 →](#2-network-components-types-and-connections)

---

## 2. Network Components, Types, and Connections

### 2.1 Clients and Servers

#### 2.1.1 Video - Clients and Servers

Dalam jaringan modern, komputer dapat berperan sebagai client, server, atau keduanya, tergantung perangkat lunak yang digunakan.

- **Server:** Komputer yang menjalankan perangkat lunak untuk menyediakan layanan atau informasi bagi perangkat lain, seperti email dan halaman web. Setiap layanan membutuhkan perangkat lunak server tersendiri.

- **Client:** Komputer yang menjalankan perangkat lunak untuk meminta dan menampilkan informasi dari server. Contohnya, browser seperti Chrome, Edge, Safari, dan Firefox digunakan untuk meminta halaman web dari server.

- **Contoh komunikasi:** Browser meminta halaman web, lalu server mengirimkannya kembali. Pada layanan email, aplikasi seperti Microsoft Outlook digunakan untuk mengirim dan menerima pesan melalui server email.

#### 2.1.2 Peran Client dan Server

Komputer yang terhubung ke jaringan dan ikut berkomunikasi disebut host. Host dapat mengirim dan menerima pesan, serta berperan sebagai client, server, atau keduanya. Peran tersebut ditentukan oleh perangkat lunak yang digunakan.

- **Server:** Komputer yang menyediakan informasi atau layanan bagi perangkat lain, seperti email, halaman web, dan penyimpanan file. Setiap layanan membutuhkan perangkat lunak server yang sesuai.

- **Client:** Komputer yang meminta dan menampilkan informasi dari server. Contohnya, browser digunakan untuk mengakses halaman web, sedangkan aplikasi email digunakan untuk membuka dan mengirim pesan.

Contoh layanan client-server:

| Layanan | Peran Server | Peran Client |
|---|---|---|
| **Email** | Menyimpan dan mengelola email | Mengakses email melalui aplikasi seperti Microsoft Outlook |
| **Web** | Menyediakan halaman web | Membuka halaman web melalui browser |
| **File** | Menyimpan dan mengelola file di satu tempat | Mengakses file menggunakan aplikasi seperti Windows File Explorer |

#### 2.1.3 Jaringan Peer-to-Peer (P2P)

Jaringan Peer-to-Peer (P2P) memungkinkan setiap komputer berperan sebagai client sekaligus server. Komputer dapat saling meminta dan menyediakan data atau layanan tanpa bergantung pada server khusus. Jaringan ini banyak digunakan di rumah dan usaha kecil.

P2P paling sederhana terdiri dari dua komputer yang terhubung langsung melalui kabel atau koneksi nirkabel untuk bertukar data dan layanan. Jika jumlah komputer bertambah, perangkat jaringan seperti switch dapat digunakan untuk menghubungkannya.

Kelebihan P2P:

- Mudah dibuat dan digunakan.
- Biaya lebih murah karena tidak membutuhkan server khusus.
- Cocok untuk kebutuhan sederhana, seperti berbagi file dan printer.

Kekurangan P2P:

- Tidak memiliki pengelolaan jaringan terpusat.
- Keamanan lebih rendah.
- Sulit dikembangkan untuk jaringan yang lebih besar.
- Komputer yang menjalankan fungsi client dan server sekaligus dapat mengalami penurunan kinerja.

Pada jaringan perusahaan besar, server khusus biasanya diperlukan untuk menangani banyak permintaan layanan dan menjaga kinerja jaringan.

#### 2.1.4 Aplikasi Peer-to-Peer

Aplikasi Peer-to-Peer (P2P) memungkinkan setiap perangkat bertindak sebagai client sekaligus server dalam komunikasi yang sama. Setiap perangkat dapat meminta maupun menyediakan data atau layanan. Untuk menjalankannya, perangkat membutuhkan antarmuka pengguna dan layanan yang berjalan di latar belakang.

Beberapa aplikasi P2P menggunakan sistem gabungan atau hybrid. Pertukaran sumber daya tetap dilakukan secara langsung antarperangkat, tetapi informasi lokasi sumber daya disimpan dalam direktori terpusat. Perangkat akan mengakses server indeks untuk menemukan lokasi data yang tersedia di perangkat lain.

#### 2.1.5 Multiple Roles in the Network

Satu komputer yang menjalankan perangkat lunak server dapat melayani satu atau banyak client secara bersamaan. Komputer tersebut juga bisa menjalankan beberapa jenis server sekaligus, misalnya file server, web server, dan email server, terutama pada jaringan rumah atau usaha kecil.

Selain itu, komputer dapat menggunakan beberapa aplikasi client untuk mengakses berbagai layanan dan server secara bersamaan. Contohnya, pengguna bisa membuka email, menjelajahi web, melakukan chat, dan mendengarkan radio internet dalam waktu yang sama.

### 2.2 Network Components

#### 2.2.1 Video - Network Infrastructure

1. Perangkat perantara (intermediate devices) berfungsi menghubungkan perangkat dalam jaringan, contohnya:
   - Router
   - Wireless router
   - Switch
   - Wireless access point

2. Perangkat akhir (end devices) merupakan perangkat yang digunakan untuk mengirim atau menerima data, seperti:
   - Laptop
   - Printer
   - Smartphone
   - IP phone
   - Server

3. Media jaringan (network media) menggambarkan jalur yang digunakan untuk menghubungkan perangkat, meliputi:
   - **LAN:** Jaringan lokal yang umumnya menggunakan Ethernet.
   - **WAN:** Jaringan area luas yang sering digunakan untuk komunikasi melalui penyedia layanan internet (ISP).
   - **Wireless:** Media komunikasi tanpa kabel.
   - **Cloud:** Simbol yang mewakili jaringan lain atau internet.

Simbol-simbol tersebut digunakan dalam diagram untuk mempermudah pembacaan dan pemahaman struktur jaringan.

#### 2.2.2 Infrastruktur Jaringan

Infrastruktur jaringan merupakan sistem yang menjadi dasar berlangsungnya komunikasi antarperangkat. Jalur pengiriman pesan bisa sesederhana satu kabel yang menghubungkan dua komputer atau berupa jaringan kompleks yang mencakup seluruh dunia.

Infrastruktur ini menyediakan jalur komunikasi yang stabil dan andal. Di dalamnya terdapat tiga kategori perangkat keras:

- **End devices:** Perangkat akhir yang mengirim atau menerima data.
- **Intermediate devices:** Perangkat perantara yang menghubungkan dan mengatur komunikasi antarperangkat.
- **Network media:** Media atau jalur yang digunakan untuk mengirimkan data, seperti kabel dan koneksi nirkabel.

<p align="center">
  <img src="image/2.2.2%20network-components.svg" alt="Komponen Jaringan" width="720">
</p>

Perangkat dan media jaringan merupakan bagian fisik atau hardware yang membentuk infrastruktur jaringan. Contohnya adalah laptop, PC, switch, router, wireless access point, serta kabel yang menghubungkan perangkat.

Tidak semua komponen jaringan dapat dilihat secara langsung. Pada jaringan nirkabel, data dikirim melalui udara menggunakan gelombang radio atau inframerah.

Contoh komponen infrastruktur jaringan di rumah:

- Router atau modem.
- Laptop dan PC.
- Smartphone.
- Kabel Ethernet (jika digunakan).
- Wireless access point atau Wi-Fi.

#### 2.2.3 Perangkat Akhir (End Devices)

End devices atau host adalah perangkat yang menjadi penghubung antara pengguna dan jaringan komunikasi. Perangkat ini berfungsi sebagai sumber maupun tujuan pesan yang dikirim melalui jaringan.

Contoh end devices meliputi:

- **Komputer:** PC, laptop, workstation, file server, dan web server.
- Printer jaringan.
- **Perangkat komunikasi:** Telepon dan alat konferensi video.
- Kamera keamanan.
- **Perangkat mobile:** Smartphone, tablet, PDA, alat pembaca kartu debit/kredit nirkabel, dan pemindai barcode.

Setiap host memiliki alamat unik untuk membedakannya dari perangkat lain. Ketika mengirim pesan, host menggunakan alamat perangkat tujuan agar data dapat dikirim ke lokasi yang tepat.

<p align="center">
  <img src="gif/2.2.3%20network-routes.gif" alt="Rute Pengiriman Pesan">
</p>

### 2.3 ISP Connectivity Options

#### 2.3.1 ISP Services

Internet Service Provider (ISP) adalah penyedia layanan yang menghubungkan jaringan rumah atau perangkat pengguna ke internet. ISP dapat berasal dari penyedia TV kabel, telepon rumah, jaringan seluler, atau perusahaan yang menyewa infrastruktur jaringan milik perusahaan lain.

Selain menyediakan akses internet, beberapa ISP juga menawarkan layanan tambahan, seperti:

- Akun email.
- Penyimpanan data di jaringan.
- Hosting website.
- Pencadangan data otomatis dan layanan keamanan.

ISP berperan penting dalam menghubungkan pengguna di seluruh dunia. Setiap ISP terhubung dengan ISP lainnya sehingga membentuk jaringan global. Hubungan tersebut tersusun secara bertingkat agar lalu lintas data dapat melewati jalur yang efisien dari sumber menuju tujuan.

Jaringan utama yang menghubungkan berbagai ISP disebut internet backbone. Jaringan ini menyediakan jalur data berkecepatan tinggi antarwilayah dan kota besar di berbagai negara. Media utama yang digunakan adalah kabel serat optik (fiber-optic cable), yang dipasang di bawah tanah maupun di dasar laut untuk menghubungkan kota, negara, dan benua.

<p align="center">
  <img src="image/2.3.1%20isp-services.svg" alt="Layanan ISP" width="720">
</p>

#### 2.3.2 Koneksi ISP

Jaringan antar-ISP yang membentuk tulang punggung internet terdiri dari kabel serat optik, switch, dan router berkapasitas tinggi. Perangkat tersebut mengatur aliran informasi dari sumber menuju tujuan. Namun, pengguna rumahan biasanya tidak perlu memahami infrastruktur yang lebih luas karena proses menghubungkan jaringan rumah ke ISP cukup sederhana.

Ada dua pilihan koneksi:

1. **Menggunakan modem secara langsung:** Komputer dihubungkan langsung ke ISP melalui modem. Cara ini tidak disarankan karena komputer tidak mendapatkan perlindungan jaringan yang memadai saat terhubung ke internet.

2. **Menggunakan router:** Komputer dihubungkan ke ISP melalui router. Ini merupakan cara yang paling umum dan lebih aman. Router nirkabel terpadu biasanya memiliki:

    - Switch untuk menghubungkan perangkat menggunakan kabel.
    - Wireless Access Point (AP) untuk menghubungkan perangkat tanpa kabel.
    - Layanan IP addressing untuk memberikan alamat IP kepada perangkat.
    - Fitur keamanan untuk melindungi perangkat di dalam jaringan.

<p align="center">
  <img src="image/2.3.2%20isp-connection.svg" alt="Koneksi ke ISP" width="720">
</p>

#### 2.3.3 Koneksi Kabel dan DSL

Sebagian besar pengguna rumahan tidak menggunakan kabel serat optik untuk terhubung ke internet. Dua jenis koneksi yang umum digunakan adalah Cable dan DSL.

- **Cable:** Menggunakan kabel koaksial yang sama dengan layanan televisi kabel untuk mengirimkan data internet. Koneksi ini memiliki bandwidth tinggi dan selalu aktif (always-on). Modem khusus memisahkan sinyal internet dari sinyal lainnya, kemudian menyediakan koneksi Ethernet ke komputer atau jaringan lokal.

- **DSL (Digital Subscriber Line):** Menggunakan saluran telepon untuk menyediakan koneksi internet berkecepatan tinggi yang selalu aktif. Modem DSL memisahkan sinyal internet dari sinyal telepon dan menyediakan koneksi Ethernet. Saluran DSL dibagi menjadi tiga kanal:

   1. Kanal suara untuk melakukan panggilan telepon tanpa memutus koneksi internet.
   2. Kanal download untuk menerima data dari internet.
   3. Kanal upload untuk mengirim data ke internet, yang biasanya sedikit lebih lambat daripada download.

Kecepatan DSL dipengaruhi oleh kualitas kabel telepon dan jarak pengguna dari pusat jaringan telepon. Semakin jauh jaraknya, biasanya semakin lambat koneksi internet yang diperoleh.

<p align="center">
  <img src="image/2.3.3%20internet-access.svg" alt="Pilihan Akses Internet" width="720">
</p>

#### 2.3.4 Pilihan Koneksi Internet Tambahan

Selain kabel dan DSL, pengguna rumahan memiliki beberapa pilihan koneksi internet lain, tergantung lokasi dan ketersediaan layanan.

- **Cellular:** Menggunakan jaringan seluler untuk mengakses internet. Koneksi ini cocok bagi pengguna yang sering berpindah tempat atau tinggal di wilayah yang belum memiliki jaringan internet kabel. Kecepatannya bergantung pada kemampuan perangkat dan menara seluler. Kekurangannya, penggunaan data biasanya dibatasi oleh paket operator dan dapat dikenakan biaya tambahan jika melebihi kuota.

- **Satellite:** Menggunakan antena parabola untuk terhubung ke satelit. Pilihan ini cocok untuk rumah atau kantor yang tidak terjangkau kabel dan DSL. Antena membutuhkan jalur pandang yang jelas ke satelit sehingga dapat terganggu oleh pepohonan atau penghalang lainnya. Biaya perangkat dan pemasangannya bisa cukup tinggi.

<p align="center">
  <img src="image/2.3.4%20satellite-connection.svg" alt="Koneksi Satelit" width="720">
</p>

- **Dial-up Telephone:** Menggunakan saluran telepon dan modem untuk menghubungkan pengguna ke ISP melalui nomor telepon akses. Biayanya relatif murah, tetapi kecepatan dan bandwidth-nya rendah sehingga kurang cocok untuk transfer data berukuran besar. Koneksi ini sebaiknya digunakan jika pilihan yang lebih cepat tidak tersedia.

- **Fiber-optic:** Di wilayah perkotaan, beberapa apartemen dan kantor kecil sudah terhubung langsung menggunakan kabel serat optik. Teknologi ini menawarkan bandwidth lebih tinggi dan dapat mendukung berbagai layanan, seperti internet, telepon, dan televisi.

Pemilihan jenis koneksi bergantung pada kondisi geografis serta layanan yang tersedia dari penyedia internet di setiap wilayah.

[← Materi 1](#1-komunikasi-di-dunia-yang-terkoneksi) · [↑ Kembali ke Daftar Isi](#daftar-isi) · [Materi 3 →](#3-wireless-and-mobile-networks)

---

## 3. Wireless and Mobile Networks

### 3.1 Wireless Networks

#### 3.1.1 Types of Wireless Networks

**Jenis Komunikasi pada Smartphone**

Smartphone dapat menggunakan beberapa jenis jaringan komunikasi sekaligus. Setiap jaringan memiliki fungsi, jangkauan, dan protokol yang berbeda.

- **Jaringan Seluler:** Digunakan untuk komunikasi suara dan menghubungkan pengguna melalui jaringan operator seluler.
- **Bluetooth:** Menghubungkan perangkat dalam jarak dekat, seperti speaker, headset, dan smartwatch.
- **Wi-Fi:** Menghubungkan smartphone ke jaringan lokal yang biasanya digunakan untuk mengakses internet.
- **NFC (Near Field Communication):** Memungkinkan pertukaran informasi dalam jarak sangat dekat, misalnya untuk pembayaran menggunakan smartphone di toko atau restoran.
- **GPS (Global Positioning System):** Menerima sinyal dari satelit untuk menentukan lokasi perangkat, biasanya dengan ketelitian hingga beberapa meter.

Semua teknologi tersebut dapat tersedia dalam satu smartphone dan bekerja secara bersamaan sesuai kebutuhan pengguna.

#### 3.1.2 Cell Phone Interactions with Different Networks

**Aktivitas dan Layanan pada Smartphone**

Smartphone digunakan untuk berbagai aktivitas yang memanfaatkan beberapa jenis jaringan komunikasi.

- **Komunikasi suara:** Melakukan panggilan ke telepon rumah, pengguna ponsel lain, maupun perusahaan melalui jaringan seluler.
- **Penggunaan data:** Mengakses internet menggunakan paket data seluler ketika tidak terhubung ke Wi-Fi (kuota).
- **Wi-Fi:** Mengakses internet melalui hotspot atau jaringan nirkabel di rumah.
- **Layanan lokasi:** Menggunakan GPS dan aplikasi peta untuk mengetahui posisi, mencari arah, serta menemukan tempat di sekitar.
- **Pembayaran digital:** Melakukan pembayaran dengan mendekatkan smartphone ke mesin pembayaran sehingga informasi transaksi dapat dikirim secara otomatis.

Setiap aktivitas tersebut menggunakan teknologi dan jaringan yang berbeda. Selanjutnya, materi membahas jenis jaringan yang mendukung berbagai layanan pada smartphone.

#### 3.1.3 Jaringan Nirkabel Lainnya

Selain jaringan seluler GSM dan 4G/5G, smartphone juga menggunakan teknologi nirkabel lain untuk berbagai kebutuhan.

- **GPS (Global Positioning System):** Menggunakan sinyal dari satelit yang mencakup seluruh dunia. Smartphone menerima sinyal tersebut untuk menentukan lokasi perangkat dengan ketelitian sekitar 10 meter.

- **Wi-Fi:** Memungkinkan smartphone terhubung ke jaringan lokal dan internet melalui pemancar serta penerima Wi-Fi. Perangkat harus berada dalam jangkauan sinyal wireless access point agar dapat mengirim dan menerima data. Jaringan Wi-Fi biasanya dimiliki secara pribadi, tetapi beberapa menyediakan akses publik melalui hotspot.

- **NFC (Near Field Communication):** Teknologi komunikasi nirkabel yang memungkinkan pertukaran data antara dua perangkat dalam jarak sangat dekat, biasanya kurang dari beberapa sentimeter. NFC menggunakan medan elektromagnetik dan sering digunakan untuk menghubungkan smartphone dengan sistem pembayaran digital.

### 3.2 Mobile Device Connectivity

#### 3.2.1 Perangkat Seluler dan Wi-Fi

Perangkat seluler memungkinkan pengguna bekerja, belajar, bermain, dan berkomunikasi tanpa harus berada di satu tempat. Pengguna dapat mengirim dan menerima suara, video, serta data melalui jaringan nirkabel. Fasilitas seperti kafe internet dan Wi-Fi kampus juga membantu pengguna mengakses jaringan di tempat yang tidak menyediakan koneksi kabel. Dengan kemampuan perangkat seluler yang semakin berkembang, berbagai pekerjaan yang sebelumnya membutuhkan komputer besar kini dapat dilakukan melalui perangkat seluler.

Hampir semua perangkat seluler dapat terhubung ke jaringan Wi-Fi. Menggunakan Wi-Fi saat tersedia dapat menghemat kuota seluler dan daya baterai, karena Wi-Fi tidak mengurangi kuota paket data dan membutuhkan daya lebih rendah dibandingkan jaringan seluler.

> Namun, koneksi Wi-Fi tetap perlu diamankan, terutama saat mengirim data penting. Beberapa langkah perlindungan yang disarankan:

- Jangan mengirim informasi login atau kata sandi dalam bentuk teks tanpa enkripsi.
- Gunakan VPN saat mengirim data sensitif jika memungkinkan.
- Aktifkan keamanan pada jaringan Wi-Fi rumah.
- Gunakan enkripsi WPA2 atau versi yang lebih tinggi.

#### 3.2.2 Wi-Fi Settings

Android dan Apple iOS merupakan dua sistem operasi yang banyak digunakan pada perangkat seluler. Keduanya menyediakan pengaturan untuk mengaktifkan Wi-Fi dan menghubungkan perangkat ke jaringan nirkabel.

Saat Wi-Fi diaktifkan, perangkat akan mencari jaringan yang tersedia dan menampilkan daftarnya. Pengguna cukup memilih jaringan yang diinginkan dan memasukkan kata sandi jika diperlukan.

Ketika perangkat berada di luar jangkauan Wi-Fi, perangkat akan mencoba mencari jaringan Wi-Fi lain. Jika tidak ada jaringan yang tersedia, perangkat akan beralih menggunakan jaringan data seluler.

Perangkat juga dapat terhubung secara otomatis ke jaringan Wi-Fi yang pernah digunakan sebelumnya. Jika menemukan jaringan baru, perangkat akan menampilkan pilihan jaringan atau meminta konfirmasi sebelum menghubungkannya.

#### 3.2.3 Configure Mobile Wi-Fi Connectivity

Jika perangkat tidak menampilkan jaringan Wi-Fi yang tersedia, kemungkinan SSID tidak disiarkan oleh router atau perangkat tidak diatur untuk terhubung secara otomatis. Pengguna dapat mengatur koneksi Wi-Fi secara manual dengan memasukkan informasi jaringan.

- **SSID:** Nama yang digunakan untuk mengenali jaringan Wi-Fi.
- **Passphrase:** Kata sandi untuk mengakses jaringan Wi-Fi.

SSID dan kata sandi harus dimasukkan dengan tepat sesuai pengaturan router. Jika salah, perangkat tidak dapat terhubung ke jaringan.

Langkah menghubungkan Wi-Fi secara manual:

**Android**

1. Buka Settings dan pilih Add network.
2. Masukkan SSID jaringan.
3. Pilih jenis keamanan melalui menu Security.
4. Masukkan kata sandi pada bagian Password.
5. Tekan Save.

**iOS**

1. Buka `Settings > Wi-Fi > Other`.
2. Masukkan SSID jaringan.
3. Pilih jenis keamanan melalui menu Security.
4. Pilih Other Network.
5. Masukkan kata sandi.
6. Tekan Join.

> Nama menu dan langkah pengaturan dapat berbeda tergantung versi sistem operasi atau penyesuaian dari produsen perangkat. Jika mengalami kesulitan, pengguna dapat melihat panduan resmi dari produsen perangkat.

<p align="center">
  <img src="image/3.2.3%20wifi-wrong-key.svg" alt="Kunci Wi-Fi Salah" width="720">
</p>

#### 3.2.4 Mengatur Data Seluler

Paket data seluler disediakan oleh sebagian besar operator telepon, tetapi batas bandwidth dan biaya pemakaian berbeda-beda tergantung operator serta jenis paketnya. Karena itu, banyak pengguna memilih memakai data seluler hanya ketika Wi-Fi tidak tersedia.

Perangkat seluler biasanya akan menggunakan Wi-Fi untuk mengakses internet jika Wi-Fi tersedia, perangkat dapat terhubung ke access point, dan berhasil memperoleh alamat IP. Jika Wi-Fi tidak tersedia, perangkat akan menggunakan data seluler selama fitur tersebut aktif dan telah dikonfigurasi.

Peralihan jaringan biasanya berlangsung otomatis tanpa disadari pengguna. Misalnya, ketika perangkat berpindah dari area dengan sinyal 4G ke area 3G, perangkat akan mengganti koneksi jaringan dari 4G ke 3G tanpa memutus komunikasi yang sedang berlangsung.

#### 3.2.6 Simple Connectivity with Bluetooth

Bluetooth merupakan teknologi nirkabel yang memudahkan perangkat seluler terhubung dengan perangkat lain atau aksesori tanpa menggunakan kabel. Teknologi ini bekerja secara otomatis, membutuhkan daya yang relatif rendah, dan membantu menghemat baterai. Dalam satu waktu, hingga delapan perangkat Bluetooth dapat saling terhubung.

Contoh penggunaan Bluetooth:

- **Headset hands-free:** Digunakan untuk menerima dan melakukan panggilan melalui earphone kecil yang dilengkapi mikrofon.
- **Keyboard atau mouse:** Memudahkan pengguna memasukkan teks dan mengendalikan perangkat seluler.
- **Stereo control:** Menghubungkan perangkat seluler ke sistem audio rumah atau mobil untuk memutar musik.
- **Car speakerphone:** Memungkinkan pengguna melakukan dan menerima panggilan melalui speaker dan mikrofon mobil.
- **Tethering:** Membagikan koneksi jaringan dari perangkat seluler ke komputer atau perangkat lain. Fitur ini juga dapat menggunakan Wi-Fi atau kabel USB.
- **Speaker portabel:** Menghubungkan perangkat seluler ke speaker nirkabel untuk menghasilkan suara tanpa perlu sistem audio tambahan.

#### 3.2.7 Bluetooth Pairing

Bluetooth pairing adalah proses menghubungkan dua perangkat Bluetooth agar dapat saling berkomunikasi dan berbagi sumber daya.

Untuk melakukan pairing, Bluetooth pada kedua perangkat harus aktif. Salah satu perangkat kemudian mencari perangkat lain yang berada dalam mode discoverable atau terlihat agar dapat ditemukan.

Saat terdeteksi, perangkat dapat memberikan informasi seperti:

- Nama perangkat.
- Kelas atau jenis perangkat Bluetooth.
- Layanan yang didukung.
- Informasi teknis, seperti fitur dan versi spesifikasi Bluetooth.

Selama proses pairing, perangkat mungkin meminta PIN untuk memastikan bahwa koneksi dilakukan dengan benar. PIN ini biasanya berupa angka atau kode tertentu. Setelah berhasil dipasangkan, PIN akan tersimpan sehingga tidak perlu dimasukkan kembali saat perangkat terhubung di kemudian hari.

**Langkah pairing pada Android:**

1. Atur perangkat Bluetooth agar berada dalam mode discoverable.
2. Periksa petunjuk perangkat untuk mengetahui PIN jika diperlukan.
3. Buka `Settings > Wireless and networks`.
4. Aktifkan Bluetooth.
5. Buka tab Bluetooth, lalu pilih Scan for devices.
6. Pilih perangkat yang ditemukan.
7. Masukkan PIN jika diminta.
8. Pilih kembali nama perangkat untuk menghubungkannya.

**Langkah pairing pada iOS:**

1. Atur perangkat Bluetooth ke mode discoverable.
2. Periksa petunjuk perangkat untuk mengetahui PIN jika diperlukan.
3. Buka `Settings > Bluetooth`.
4. Aktifkan Bluetooth.
5. Pilih perangkat yang ditemukan.
6. Masukkan PIN jika diminta.

> Nama menu dan langkah pengaturan dapat berbeda sesuai versi sistem operasi dan model perangkat. Untuk petunjuk yang sesuai, gunakan dokumentasi resmi dari produsen perangkat.

[← Materi 2](#2-network-components-types-and-connections) · [↑ Kembali ke Daftar Isi](#daftar-isi) · [Materi 4 →](#4-membangun-jaringan-rumahan)

---

## 4. Membangun Jaringan Rumahan

### 4.1 Home Network Basics

#### 4.1.1 Typical Home Network Setup

**Perangkat yang Digunakan dalam Jaringan Rumah**

Jaringan rumah umumnya terdiri dari dua jaringan utama, yaitu jaringan publik dari penyedia layanan internet (ISP) dan jaringan lokal yang digunakan oleh perangkat di rumah.

**1. Modem**

Modem berfungsi mengubah sinyal dari penyedia layanan internet agar dapat digunakan oleh jaringan rumah. Contohnya, modem kabel menerima sinyal melalui kabel koaksial, kemudian meneruskannya ke jaringan lokal.

Beberapa perangkat jaringan rumah sudah memiliki modem bawaan sehingga tidak membutuhkan modem terpisah.

**2. Wireless Router**

Wireless router menghubungkan jaringan dari penyedia internet dengan jaringan lokal di rumah. Perangkat ini umumnya memiliki:

- **Port Internet (WAN):** Menghubungkan router ke modem atau sumber internet.
- **Port LAN:** Menghubungkan perangkat melalui kabel Ethernet.
- **Wireless Access Point:** Memungkinkan perangkat terhubung tanpa kabel melalui Wi-Fi.

**3. Jaringan Lokal (LAN)**

Perangkat yang terhubung melalui kabel Ethernet maupun Wi-Fi biasanya berada dalam jaringan lokal yang sama. Karena itu, perangkat berkabel dan nirkabel umumnya mendapatkan alamat IP dari jaringan yang sama dan dapat saling berkomunikasi.

#### 4.1.2 Components of a Home Network

Selain router terpadu, jaringan rumah dapat menghubungkan berbagai perangkat, seperti:

- Komputer desktop.
- Konsol game.
- Smart TV.
- Printer dan scanner.
- Kamera keamanan.
- Telepon.
- Perangkat pengatur suhu ruangan.

Seiring berkembangnya teknologi, semakin banyak peralatan rumah tangga yang menggunakan jaringan untuk mengakses internet, bertukar data, dan dikendalikan dari jarak jauh.

Home Wireless Local Area Network (WLAN) adalah jaringan lokal rumah yang menghubungkan perangkat secara nirkabel melalui Wi-Fi.

<p align="center">
  <img src="image/4.1.2%20%20home-wlan-3d.svg" alt="WLAN Rumah 3D" width="720">
</p>

#### 4.1.3 Port pada Router Jaringan Rumah

Router yang digunakan di rumah maupun usaha kecil umumnya memiliki dua jenis port utama:

- **Ethernet Port (LAN):** Digunakan untuk menghubungkan perangkat melalui kabel Ethernet. Semua perangkat yang terhubung ke port LAN berada dalam jaringan lokal yang sama.

- **Internet Port (WAN):** Digunakan untuk menghubungkan router ke jaringan lain, biasanya melalui modem kabel atau DSL agar perangkat dapat mengakses internet.

Selain port kabel, sebagian besar router rumah juga dilengkapi antena dan wireless access point untuk menyediakan koneksi Wi-Fi.

Secara bawaan, perangkat yang terhubung melalui Wi-Fi berada dalam jaringan lokal yang sama dengan perangkat yang menggunakan kabel LAN. Sementara itu, port Internet (WAN) terhubung ke jaringan yang berbeda.

<p align="center">
  <img src="image/4.1.3%20router-ports.svg" alt="Port pada Router" width="720">
</p>

### 4.2 Network Technologies in the Home

#### 4.2.1 Frekuensi Nirkabel LAN

Jaringan rumah umumnya menggunakan frekuensi nirkabel 2,4 GHz dan 5 GHz. Kedua rentang frekuensi tersebut termasuk spektrum yang dapat digunakan tanpa izin khusus.

Ada dua teknologi nirkabel yang umum digunakan:

- **Bluetooth (2,4 GHz):** Digunakan untuk komunikasi jarak dekat dengan kecepatan relatif rendah. Tetapi, kelebihan Bluetooth adalah dapat menghubungkan beberapa perangkat sekaligus, sehingga cocok untuk aksesori seperti mouse, keyboard, printer nirkabel, headset, dan speaker.

- **Wi-Fi (IEEE 802.11):** Menggunakan frekuensi 2,4 GHz dan 5 GHz. Dibandingkan Bluetooth, Wi-Fi memancarkan sinyal dengan daya lebih tinggi sehingga memiliki jangkauan lebih luas dan kemampuan transfer data lebih cepat.

Keduanya menggunakan frekuensi radio, tetapi memiliki fungsi dan kemampuan yang berbeda.

<p align="center">
  <img src="image/4.2.1%20wireless-spectrum.svg" alt="Spektrum Elektromagnetik Teknologi Nirkabel" width="720">
</p>

#### 4.2.2 Wired Network Technologies

Meskipun banyak perangkat jaringan rumah menggunakan koneksi nirkabel, beberapa perangkat tetap lebih cocok menggunakan kabel Ethernet. Koneksi kabel melalui switch dapat memberikan jalur komunikasi yang tidak digunakan bersama oleh pengguna nirkabel lainnya.

Ethernet merupakan teknologi kabel yang paling umum digunakan pada jaringan LAN. Perangkat dapat dihubungkan menggunakan kabel Ethernet patch, biasanya berupa kabel UTP dengan konektor RJ-45. Kabel ini tersedia dalam berbagai ukuran. Rumah yang lebih baru biasanya sudah memiliki soket Ethernet di dinding. Jika belum tersedia, teknologi seperti powerline dapat digunakan untuk menyalurkan koneksi jaringan melalui instalasi listrik rumah.

Beberapa jenis kabel yang digunakan dalam jaringan antara lain:

- **Cat 5e:** Jenis kabel yang paling umum digunakan pada LAN. Terdiri dari empat pasang kabel yang dipilin untuk mengurangi gangguan listrik.

- **Kabel Koaksial:** Memiliki kawat inti di bagian tengah, lapisan isolator, pelindung konduktif, dan lapisan pelindung luar.

- **Fiber Optik:** Terbuat dari kaca atau plastik dengan ukuran sangat kecil, hampir seperti rambut manusia. Kabel ini mampu mengirimkan data digital dengan kecepatan tinggi dalam jarak jauh dan memiliki kapasitas bandwidth yang besar.

<p align="center">
  <img src="image/4.2.2%20network-cables-detail.svg" alt="Struktur Detail Kabel Jaringan" width="720">
</p>

### 4.3.2 Wireless Settings

Router nirkabel dengan standar 802.11 memiliki beberapa pengaturan yang perlu dikonfigurasi agar perangkat dapat terhubung ke jaringan Wi-Fi. Pengaturan utamanya meliputi:

- **Network Mode:** Menentukan standar Wi-Fi yang didukung, seperti 802.11b, 802.11g, 802.11n, atau Mixed Mode.
- **Network Name (SSID):** Nama yang digunakan untuk mengenali jaringan Wi-Fi. Perangkat yang ingin terhubung harus menggunakan SSID yang sama.
- **Standard Channel:** Menentukan saluran frekuensi untuk komunikasi. Pengaturan bawaan biasanya Auto, sehingga access point dapat memilih saluran yang dianggap paling sesuai.
- **SSID Broadcast:** Mengatur apakah nama jaringan Wi-Fi ditampilkan kepada perangkat di sekitarnya. Secara default, fitur ini biasanya aktif (Enabled).

**Network Mode dan SSID**

Jika semua perangkat menggunakan standar 802.11 yang sama, jaringan dapat bekerja dengan kecepatan maksimal sesuai standar tersebut. Namun, jika router hanya menerima satu standar tertentu, perangkat yang menggunakan standar berbeda tidak dapat terhubung.

Pengaturan Mixed Mode memungkinkan perangkat dengan berbagai standar Wi-Fi terhubung ke jaringan yang sama, termasuk perangkat lama yang belum mendukung standar terbaru.

SSID (Service Set Identifier) merupakan nama jaringan Wi-Fi yang terdiri dari huruf dan angka, dengan panjang maksimal 32 karakter. SSID membedakan satu jaringan dengan jaringan lainnya sehingga perangkat dapat mengenali jaringan yang ingin digunakan.

Secara default, router biasanya menyiarkan SSID agar perangkat di sekitarnya dapat menemukan jaringan secara otomatis. Jika fitur SSID Broadcast dinonaktifkan, pengguna harus memasukkan nama jaringan secara manual.

> Menonaktifkan siaran SSID memang membuat jaringan lebih sulit ditemukan, tetapi tidak cukup untuk mencegah akses tanpa izin. Jaringan Wi-Fi tetap perlu menggunakan enkripsi terkuat yang tersedia untuk melindungi koneksi dari pihak yang tidak berwenang.

### 4.4 Set Up a Home Router

#### 4.4.1 First Time Setup

Sebagian besar router nirkabel untuk rumah memiliki fitur pengaturan otomatis yang memudahkan konfigurasi dasar. Biasanya, proses ini membutuhkan komputer atau laptop yang terhubung ke router menggunakan kabel. Jika tidak tersedia perangkat dengan koneksi kabel, pengaturan Wi-Fi pada laptop atau tablet mungkin perlu dilakukan terlebih dahulu.

Untuk menghubungkan komputer ke router menggunakan kabel:

1. Sambungkan kabel Ethernet ke port jaringan pada komputer.
2. Hubungkan ujung kabel lainnya ke salah satu port LAN pada router.
3. Jangan memasang kabel ke port Internet, karena port tersebut digunakan untuk menghubungkan router ke modem DSL atau kabel.

Jika router memiliki modem bawaan, pastikan jenis koneksinya sesuai dengan layanan internet yang digunakan:

- **Modem kabel:** Menggunakan konektor koaksial.
- **Modem DSL:** Menggunakan kabel telepon, biasanya dengan konektor RJ-11.

Setelah komputer terhubung dan lampu indikator pada kartu jaringan (NIC) menunjukkan koneksi aktif, komputer perlu mendapatkan alamat IP. Umumnya, router menyediakan layanan DHCP yang secara otomatis memberikan alamat IP kepada perangkat.

Jika alamat IP tidak diperoleh secara otomatis, periksa dokumentasi router dan lakukan pengaturan manual. Informasi yang diperlukan meliputi alamat IP unik, subnet mask, default gateway, dan DNS.

#### 4.4.2 Design Considerations

**Praktikum Konfigurasi Jaringan Rumah di Packet Tracer**

Praktikum ini bertujuan menghubungkan jaringan rumah ke ISP menggunakan layanan internet kabel, mengatur router nirkabel, mengonfigurasi alamat IP, dan menguji konektivitas antarperangkat.

**1. Menghubungkan Perangkat**

Perangkat dihubungkan menggunakan kabel koaksial dan kabel Ethernet straight-through.

- Hubungkan cable splitter ke TV dan cable modem menggunakan kabel koaksial.
- Hubungkan cable modem ke port Internet pada wireless router.
- Hubungkan PC kantor dan PC kamar tidur ke port LAN router menggunakan kabel Ethernet.
- Pastikan koneksi perangkat aktif sebelum melanjutkan konfigurasi.

**2. Mengatur Alamat IP PC**

PC kantor perlu memperoleh alamat IP agar dapat mengakses router.

- Buka PC, pilih tab Desktop, lalu IP Configuration.
- Ubah pengaturan dari Static menjadi DHCP agar alamat IP diperoleh secara otomatis.
- Catat alamat default gateway, yaitu `192.168.0.1`, yang merupakan alamat IP router.
- Buka browser dan masukkan alamat tersebut untuk mengakses halaman konfigurasi router.

**3. Mengonfigurasi Router**

Router Packet Tracer menggunakan kredensial bawaan `admin` untuk username dan password.

Pengaturan yang dilakukan meliputi:

- Membatasi jumlah pengguna menjadi 10.
- Mengubah password administrator menjadi `MyPassword1!`.
- Mengaktifkan jaringan Wi-Fi 2,4 GHz.
- Mengubah nama jaringan (SSID) menjadi `MyHome`.
- Mengatur keamanan Wi-Fi menggunakan WPA2 Personal.
- Mengatur passphrase Wi-Fi menjadi `MyPassPhrase1!`.

Setiap perubahan perlu disimpan melalui tombol Save Settings.

**4. Menghubungkan Laptop ke Wi-Fi**

- Buka Laptop, pilih Desktop, lalu PC Wireless.
- Masuk ke menu Connect dan pilih jaringan yang tersedia.
- Masukkan passphrase `MyPassPhrase1!`.
- Pastikan muncul pesan bahwa laptop berhasil terhubung ke access point.
- Periksa IP Configuration untuk memastikan laptop memperoleh alamat IP yang diawali 192.

**5. Menguji Koneksi Jaringan**

Setelah seluruh perangkat terhubung dan memperoleh alamat IP, lakukan pengujian konektivitas.

- Buka browser pada laptop.
- Masukkan alamat `skillsforall.srv`.
- Pastikan halaman menampilkan pesan “Welcome to Skills for All”.
- Lakukan pengujian yang sama pada PC kantor dan PC kamar tidur.

Jika seluruh konfigurasi berhasil, persentase penyelesaian praktikum akan mencapai 100%. Jika belum, gunakan fitur Check Results untuk mengetahui bagian yang masih perlu diperbaiki.

Perangkat tambahan seperti tablet dan smartphone juga dapat ditambahkan melalui menu End Devices, lalu dihubungkan ke jaringan dan diuji konektivitasnya.

[← Materi 3](#3-wireless-and-mobile-networks) · [↑ Kembali ke Daftar Isi](#daftar-isi) · [Materi 5 →](#5-prinsip-prinsip-komunikasi)

---

## 5. Prinsip-Prinsip Komunikasi

### 5.1 Communication Protocols

#### 5.1.1 Protokol Komunikasi

Komunikasi dapat berlangsung dalam berbagai situasi, seperti percakapan melalui internet atau wawancara kerja. Setiap situasi memiliki aturan, perilaku, dan cara berkomunikasi yang berbeda.

Sebelum komunikasi dimulai, diperlukan kesepakatan atau protokol komunikasi yang mengatur:

- **Metode komunikasi:** Cara pesan disampaikan, misalnya melalui bahasa isyarat atau tulisan.
- **Bahasa:** Bahasa yang digunakan agar kedua pihak dapat saling memahami.
- **Konfirmasi:** Cara memastikan pesan telah diterima dan dipahami dengan benar.

Komunikasi dapat dimulai setelah kedua pihak menyepakati metode dan bahasa yang digunakan. Selanjutnya, pesan perlu dikonfirmasi untuk memastikan tidak terjadi kesalahpahaman.

> Intinya, komunikasi berhasil jika pesan disampaikan, dipahami, dan dikonfirmasi oleh pihak yang menerima.

#### 5.1.2 Mengapa Protokol Penting?

Komputer menggunakan aturan yang disebut protokol agar dapat saling berkomunikasi. Dalam jaringan kabel maupun nirkabel, perangkat harus menggunakan protokol yang sama agar dapat bertukar data dengan benar.

Seperti manusia yang sulit berkomunikasi jika menggunakan bahasa berbeda, komputer juga tidak dapat saling memahami jika protokol yang digunakan tidak sesuai.

Protokol jaringan mengatur beberapa aspek komunikasi, yaitu:

- **Format Pesan:** Menentukan struktur pesan yang dikirim agar sesuai dengan jenis pesan dan media komunikasi yang digunakan.
- **Ukuran Pesan:** Mengatur ukuran data yang dikirim. Pesan berukuran besar dapat dipecah menjadi bagian-bagian kecil agar lebih mudah dikirim dan diterima dengan baik.
- **Waktu (Timing):** Mengatur kecepatan pengiriman bit, kapan perangkat dapat mengirim data, dan jumlah data yang dikirim dalam satu transmisi.
- **Encoding:** Mengubah pesan menjadi bit, kemudian menerjemahkannya menjadi sinyal suara, cahaya, atau impuls listrik sesuai media jaringan. Perangkat penerima mengubah sinyal tersebut kembali agar dapat dipahami.
- **Encapsulation:** Menambahkan informasi seperti alamat sumber dan tujuan serta informasi lain pada data agar dapat dikirim ke perangkat dan aplikasi yang tepat.
- **Pola Pesan:** Mengatur cara pesan dikirim dan diterima. Sebagian komunikasi membutuhkan konfirmasi dari penerima sebelum pesan berikutnya dikirim, sedangkan komunikasi lain dapat berlangsung terus-menerus tanpa menunggu konfirmasi.

Protokol memastikan komunikasi jaringan berlangsung sesuai aturan sehingga perangkat dapat bertukar data dengan benar.

### 5.2 Communication Standards

#### 5.2.1 Devices in a Bubble

Diagram topologi jaringan memperlihatkan perangkat dalam jaringan, seperti end device (komputer dan server) serta intermediary device (switch dan router). Diagram juga dapat memuat informasi perangkat, seperti MAC address, IP address, default gateway, dan DNS server.

Namun, setiap perangkat sebenarnya berada dalam bubble atau lingkupnya sendiri. Perangkat hanya mengetahui informasi alamatnya sendiri dan tidak secara langsung melihat keseluruhan jaringan.

Agar dapat berkomunikasi, perangkat menggunakan protokol, yaitu aturan yang mengatur cara perangkat saling bertukar informasi. Data biasanya dibagi menjadi unit kecil yang disebut packet, lalu berbagai protokol bekerja sama untuk mengirimkannya ke tujuan.

- Ethernet dan protokol wireless menghubungkan perangkat ke jaringan.
- DHCP dan ICMPv6 membantu menyediakan informasi konfigurasi IP, termasuk jaringan tempat perangkat berada dan alamat default gateway serta DNS server.
- Default gateway menjadi tujuan pengiriman packet jika perangkat ingin berkomunikasi dengan jaringan lain.
- DNS menerjemahkan nama domain, seperti `www.example.com`, menjadi IP address tujuan.
- IP mengirim packet dari sumber menuju tujuan akhir.
- TCP memastikan data diterima dengan lengkap dan mengirim ulang packet yang hilang.

<p align="center">
  <img src="image/5.2.1%20network-addressing.svg" alt="Pengalamatan Jaringan" width="720">
</p>

Contohnya, saat pengguna membuka halaman web, perangkat meminta DNS mencari IP address domain tersebut. Setelah itu, IP mengirim packet ke web server. Server mengirimkan halaman web kembali, sementara TCP memastikan data yang diterima lengkap.

> Intinya, perangkat dapat berkomunikasi dan mengetahui cara mencapai tujuan melalui kerja sama berbagai protokol jaringan.

<p align="center">
  <img src="image/5.2.1%20web-protocols.svg" alt="Protokol Saat Membuka Halaman Web" width="720">
</p>

#### 5.2.2 Internet dan Standar

Standar internet merupakan sekumpulan aturan yang mengatur bagaimana sesuatu harus dilakukan dalam jaringan. Standar ini memastikan semua perangkat menggunakan protokol dan aturan komunikasi yang sama sehingga dapat saling bertukar informasi.

Dengan adanya standar, berbagai jenis perangkat tetap dapat berkomunikasi meskipun memiliki teknologi yang berbeda. Contohnya, email yang dikirim melalui komputer dapat diterima dan dibaca melalui ponsel, selama keduanya menggunakan standar yang sesuai.

Standar internet juga membantu menjaga agar layanan seperti email tetap berjalan dengan baik meskipun jumlah perangkat dan teknologi terus berkembang.

#### 5.2.3 Organisasi Standar Jaringan

Standar internet dibuat melalui proses diskusi, pemecahan masalah, dan pengujian secara menyeluruh. Proses pengembangan hingga persetujuan standar dilakukan oleh berbagai organisasi.

Setiap tahap pengembangan standar dicatat dalam dokumen Request for Comments (RFC) yang memiliki nomor khusus. Dokumen ini berfungsi untuk melacak perkembangan suatu standar.

Internet Engineering Task Force (IETF) merupakan organisasi yang menerbitkan dan mengelola RFC untuk standar internet. Selain IETF, terdapat organisasi standar lainnya yang turut mendukung perkembangan internet.

<p align="center">
  <img src="image/5.2.3%20network-standards-organizations.svg" alt="Organisasi Standar Jaringan dan Internet" width="720">
</p>

### 5.3 Network Communication Models

#### 5.3.1 Network Protocols

Protokol adalah aturan yang mengatur komunikasi, baik antarmanusia maupun antarperangkat komputer. Dalam komunikasi manusia, protokol dapat berupa penggunaan bahasa yang sama, cara menyapa, berbicara formal atau informal, hingga cara berpakaian.

Dalam jaringan komputer, beberapa protokol bekerja sama untuk mengatur pengiriman dan penerimaan data. Satu pesan jaringan dapat melibatkan beberapa protokol sekaligus, di antaranya:

- **Ethernet:** Mengatur komunikasi antara Network Interface Card (NIC) dengan NIC lain dalam jaringan yang sama.
- **IP (Internet Protocol):** Mengatur pengiriman packet dari sumber hingga tujuan akhir. Router menggunakan informasi IP untuk menentukan arah pengiriman packet.
- **TCP (Transmission Control Protocol):** Memastikan data diterima dengan andal. TCP juga mengatur kembali urutan packet jika tiba tidak berurutan.
- **HTTP (Hypertext Transfer Protocol):** Mengatur pertukaran atau pengiriman dokumen HTML yang digunakan dalam halaman web.

Contohnya, ketika pengguna meminta atau mengunduh halaman web, pesan yang dikirim melibatkan beberapa protokol tersebut untuk menjalankan tugas masing-masing.

Memahami protokol jaringan membantu kita mengetahui cara kerja jaringan, melakukan konfigurasi, serta mengatasi masalah jaringan (troubleshooting).

#### 5.3.2 The Protocol Stack

**Protocol Stack (Tumpukan Protokol)**

Komunikasi jaringan membutuhkan beberapa protokol yang bekerja sama. Kumpulan protokol yang digunakan untuk mengirim pesan disebut Protocol Stack.

Salah satu contohnya adalah model TCP/IP yang terdiri dari empat lapisan (layer):

1. **Network Access Layer:** Menggunakan protokol Ethernet untuk mengatur komunikasi antar-NIC dalam jaringan yang sama.
2. **Internet Layer:** Menggunakan protokol IP (IPv4 atau IPv6) untuk mengirim pesan dari sumber ke tujuan, baik dalam jaringan yang sama maupun melalui beberapa jaringan.
3. **Transport Layer:** Menggunakan TCP untuk memastikan data sampai ke tujuan dengan andal.
4. **Application Layer:** Menggunakan HTTP untuk mengatur pertukaran atau pengiriman dokumen HTML.

Setiap lapisan memiliki tugas dan protokol masing-masing. Ketika perangkat mengirim pesan, protokol dari berbagai lapisan tersebut bekerja sama agar komunikasi dapat berlangsung dengan baik.

<p align="center">
  <img src="image/5.3.2%20tcpip-model.svg" alt="Model TCP/IP" width="720">
</p>

#### 5.3.3 Model TCP/IP

Model berlapis (layered model) digunakan untuk memahami bagaimana berbagai protokol bekerja sama dalam komunikasi jaringan. Setiap lapisan memiliki tugas tertentu dan berinteraksi dengan lapisan di atas maupun di bawahnya.

Manfaat model berlapis:

- Membantu perancangan protokol karena setiap lapisan memiliki fungsi dan batas kerja yang jelas.
- Memungkinkan produk dari vendor berbeda tetap dapat bekerja sama.
- Memungkinkan perubahan teknologi pada satu lapisan tanpa memengaruhi lapisan lainnya.
- Menyediakan istilah umum untuk menjelaskan fungsi dan kemampuan jaringan.

Model komunikasi internet pertama kali dikembangkan pada awal tahun 1970-an. Model ini membagi proses komunikasi menjadi empat kelompok fungsi. Karena protokol TCP/IP mengikuti struktur tersebut, model ini dikenal sebagai TCP/IP Model.

Empat lapisan TCP/IP:

| Lapisan | Fungsi |
|---|---|
| **Application** | Menyajikan data kepada pengguna, termasuk pengaturan encoding dan komunikasi. |
| **Transport** | Mendukung komunikasi antarperangkat melalui berbagai jaringan. |
| **Internet** | Menentukan jalur terbaik untuk mengirimkan data melalui jaringan. |
| **Network Access** | Mengatur perangkat keras dan media yang membentuk jaringan. |

#### 5.3.4 Model Referensi OSI

Terdapat dua jenis model yang digunakan untuk menjelaskan proses komunikasi jaringan, yaitu Protocol Model dan Reference Model.

- **Protocol Model:** Model yang menjelaskan bagaimana sekumpulan protokol bekerja dalam komunikasi jaringan. Model ini menunjukkan tugas setiap lapisan beserta protokol yang digunakan. Contohnya, model TCP/IP yang menjelaskan bagaimana protokol seperti HTTP, TCP, dan IP bekerja pada lapisan masing-masing.

- **Reference Model:** Model yang menjelaskan tugas setiap lapisan dalam komunikasi jaringan, tetapi tidak menentukan protokol apa yang harus digunakan atau bagaimana cara kerjanya secara detail. Model ini lebih berfungsi sebagai panduan untuk memahami proses komunikasi jaringan. Contohnya, model OSI yang membagi komunikasi jaringan menjadi tujuh lapisan.

Sederhananya:

- Protocol Model menjelaskan bagaimana protokol bekerja.
- Reference Model menjelaskan apa tugas setiap lapisan.

<p align="center">
  <img src="image/5.3.4%20osi-model-visual.svg" alt="OSI dan TCP/IP Model" width="720">
</p>

| Nama Lapisan | Penjelasan |
|---|---|
| **7. Application** | Lapisan yang berhubungan langsung dengan aplikasi yang digunakan pengguna untuk berkomunikasi melalui jaringan, seperti browser dan email. |
| **6. Presentation** | Mengatur format data agar dapat dipahami oleh perangkat penerima. Misalnya, mengatur proses penerjemahan format, kompresi, dan enkripsi data. |
| **5. Session** | Mengatur hubungan komunikasi antara dua perangkat, mulai dari membuka, menjaga, hingga mengakhiri sesi komunikasi. |
| **4. Transport** | Membagi data menjadi bagian-bagian kecil, mengatur pengirimannya, dan menyusunnya kembali agar dapat diterima dengan benar. |
| **3. Network** | Menentukan alamat tujuan dan jalur yang harus dilewati data agar sampai ke perangkat tujuan, termasuk melalui jaringan yang berbeda. |
| **2. Data Link** | Mengatur pengiriman data antarperangkat yang terhubung dalam jaringan yang sama melalui frame. |
| **1. Physical** | Mengatur pengiriman bit (0 dan 1) melalui media fisik, seperti kabel jaringan, serat optik, atau sinyal nirkabel. |

#### 5.3.5 Perbandingan Model OSI dan TCP/IP

Model TCP/IP digunakan untuk menggambarkan bagaimana protokol-protokol dalam TCP/IP bekerja sama dalam komunikasi internet. Namun, model ini lebih berfokus pada fungsi protokol TCP/IP dan tidak menjelaskan seluruh fungsi umum yang dibutuhkan dalam komunikasi jaringan.

Sementara itu, model OSI memberikan penjelasan yang lebih terperinci mengenai fungsi setiap lapisan jaringan, termasuk proses pengiriman data melalui media fisik.

Contohnya, pada model TCP/IP, Network Access Layer tidak menjelaskan secara khusus jenis protokol yang digunakan untuk mengakses media jaringan maupun cara sinyal dikodekan saat dikirim. Hal tersebut dijelaskan lebih terperinci dalam OSI Layer 1 (Physical) dan Layer 2 (Data Link).

Perbandingan kedua model:

- Internet Layer pada TCP/IP memiliki fungsi yang sesuai dengan Network Layer pada OSI.
- Transport Layer memiliki fungsi yang sama pada kedua model.
- Network Access Layer pada TCP/IP dibagi menjadi dua lapisan dalam OSI, yaitu Data Link dan Physical.
- Application Layer pada TCP/IP dibagi menjadi tiga lapisan dalam OSI, yaitu Application, Presentation, dan Session.

Model TCP/IP menjelaskan cara kerja kumpulan protokol yang digunakan dalam komunikasi internet, sedangkan model OSI membantu memahami fungsi komunikasi jaringan secara lebih terperinci melalui tujuh lapisan. Keduanya saling melengkapi dalam mempelajari jaringan komputer.

<p align="center">
  <img src="image/5.3.4%20osi-model-visual.svg" alt="OSI dan TCP/IP Model" width="720">
</p>

**Persamaan dan Perbedaan Model OSI dan TCP/IP**

Kedua model memiliki kesamaan fungsi pada lapisan Network/Internet dan Transport. Namun, keduanya berbeda dalam pembagian lapisan lainnya.

- **OSI Layer 3 (Network) dan TCP/IP Internet Layer:** Keduanya mengatur pengalamatan dan menentukan jalur pengiriman data melalui jaringan yang berbeda.

- **OSI Layer 4 (Transport) dan TCP/IP Transport Layer:** Keduanya mengatur pengiriman data dari perangkat sumber ke perangkat tujuan agar berjalan secara berurutan dan andal.

- **TCP/IP Application Layer dan OSI Layer 5, 6, dan 7:** TCP/IP menggabungkan fungsi aplikasi dalam satu lapisan. Sementara itu, OSI membaginya menjadi tiga lapisan, yaitu Session, Presentation, dan Application. Pembagian ini membantu pengembang memahami fungsi yang dibutuhkan dalam aplikasi jaringan.

- **Penggunaan kedua model:** Model TCP/IP dan OSI sama-sama digunakan untuk menjelaskan protokol berdasarkan lapisannya. Namun, model OSI lebih sering digunakan untuk membahas lapisan bawah jaringan karena memisahkan Data Link dan Physical menjadi dua lapisan berbeda.

> Intinya: Model TCP/IP dan OSI memiliki fungsi yang saling berkaitan. Perbedaan utamanya terletak pada pembagian lapisan, terutama pada bagian Application dan Network Access.

[← Materi 4](#4-membangun-jaringan-rumahan) · [↑ Kembali ke Daftar Isi](#daftar-isi) · [Materi 6 →](#6-network-media)

---

## 6. Network Media

### 6.1.1 Network Media Types

**Network Media (Media Jaringan)**

Media jaringan adalah sarana yang menyediakan konektivitas dan jalur bagi data untuk berpindah antarperangkat dalam jaringan. Pada jaringan modern, koneksi umumnya menggunakan wireless, kabel tembaga, atau fiber optic.

**1. Wireless**

Menghubungkan perangkat melalui udara menggunakan sinyal nirkabel, sehingga tidak memerlukan kabel fisik sebagai media koneksi.

**2. Kabel Twisted Pair (UTP)**

- Jenis kabel yang paling umum digunakan dalam jaringan Ethernet.
- Terdiri dari 8 kabel yang disusun menjadi 4 pasang dan memiliki kode warna.
- Susunan kabel dibuat sesuai standar agar pola koneksi pada kedua ujung kabel sesuai.
- Menggunakan konektor RJ45 untuk menghubungkan perangkat seperti NIC, switch, dan router.
- Pemasangan konektor harus benar dan mengikuti standar agar koneksi berfungsi dengan baik.

**3. Kabel Coaxial**

- Umumnya digunakan pada koneksi televisi kabel.
- Memiliki satu inti tembaga padat yang menjadi jalur komunikasi.
- Inti tembaga dilapisi bahan plastik sebagai isolator, serta pelindung logam untuk mengurangi gangguan elektromagnetik.
- Menggunakan konektor seperti BNC atau F-Type.

**4. Fiber Optic**

- Terbuat dari kaca atau plastik dan mengirimkan data menggunakan sinyal cahaya.
- Memiliki inti (core) yang dikelilingi lapisan lain untuk membantu memantulkan cahaya di sepanjang kabel.
- Tidak terpengaruh gangguan elektromagnetik seperti kabel tembaga.
- Dapat mengirimkan data dalam jarak jauh, bahkan hingga bermil-mil.
- Memiliki variasi jenis kabel dan perangkat yang mendukung berbagai kecepatan serta kebutuhan jaringan.

### 6.1.2 Three Media Types

Media jaringan merupakan jalur yang digunakan untuk mengirimkan data dari perangkat sumber ke perangkat tujuan.

Terdapat tiga jenis media utama dalam jaringan modern:

**1. Metal Wires (Kabel Logam)**

Data dikirim melalui kabel menggunakan sinyal atau impuls listrik.

**2. Fiber-Optic Cable (Kabel Serat Optik)**

Menggunakan serat kaca atau plastik untuk mengirimkan data dalam bentuk pulsa cahaya.

**3. Wireless Transmission (Transmisi Nirkabel)**

Mengirimkan data melalui udara menggunakan gelombang elektromagnetik dengan frekuensi tertentu yang dimodulasi.

Ketiga media tersebut memiliki cara berbeda dalam membawa data, yaitu melalui sinyal listrik, cahaya, atau gelombang elektromagnetik.

Terdapat empat kriteria utama dalam memilih media jaringan:

1. **Jarak Maksimum:** Seberapa jauh media dapat mengirimkan sinyal dengan baik tanpa kehilangan kualitas komunikasi.
2. **Lingkungan Pemasangan:** Kondisi lingkungan tempat media akan dipasang, seperti di dalam atau luar ruangan serta potensi gangguan.
3. **Jumlah dan Kecepatan Data:** Seberapa banyak data yang harus dikirim dan seberapa cepat proses pengiriman dibutuhkan.
4. **Biaya:** Biaya media jaringan beserta pemasangan dan instalasinya.

<p align="center">
  <img src="image/6.1.2%20network-media.svg" alt="Media Jaringan" width="720">
</p>

### 6.1.3 Common Network Cables

Terdapat tiga jenis kabel jaringan yang paling umum digunakan, yaitu Twisted-Pair, Coaxial, dan Fiber-Optic.

**1. Twisted-Pair Cable**

- Umumnya digunakan dalam teknologi Ethernet untuk menghubungkan perangkat jaringan.
- Menjadi jenis kabel yang paling sering digunakan karena Ethernet merupakan dasar bagi sebagian besar jaringan lokal (LAN).
- Terdiri dari kabel-kabel yang dipasangkan dan dipilin untuk mengurangi gangguan sinyal.
- Setiap kabel memiliki kode warna agar mudah dikenali dan dipasang dengan susunan yang sesuai pada kedua ujungnya.

<p align="center">
  <img src="image/6.1.3%20twisted-pair-cable.svg" alt="Twisted-Pair Cable" width="720">
</p>

**2. Coaxial Cable**

- Merupakan salah satu jenis kabel jaringan paling awal.
- Digunakan pada jaringan televisi kabel dan sistem komunikasi satelit.
- Memiliki inti tembaga padat yang menghantarkan sinyal.
- Inti tersebut dilapisi isolator, pelindung logam berbentuk anyaman, dan lapisan luar pelindung.
- Digunakan untuk membawa sinyal frekuensi tinggi dan sinyal broadband.

<p align="center">
  <img src="image/6.1.3%20coaxial-cable.svg" alt="Coaxial Cable" width="720">
</p>

**3. Fiber-Optic Cable**

- Terbuat dari kaca atau plastik dengan diameter yang kurang lebih setipis rambut manusia.
- Mengirimkan informasi digital menggunakan cahaya dengan kecepatan tinggi dan jarak jauh.
- Tidak terpengaruh gangguan listrik atau elektromagnetik karena menggunakan cahaya, bukan listrik.
- Memiliki bandwidth sangat tinggi sehingga mampu membawa data dalam jumlah besar.
- Banyak digunakan pada jaringan backbone, perusahaan besar, pusat data, dan jaringan telepon.
- Selain komunikasi, fiber optic juga digunakan dalam pencitraan medis, perawatan medis, dan pemeriksaan teknik mesin.

<p align="center">
  <img src="image/6.1.3%20fiber-optic-cable.svg" alt="Fiber-Optic Cable" width="720">
</p>

Twisted-Pair paling umum digunakan pada jaringan Ethernet, Coaxial banyak digunakan untuk TV kabel dan sinyal frekuensi tinggi, sedangkan Fiber-Optic unggul dalam kecepatan, kapasitas data, dan komunikasi jarak jauh.

[← Materi 5](#5-prinsip-prinsip-komunikasi) · [↑ Kembali ke Daftar Isi](#daftar-isi) · [Materi 7 →](#7-the-access-layer)

---

## 7. The Access Layer

### 7.1 Encapsulation and the Ethernet Frame

#### 7.1.1 The Fields of the Ethernet Frame

Ethernet merupakan teknologi yang umum digunakan pada jaringan lokal (LAN). Perangkat terhubung ke jaringan Ethernet menggunakan Ethernet Network Interface Card (NIC). Setiap NIC Ethernet memiliki alamat unik yang tertanam secara permanen, disebut MAC Address (Media Access Control Address).

MAC Address sumber dan tujuan dicantumkan dalam Ethernet Frame untuk mengatur pengiriman data antar-NIC dalam jaringan yang sama.

**Struktur Ethernet Frame**

<p align="center">
  <img src="image/7.1.1%20ethernet-frame.svg" alt="Ethernet Frame" width="720">
</p>

| Field | Fungsi |
|---|---|
| **Preamble** | Membantu NIC penerima menyelaraskan diri dengan bit-bit yang masuk agar dapat membaca data dengan benar. |
| **Start Frame Delimiter (SFD)** | Menandai akhir bagian awal frame dan menunjukkan bahwa informasi Ethernet Frame akan segera dimulai. |
| **Destination MAC Address** | Menunjukkan MAC Address perangkat tujuan yang akan menerima frame dalam jaringan. |
| **Source MAC Address** | Menunjukkan MAC Address perangkat yang mengirimkan frame. |
| **Length / Type** | Menunjukkan panjang data yang dibawa atau jenis data di dalam frame, misalnya paket IPv4 atau IPv6. |
| **Encapsulated Data** | Berisi data yang dikirim, seperti paket IP yang dapat mencakup header TCP, HTTP, dan informasi lainnya. Ethernet bertugas mengirimkan data ini tanpa perlu mengetahui isi protokol di dalamnya. |
| **Frame Check Sequence (FCS)** | Digunakan perangkat penerima untuk memeriksa apakah frame mengalami kesalahan selama proses transmisi. |

Ukuran setiap field dapat dinyatakan dalam byte. Untuk mengubah byte menjadi bit, kalikan nilainya dengan 8.

Ethernet Frame merupakan format pembungkus data yang memuat alamat MAC sumber dan tujuan, informasi jenis atau panjang data, isi data, serta pemeriksaan kesalahan agar data dapat dikirim antarperangkat dalam jaringan lokal.

#### 7.1.2 Encapsulation

Encapsulation adalah proses membungkus suatu pesan ke dalam format pesan lain agar dapat dikirim melalui jaringan dan diterima dengan benar.

**1. Analogi Surat**

Ketika mengirim surat, isi surat dimasukkan ke dalam amplop yang mencantumkan alamat pengirim dan penerima.

- **Surat:** Isi pesan yang ingin disampaikan.
- **Amplop:** Pembungkus yang berisi informasi alamat pengirim dan tujuan.
- **Encapsulation:** Proses memasukkan surat ke dalam amplop.
- **De-encapsulation:** Proses penerima membuka amplop dan mengambil surat di dalamnya.

Jika format atau alamat pada amplop salah, surat bisa gagal sampai ke tujuan.

<p align="center">
  <img src="gif/7.1.2%20letter-encapsulation.gif" alt="Analogi Surat untuk Enkapsulasi">
</p>

**2. Encapsulation dalam Jaringan**

Dalam jaringan komputer, pesan juga harus mengikuti format tertentu sebelum dikirim. Pesan dibungkus dalam format yang disebut frame, yang berisi informasi alamat sumber dan tujuan.

Format frame bergantung pada jenis pesan dan media jaringan yang digunakan. Jika pesan tidak memiliki format yang benar, perangkat tujuan mungkin gagal menerima atau memprosesnya.

Internet Protocol (IP) memiliki fungsi serupa dengan amplop. Pada paket IPv6, terdapat informasi alamat sumber dan tujuan yang membantu mengirimkan pesan melalui satu atau beberapa jaringan hingga mencapai tujuan.

<p align="center">
  <img src="image/7.1.2%20ipv6-header.svg" alt="Struktur Header IPv6" width="720">
</p>

**Intinya:**

- **Encapsulation:** Membungkus data dengan informasi tambahan agar dapat dikirim.
- **De-encapsulation:** Membuka pembungkus dan mengambil data saat diterima.
- IP membantu mengarahkan pesan dari sumber ke tujuan melalui jaringan.

### 7.2 The Access Layer

#### 7.2.1 Ethernet Switches

**Cara Kerja Ethernet Switch**

**1. Switch bekerja pada Layer 2**

Ethernet switch bekerja pada Data Link Layer (Layer 2) model OSI karena keputusan penerusan data didasarkan pada informasi Layer 2, yaitu header Ethernet pada frame.

**2. MAC Address Table**

Switch memiliki tabel MAC Address yang berisi informasi alamat MAC perangkat dan port tempat perangkat tersebut terhubung.

Dalam contoh video terdapat empat host (H1–H4) dengan alamat MAC singkat:

| Host | MAC Address |
|---|---|
| H1 | `AAAA` |
| H2 | `BBBB` |
| H3 | `CCCC` |
| H4 | `DDDD` |

**3. Proses Pengiriman Frame**

Misalnya, H1 ingin mengirim Ethernet frame ke H4.

1. H1 membuat frame dengan Source MAC Address `AAAA` dan Destination MAC Address `DDDD`.
2. Frame dikirim ke switch melalui port Fast Ethernet 0/1.
3. Switch membaca Destination MAC Address pada header Ethernet.
4. Switch mencari alamat `DDDD` di MAC Address Table.
5. Tabel menunjukkan bahwa MAC `DDDD` berada di port Fast Ethernet 0/4.
6. Switch meneruskan frame hanya melalui port Fast Ethernet 0/4 menuju H4.

> Intinya: Switch menggunakan MAC Address Table untuk menentukan port tujuan dan meneruskan frame ke port yang sesuai, bukan ke semua port.

#### 7.2.2 MAC Address Tables

**1. Switch mempelajari Source MAC Address**

Ethernet switch bekerja pada Layer 2 (Data Link Layer) dan menggunakan informasi pada header Ethernet frame untuk menentukan penerusan data.

Saat switch menerima frame, hal pertama yang dilakukan adalah memeriksa Source MAC Address dan port tempat frame masuk.

Contoh:

- H1 memiliki MAC Address `AA-AA`.
- H1 mengirim frame melalui port Fast Ethernet 0/1.
- Switch memeriksa apakah MAC Address `AA-AA` sudah ada di MAC Address Table.
- Jika belum, switch menyimpan MAC Address `AA-AA` beserta port Fast Ethernet 0/1 ke dalam tabel.

Dengan cara ini, switch secara bertahap mempelajari lokasi perangkat yang terhubung.

**2. Unknown Unicast dan Flooding**

Setelah mempelajari Source MAC Address, switch memeriksa Destination MAC Address untuk menentukan tujuan frame.

Pada pengiriman pertama dari H1 ke H4:

- **Source MAC:** `AA-AA`
- **Destination MAC:** `DD-DD`
- MAC Address `DD-DD` belum dikenal oleh switch.

Kondisi ini disebut Unknown Unicast.

Karena belum mengetahui port tujuan, switch mengirim frame melalui semua port kecuali port tempat frame masuk. Proses ini disebut Flooding.

Perangkat yang menerima frame akan memeriksa Destination MAC Address:

- **H2:** MAC tidak cocok, frame diabaikan.
- **H3:** MAC tidak cocok, frame diabaikan.
- **H4:** MAC cocok, frame diterima sepenuhnya.

**3. Switch Mempelajari MAC Address H4**

Ketika H4 mengirim frame balasan ke H1:

- **Source MAC:** `DD-DD`
- **Destination MAC:** `AA-AA`
- Frame masuk melalui Fast Ethernet 0/4.

Switch memeriksa Source MAC Address `DD-DD`. Karena belum ada dalam tabel, switch menyimpan MAC tersebut pada port Fast Ethernet 0/4.

Kemudian switch mencari Destination MAC `AA-AA`. Karena sudah diketahui berada di Fast Ethernet 0/1, switch meneruskan frame hanya melalui port Fast Ethernet 0/1.

**4. Pengiriman Frame Berikutnya**

Ketika H1 kembali mengirim frame ke H4, switch sudah mengetahui lokasi kedua perangkat.

| MAC Address | Port |
|---|---|
| `AA-AA` | Fast Ethernet 0/1 |
| `DD-DD` | Fast Ethernet 0/4 |

Switch tidak perlu melakukan flooding lagi. Frame langsung diteruskan ke Fast Ethernet 0/4 menuju H4.

> Di video disebutkan bahwa informasi MAC Address biasanya disimpan switch selama sekitar 5 menit.

**Kesimpulan**

Switch membangun MAC Address Table dengan mempelajari Source MAC Address dari setiap frame yang masuk beserta port asalnya. Setelah mengetahui MAC Address tujuan, switch dapat meneruskan frame melalui port yang tepat.

**Alur kerja switch:**

1. Menerima Ethernet frame.
2. Membaca Source MAC Address dan port masuk.
3. Mempelajari serta menyimpan MAC Address jika belum dikenal.
4. Memeriksa Destination MAC Address.
5. Jika tujuan belum diketahui, melakukan flooding ke semua port kecuali port masuk.
6. Jika tujuan diketahui, meneruskan frame hanya ke port tujuan.

<p align="center">
  <img src="gif/7.2.2%20%20mac-learning.gif" alt="Cara Switch Membangun MAC Address Table">
</p>

[← Materi 6](#6-network-media) · [↑ Kembali ke Daftar Isi](#daftar-isi)
