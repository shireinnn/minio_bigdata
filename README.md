**Menjalankan Minilab Ekosistem Big Data**


**Prasyarat**

  Sebelum menjalankan sistem, pastikan perangkat telah memenuhi kebutuhan berikut:
  - Python telah terinstal dan terkonfigurasi pada environment variable (PATH)
  - Docker dan Docker Compose telah terinstal dan berjalan dengan baik
  

**Langkah-Langkah Menjalankan Sistem**
1. Instalasi Library Python

    Tahap awal dilakukan dengan menginstal seluruh library yang dibutuhkan untuk proses ingestion data. Jalankan perintah berikut pada terminal:
    
    pip install pandas sqlalchemy psycopg2-binary openpyxl minio jupyter
    
    Library tersebut digunakan untuk:
    - pandas → pengolahan data dalam bentuk DataFrame
    - sqlalchemy → koneksi ke database PostgreSQL
    - minio → integrasi dengan object storage
    - jupyter → lingkungan eksekusi berbasis notebook

2. Menjalankan Container (PostgreSQL dan MinIO)

    Setelah dependency siap, jalankan container menggunakan Docker Compose:
    
    docker compose up -d
    
    Maka Docker akan:
    - Mengunduh image PostgreSQL dan MinIO
    - Membuat serta menjalankan container
    
    Untuk memastikan container berjalan dengan baik, lakukan validasi dengan perintah:
    
    docker ps
   
3. Menjalankan Jupyter Notebook
     Selanjutnya, jalankan Jupyter Notebook sebagai media untuk proses ingestion data:
  
     jupyter notebook
  
     Apabila browser tidak terbuka secara otomatis, maka akses Jupyter Notebook secara manual melalui URL yang ditampilkan pada terminal.

4. Proses Ingestion Data

   Proses ingestion dilakukan di dalam Jupyter Notebook menggunakan Python. Tahapan yang dilakukan meliputi:

    - Ingestion dari PostgreSQL
    - Mengambil data menggunakan query SQL
    - Memuat data ke dalam DataFrame menggunakan pandas
    - Mengonversi data ke format CSV
    - Mengunggah data ke MinIO
    - Ingestion dari File
    - Membaca file CSV menggunakan pandas
    - Membaca file XLSX menggunakan openpyxl
    - Mengunggah data ke MinIO
  
    Proses ini bertujuan untuk mengintegrasikan berbagai sumber data ke dalam satu penyimpanan terpusat (data lake).

5. Akses dan Validasi MinIO

    MinIO digunakan sebagai object storage untuk menyimpan hasil ingestion. Akses MinIO melalui browser:

    http://localhost:9001

    Data yang berhasil diunggah akan tersimpan dalam struktur berikut:

    raw/
   
     ├── rdbms/
   
     ├── csv/
   
     └── xlsx/
