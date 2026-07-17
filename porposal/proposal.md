# MAPID WEBGIS COMPETITION 2026
## MASS TRANSPORTATION EDITION
## DOKUMEN PROPOSAL PENGEMBANGAN APLIKASI

![logo.png](logo.png)

# CROWDPARK AI
## Predictive Parking Advisor for Mass Transit Hubs
## WebGIS untuk Memperkirakan Ketersediaan Parkir di Sekitar Simpul Transportasi Massal

**Disusun oleh:**  
**Kelompok: CrowdPark**

- **Januarsyah Akbar**
- **Muhammad Fatih Al Fawwaz**
- **Nasauramecca Nour Haqqanshah Shodiqin**
- **Muhammad Abel Abhinaya Riananto**
- **Naila Zidna Ilma**

**UNIVERSITAS GADJAH MADA**  
**Yogyakarta**  
**2026**

---

# Ringkasan eksekutif

Pengguna transportasi massal yang membawa kendaraan pribadi sering tidak mengetahui apakah area parkir di stasiun masih tersedia ketika mereka tiba. Ketidakpastian ini membuat pengguna berputar mencari tempat parkir, terlambat melanjutkan perjalanan, atau memarkir kendaraan di lokasi yang tidak semestinya. Informasi lokasi parkir yang tersedia saat ini juga umumnya bersifat statis dan tidak menunjukkan pola keterisian menurut jam dan hari.

CrowdPark AI diusulkan sebagai WebGIS yang membantu pengguna merencanakan parkir sebelum menuju stasiun. Peta menampilkan lokasi parkir, kapasitas, status pembaruan terakhir, estimasi keterisian pada waktu kedatangan, jarak berjalan kaki menuju pintu masuk stasiun, dan alternatif yang masih memungkinkan untuk digunakan. Tahap awal pengembangan difokuskan pada beberapa stasiun studi kasus agar kebutuhan data dan akurasi analisis dapat diuji dalam waktu kompetisi.

Sumber utama sistem adalah data kapasitas dari pengelola parkir, catatan kendaraan masuk dan keluar atau sensor pada lokasi yang memilikinya, serta survei lapangan melalui MAPID Apps. Community Maps digunakan sebagai data aktivitas berbasis lokasi dan dokumentasi pendukung. Menu Go digunakan secara terbatas untuk menunjukkan fasilitas kuliner di sekitar stasiun dan kondisi keramaian yang tercatat saat pendataan. Data tersebut tidak diperlakukan sebagai transaksi atau pelacakan mobilitas pengguna secara waktu nyata.

Estimasi keterisian disusun dari rasio kendaraan terparkir terhadap kapasitas total pada lokasi, hari, dan jam yang sama. Sistem membandingkan pola tersebut dengan status terbaru yang tersedia. Metode estimasi akan dipilih setelah jumlah dan kualitas data diketahui, sehingga proposal ini tidak mengunci penggunaan algoritma tertentu sebelum data terkumpul. Jika suatu lokasi memiliki integrasi sistem parkir atau sensor, WebGIS dapat menampilkan status yang lebih mutakhir. Lokasi tanpa integrasi menampilkan waktu pembaruan agar pengguna memahami keterbatasan informasinya.

Komponen AI hadir melalui panel AI Insight di dalam WebGIS. Panel ini membaca hasil analisis yang telah terstruktur, lalu merangkum kondisi parkir, membandingkan beberapa pilihan, dan memberi rekomendasi berdasarkan waktu kedatangan pengguna. Dengan alur ini, AI tidak menebak jumlah kendaraan dari foto. Setiap jawaban tetap merujuk pada data kapasitas, estimasi keterisian, jarak, tarif, serta waktu pembaruan yang ditampilkan pada peta.

CrowdPark AI ditujukan untuk mengurangi ketidakpastian parkir dan membantu pengelola membaca pola permintaan pada area parkir stasiun. Hasil MVP dapat menjadi dasar evaluasi kapasitas, jam sibuk, dan kebutuhan integrasi data yang lebih lengkap pada tahap berikutnya.

---

# Daftar isi

1. [Pendahuluan](#bab-1---pendahuluan)
2. [Solusi WebGIS yang diusulkan](#bab-2---solusi-webgis-yang-diusulkan)
3. [Potensi implementasi dan manfaat](#bab-3---potensi-implementasi-dan-manfaat)
4. [Kelayakan teknis](#bab-4---kelayakan-teknis)
5. [Penutup](#bab-5---penutup)
6. [Daftar pustaka](#daftar-pustaka)
7. [Lampiran](#lampiran)

---

# BAB 1 - PENDAHULUAN

## Latar belakang

Fasilitas *park-and-ride* membantu masyarakat menggabungkan kendaraan pribadi dengan transportasi massal. Pengguna dapat memarkir kendaraan di sekitar stasiun, kemudian melanjutkan perjalanan dengan kereta atau moda angkutan umum lain. Namun, manfaat tersebut berkurang ketika pengguna tidak mengetahui kondisi parkir sebelum berangkat.

Area parkir di stasiun memiliki pola permintaan yang berubah menurut waktu. Pada hari kerja, keterisian dapat meningkat pada jam keberangkatan komuter dan berkurang setelah jam pulang. Polanya dapat berbeda pada akhir pekan, hari libur, atau ketika ada kegiatan di sekitar stasiun. Peta lokasi biasa belum cukup untuk menjawab pertanyaan pengguna: parkir mana yang mungkin masih tersedia ketika saya tiba?

Ketika parkir tujuan penuh, pengemudi harus mencari lokasi lain. Proses pencarian tersebut menambah waktu perjalanan, konsumsi bahan bakar, dan pergerakan kendaraan di sekitar stasiun. Kajian Shoup menyebut aktivitas kendaraan yang berputar mencari parkir sebagai *cruising for parking* dan menunjukkan kaitannya dengan kemacetan lokal [^shoup_2006].

WebGIS dapat menghubungkan informasi lokasi dengan kapasitas dan pola waktu. Dalam CrowdPark AI, peta menjadi ruang utama untuk melihat sebaran parkir, kondisi terbaru, estimasi pada jam kedatangan, dan jarak berjalan kaki ke stasiun. AI membantu menerjemahkan hasil analisis tersebut menjadi penjelasan dan rekomendasi yang mudah dipahami.

Proposal ini membatasi MVP pada parkir yang dapat diverifikasi melalui pengelola, data sistem parkir, atau survei lapangan. Fokus tersebut memungkinkan tim menguji kualitas estimasi dan pengalaman pengguna sebelum memperluas cakupan lokasi.

## Rumusan masalah

1. Bagaimana memetakan lokasi, kapasitas, status terbaru, dan akses berjalan kaki dari area parkir menuju stasiun dalam WebGIS interaktif?
2. Bagaimana menyusun estimasi keterisian berdasarkan lokasi, hari, jam, dan data terbaru yang tersedia?
3. Bagaimana menyampaikan keterbatasan dan waktu pembaruan data agar pengguna tidak menganggap seluruh informasi bersifat waktu nyata?
4. Bagaimana menggunakan AI untuk menjelaskan hasil analisis dan membandingkan pilihan parkir tanpa menghasilkan rekomendasi yang tidak didukung data?

## Tujuan

1. Mengembangkan WebGIS yang memetakan area parkir di sekitar stasiun studi kasus.
2. Mengumpulkan data kapasitas dan sampel keterisian melalui sumber pengelola serta survei lapangan menggunakan MAPID Apps.
3. Menyusun profil keterisian menurut lokasi, jenis hari, dan jam sebagai dasar estimasi waktu kedatangan.
4. Menyediakan peta interaktif, filter waktu, informasi sumber data, dan waktu pembaruan.
5. Menyediakan AI Insight yang dapat merangkum kondisi dan membandingkan alternatif berdasarkan hasil analisis.

## Manfaat

- Pengguna dapat memperkirakan kondisi parkir sebelum berangkat dan menyiapkan alternatif.
- Pengelola dapat melihat periode dengan permintaan tinggi serta selisih antara kapasitas dan penggunaan.
- Dinas Perhubungan dapat menggunakan hasil pemetaan sebagai informasi awal untuk mengevaluasi kebutuhan parkir dan pergerakan kendaraan di sekitar stasiun.
- Tim pengembang memperoleh dasar data untuk menilai apakah integrasi sensor atau sistem parkir diperlukan pada tahap lanjutan.

---

# BAB 2 - SOLUSI WEBGIS YANG DIUSULKAN

## Konsep solusi

CrowdPark AI adalah WebGIS pendukung keputusan untuk parkir di sekitar simpul transportasi massal. Pengguna memilih stasiun dan waktu kedatangan. Sistem kemudian menampilkan lokasi parkir yang terdata, estimasi keterisian, jarak berjalan kaki, tarif jika tersedia, serta waktu pembaruan terakhir.

MVP difokuskan pada beberapa stasiun yang dapat dijangkau tim untuk survei. Pembatasan wilayah membuat proses pengumpulan data, validasi, dan evaluasi hasil lebih masuk akal selama kompetisi. Setelah alurnya terbukti, lokasi lain dapat ditambahkan dengan struktur data yang sama.

## Data yang digunakan

### Data dari ekosistem MAPID

1. **Community Maps**

   Data ini berisi aktivitas pengguna berbasis lokasi, seperti judul, deskripsi, koordinat, foto, dan video. CrowdPark menggunakan data yang relevan sebagai konteks aktivitas di sekitar stasiun dan dokumentasi pendukung. Data ini tidak diperlakukan sebagai jejak pergerakan pengguna.

2. **Menu Go**

   Menu Go mendokumentasikan tempat makan, jenis tempat, menu, harga, lokasi, dan kondisi pembeli saat kunjungan dilakukan. CrowdPark menggunakannya sebagai lapisan fasilitas sekitar dan konteks keramaian hasil observasi pada waktu pencatatan. Karena datanya bukan log transaksi dan bukan pencacahan arus orang, Menu Go tidak digunakan sebagai pengganti data keterisian parkir.

3. **Survey Activities melalui MAPID Apps**

   Tim menggunakan Survey Activities untuk mencatat dan memvalidasi lokasi parkir, kapasitas, jumlah kendaraan terparkir saat observasi, jam survei, tarif, foto, serta catatan akses. Survei dilakukan pada sampel waktu yang telah ditentukan, bukan untuk memantau pengguna secara terus-menerus.

### Data pengelola dan data pendukung

1. **Data area parkir:** koordinat pintu masuk, kapasitas kendaraan, jam operasional, tarif, dan kontak atau identitas pengelola.
2. **Data keterisian:** jumlah kendaraan masuk dan keluar, jumlah slot terisi, atau keluaran sensor jika pengelola memiliki sistem tersebut.
3. **Jaringan jalan dan jalur pejalan kaki:** digunakan untuk menghitung jarak rute dari parkir menuju pintu masuk stasiun.
4. **Kalender:** jenis hari, hari libur, dan kegiatan khusus yang diketahui dapat dicatat sebagai konteks analisis.

Setiap dataset dicantumkan bersama sumber, tanggal pengambilan, cakupan, dan batas penggunaannya. Data yang tidak tersedia tidak akan diganti dengan asumsi tersembunyi.

## Rencana survei lapangan

Survei awal dilakukan pada setiap lokasi parkir yang masuk area studi. Tim mencatat kapasitas satu kali dan mengambil sampel keterisian pada beberapa periode, misalnya pagi, siang, dan sore. Waktu survei disesuaikan dengan sumber daya tim dan arahan panitia setelah tahap kurasi.

Formulir survei sekurang-kurangnya memuat:

- identitas dan koordinat area parkir;
- kapasitas motor dan mobil;
- jumlah kendaraan terparkir saat observasi;
- tanggal dan jam pengamatan;
- tarif dan jam operasional;
- foto kondisi;
- catatan akses berjalan kaki; dan
- sumber data serta nama petugas survei.

Data dari pengelola dibandingkan dengan hasil observasi pada waktu yang sama jika memungkinkan. Perbedaan dicatat sebagai bahan evaluasi, bukan disembunyikan.

## Pengolahan dan analisis

### Rasio keterisian

Rasio keterisian menunjukkan bagian kapasitas yang sedang digunakan:

$$
Rasio\ Keterisian = \frac{Jumlah\ Kendaraan\ Terparkir}{Kapasitas\ Total} \times 100\%
$$

Nilai tersebut dikelompokkan menurut lokasi, jenis kendaraan, hari, dan jam. Sistem menampilkan tiga kategori agar mudah dibaca:

- rendah, kurang dari 50 persen;
- sedang, 50 sampai 79 persen; dan
- tinggi, 80 persen atau lebih.

Batas kategori dapat disesuaikan setelah membandingkan hasil dengan kondisi lapangan.

### Estimasi waktu kedatangan

Untuk waktu yang dipilih pengguna, sistem mencari pola historis pada lokasi, jenis hari, dan rentang jam yang sama. Status terbaru digunakan untuk menyesuaikan hasil jika tersedia. Pada tahap awal, metode yang digunakan dapat berupa median atau rata-rata bergerak karena mudah dijelaskan dan divalidasi. Model yang lebih kompleks baru dipertimbangkan apabila jumlah data, rentang waktu, dan hasil evaluasi memang mendukung.

Setiap estimasi menampilkan jumlah observasi, rentang data, dan tingkat keyakinan sederhana berdasarkan kelengkapan data. Jika datanya belum cukup, sistem menyatakan bahwa estimasi belum tersedia.

### Analisis jarak

Jarak dihitung mengikuti jaringan jalan atau jalur pejalan kaki dari pintu masuk parkir ke pintu masuk stasiun. Analisis ini membantu pengguna memahami konsekuensi dari memilih lokasi dengan kapasitas lebih longgar tetapi posisi lebih jauh.

## Skor Prioritas Parkir

Skor Prioritas Parkir digunakan untuk mengurutkan alternatif pada waktu kedatangan yang dipilih. Skor ini tidak digunakan untuk menilai kelayakan pembangunan lahan parkir baru.

$$
SPP = 0{,}70 \times K + 0{,}30 \times J
$$

Keterangan:

- **K** adalah estimasi persentase kapasitas yang masih tersedia, dinormalisasi menjadi nilai 0 sampai 100.
- **J** adalah nilai kedekatan 0 sampai 100 berdasarkan jarak berjalan kaki. Lokasi terdekat pada pilihan yang dibandingkan memperoleh nilai tertinggi.

Tarif dan informasi fasilitas tetap ditampilkan sebagai atribut agar pengguna dapat mempertimbangkannya. Keduanya tidak dimasukkan ke dalam skor MVP karena preferensi tarif berbeda antar pengguna dan data fasilitas belum tentu lengkap.

## Peran AI

AI Insight bekerja setelah data dibersihkan dan dianalisis. Input AI terdiri atas hasil terstruktur, seperti estimasi keterisian, waktu pembaruan, jarak, tarif, jumlah observasi, dan Skor Prioritas Parkir. AI menghasilkan:

- ringkasan kondisi parkir pada stasiun dan waktu terpilih;
- perbandingan beberapa lokasi;
- penjelasan alasan suatu lokasi direkomendasikan; dan
- peringatan ketika data belum cukup atau sudah terlalu lama.

AI tidak mengubah angka hasil analisis. Jawaban harus menyebut lokasi, waktu, dan data yang menjadi dasarnya. Sistem membatasi konteks AI pada data yang sedang ditampilkan, sehingga rekomendasinya dapat diperiksa kembali oleh pengguna.

Validasi dilakukan dengan membandingkan ringkasan AI terhadap tabel sumber. Tim menyiapkan beberapa pertanyaan uji, kemudian memeriksa apakah jawaban menggunakan angka yang benar, menyebut keterbatasan data, dan tidak membuat lokasi atau kapasitas baru.

## Alur sistem

1. Tim memperoleh data dasar MAPID dan menentukan stasiun studi kasus.
2. Data parkir dibersihkan dan diseragamkan berdasarkan lokasi, waktu, jenis kendaraan, serta sumber.
3. Survey Activities melengkapi dan memvalidasi kapasitas serta keterisian pada waktu sampel.
4. Sistem menghitung rasio keterisian, profil waktu, estimasi kedatangan, jarak berjalan kaki, dan Skor Prioritas Parkir.
5. Hasil analisis disimpan sebagai layer dan atribut di GEO MAPID.
6. WebGIS menampilkan peta, filter, grafik, waktu pembaruan, dan pilihan parkir.
7. AI Insight membaca hasil terstruktur dan menyusun penjelasan atau perbandingan bagi pengguna.

## Fitur utama

1. **Peta parkir interaktif:** mendukung zoom, pencarian stasiun, klik objek, filter jenis kendaraan, tabel lokasi, dan kontrol layer.
2. **Pemilih waktu kedatangan:** pengguna memilih tanggal dan jam untuk melihat estimasi yang tersedia.
3. **Detail lokasi:** menampilkan kapasitas, estimasi keterisian, jarak, tarif, sumber data, jumlah observasi, dan waktu pembaruan.
4. **Perbandingan parkir:** membandingkan beberapa lokasi dalam tabel atau kartu.
5. **AI Insight:** menjelaskan kondisi dan alasan rekomendasi berdasarkan data yang sedang dipilih.
6. **Halaman metodologi:** menjelaskan sumber, cara pengolahan, keterbatasan, dan hasil validasi.

## Output

| Output | Bentuk | Pengguna |
|---|---|---|
| Peta lokasi dan kapasitas parkir | Layer titik atau poligon | Komuter dan pengelola |
| Profil keterisian menurut waktu | Grafik dan atribut lokasi | Komuter dan pengelola |
| Estimasi pada waktu kedatangan | Simbol peta dan kartu detail | Komuter |
| Jarak berjalan kaki | Rute dan nilai jarak | Komuter |
| Ringkasan dan perbandingan AI | Panel di dalam WebGIS | Semua pengguna |
| Metadata dan kualitas data | Halaman metodologi | Pengelola, pemerintah, dan penilai |

---

# BAB 3 - POTENSI IMPLEMENTASI DAN MANFAAT

## Target pengguna

- Komuter yang membawa motor atau mobil menuju stasiun.
- Pengelola parkir yang membutuhkan gambaran pola keterisian.
- Pengelola stasiun dan Dinas Perhubungan yang mengevaluasi kapasitas serta akses parkir.

## Nilai yang ditawarkan

Bagi komuter, CrowdPark memberi informasi untuk memilih parkir sebelum berangkat. Pengguna dapat melihat apakah sebuah rekomendasi didasarkan pada status terbaru atau pola historis.

Bagi pengelola, CrowdPark merangkum data keterisian menjadi pola per jam dan hari. Informasi tersebut dapat membantu penjadwalan petugas, penyampaian informasi kepada pengguna, dan evaluasi kebutuhan integrasi sistem parkir.

Bagi pemerintah, peta memberikan gambaran awal mengenai lokasi, kapasitas, keterisian, dan akses pejalan kaki. Data tersebut dapat mendukung survei lanjutan dan pembahasan kebijakan, tetapi tidak menggantikan kajian teknis atau legal yang diperlukan pemerintah.

## Tahapan implementasi

### Tahap 1: MVP kompetisi

- memilih beberapa stasiun studi kasus;
- menyusun formulir dan jadwal survei;
- mengumpulkan data kapasitas serta sampel keterisian;
- membangun profil okupansi dan analisis jarak;
- mengembangkan peta interaktif dan AI Insight; dan
- menguji hasil terhadap observasi lapangan.

### Tahap 2: Integrasi pengelola

Jika pengelola bersedia menyediakan data, sistem dapat menerima catatan kendaraan masuk dan keluar melalui impor berkala atau API. Pada lokasi yang memiliki sensor, keluaran sensor dapat dipakai sebagai status terbaru. WebGIS tetap menampilkan sumber dan waktu pembaruan.

### Tahap 3: Perluasan wilayah

Penambahan stasiun dilakukan setelah format data, proses validasi, dan kinerja MVP terbukti. Pengembangan ke destinasi nontransit berada di luar ruang lingkup proposal awal karena pola pengguna dan kebutuhan operasionalnya dapat berbeda.

## Dampak yang dapat diukur

Proposal tidak menetapkan angka penghematan atau penurunan emisi sebelum uji lapangan dilakukan. Evaluasi MVP menggunakan indikator yang dapat diukur, yaitu:

- selisih estimasi keterisian dengan hasil observasi;
- persentase lokasi yang memiliki data kapasitas terverifikasi;
- persentase rekomendasi AI yang sesuai dengan tabel sumber;
- waktu yang dibutuhkan pengguna untuk menemukan alternatif pada uji kegunaan; dan
- jumlah pengguna uji yang memahami waktu pembaruan serta keterbatasan data.

Jika tahap uji menunjukkan bahwa rekomendasi mengurangi perjalanan mencari parkir, dampak waktu dan emisi dapat dihitung menggunakan jarak pencarian yang benar-benar tercatat.

---

# BAB 4 - KELAYAKAN TEKNIS

## Teknologi yang digunakan

- **MAPID Apps:** pengumpulan dan dokumentasi data survei.
- **GEO MAPID:** pengelolaan layer, atribut, serta hasil analisis spasial.
- **MAPID MAPS:** peta dasar utama pada WebGIS.
- **Aplikasi web:** antarmuka responsif untuk peta, filter, grafik, perbandingan, dan AI Insight.
- **Basis data:** penyimpanan lokasi, waktu observasi, kapasitas, keterisian, jarak, dan metadata.
- **Layanan AI:** penyusunan ringkasan serta rekomendasi dari hasil analisis terstruktur.

Pemilihan framework aplikasi dan penyedia model AI dilakukan pada tahap pengembangan dengan mempertimbangkan dokumentasi MAPID, kemampuan tim, biaya, dan kemudahan publikasi.

## Arsitektur sistem

Arsitektur MVP menggunakan alur sederhana agar dapat dibangun dan diperiksa selama kompetisi.

```text
[Community Maps dan Menu Go]       [Data pengelola]
               \                       /
                \                     /
                 v                   v
             [Pembersihan dan standardisasi]
                            ^
                            |
              [Survey Activities MAPID Apps]
                            |
                            v
       [Analisis okupansi, waktu, jarak, dan prioritas]
                            |
                            v
                    [Database dan GEO MAPID]
                            |
                   +--------+--------+
                   |                 |
                   v                 v
          [WebGIS MAPID MAPS]   [AI Insight]
                   |                 |
                   +--------+--------+
                            v
              [Informasi dan rekomendasi pengguna]
```

AI Insight hanya menerima data hasil analisis yang dibutuhkan untuk pertanyaan pengguna. Pendekatan ini mengurangi risiko jawaban yang tidak sesuai dengan peta dan memudahkan proses validasi.

## Kebutuhan implementasi

### Data

- daftar area parkir pada stasiun studi kasus;
- kapasitas yang dikonfirmasi pengelola atau diukur melalui survei;
- sampel keterisian pada beberapa hari dan jam;
- jaringan akses menuju stasiun;
- data Community Maps dan minimal satu data mission sesuai ketentuan panitia; dan
- metadata sumber serta waktu pembaruan.

### Sumber daya manusia

- analis GIS untuk pengolahan lokasi, rute, dan atribut;
- analis data untuk profil okupansi serta evaluasi estimasi;
- pengembang WebGIS untuk integrasi peta, data, dan AI Insight;
- perancang UI/UX untuk memastikan informasi mudah dibaca; dan
- surveyor untuk pengumpulan serta validasi data lapangan.

### Infrastruktur

MVP membutuhkan basis data, layanan aplikasi web yang dapat diakses publik, dan layanan AI dengan batas penggunaan yang sesuai kebutuhan uji. Pemrosesan foto untuk deteksi kendaraan tidak diperlukan, sehingga kebutuhan komputasinya lebih ringan dibanding rancangan sebelumnya.

## Risiko dan mitigasi

| Risiko | Mitigasi |
|---|---|
| Data keterisian belum cukup panjang | Gunakan estimasi sederhana, tampilkan jumlah observasi, dan nyatakan jika data belum memadai |
| Pengelola tidak menyediakan data masuk dan keluar | Gunakan sampel survei berkala dan batasi klaim sebagai estimasi |
| Status sudah lama diperbarui | Tampilkan waktu pembaruan dan turunkan tingkat keyakinan |
| AI memberi penjelasan yang tidak sesuai | Batasi input pada hasil terstruktur dan uji jawaban terhadap tabel sumber |
| Jarak udara berbeda dari rute berjalan | Gunakan jaringan jalan atau jalur pejalan kaki dan validasi melalui survei |

---

# BAB 5 - PENUTUP

## Kesimpulan

CrowdPark AI menawarkan WebGIS untuk membantu komuter memperkirakan kondisi parkir di sekitar stasiun sebelum tiba. Solusi ini menggabungkan data kapasitas, sampel keterisian, waktu, dan jarak berjalan kaki. Informasi disajikan melalui peta interaktif, sedangkan AI Insight membantu pengguna memahami dan membandingkan pilihan yang tersedia.

Rancangan MVP sengaja dibatasi pada lokasi dan data yang dapat diverifikasi. Menu Go digunakan sebagai konteks fasilitas kuliner dan kondisi keramaian saat pendataan, bukan sebagai data transaksi atau mobilitas. Survey Activities digunakan untuk pengumpulan serta validasi lapangan. Status waktu nyata hanya diberikan pada lokasi yang memiliki sumber data langsung.

Metode estimasi tidak dikunci pada algoritma tertentu sebelum data terkumpul. Pendekatan awal menggunakan profil okupansi menurut lokasi, hari, dan jam karena hasilnya mudah diperiksa. Skor Prioritas Parkir mengurutkan alternatif berdasarkan estimasi ketersediaan dan jarak.

Dengan ruang lingkup tersebut, tim dapat membangun produk yang sesuai ketentuan MAPID, menjelaskan alur data sampai rekomendasi, dan menguji manfaatnya secara terukur selama kompetisi.

---

# Daftar pustaka

1. Shoup, D. C. (2006). Cruising for parking. *Transport Policy*, 13(6), 479-486. https://doi.org/10.1016/j.tranpol.2006.05.005
2. Shoup, D. C. (2005). *The High Cost of Free Parking*. Chicago: Planners Press, American Planning Association.
3. MAPID. (2026). *Ketentuan Data & WebGIS MAPID WebGIS Competition 2026*.
4. MAPID. *MAPID Platform Documentation: GEO MAPID, MAPID MAPS, dan MAPID Apps*. https://docs.mapid.io

[^shoup_2006]: Shoup, D. C. (2006). Cruising for parking. *Transport Policy*, 13(6), 479-486.

---

# Lampiran

## Contoh struktur data parkir

| Kolom | Isi |
|---|---|
| `parking_id` | ID unik lokasi parkir |
| `parking_name` | Nama area parkir |
| `latitude`, `longitude` | Koordinat pintu masuk |
| `vehicle_type` | Motor atau mobil |
| `capacity` | Kapasitas total |
| `occupied` | Jumlah kendaraan saat observasi |
| `observed_at` | Tanggal dan jam observasi |
| `source_type` | Pengelola, sensor, atau survei |
| `source_name` | Nama sumber atau petugas |
| `walking_distance_m` | Jarak rute menuju pintu masuk stasiun |
| `tariff` | Tarif jika tersedia |
| `updated_at` | Waktu pembaruan data |

## Contoh penggunaan Skor Prioritas Parkir

Pada pukul 07.00, Parkir A diperkirakan memiliki 20 persen kapasitas tersisa dan berjarak 100 meter dari stasiun. Parkir B diperkirakan memiliki 60 persen kapasitas tersisa dan berjarak 250 meter. Sistem menormalisasi kedua nilai, menghitung skor, lalu menjelaskan komprominya. Parkir B dapat ditempatkan lebih tinggi karena peluang mendapatkan ruang lebih besar, meskipun pengguna harus berjalan lebih jauh.

Skor tidak menggantikan keputusan pengguna. Tarif, jenis kendaraan, waktu pembaruan, dan tingkat keyakinan tetap ditampilkan bersama rekomendasi.
