# PRAKTIKUM MINGGU 10

Nama : Dwi Ismi Andriani <br>
Nim : 255410012 <br>
Kelas : Informatika - 1 <br>

Laporan praktikum ke - 10 <br>
Topik :Data Terdistribusi<br>

# TUJUAN
1. Memahami konsep dasar pengelolaan data terdistribusi untuk mencapai skalabilitas (scalability) dan ketersediaan tinggi (high availability).

2. Melakukan instalasi dan konfigurasi lingkungan sistem basis data terdistribusi menggunakan YugabyteDB pada sistem operasi Linux.

3. Membangun dan mengonfigurasi arsitektur klaster multi-node (3 node) secara lokal beserta pengaturan fault tolerance tingkat zona (availability zone).

4. Menganalisis mekanisme partisi data (sharding) melalui perbandingan antara Range Sharding dan Hash Sharding menggunakan analisis rencana eksekusi query (EXPLAIN ANALYZE).

#  DASAR TEORI
#### 1. Data Terdistribusi dan YugabyteDB
Data terdistribusi merupakan strategi pengelolaan basis data di mana data disebar dan direplikasi ke beberapa node atau server yang saling terhubung dalam jaringan. Pendekatan ini bertujuan untuk mengatasi keterbatasan kapasitas penyimpanan pada satu mesin tunggal sekaligus menjamin sistem tetap beroperasi apabila terjadi kegagalan pada salah satu titik (high availability). Salah satu implementasi modern dari basis data SQL terdistribusi (Distributed SQL) adalah YugabyteDB, yang menggabungkan kapabilitas transaksi relasional yang kompatibel dengan PostgreSQL (YSQL) serta skalabilitas horizontal layaknya sistem NoSQL (YCQL). Dalam siklus rilisnya, YugabyteDB menyediakan versi STS (Short-Term Support) yang berfokus pada pembaruan fitur terkini, serta versi LTS (Long-Term Support) yang mengutamakan stabilitas dan keamanan jangka panjang untuk kebutuhan produksi.

#### 2. Arsitektur Klaster, Replikasi, dan Fault Tolerance
Dalam arsitektur klaster terdistribusi, setiap node menjalankan layanan yang menyimpan sebagian data dan berkomunikasi untuk menjaga konsistensi klaster. Untuk mencegah kehilangan data akibat gangguan perangkat keras atau jaringan, diterapkan mekanisme Replication Factor (RF), yaitu jumlah salinan data yang disebar ke berbagai node dalam satu klaster. Penempatan data (data placement) dapat dikonfigurasi berdasarkan lokasi fisik maupun logis (region dan availability zone). Dengan mengatur parameter --fault_tolerance=zone pada klaster beranggotakan 3 node yang tersebar di 3 zona berbeda (Replication Factor = 3), sistem memiliki toleransi kesalahan sehingga klaster tetap dapat melayani operasi baca/tulis meskipun salah satu availability zone mengalami kegagalan.

#### 3. Partisi Data (Sharding)
Sharding adalah proses memecah tabel berukuran besar menjadi unit-unit penyimpanan logis yang lebih kecil dan terdistribusi ke berbagai node dalam klaster. Pada YugabyteDB, unit pecahan tabel ini disebut sebagai tablet. Pemetaan setiap baris data ke dalam tablet dilakukan secara deterministik berdasarkan nilai primary key sehingga sistem dapat menemukan lokasi data dengan cepat tanpa harus memindai seluruh klaster. Terdapat dua mekanisme utama dalam pembagian tablet:
- Range Sharding: Data disusun dan dipartisi secara berurutan berdasarkan rentang nilai primary key (misalnya PRIMARY KEY (id ASC)). Secara bawaan (default), tabel dengan range sharding hanya membentuk 1 tablet, namun dapat dipecah menjadi beberapa tablet secara eksplisit menggunakan klausa SPLIT AT VALUES. Mekanisme ini sangat optimal untuk query pencarian berbasis rentang nilai (range query seperti WHERE id > 2 AND id < 6), karena sistem hanya memindai baris yang berada pada rentang tablet terkait tanpa membaca keseluruhan tabel.
- Hash Sharding: Data didistribusikan secara merata ke seluruh tablet berdasarkan hasil komputasi fungsi hash dari nilai primary key (PRIMARY KEY (id HASH)). Metode ini sangat efektif untuk mencegah penumpukan beban baca/tulis pada satu node (hotspot) dan memberikan performa tinggi untuk pencarian titik tunggal (point lookup seperti WHERE id = 1). Namun, karena urutan nilai kunci diacak oleh fungsi hash, metode ini kurang efisien untuk range query sebab mesin basis data terpaksa melakukan pemindaian menyeluruh (Sequential Scan) terhadap seluruh baris di semua tablet untuk menyaring data yang sesuai.

# PRAKTIK
## 1. Unduh, Ekstraksi, dan Konfigurasi Lingkungan
### 1. Buat direktori kerja dan unduh YugabyteDB versi LTS:

```
S C:\Users\Asus\OneDrive\Desktop\prak-dis-dec\10> wsl -d Ubuntu
asus@LAPTOP-ET8TC1DC:/mnt/c/Users/Asus/OneDrive/Desktop/prak-dis-dec/10$ mkdir -p ~/master/dbms/yugabytedb ~/software/dbms
asus@LAPTOP-ET8TC1DC:/mnt/c/Users/Asus/OneDrive/Desktop/prak-dis-dec/10$ cd ~/master/dbms/yugabytedb
asus@LAPTOP-ET8TC1DC:~/master/dbms/yugabytedb$ wget https://software.yugabyte.com/releases/2025.2.3.0/yugabyte-2025.2.3.0-b149-linux-x86_64.tar.gz
--2026-12-08 10:21:36--  https://software.yugabyte.com/releases/2025.2.3.0/yugabyte-2025.2.3.0-b149-linux-x86_64.tar.gz
Resolving software.yugabyte.com (software.yugabyte.com)... 54.244.195.224, 34.213.189.139, 52.33.86.107
Connecting to software.yugabyte.com (software.yugabyte.com)|54.244.195.224|:443... connected.
HTTP request sent, awaiting response... 307 Temporary Redirect
Location: https://downloads.yugabyte.com/releases/2025.2.3.0/yugabyte-2025.2.3.0-b149-linux-x86_64.tar.gz [following]
--2026-12-08 10:21:37--  https://downloads.yugabyte.com/releases/2025.2.3.0/yugabyte-2025.2.3.0-b149-linux-x86_64.tar.gz
Resolving downloads.yugabyte.com (downloads.yugabyte.com)... 172.66.42.235, 172.66.41.21, 2606:4700:3108::ac42:2aeb, ...
Connecting to downloads.yugabyte.com (downloads.yugabyte.com)|172.66.42.235|:443... connected.
HTTP request sent, awaiting response... 200 OK
Length: 479131040 (457M) [binary/octet-stream]
Saving to: ‘yugabyte-2025.2.3.0-b149-linux-x86_64.tar.gz’

yugabyte-2025.2.3.0-b149-lin 100%[==============================================>] 456.93M  8.08MB/s    in 68s      

2026-12-08 10:22:46 (6.72 MB/s) - ‘yugabyte-2025.2.3.0-b149-linux-x86_64.tar.gz’ saved [479131040/479131040]
```

Pembahasan : <br>

Pada langkah ini, disiapkan struktur direktori kerja terlebih dahulu dengan membuat folder ~/master/dbms/yugabytedb sebagai tempat penyimpanan berkas mentah hasil unduhan, serta folder ~/software/dbms sebagai lokasi instalasi aplikasi. Setelah berpindah ke direktori unduhan, paket instalasi YugabyteDB diunduh langsung dari repositori resmi menggunakan perintah wget. Versi yang dipilih adalah v2025.2.3.0 (LTS / Long-Term Support) untuk menjamin stabilitas dan keandalan sistem dibandingkan versi STS (Short-Term Support) yang ditujukan untuk fitur terbaru. Proses ini menghasilkan berkas arsip terkompresi yugabyte-2025.2.3.0-b149-linux-x86_64.tar.gz berukuran 457 MB yang siap diekstrak pada tahap berikutnya.

### 2. Ekstrak dan pindahkan ke direktori target:

