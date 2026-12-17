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
### 1. buat file dan Salin kode simple_chat.pybernama simple_chat.py.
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
  - Terminal 1 (Node A):
  <img src="images/02_pert_12.png" width="700"> <br>

  - Terminal 2 (Node B):
  <img src="images/03_pert_12.png" width="700"> <br>

  #### Pembahasan :
  Pada pengujian ini, program simple_chat.py dijalankan secara bersamaan pada dua jendela terminal terpisah untuk mensimulasikan dua node dalam jaringan P2P. Terminal 1 berperan sebagai Node A dengan port lokal 5001 yang terhubung ke target localhost:5002, sedangkan Terminal 2 berperan sebagai Node B dengan port lokal 5002 yang terhubung ke target localhost:5001. Setelah kedua node berhasil terhubung sebagai client sekaligus server, komunikasi dua arah berlangsung secara langsung (real-time). Pesan "Halo Ismi!" yang dikirim dari Node A langsung diterima dan ditampilkan oleh Node B sebagai [Peer]: Halo Ismi!, begitu pula balasan "Iya saya di sini." dari Node B berhasil diterima oleh Node A. Hal ini membuktikan bahwa konsep Peer-to-Peer berjalan dengan baik karena kedua node dapat mengirim dan menerima pesan tanpa memerlukan server pusat sebagai perantara. Ohiya, pada hasil output: teks <_io.TextIOWrapper name='<stderr>'...> muncul karena penulisan print(sys.stderr, ...) pada kode modul seharusnya menggunakan parameter file=sys.stderr, tetapi secara fungsi komunikasi chat tetap berjalan dengan sukses.

### 3. Tugas Pertanyaan :
1. Jelaskan bagian dalam program tersebut yang digunakan untuk:
#### a. Membuka port yang akan menerima dan mengirim pesan
#### b. Menerima pesan
#### c. Menerima pesan

