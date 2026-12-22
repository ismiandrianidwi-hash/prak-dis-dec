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

# PRAKTIK
## 0. Persiapan Folder & Environment
1. buat virtual environment agar install library bcoding nanti rapi:

<img src="images/01_pert_12.png" width="700"> <br>

#### Pembahasan : 
Pada tahap persiapan ini, terminal Git Bash diarahkan ke direktori kerja Modul 12 menggunakan perintah cd 12 agar seluruh berkas praktikum dan konfigurasi tersimpan rapi di dalam folder khusus. Selanjutnya, dibuat sebuah lingkungan virtual Python (virtual environment) bernama .venv melalui perintah python -m venv .venv, lalu diaktifkan dengan source .venv/Scripts/activate. Keberhasilan aktivasi ditandai dengan munculnya label (.venv) pada baris prompt terminal, yang memastikan bahwa instalasi library tambahan seperti bcoding nantinya terisolasi secara rapi dan tidak mengganggu dependensi Python global maupun proyek dari modul lainnya.

## 1. Sub-topik 1: Koneksi Antar Nodes (simple_chat.py)
### 1. buat file dan Salin kode bernama simple_chat.py.
#### simple_chat.py.
```
import socket
import threading
import sys

def terima_pesan(port_saya):
    server_socket = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
    
    try:
        server_socket.bind(('0.0.0.0', port_saya))
        server_socket.listen(1)
        print(sys.stderr, f"\n[SERVER] Mendengarkan di port {port_saya}...")
        
        koneksi, alamat_peer = server_socket.accept()
        print(sys.stderr, f"\n[SERVER] Terhubung dengan peer: {alamat_peer}")
        
        while True:
            data = koneksi.recv(1024)
            if not data:
                print(sys.stderr, "\n[SERVER] Peer memutuskan koneksi.")
                break
            print(f"\n[Peer]: {data.decode('utf-8')}")
            
    except Exception as e:
        print(sys.stderr, f"[SERVER] Error: {e}")
    finally:
        server_socket.close()

def kirim_pesan(ip_tujuan, port_tujuan):
    client_socket = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
    
    print(sys.stderr, f"[CLIENT] Mencoba terhubung ke {ip_tujuan}:{port_tujuan}...")
    try:
        client_socket.connect((ip_tujuan, port_tujuan))
        print(sys.stderr, "[CLIENT] Sukses terhubung!")
        
        print("Silakan ketik pesan dan tekan Enter (Ketik 'keluar' untuk berhenti):")
        while True:
            pesan = input()
            if pesan.lower() == 'keluar':
                break
            client_socket.sendall(pesan.encode('utf-8'))
            
    except Exception as e:
        print(sys.stderr, f"[CLIENT] Gagal terhubung atau mengirim pesan: {e}")
    finally:
        client_socket.close()

if __name__ == "__main__":
    print("=== Praktikum Modul 12 - Sub 01 ===")
    
    port_lokal = int(input("Masukkan PORT LOKAL untuk server Anda (contoh: 5001): "))
    
    thread_server = threading.Thread(target=terima_pesan, args=(port_lokal,))
    thread_server.daemon = True 
    thread_server.start()
    
    import time
    time.sleep(1)
    
    print("\n--- Konfigurasi Hubungan ke Peer Lain ---")
    ip_target = input("Masukkan IP TARGET (Peer tujuan, contoh: 192.168.1.10 atau localhost): ")
    port_target = int(input("Masukkan PORT TARGET (Port server peer tujuan): "))
    
    kirim_pesan(ip_target, port_target)
    
    print("\nProgram Selesai.")
```

#### Pembahasan :
Program simple_chat.py mengimplementasikan komunikasi chat dua arah secara langsung antar node (P2P) menggunakan socket TCP (socket.AF_INET, socket.SOCK_STREAM) dan multithreading pada Python. Saat dijalankan, program meminta pengguna memasukkan port_lokal lalu menjalankan fungsi terima_pesan di dalam thread terpisah (daemon thread) agar node dapat berfungsi sebagai server yang mendengarkan koneksi masuk pada alamat 0.0.0.0 dan menerima pesan secara real-time di latar belakang tanpa mengganggu input pengguna. Setelah jeda singkat satu detik, thread utama meminta alamat IP dan port tujuan untuk menjalankan fungsi kirim_pesan sebagai client yang terhubung ke peer lain. Setiap pesan yang diketik di-encode ke format UTF-8 lalu dikirim melalui sendall(), sedangkan pesan yang masuk di sisi penerima di-decode dan ditampilkan di layar secara bersamaan hingga pengguna mengetik 'keluar' untuk menutup koneksi.   

### 2. Pengujian Komunikasi Chat Antar Node (Node A dan Node B)
  - Terminal 1 (Node A):<br>
  <img src="images/02_pert_12.png" width="700"> <br>

  - Terminal 2 (Node B):<br>
  <img src="images/03_pert_12.png" width="700"> <br>

  #### Pembahasan :
  Pada pengujian ini, program simple_chat.py dijalankan secara bersamaan pada dua jendela terminal terpisah untuk mensimulasikan dua node dalam jaringan P2P. Terminal 1 berperan sebagai Node A dengan port lokal 5001 yang terhubung ke target localhost:5002, sedangkan Terminal 2 berperan sebagai Node B dengan port lokal 5002 yang terhubung ke target localhost:5001. Setelah kedua node berhasil terhubung sebagai client sekaligus server, komunikasi dua arah berlangsung secara langsung (real-time). Pesan "Halo Ismi!" yang dikirim dari Node A langsung diterima dan ditampilkan oleh Node B sebagai [Peer]: Halo Ismi!, begitu pula balasan "Iya saya di sini." dari Node B berhasil diterima oleh Node A. Hal ini membuktikan bahwa konsep Peer-to-Peer berjalan dengan baik karena kedua node dapat mengirim dan menerima pesan tanpa memerlukan server pusat sebagai perantara. Ohiya, pada hasil output: teks <_io.TextIOWrapper name='<stderr>'...> muncul karena penulisan print(sys.stderr, ...) pada kode modul seharusnya menggunakan parameter file=sys.stderr, tetapi secara fungsi komunikasi chat tetap berjalan dengan sukses.

### 3. Tugas Pertanyaan :
1. Jelaskan bagian dalam program tersebut yang digunakan untuk:
#### a. Membuka port yang akan menerima dan mengirim pesan
#### Jawaban :
Program membuat objek socket TCP berbasis IPv4 (socket.AF_INET dan socket.SOCK_STREAM) untuk kedua peran. Pada sisi server (penerima), socket diikat ke semua antarmuka jaringan lokal pada nomor port pilihan pengguna menggunakan perintah bind(('0.0.0.0', port_saya)), lalu diaktifkan untuk mendengarkan koneksi masuk melalui listen(1). Sementara itu, pada sisi client (pengirim), program membuat socket baru dan langsung membuka koneksi menuju alamat IP serta port server milik peer tujuan menggunakan perintah connect((ip_tujuan, port_tujuan)).

#### b. Menerima pesan
#### Jawaban :
Proses penerimaan pesan ditangani oleh fungsi terima_pesan(port_saya) yang dijalankan pada thread terpisah (daemon thread) agar berjalan di latar belakang tanpa mengganggu input pengguna. Fungsi ini menerima koneksi yang masuk dengan server_socket.accept(), kemudian di dalam perulangan while True terus membaca data yang dikirim peer melalui koneksi.recv(1024) dengan batas maksimal 1024 byte. Jika data berhasil diterima, data biner tersebut diterjemahkan kembali menjadi teks menggunakan decode('utf-8') dan langsung ditampilkan di layar dengan label [Peer]:.

#### c. Menerima pesan
#### Jawaban :
Proses pengiriman pesan ditangani oleh fungsi kirim_pesan(ip_tujuan, port_tujuan) yang berjalan pada thread utama. Di dalam perulangan while True, program membaca teks yang diketik pengguna melalui input(). Selama pengguna tidak mengetik 'keluar', teks tersebut diubah dari format string menjadi biner menggunakan encode('utf-8'), lalu dikirim seluruhnya ke peer tujuan melalui perintah client_socket.sendall().

## 2. Sub-topik 2: DHT (dht.py)
### 1. Buat file baru Salin kode bernama dht.py
<img src="images/04_pert_12.png" width="700"> <br>

```
import hashlib

def hitung_hash_8bit(teks):
    sha1 = hashlib.sha1(teks.encode('utf-8')).hexdigest()
    return int(sha1[-2:], 16)

class NodeP2P:
    def __init__(self, nama_node):
        self.nama = nama_node
        self.id = hitung_hash_8bit(nama_node)
        self.penyimpanan_lokal = {} 
        print(f"Node '{self.nama}' berhasil dibuat dengan ID: {self.id}")

class LingkaranDHT:
    def __init__(self):
        self.daftar_node = []

    def tambah_node(self, node):
        self.daftar_node.append(node)
        self.daftar_node.sort(key=lambda x: x.id)

    def cari_node_terdekat(self, key_data):
        for node in self.daftar_node:
            if node.id >= key_data:
                return node
        return self.daftar_node[0]

    def simpan_data(self, nama_file, isi_konten):
        key_data = hitung_hash_8bit(nama_file)
        node_target = self.cari_node_terdekat(key_data)
        
        node_target.penyimpanan_lokal[key_data] = (nama_file, isi_konten)
        print(f"[SIMPAN] File '{nama_file}' (Key ID: {key_data}) disimpan di Node '{node_target.nama}' (Node ID: {node_target.id})")

    def cari_data(self, nama_file):
        key_data = hitung_hash_8bit(nama_file)
        node_target = self.cari_node_terdekat(key_data)
        
        print(f"\n[PENCARIAN] Mencari file '{nama_file}' dengan Key ID: {key_data}...")
        print(f"[ROUTING] Request diarahkan ke Node terdekat: '{node_target.nama}' (Node ID: {node_target.id})")
        
        if key_data in node_target.penyimpanan_lokal:
            nama, konten = node_target.penyimpanan_lokal[key_data]
            print(f"[SUKSES] Data ditemukan! Isi konten: '{konten}'")
        else:
            print("[GAGAL] Data tidak ditemukan di jaringan.")

if __name__ == "__main__":
    print("=== Praktikum Modul 12 - Teknologi P2P - Simulasi Distributed Hash Table (DHT) ===")
    
    dht = LingkaranDHT()
    
    node_a = NodeP2P("Node A")
    node_b = NodeP2P("Node B")
    node_c = NodeP2P("Node C")
    
    dht.tambah_node(node_a)
    dht.tambah_node(node_b)
    dht.tambah_node(node_c)
    
    print("\nUrutan Node dalam Lingkaran DHT (Ring):")
    for n in dht.daftar_node:
        print(f" -> Node ID: {n.id} ({n.nama})")
        
    dht.simpan_data("tugas_jaringan.pdf", "Konten: Laporan Praktikum Modul 1")
    dht.simpan_data("foto_makrab.jpg", "Konten: Data biner gambar makrab angkatan")
    dht.simpan_data("source_code.py", "Konten: print('Hello P2P')")
    
    dht.cari_data("tugas_jaringan.pdf")
    dht.cari_data("source_code.py")
    dht.cari_data("praktikum.py")
```
#### Pembahasan :
Program dht.py yang disimpan di dalam direktori src/02 mensimulasikan cara kerja Distributed Hash Table (DHT) untuk menyimpan dan mencari data secara terdesentralisasi pada jaringan Peer-to-Peer (P2P). Setiap node (Node A, Node B, Node C) maupun nama berkas dipetakan menjadi nilai ID numerik 8-bit (0–255) melalui fungsi hitung_hash_8bit() yang memanfaatkan dua digit heksadesimal terakhir dari hasil hash SHA-1. Selanjutnya, kelas LingkaranDHT mengurutkan seluruh node berdasarkan nilai ID-nya untuk membentuk topologi cincin (ring). Ketika metode simpan_data() atau cari_data() dipanggil, program menghitung Key ID dari nama berkas lalu memanggil cari_node_terdekat() guna mengarahkan permintaan ke node pertama yang memiliki ID lebih besar atau sama dengan Key ID tersebut (atau kembali ke node pertama di awal cincin jika tidak ada yang lebih besar). Hasil pengujian nantinya akan menampilkan [SUKSES] untuk berkas yang telah tersimpan di node target (tugas_jaringan.pdf dan source_code.py), serta [GAGAL] untuk berkas yang belum pernah disimpan (praktikum.py).

### 2. Menjalankan program di terminal
 
 <img src="images/05_pert_12.png" width="700"> <br>

 #### Jawaban Soal 2 dan Pembahasan :

 1. Penjelasan Singkat Program dht.py

 Program dht.py mensimulasikan mekanisme penyimpanan dan pencarian data secara terdesentralisasi pada jaringan Peer-to-Peer (P2P) menggunakan Distributed Hash Table (DHT) dengan topologi cincin (ring). Program ini bekerja dengan mengubah nama setiap node dan nama setiap berkas menjadi angka ID 8-bit (rentang 0–255) menggunakan fungsi hash SHA-1. Seluruh node yang terdaftar diurutkan berdasarkan nilai ID-nya dari yang terkecil ke yang terbesar. Saat menyimpan atau mencari berkas, program tidak bertanya ke server pusat, melainkan langsung menghitung Key ID dari nama berkas tersebut dan mengarahkan permintaan ke node penanggung jawab yang memiliki ID terdekat ($\ge$ Key ID).

 2. Cara Kerja DHT dalam Pencarian Data dan Algoritmanya

 ####  Cara Kerja Pencarian Data

Pada DHT, setiap node bertanggung jawab atas rentang ID tertentu. Karena fungsi hash bersifat konsisten (deterministic), setiap kali suatu node ingin mencari berkas tertentu, ia tidak perlu menanyakan ke seluruh node di jaringan. Ia cukup menghitung nilai hash (Key ID) dari nama berkas yang dicari, lalu membandingkannya dengan daftar ID node yang ada di dalam cincin DHT. Permintaan pencarian (routing) akan langsung diarahkan ke node pertama yang memiliki ID lebih besar atau sama dengan Key ID berkas tersebut (successor). Jika Key ID lebih besar dari ID semua node yang ada, pencarian otomatis berputar kembali (wrap around) ke node dengan ID terkecil di awal cincin.

#### Algoritma Pencarian Data pada DHT
1. Mulai.

2. Input nama berkas yang akan dicari (nama_file).

3. Hitung Hash: Ubah nama_file menjadi nilai hash SHA-1, ambil 2 digit heksadesimal terakhirnya, lalu konversi ke bilangan desimal 8-bit (0–255) sebagai key_data.

4. Cari Node Terdekat (cari_node_terdekat):
    - Telusuri seluruh node di dalam daftar_node (yang sudah terurut menaik berdasarkan node.id).
    - Jika ditemukan node.id >= key_data, tetapkan node tersebut sebagai node_target dan hentikan penelusuran.
    - Jika tidak ada node yang memenuhi syarat tersebut (nilai key_data lebih besar dari semua node.id), tetapkan node pertama (daftar_node[0]) sebagai node_target.

5. Routing & Pengecekan Data: Arahkan permintaan pencarian ke node_target, lalu periksa apakah key_data terdapat di dalam penyimpanan lokal (penyimpanan_lokal) milik node_target:
    - Jika ada: Tampilkan pesan [SUKSES] beserta nama dan isi konten data.
    - Jika tidak ada: Tampilkan pesan [GAGAL] Data tidak ditemukan di jaringan.

6. Selesai.

## 3. Sub-topik 3 : Torrent (read_torrent.py)

### 1. Install library bcoding:

  <img src="images/06_pert_12.png" width="700"> <br>

#### Pembahasan : 
Dilakukan instalasi library bcoding menggunakan perintah uv pip install bcoding melalui terminal Git Bash. Proses instalasi berjalan dengan cepat ke dalam lingkungan virtual Python 3.15.0 yang berada di direktori 12\.venv, ditandai dengan keberhasilan pemasangan paket bcoding==1.5 dalam waktu 44 ms. Library ini diperlukan agar program read_torrent.py nantinya dapat melakukan proses decode dan encode format Bencoding untuk membaca metadata yang tersimpan di dalam berkas .torrent.

### 2. Unduh file .torrent:

  <img src="images/07_pert_12.png" width="700"> <br>

  <img src="images/08_pert_12.png" width="700"> <br>

#### Pembahasan :
Berkas FreeBSD-15.2-RELEASE-amd64-bootonly.iso.torrent yang diunduh dari situs FOSS Torrents ditempatkan di dalam direktori 12/src/03, sejajar dengan skrip read_torrent.py. Berkas .torrent ini berukuran kecil karena hanya menyimpan metadata mengenai berkas utama dalam format biner Bencoding, bukan keseluruhan file ISO. Oleh sebab itu, ketika dibuka secara langsung di editor teks, yang terlihat hanya teks terstruktur pada bagian awal (seperti alamat tracker) diikuti oleh karakter biner acak pada bagian pieces yang berisi kumpulan hash SHA-1 mentah dari setiap potongan berkas.

### 3. Buat dan jalankan read_torrent.py (versi awal sesuai modul):

  <img src="images/09_pert_12.png" width="700"> <br>

#### Pembahasan :
Pada tahap ini, berkas FreeBSD-15.2-RELEASE-amd64-bootonly.iso.torrent dan skrip read_torrent.py ditempatkan sejajar di dalam direktori 12/src/03. Berkas .torrent tersebut menyimpan metadata dalam format biner Bencoding, sehingga ketika dibuka langsung di editor teks hanya menampilkan teks terstruktur di bagian awal (seperti alamat tracker) diikuti karakter biner acak pada bagian pieces yang berisi kumpulan hash SHA-1 mentah. Program read_torrent.py kemudian memanfaatkan pustaka bcoding untuk melakukan decode isi berkas .torrent agar dapat dibaca dengan mudah. Saat dijalankan menggunakan lingkungan virtual Python melalui PowerShell (..\..\.venv\Scripts\python.exe read_torrent.py), program berhasil mengekstrak metadata utama berupa alamat Tracker (udp://[fosstorrents.com:6969/announce](https://fosstorrents.com:6969/announce)), nama berkas asli (FreeBSD-15.2-RELEASE-amd64-bootonly.iso), ukuran berkas sebesar 551546880 bytes, serta ukuran tiap potongan (piece) sebesar 262144 bytes (256 KB). Selain itu, program menghitung ulang nilai Info Hash SHA-1 (a80d47c05da4a75019143b76b1f3ce288345e8e2) dari kamus info yang di-bencode sebagai identitas unik torrent di jaringan P2P, serta membagi panjang data pieces (42.080 byte) dengan 20 byte (ukuran satu hash SHA-1) sehingga diperoleh total 2104 potongan berkas.

### 4. Modifikasi read_torrent.py (Tugas nomor 3):

```
import bcoding
import hashlib
import sys

def baca_metadata_torrent(path_file_torrent):
    print(f"=== ANALISIS METADATA TORRENT: {path_file_torrent} ===")
    try:
        with open(path_file_torrent, 'rb') as f:
            data_torrent = bcoding.bdecode(f)

        print(f"[TRACKER URL]  : {data_torrent.get('announce')}")
        info = data_torrent.get('info')
        if info:
            print(f"[NAMA FILE]    : {info.get('name')}")
            print(f"[UKURAN FILE]  : {info.get('length')} bytes")
            print(f"[UKURAN PIECE] : {info.get('piece length')} bytes")

            info_bencoded = bcoding.bencode(info)
            info_hash = hashlib.sha1(info_bencoded).hexdigest()
            print(f"[INFO HASH]    : {info_hash}")

            jumlah_pieces = len(info.get('pieces')) // 20
            print(f"[TOTAL PIECES] : {jumlah_pieces} potongan")
    except FileNotFoundError:
        print("Gagal: File .torrent tidak ditemukan. Pastikan path benar.")
    except Exception as e:
        print(f"Error saat membaca torrent: {e}")

if __name__ == "__main__":
    if len(sys.argv) < 2:
        print("Penggunaan: python read_torrent.py <namafile.torrent>")
    else:
        nama_file = sys.argv[1]
        baca_metadata_torrent(nama_file)
```
#### Output :

  <img src="images/10_pert_12.png" width="700"> <br>

#### Pembahasan :
Program read_torrent.py telah dimodifikasi agar lebih fleksibel dengan menambahkan modul sys dan memanfaatkan sys.argv[1] untuk menerima nama berkas .torrent secara dinamis melalui argumen baris perintah (command-line argument). Sebelumnya, nama berkas dikunci (hardcode) langsung di dalam skrip sehingga kurang praktis apabila ingin menganalisis berkas .torrent yang berbeda. Setelah ditambahkan validasi panjang argumen (len(sys.argv) < 2) untuk mencegah error ketika pengguna lupa memasukkan nama berkas, program diuji kembali melalui PowerShell dengan menjalankan ..\..\.venv\Scripts\python.exe read_torrent.py FreeBSD-15.2-RELEASE-amd64-bootonly.iso.torrent. Hasil pengujian menunjukkan program berhasil membaca dan menampilkan metadata lengkap secara akurat, mulai dari alamat Tracker (udp://[fosstorrents.com:6969/announce](https://fosstorrents.com:6969/announce)), nama berkas, ukuran berkas (551546880 bytes), ukuran piece (262144 bytes), Info Hash (a80d47c05da4a75019143b76b1f3ce288345e8e2), hingga total 2104 potongan tanpa perlu mengubah kode sumber lagi.

# KESIMPULAN :
Berdasarkan seluruh rangkaian praktikum Modul 12 mengenai Teknologi Peer-to-Peer (P2P) yang telah dilakukan, dapat disimpulkan bahwa arsitektur P2P mampu mendukung komunikasi, penyimpanan, serta distribusi data secara terdesentralisasi tanpa bergantung pada satu server pusat. Pada implementasi simple_chat.py, setiap node dapat bertindak sekaligus sebagai pengirim dan penerima pesan melalui komunikasi socket. Selanjutnya, simulasi dht.py membuktikan bahwa Distributed Hash Table (DHT) bertopologi cincin (ring) menggunakan fungsi hash SHA-1 8-bit efektif dalam memetakan dan mengarahkan pencarian data secara langsung ke node target terdekat berdasarkan nilai Key ID. Terakhir, analisis metadata pada berkas .torrent menggunakan pustaka bcoding pada read_torrent.py menunjukkan bagaimana sistem BitTorrent menyimpan informasi penting—seperti alamat tracker, ukuran berkas, ukuran dan jumlah potongan (pieces), serta Info Hash—dalam format biner Bencoding. Penambahan dukungan argumen baris perintah (sys.argv) juga membuat skrip read_torrent.py menjadi lebih fleksibel karena dapat menganalisis berbagai berkas .torrent langsung melalui terminal tanpa perlu mengubah kode sumber.







