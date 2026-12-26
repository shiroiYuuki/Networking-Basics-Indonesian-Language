# Basic Networking Notes
 
Catatan pembelajaran dasar jaringan komputer dalam bahasa Indonesia berdasarkan materi Cisco Networking Academy.
Dokumentasi belajar pribadi ini dapat digunakan sebagai referensi.
 
## Daftar Isi
 
- [1. Komunikasi di Dunia yang Terkoneksi](#1-komunikasi-di-dunia-yang-terkoneksi)
  - [1.1 Network Type](#11-network-type)
    - [1.1.1 Siapa yang Mempunyai Internet](#111-siapa-yang-mempunyai-internet)
    - [1.1.2 Jaringan lokal](#112-jaringan-lokal)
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
- [2. Clients and Servers](#2-clients-and-servers)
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
 
---
 
## 1. Komunikasi di Dunia yang Terkoneksi
 
### 1.1 Network Type
 
#### 1.1.1 Siapa yang Mempunyai Internet
 
Internet bukan milik individu atau kelompok tertentu, melainkan jaringan global yang menghubungkan berbagai jaringan untuk bertukar informasi melalui standar yang sama, melalui kabel telepon, kabel serat optik, transmisi nirkabel, dan tautan satelit.
 
Semua layanan online, seperti media sosial, game online, email, dan kursus daring, terhubung ke jaringan lokal yang mengirim dan menerima data melalui internet. Banyak aktivitas sehari-hari membutuhkan koneksi internet untuk berkomunikasi dan mengakses informasi.
 
Internet adalah *a network of networks*.
 
> “A network of networks” artinya jaringan dari berbagai jaringan yang saling terhubung. Istilah ini sering dipakai untuk menjelaskan internet: banyak jaringan kecil dan besar yang terhubung sehingga perangkat di dalamnya dapat berkomunikasi.
 
#### 1.1.2 Jaringan lokal
 
Jaringan lokal memiliki berbagai ukuran, mulai dari dua komputer hingga ratusan ribu perangkat. Jaringan rumah dan kantor kecil (`SOHO`) memungkinkan pengguna berbagi printer, dokumen, gambar, dan musik.
 
Dalam bisnis, jaringan yang besar digunakan untuk menjual produk, memesan barang, berkomunikasi dengan pelanggan, dan berbagi informasi. Komunikasi melalui jaringan lebih cepat dan murah dibandingkan surat atau telepon jarak jauh. Jaringan juga menyediakan akses ke data yang tersimpan di server dan koneksi internet bersama.
 
Jenis jaringan berdasarkan skala penggunaannya:
 
- **Jaringan rumah kecil:** Menghubungkan beberapa komputer satu sama lain dan ke internet.
- **Jaringan SOHO:** Menghubungkan komputer di rumah atau kantor jarak jauh ke jaringan perusahaan dan sumber daya bersama.
- **Jaringan menengah hingga besar:** Digunakan oleh perusahaan dan sekolah untuk menghubungkan banyak perangkat di berbagai lokasi.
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
 
**Data** adalah informasi mentah yang kita masukkan, kirim, atau simpan melalui jaringan. Setiap kali mengirim pesan, membagikan sesuatu, atau mengunggah file, kita sedang mengirim data ke internet.
 
Ada tiga jenis data yang dikumpulkan dari aktivitas pengguna:
 
1. **Volunteer Data:** Data yang sengaja diberikan oleh pengguna, misalnya informasi yang dibagikan atau disimpan secara online dengan persetujuan sendiri.
2. **Inferred Data:** Data yang dikumpulkan dari aktivitas pengguna tanpa harus diberikan secara langsung. Contohnya, riwayat transaksi kartu kredit dapat menunjukkan kebiasaan belanja, tempat yang sering dikunjungi, dan perkiraan lokasi seseorang.
3. **Observed Data:** Data yang dikumpulkan melalui pengamatan perangkat terhadap aktivitas pengguna. Contohnya, ponsel yang merekam lokasi melalui fitur layanan lokasi dan mengirimkannya ke operator seluler.
 
Data dari berbagai aktivitas tersebut dapat dikumpulkan dan disimpan dalam jumlah besar (big data) di cloud. Karena itu, kita perlu memperhatikan ke mana data dikirim setiap kali menggunakan fitur berbagi atau penyimpanan di perangkat.
 
#### 1.2.2 Bit
 
Komputer dan jaringan menggunakan sistem biner yang terdiri dari angka 0 dan 1 untuk menyimpan serta mengirim data. Setiap angka disebut **bit** (*binary digit*), yaitu satuan data terkecil. Manusia memahami kata dan gambar, sedangkan komputer memproses pola bit.
 
Bit disimpan dan dikirim melalui dua kondisi fisik yang berbeda, seperti tegangan listrik tinggi dan rendah atau cahaya terang dan redup. Contoh sederhananya adalah sakelar lampu: kondisi ON mewakili angka 1, sedangkan OFF mewakili angka 0.
 
Perangkat input seperti mouse, keyboard, dan mikrofon mengubah perintah manusia menjadi kode biner agar bisa diproses komputer. Sebaliknya, perangkat output seperti monitor, printer, dan speaker mengubah data biner menjadi bentuk yang bisa dipahami manusia.
 
Komputer juga menggunakan kode biner untuk mewakili huruf, angka, dan simbol. Salah satu standar yang digunakan adalah `ASCII`, yang mewakili setiap karakter dengan 8 bit.
 
Contohnya:
 
- Huruf `A`: `01000001`
- Angka `9`: `00111001`
- Simbol `#`: `00100011`
 
Kumpulan 8 bit disebut **byte**. Kode biner dapat digunakan untuk mewakili berbagai jenis data, seperti teks, gambar, foto, suara, video, dan musik.
 
#### 1.2.3 Metode Umum Transmisi Data
 
Setelah data diubah menjadi kumpulan bit, data tersebut perlu diubah menjadi sinyal agar bisa dikirim melalui media jaringan ke tujuan. **Media jaringan** adalah jalur yang digunakan untuk membawa sinyal, seperti kabel tembaga, kabel serat optik, dan gelombang elektromagnetik di udara.
 
Sinyal membawa data dalam bentuk pulsa listrik, cahaya, atau gelombang radio. Selama perjalanan, sinyal bisa mengalami perubahan bentuk menyesuaikan media yang digunakan.
 
Ada tiga metode umum pengiriman sinyal dalam jaringan:
 
- **Sinyal Listrik:** Mengirimkan data melalui pulsa listrik pada kabel tembaga.
- **Sinyal Optik:** Mengubah sinyal listrik menjadi pulsa cahaya untuk dikirim melalui kabel serat optik.
- **Sinyal Nirkabel:** Mengirimkan data menggunakan gelombang inframerah, mikro, atau radio melalui udara.
 
Pada jaringan rumah dan kantor kecil, pengiriman data biasanya menggunakan kabel tembaga atau Wi-Fi. Sementara itu, jaringan berskala besar lebih banyak menggunakan kabel serat optik karena mampu mengirimkan sinyal dengan baik dalam jarak jauh.
 
### 1.3 Bandwidth and Throughput
 
#### 1.3.1 Bandwidth
 
**Bandwidth** adalah kapasitas suatu media jaringan dalam mengirimkan data dalam waktu tertentu. Semakin besar bandwidth, semakin banyak data yang bisa dikirim setiap detiknya. Hal ini dibutuhkan untuk aktivitas seperti streaming film dan bermain game online.
 
Bandwidth biasanya diukur dalam satuan *bit per second* (`bps`) yang dapat dikirim melalui media jaringan setiap detiknya. Beberapa satuan yang umum digunakan:
 
| Satuan | Singkatan | Nilai |
| :-- | :-- | --: |
| Bits per second | bps | 1 bit/detik |
| Kilobits per second | Kbps | 1.000 bps |
| Megabits per second | Mbps | 1.000.000 bps |
| Gigabits per second | Gbps | 1.000.000.000 bps |
| Terabits per second | Tbps | 1.000.000.000.000 bps |
 
Kecepatan transfer data dipengaruhi oleh jenis media fisik, teknologi yang digunakan, dan batasan hukum fisika.
 
#### 1.3.2 Throughput
 
**Throughput** adalah jumlah data yang berhasil dikirim melalui jaringan dalam waktu tertentu. Berbeda dengan bandwidth, throughput biasanya lebih rendah karena dipengaruhi beberapa faktor, seperti:
 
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
 
Tes kecepatan internet dapat digunakan untuk mengetahui performa jaringan dan koneksi dari penyedia layanan internet (`ISP`).
 
[↑ Kembali ke Daftar Isi](#daftar-isi) · [Materi berikutnya →](#2-clients-and-servers)
 
---
 
## 2. Clients and Servers
 
### 2.1 Clients and Servers
 
#### 2.1.1 Video - Clients and Servers
 
Dalam jaringan modern, komputer dapat berperan sebagai client, server, atau keduanya, tergantung perangkat lunak yang digunakan.
 
- **Server:** Komputer yang menjalankan perangkat lunak untuk menyediakan layanan atau informasi bagi perangkat lain, seperti email dan halaman web. Setiap layanan membutuhkan perangkat lunak server tersendiri.
 
- **Client:** Komputer yang menjalankan perangkat lunak untuk meminta dan menampilkan informasi dari server. Contohnya, browser seperti Chrome, Edge, Safari, dan Firefox digunakan untuk meminta halaman web dari server.
 
- **Contoh komunikasi:** Browser meminta halaman web, lalu server mengirimkannya kembali. Pada layanan email, aplikasi seperti Microsoft Outlook digunakan untuk mengirim dan menerima pesan melalui server email.
 
#### 2.1.2 Peran Client dan Server
 
Komputer yang terhubung ke jaringan dan ikut berkomunikasi disebut **host**. Host dapat mengirim dan menerima pesan, serta berperan sebagai client, server, atau keduanya. Peran tersebut ditentukan oleh perangkat lunak yang digunakan.
 
- **Server:** Komputer yang menyediakan informasi atau layanan bagi perangkat lain, seperti email, halaman web, dan penyimpanan file. Setiap layanan membutuhkan perangkat lunak server yang sesuai.
 
- **Client:** Komputer yang meminta dan menampilkan informasi dari server. Contohnya, browser digunakan untuk mengakses halaman web, sedangkan aplikasi email digunakan untuk membuka dan mengirim pesan.
 
Contoh layanan client-server:
 
| Layanan | Peran Server | Peran Client |
| :-- | :-- | :-- |
| **Email** | Menyimpan dan mengelola email | Mengakses email melalui aplikasi seperti Microsoft Outlook |
| **Web** | Menyediakan halaman web | Membuka halaman web melalui browser |
| **File** | Menyimpan dan mengelola file di satu tempat | Mengakses file menggunakan aplikasi seperti Windows File Explorer |
 
#### 2.1.3 Jaringan Peer-to-Peer (P2P)
 
Jaringan **Peer-to-Peer** (`P2P`) memungkinkan setiap komputer berperan sebagai client sekaligus server. Komputer dapat saling meminta dan menyediakan data atau layanan tanpa bergantung pada server khusus. Jaringan ini banyak digunakan di rumah dan usaha kecil.
 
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
 
Beberapa aplikasi P2P menggunakan sistem gabungan atau **hybrid**. Pertukaran sumber daya tetap dilakukan secara langsung antarperangkat, tetapi informasi lokasi sumber daya disimpan dalam direktori terpusat. Perangkat akan mengakses server indeks untuk menemukan lokasi data yang tersedia di perangkat lain.
 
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
 
**Infrastruktur jaringan** merupakan sistem yang menjadi dasar berlangsungnya komunikasi antarperangkat. Jalur pengiriman pesan bisa sesederhana satu kabel yang menghubungkan dua komputer atau berupa jaringan kompleks yang mencakup seluruh dunia.
 
Infrastruktur ini menyediakan jalur komunikasi yang stabil dan andal. Di dalamnya terdapat tiga kategori perangkat keras:
 
- **End devices:** Perangkat akhir yang mengirim atau menerima data.
- **Intermediate devices:** Perangkat perantara yang menghubungkan dan mengatur komunikasi antarperangkat.
- **Network media:** Media atau jalur yang digunakan untuk mengirimkan data, seperti kabel dan koneksi nirkabel.
 
![Komponen Jaringan](image/2.2.2%20network-components.svg)
 
Perangkat dan media jaringan merupakan bagian fisik atau hardware yang membentuk infrastruktur jaringan. Contohnya adalah laptop, PC, switch, router, wireless access point, serta kabel yang menghubungkan perangkat.
 
> Tidak semua komponen jaringan dapat dilihat secara langsung. Pada jaringan nirkabel, data dikirim melalui udara menggunakan gelombang radio atau inframerah.
 
Contoh komponen infrastruktur jaringan di rumah:
 
- Router atau modem.
- Laptop dan PC.
- Smartphone.
- Kabel Ethernet (jika digunakan).
- Wireless access point atau Wi-Fi.
 
#### 2.2.3 Perangkat Akhir (End Devices)
 
**End devices** atau **host** adalah perangkat yang menjadi penghubung antara pengguna dan jaringan komunikasi. Perangkat ini berfungsi sebagai sumber maupun tujuan pesan yang dikirim melalui jaringan.
 
Contoh end devices meliputi:
 
- **Komputer:** PC, laptop, workstation, file server, dan web server.
- Printer jaringan.
- **Perangkat komunikasi:** Telepon dan alat konferensi video.
- Kamera keamanan.
- **Perangkat mobile:** Smartphone, tablet, PDA, alat pembaca kartu debit/kredit nirkabel, dan pemindai barcode.
 
Setiap host memiliki alamat unik untuk membedakannya dari perangkat lain. Ketika mengirim pesan, host menggunakan alamat perangkat tujuan agar data dapat dikirim ke lokasi yang tepat.
 
![Rute Pengiriman Pesan](gif/2.2.3%20network-routes.gif)
 
### 2.3 ISP Connectivity Options
 
#### 2.3.1 ISP Services
 
**Internet Service Provider** (`ISP`) adalah penyedia layanan yang menghubungkan jaringan rumah atau perangkat pengguna ke internet. ISP dapat berasal dari penyedia TV kabel, telepon rumah, jaringan seluler, atau perusahaan yang menyewa infrastruktur jaringan milik perusahaan lain.
 
Selain menyediakan akses internet, beberapa ISP juga menawarkan layanan tambahan, seperti:
 
- Akun email.
- Penyimpanan data di jaringan.
- Hosting website.
- Pencadangan data otomatis dan layanan keamanan.
 
ISP berperan penting dalam menghubungkan pengguna di seluruh dunia. Setiap ISP terhubung dengan ISP lainnya sehingga membentuk jaringan global. Hubungan tersebut tersusun secara bertingkat agar lalu lintas data dapat melewati jalur yang efisien dari sumber menuju tujuan.
 
Jaringan utama yang menghubungkan berbagai ISP disebut **internet backbone**. Jaringan ini menyediakan jalur data berkecepatan tinggi antarwilayah dan kota besar di berbagai negara. Media utama yang digunakan adalah kabel serat optik (fiber-optic cable), yang dipasang di bawah tanah maupun di dasar laut untuk menghubungkan kota, negara, dan benua.
 
![Layanan ISP](image/2.3.1%20isp-services.svg)
 
#### 2.3.2 Koneksi ISP
 
Jaringan antar-ISP yang membentuk tulang punggung internet terdiri dari kabel serat optik, switch, dan router berkapasitas tinggi. Perangkat tersebut mengatur aliran informasi dari sumber menuju tujuan. Namun, pengguna rumahan biasanya tidak perlu memahami infrastruktur yang lebih luas karena proses menghubungkan jaringan rumah ke ISP cukup sederhana.
 
Ada dua pilihan koneksi:
 
1. **Menggunakan modem secara langsung:** Komputer dihubungkan langsung ke ISP melalui modem. Cara ini tidak disarankan karena komputer tidak mendapatkan perlindungan jaringan yang memadai saat terhubung ke internet.
 
2. **Menggunakan router:** Komputer dihubungkan ke ISP melalui router. Ini merupakan cara yang paling umum dan lebih aman. Router nirkabel terpadu biasanya memiliki:
 
    - Switch untuk menghubungkan perangkat menggunakan kabel.
    - Wireless Access Point (AP) untuk menghubungkan perangkat tanpa kabel.
    - Layanan IP addressing untuk memberikan alamat IP kepada perangkat.
    - Fitur keamanan untuk melindungi perangkat di dalam jaringan.
 
![Koneksi ke ISP](image/2.3.2%20isp-connection.svg)
 
#### 2.3.3 Koneksi Kabel dan DSL
 
Sebagian besar pengguna rumahan tidak menggunakan kabel serat optik untuk terhubung ke internet. Dua jenis koneksi yang umum digunakan adalah Cable dan DSL.
 
- **Cable:** Menggunakan kabel koaksial yang sama dengan layanan televisi kabel untuk mengirimkan data internet. Koneksi ini memiliki bandwidth tinggi dan selalu aktif (always-on). Modem khusus memisahkan sinyal internet dari sinyal lainnya, kemudian menyediakan koneksi Ethernet ke komputer atau jaringan lokal.
 
- **DSL (Digital Subscriber Line):** Menggunakan saluran telepon untuk menyediakan koneksi internet berkecepatan tinggi yang selalu aktif. Modem DSL memisahkan sinyal internet dari sinyal telepon dan menyediakan koneksi Ethernet. Saluran DSL dibagi menjadi tiga kanal:
 
  1. Kanal suara untuk melakukan panggilan telepon tanpa memutus koneksi internet.
  2. Kanal download untuk menerima data dari internet.
  3. Kanal upload untuk mengirim data ke internet, yang biasanya sedikit lebih lambat daripada download.
 
  Kecepatan DSL dipengaruhi oleh kualitas kabel telepon dan jarak pengguna dari pusat jaringan telepon. Semakin jauh jaraknya, biasanya semakin lambat koneksi internet yang diperoleh.
 
![Pilihan Akses Internet](image/2.3.3%20internet-access.svg)
 
#### 2.3.4 Pilihan Koneksi Internet Tambahan
 
Selain kabel dan DSL, pengguna rumahan memiliki beberapa pilihan koneksi internet lain, tergantung lokasi dan ketersediaan layanan.
 
- **Cellular:** Menggunakan jaringan seluler untuk mengakses internet. Koneksi ini cocok bagi pengguna yang sering berpindah tempat atau tinggal di wilayah yang belum memiliki jaringan internet kabel. Kecepatannya bergantung pada kemampuan perangkat dan menara seluler. Kekurangannya, penggunaan data biasanya dibatasi oleh paket operator dan dapat dikenakan biaya tambahan jika melebihi kuota.
 
- **Satellite:** Menggunakan antena parabola untuk terhubung ke satelit. Pilihan ini cocok untuk rumah atau kantor yang tidak terjangkau kabel dan DSL. Antena membutuhkan jalur pandang yang jelas ke satelit sehingga dapat terganggu oleh pepohonan atau penghalang lainnya. Biaya perangkat dan pemasangannya bisa cukup tinggi.
 
  ![Koneksi Satelit](image/2.3.4%20satellite-connection.svg)
 
- **Dial-up Telephone:** Menggunakan saluran telepon dan modem untuk menghubungkan pengguna ke ISP melalui nomor telepon akses. Biayanya relatif murah, tetapi kecepatan dan bandwidth-nya rendah sehingga kurang cocok untuk transfer data berukuran besar. Koneksi ini sebaiknya digunakan jika pilihan yang lebih cepat tidak tersedia.
 
- **Fiber-optic:** Di wilayah perkotaan, beberapa apartemen dan kantor kecil sudah terhubung langsung menggunakan kabel serat optik. Teknologi ini menawarkan bandwidth lebih tinggi dan dapat mendukung berbagai layanan, seperti internet, telepon, dan televisi.
 
> Pemilihan jenis koneksi bergantung pada kondisi geografis serta layanan yang tersedia dari penyedia internet di setiap wilayah.
 
[← Materi sebelumnya](#1-komunikasi-di-dunia-yang-terkoneksi) · [↑ Kembali ke Daftar Isi](#daftar-isi)