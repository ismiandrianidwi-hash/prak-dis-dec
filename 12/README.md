# PRAKTIKUM MINGGU 12

Nama : Dwi Ismi Andriani <br>
Nim : 255410012 <br>
Kelas : Informatika - 1 <br>

Laporan praktikum ke - 12 <br>
Topik : Teknologi P2P (Peer-to-Peer)<br>

# TUJUAN
1. Memahami konsep dasar arsitektur jaringan Peer-to-Peer (P2P) di mana setiap node dapat berfungsi secara bersamaan sebagai client maupun server tanpa perantara server pusat.
2. Mengimplementasikan dan memahami cara kerja koneksi langsung serta pengiriman pesan antar node menggunakan socket TCP dan multithreading pada bahasa pemrograman Python.
3. Memahami konsep, mekanisme kerja, serta algoritma pencarian data terdesentralisasi menggunakan Distributed Hash Table (DHT) pada jaringan P2P.
4. Memahami cara kerja teknologi berbagi berkas (file sharing) BitTorrent dan mampu membaca serta menganalisis metadata dari file .torrent menggunakan program Python.

# DASAR TEORI
#### A. Teknologi Peer-to-Peer (P2P)
Teknologi Peer-to-Peer (P2P) adalah model arsitektur jaringan terdistribusi yang terdiri atas sekumpulan komputer atau perangkat (nodes) yang saling terhubung secara langsung tanpa adanya satu server pusat yang bertindak sebagai perantara. Karena tidak adanya server terpusat, setiap node dalam jaringan P2P memiliki peran ganda, yaitu dapat berfungsi sebagai client (meminta layanan atau mengirim data) sekaligus sebagai server (melayani permintaan atau menerima data). Beberapa contoh penerapan teknologi P2P dalam kehidupan sehari-hari antara lain sistem berbagi berkas (file sharing), aplikasi percakapan (chat), dan aplikasi permainan daring (games).

#### B. Koneksi Antar Nodes (Socket & Multithreading)
Untuk membangun komunikasi langsung antar node dalam jaringan P2P, diperlukan protokol komunikasi tingkat transport seperti Transmission Control Protocol (TCP) melalui antarmuka socket (AF_INET dan SOCK_STREAM). Agar sebuah node dapat mendengarkan koneksi masuk (berperan sebagai server) sekaligus mengirimkan pesan ke node lain (berperan sebagai client) secara bersamaan tanpa saling memblokir (blocking), digunakan teknik multithreading. Pada implementasinya, proses penerimaan pesan dijalankan pada thread terpisah (daemon thread) di background, sementara proses pengiriman pesan berjalan di thread utama.

#### C. Distributed Hash Table (DHT)
Distributed Hash Table (DHT) adalah mekanisme terdesentralisasi yang umum digunakan dalam teknologi P2P (seperti pada BitTorrent) untuk melakukan penyimpanan dan pencarian data tanpa memerlukan server terpusat yang menyimpan seluruh indeks data. Dalam sistem DHT:
- Setiap node dan setiap data (nama file) dipetakan ke dalam ruang identitas (identifier space) yang sama menggunakan fungsi hash kriptografi (seperti SHA-1).
- Seluruh node diurutkan berdasarkan nilai ID-nya membentuk sebuah topologi logis menyerupai lingkaran atau cincin (ring).
- Data akan disimpan pada dan dicari dari node terdekat (successor), yaitu node pertama yang memiliki ID lebih besar atau sama dengan nilai hash (key) dari data tersebut. Jika nilai key data lebih besar dari seluruh ID node yang ada, maka pencarian akan berputar kembali (wrap around) ke node dengan ID terkecil di awal lingkaran.

#### D. Teknologi BitTorrent dan Metadata .torrent
Torrent (BitTorrent) adalah salah satu protokol berbagi berkas (file sharing) P2P yang dirancang untuk mendistribusikan berkas berukuran besar secara cepat dan efisien langsung antar pengguna tanpa membebani satu server pusat. Ekosistem jaringan BitTorrent melibatkan beberapa komponen utama:
- File .torrent: Berkas kecil yang berisi metadata mengenai file yang akan dibagikan (seperti alamat URL Tracker, nama file, ukuran file, ukuran tiap potongan/piece, serta info hash SHA-1) dalam format Bencoding.
- Tracker: Server yang mencatat daftar alamat IP peer yang sedang mengunduh atau mengunggah file tertentu.
- Swarm: Sekumpulan peer yang sedang berpartisipasi dalam pertukaran suatu file yang sama.
- Seed: Peer yang sudah memiliki salinan file secara utuh dan hanya melakukan pengunggahan (upload) ke peer lain.
- Leech: Peer yang masih dalam proses mengunduh file (belum utuh), namun pada saat yang sama turut membagikan potongan file yang sudah dimilikinya kepada leech lain.

