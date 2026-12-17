# PRAKTIKUM MINGGU 11

Nama : Dwi Ismi Andriani <br>
Nim : 255410012 <br>
Kelas : Informatika - 1 <br>

Laporan praktikum ke - 11 <br>
Topik : Sistem Terdesentralisasi, Blockchain dan Web 3.0 <br>

# TUJUAN

1. Memahami konsep dasar sistem terdesentralisasi, teknologi blockchain, serta keterkaitannya dengan evolusi Web 3.0.
2. Memahami cara kerja kriptografi hashing (SHA-256) dan mekanisme pembentukan rantai blok (blockchain) melalui simulasi program berbasis Python (UtdiBlockchain).
3. Mengenal jenis-jenis jaringan blockchain (public, private, dan consortium) serta mengonfigurasi lingkungan pengembangan pada jaringan Ethereum menggunakan wallet MetaMask dan testnet Sepolia.

# DASAR TEORI

Sistem terdesentralisasi merupakan arsitektur komputasi yang mendelegasikan kontrol serta pengambilan keputusan ke sekumpulan node yang saling terhubung, sehingga tidak bergantung pada satu otoritas pusat tunggal. Konsep arsitektur ini menjadi fondasi bagi Web 3.0, yakni visi generasi ketiga internet yang menekankan transparansi serta kendali penuh pengguna atas data pribadinya—berbeda dengan Web 2.0 yang terpusat pada platform milik perusahaan teknologi besar. Untuk merealisasikan sistem terdesentralisasi dalam ekosistem Web 3.0, salah satu teknologi utama yang digunakan adalah blockchain (di samping teknologi lain seperti jaringan peer-to-peer dan Holochain).<br>

Secara teknis, blockchain bekerja dengan menyusun sekumpulan blok data yang saling terhubung dan dikunci menggunakan fungsi kriptografi hash. Hash merupakan representasi string heksadesimal unik dengan panjang tetap yang dihasilkan oleh algoritma tertentu (seperti SHA-256) dari suatu input data. Setiap blok di dalam rantai umumnya memuat indeks, timestamp, data transaksi, nilai nonce (number used only once), serta menyimpan nilai hash dari blok sebelumnya (previous hash), dimulai dari blok pertama yang disebut Genesis Block. Keterkaitan nilai hash antarblok ini menjamin integritas data karena perubahan sekecil apa pun pada satu blok akan mengubah hash-nya dan memutus validitas rantai blok berikutnya. <br>

Berdasarkan hak akses jaringannya, blockchain terbagi menjadi tiga tipe utama: public blockchain (terbuka bagi siapa saja secara global), private blockchain (terbatas pada jaringan lokal tertentu), dan consortium blockchain (terbatas bagi beberapa organisasi yang diberi izin). Ethereum merupakan salah satu implementasi public blockchain yang mendukung pengembangan aplikasi terdesentralisasi dan smart contract. Untuk berinteraksi dengan jaringan Ethereum, pengguna memerlukan dompet kripto (wallet) seperti MetaMask untuk mengelola akun dan kunci kriptografi, serta dapat memanfaatkan jaringan uji coba (testnet) seperti Sepolia beserta faucet guna melakukan pengujian transaksi tanpa menggunakan aset finansial nyata.

# PRAKTIK

## 1. Tahap 1: Persiapan Direktori Kerja

<img src="images/01_Pert-11.png" width="700"> <br>

#### Pembahasan : <br>
Pada tahap persiapan direktori kerja, seluruh file praktikum Modul 11 diorganisasikan ke dalam direktori 11/ yang telah tersedia di dalam struktur repositori utama praktikum (PRAK-DIS-DEC). Sebelum menjalankan skrip maupun membuat kode program baru, terminal diarahkan langsung ke direktori tersebut menggunakan perintah cd 11 (berlaku sama pada terminal Ubuntu maupun PowerShell). Langkah ini bertujuan untuk memisahkan berkas kode sumber Python (CoreBlockchain.py, UtdiBlockchain.py, dan blockchain_demo_01.py) serta dokumentasi laporan (README.md) dari modul-modul praktikum lainnya agar manajemen berkas dan pelacakan versi (version control) melalui Git tetap terstruktur rapi.

## 2. Tahap 2: Praktik Hashing SHA-256 (Tugas 1)

<img src="images/02_Pert-11.png" width="700"> <br>

#### Pembahasan :

Pada tahap ini dilakukan pengujian fungsi kriptografi hashing menggunakan modul bawaan Python hashlib dengan algoritma SHA-256 melalui mode interaktif Python (py) pada direktori 11. Setiap string teks terlebih dahulu diubah ke format byte menggunakan encode('utf-8'), diproses dengan hashlib.sha256(), dan dikonversi menjadi representasi string heksadesimal melalui metode hexdigest(). Pada percobaan pertama sempat terjadi kendala SyntaxError: '(' was never closed akibat tanda kurung tutup pada fungsi print() terakhir yang tertinggal saat pengetikan. Setelah sintaks diperbaiki dan dijalankan ulang, diperoleh hasil bahwa teks "UTDI" menghasilkan nilai hash e26d7d497c24e33ca2027102df133770c250847dd64280218fb7cb38a5127e64, sedangkan teks "Fakultas Teknologi Informasi" menghasilkan nilai hash 55763386b23c14645c89874760dd19a42023e7b67b080e4d0d142ac82ef608fa.<br>

#### Simpulan Hasil Hashing Tugas 1:

1.  Panjang Output Tetap (Fixed Length): Meskipun panjang teks input berbeda (4 karakter dan 28 karakter), algoritma SHA-256 selalu menghasilkan string hash heksadesimal dengan panjang tetap yakni 64 karakter (256 bit).
2.  Deterministik & Unik: Input yang sama persis akan selalu menghasilkan nilai hash yang identik di sistem mana pun, sedangkan perubahan karakter sekecil apa pun akan menghasilkan nilai hash yang sepenuhnya berbeda.
3.  Satu Arah (One-Way Function): Nilai hash bersifat satu arah sehingga tidak dapat dikembalikan ke bentuk teks aslinya, menjadikannya mekanisme yang efektif untuk mengunci dan menjaga integritas data pada blockchain.

## 3. Tahap 3: Membuat Simulasi UtdiBlockchain (Tugas 2)

### 1. Buat file pertama bernama CoreBlockchain.py:

<img src="images/03_Pert-11.png" width="700"> <br>

### 2. Buat file kedua bernama UtdiBlockchain.py:

<img src="images/04_Pert-11.png" width="700"> <br>

### 3. Buat file ketiga bernama blockchain_demo_01.py:

<img src="images/05_Pert-11.png" width="700"> <br>

### 4. Jalankan program demo melalui terminal:

<img src="images/06_Pert-11.png" width="700"> <br>

#### Pembahasan :

Pada tahap ini dibangun simulasi blockchain sederhana bernama UtdiBlockchain di dalam direktori 11/ yang terdiri dari tiga berkas program Python. Setelah mengeksekusi perintah py blockchain_demo_01.py, program menghasilkan tiga blok berurutan (Blok #0, Blok #1, dan Blok #2) yang membuktikan keterkaitan rantai kriptografi. Terlihat bahwa nilai Hash Sekarang milik Blok #0 (7d422cefa17b3248c7565b7c5b3b3c544148683dc7bb3228fc4e7e2bed4a568a) tersimpan identik sebagai Hash Sebelumnya pada Blok #1, dan nilai Hash Sekarang milik Blok #1 (d3874a1453465a9ca5aa5d42bf31da643bd87cf06987a94c6450cf8c777af7f4) menjadi Hash Sebelumnya pada Blok #2. Mekanisme penguncian berantai ini menjaga integritas data karena perubahan isi pada satu blok akan mengubah hash-nya dan memutus validitas seluruh blok setelahnya. <br>

#### Penjelasan Struktur Source Code Tugas 2:

- CoreBlockchain.py: Mendefinisikan cetak biru (class) satu unit blok yang menginisialisasi atribut indeks (idx), waktu pembuatan otomatis (timestamp), isi transaksi (data), referensi hash blok sebelumnya (previous_hash), nilai nonce (0), serta metode count_hash() untuk menggabungkan seluruh atribut tersebut menjadi string dan menghitung identitas SHA-256-nya.
- UtdiBlockchain.py: Mengelola struktur rantai blok dalam bentuk list (self.chain). Saat diinisialisasi, metode init_genesis_block() otomatis membuat blok pertama (indeks 0) dengan previous_hash bernilai "0", sedangkan metode add_block() berfungsi menambahkan blok baru yang selalu mengunci dirinya menggunakan nilai hash milik blok terakhir (self.chain[-1].hash).
- blockchain_demo_01.py: Berfungsi sebagai program utama untuk menguji simulasi dengan menginstansiasi objek UtdiBlockchain, menambahkan dua data transaksi transfer koin ke dalam rantai, lalu melakukan iterasi (looping) untuk mencetak detail indeks, data, Hash Sebelumnya, dan Hash Sekarang dari setiap blok.

## 4. Tahap 4: Konfigurasi MetaMask & Klaim Faucet Sepolia (Persiapan Smart Contract)

### 1. Instalasi Ekstensi MetaMask:

<img src="images/07_Pert-11.png" width="700"> <br>
<img src="images/08_Pert-11.png" width="700"> <br>
<img src="images/09_Pert-11.png" width="700"> <br>
<img src="images/10_Pert-11.png" width="700"> <br>
<img src="images/11_Pert-11.png" width="700"> <br>
<img src="images/12_Pert-11.png" width="700"> <br>

#### Pembahasan :

Untuk berinteraksi dengan jaringan Ethereum, dilakukan instalasi dompet kripto (wallet) MetaMask sebagai ekstensi pada peramban Google Chrome dengan mengakses situs resmi metamask.com dan memilih opsi Get MetaMask. Halaman kemudian diarahkan ke Chrome Web Store untuk menambahkan ekstensi resmi besutan Consensys Software Inc. melalui tombol Tambahkan ke Chrome. Setelah proses instalasi selesai, halaman onboarding ekstensi MetaMask terbuka dan dilanjutkan dengan memilih opsi Create a new wallet menggunakan metode Secret Recovery Phrase, pembuatan kata sandi lokal, serta penyimpanan frasa pemulihan guna membentuk akun Ethereum baru yang siap digunakan.

### 2. Mengaktifkan Jaringan Testnet Sepolia:

<img src="images/13_Pert-11.png" width="700"> <br>
<img src="images/14_Pert-11.png" width="700"> <br>
<img src="images/15_Pert-11.png" width="700"> <br>
<img src="images/17_Pert-11.png" width="700"> <br>

#### Pembahasan :

Untuk melakukan pengujian transaksi dan pengembangan smart contract tanpa menggunakan aset kripto bernilai nyata, jaringan pada MetaMask dialihkan ke lingkungan uji coba melalui menu Manage networks dengan mengaktifkan sakelar Show test networks hingga daftar jaringan testnet seperti Sepolia muncul. Pada konfigurasi jaringan Sepolia, parameter yang digunakan meliputi Default RPC URL Infura sepolia.infura.io, Chain ID 11155111, simbol mata uang SepoliaETH, serta Block explorer URL sepolia.etherscan.io. Setelah konfigurasi jaringan disimpan dan dipilih, dompet MetaMask siap menerima token uji coba melalui faucet dengan satuan saldo SepoliaETH.

### 3. Mengisi Saldo Uji Coba via Chainlink Faucet:

<img src="images/18_Pert-11.png" width="700"> <br>
<img src="images/19_Pert-11.png" width="700"> <br>

#### Pembahasan : 
 Untuk mengisi saldo dompet uji coba tanpa menggunakan aset finansial nyata, dilakukan permintaan token testnet melalui situs Chainlink Faucet ([https://faucets.chain.link](https://faucets.chain.link)). Pada halaman pemilihan faucet, sempat dipilih opsi Ethereum Sepolia (Drips 0.5 ETH) yang memerlukan syarat kepemilikan saldo minimal 1 LINK di jaringan Ethereum Mainnet, sehingga pilihan dialihkan ke opsi Ethereum Sepolia (Drips 25 LINK) yang tidak mensyaratkan saldo Mainnet. Setelah menghubungkan akun dompet MetaMask melalui Google Chrome dan menyetujui permintaan tanda tangan digital (Signature request), proses pengiriman berhasil dieksekusi dengan status Finished (Success) untuk 25 LINK pada jaringan Ethereum Sepolia dengan kode bukti transaksi (Transaction Hash) 0x71d3...9be9.

 #### Tugas 3 : 
 1. Menjelasan Istilah dalam Ekosistem Blockchain & Web 3.0
    - DApps (Decentralized Applications): Aplikasi yang berjalan di atas jaringan peer-to-peer terdesentralisasi (seperti blockchain Ethereum) menggunakan smart contract sebagai logika backend-nya, sehingga tidak dikendalikan oleh satu server atau otoritas pusat tunggal.
    - NFT (Non-Fungible Token): Aset kripto unik yang tersimpan di blockchain untuk merepresentasikan bukti kepemilikan dan keaslian atas barang digital maupun fisik tertentu (seperti karya seni, sertifikat, atau item gim) yang tidak dapat dipertukarkan secara setara satu sama lain.
    - DEX (Decentralized Exchange): Platform pertukaran aset kripto yang beroperasi secara otomatis tanpa perantara pihak ketiga melalui mekanisme smart contract dan liquidity pool, sehingga pengguna tetap memegang kendali penuh atas aset di dalam wallet pribadinya selama bertransaksi.
    - Tokenization: Proses mengubah hak kepemilikan atau nilai dari suatu aset dunia nyata (real-world assets seperti properti, saham, atau komoditas) maupun aset digital menjadi token kriptografi di atas jaringan blockchain agar lebih mudah dibagi, dilacak, dan diperdagangkan.
    - Stablecoins: Jenis mata uang kripto yang nilainya dirancang stabil dengan mematok (pegging) harganya terhadap aset cadangan yang stabil, seperti mata uang fiat (misalnya 1 USDT atau USDC bernilai setara 1 Dolar AS) maupun komoditas emas, guna mengurangi volatilitas harga.

2. Peranti Pengembangan (Development Tools) DApps di Ethereum

Jika akan membangun DApps di jaringan Ethereum, kombinasi peranti pengembangan (tech stack) yang digunakan meliputi Solidity, Hardhat (atau Foundry), Ethers.js / Web3.js, React.js / Next.js, serta MetaMask dengan jaringan uji coba Sepolia. Pemilihan peranti tersebut didasarkan pada alasan berikut:

- Solidity: Bahasa pemrograman utama berorientasi kontrak yang dirancang khusus untuk mengeksekusi smart contract pada Ethereum Virtual Machine (EVM), dengan dukungan dokumentasi serta pustaka keamanan standar industri seperti OpenZeppelin yang sangat matang.
- Hardhat: Kerangka kerja (framework) pengembangan Ethereum berbasis JavaScript/TypeScript yang memudahkan proses kompilasi, pengujian otomatis (unit testing), debugging pesan error secara detail, serta skrip deployment smart contract ke jaringan lokal maupun testnet seperti Sepolia.
- Ethers.js: Pustaka penghubung antara antarmuka aplikasi web (frontend) dengan blockchain Ethereum yang berukuran ringan, modular, serta memiliki dukungan tipe data yang kuat untuk membaca data on-chain maupun mengirim transaksi yang ditandatangani melalui MetaMask.
- React.js / Next.js & MetaMask: Memungkinkan pembangunan antarmuka pengguna modern yang terintegrasi mulus dengan ekstensi dompet MetaMask sebagai gerbang autentikasi akun dan penandatanganan transaksi pengguna di sisi klien.

# KESIMPULAN
Berdasarkan praktikum yang telah dilaksanakan, dapat disimpulkan bahwa sistem terdesentralisasi menghilangkan ketergantungan pada otoritas pusat melalui distribusi kontrol antar-node, yang direalisasikan dalam teknologi blockchain sebagai fondasi utama evolusi Web 3.0. Melalui simulasi program Python (UtdiBlockchain), terbukti bahwa algoritma kriptografi SHA-256 menghasilkan identitas hash heksadesimal unik berpanjang tetap yang mengunci setiap blok secara berantai terhadap blok sebelumnya demi menjamin keutuhan dan keamanan data. Selain itu, konfigurasi dompet MetaMask pada jaringan uji coba Sepolia beserta pengisian token melalui Chainlink Faucet berhasil menyediakan lingkungan simulasi transaksi jaringan public blockchain Ethereum yang aman sebagai persiapan tahap pengembangan smart contract dan DApps berikutnya.
