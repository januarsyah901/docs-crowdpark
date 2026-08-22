# MAPID WEBGIS COMPETITION 2026
## MASS TRANSPORTATION EDITION
## DOKUMEN PROPOSAL IDE WEBGIS

# CROWDPARK AI
## Predictive Parking Advisor for Mass Transit Hubs
## WebGIS untuk Memperkirakan Ketersediaan Parkir di Sekitar Simpul Transportasi Massal

**Disusun oleh:**  
**Kelompok: KURAKURANINJA**

| Nama | Email | No. WA |
|---|---|---|
| Januarsyah Akbar | `januarsyahakbar791@gmail.com` | +62 813-4900-3626 |
| Muhammad Fatih Al Fawwaz | `fatihfwz87@gmail.com` | +62 813-3335-0504 |
| Nasauramecca Nour Haqqanshah Shodiqin | `nasauramecca@gmail.com` | +62 823-3277-7948 |
| Muhammad Abel Abhinaya Riananto | `muhamadabelugm@gmail.com` | +62 881-3798-385 |
| Naila Zidna Ilma | `nailazidnailma@mail.ugm.ac.id` | +62 812-3174-4766 |

**Asal Institusi Pendidikan:**  
**UNIVERSITAS GADJAH MADA**  
**Yogyakarta**  
**2026**

---

# Ringkasan Eksekutif

Pengguna transportasi massal yang membawa kendaraan pribadi sering tidak mengetahui apakah area parkir di stasiun masih tersedia ketika mereka tiba. Ketidakpastian ini membuat pengguna berputar mencari tempat parkir, terlambat melanjutkan perjalanan, atau memarkir kendaraan di lokasi yang tidak semestinya. Informasi lokasi parkir yang tersedia saat ini juga umumnya bersifat statis dan tidak menunjukkan pola keterisian menurut jam dan hari.

CrowdPark AI diusulkan sebagai WebGIS yang membantu pengguna merencanakan parkir sebelum menuju stasiun. Peta menampilkan lokasi parkir, kapasitas, status pembaruan terakhir, estimasi keterisian pada waktu kedatangan, jarak berjalan kaki menuju pintu masuk stasiun, dan alternatif yang masih memungkinkan untuk digunakan. Tahap awal pengembangan difokuskan pada beberapa stasiun studi kasus agar kebutuhan data dan akurasi analisis dapat diuji dalam waktu kompetisi.

Dataset yang digunakan mengikuti ketentuan panitia: data kapasitas dari pengelola parkir, catatan kendaraan masuk-keluar atau sensor pada lokasi yang memilikinya, serta survei lapangan melalui MAPID Apps (Survey Activities). Community Maps digunakan sebagai data aktivitas berbasis lokasi dan dokumentasi pendukung, sedangkan Menu Go digunakan secara terbatas untuk menunjukkan fasilitas kuliner di sekitar stasiun dan kondisi keramaian yang tercatat saat pendataan. Data tersebut tidak diperlakukan sebagai transaksi atau pelacakan mobilitas pengguna secara waktu nyata. Estimasi keterisian disusun dari rasio kendaraan terparkir terhadap kapasitas total pada lokasi, hari, dan jam yang sama, lalu dibaca melalui panel AI Insight yang merangkum kondisi parkir, membandingkan pilihan, dan memberi rekomendasi tanpa mengubah angka hasil analisis.

Dampak potensial yang disasar adalah berkurangnya ketidakpastian parkir bagi komuter, kemudahan bagi pengelola untuk membaca pola permintaan pada area parkir stasiun, serta tersedianya data awal bagi Dinas Perhubungan untuk mengevaluasi kapasitas dan kebutuhan integrasi data yang lebih lengkap. Hasil MVP dirancang sebagai dasar yang dapat diuji dan diperluas pada tahap pengembangan berikutnya.

---

# BAB I - LATAR BELAKANG MASALAH

Fasilitas *park-and-ride* membantu masyarakat menggabungkan kendaraan pribadi dengan transportasi massal. Pengguna dapat memarkir kendaraan di sekitar stasiun, kemudian melanjutkan perjalanan dengan kereta atau moda angkutan umum lain. Namun, manfaat tersebut berkurang ketika pengguna tidak mengetahui kondisi parkir sebelum berangkat.

Area parkir di stasiun memiliki pola permintaan yang berubah menurut waktu. Pada hari kerja, keterisian dapat meningkat pada jam keberangkatan komuter dan berkurang setelah jam pulang. Polanya dapat berbeda pada akhir pekan, hari libur, atau ketika ada kegiatan di sekitar stasiun. Peta lokasi biasa belum cukup untuk menjawab pertanyaan pengguna: parkir mana yang mungkin masih tersedia ketika saya tiba?

Ketika parkir tujuan penuh, pengemudi harus mencari lokasi lain. Proses pencarian tersebut menambah waktu perjalanan, konsumsi bahan bakar, dan pergerakan kendaraan di sekitar stasiun. Kajian Shoup menyebut aktivitas kendaraan yang berputar mencari parkir sebagai *cruising for parking* dan menunjukkan kaitannya dengan kemacetan lokal [1].

Masalah ini berada tepat di titik temu transportasi massal dan parkir sebagai simpul antar-moda: kegagalan menyediakan informasi parkir yang andal di sekitar stasiun membuat sebagian orang mengurungkan niat menggunakan kereta atau angkutan umum karena kepastian akhir perjalanan mereka bergantung pada kendaraan pribadi. Dengan kata lain, ketidakpastian parkir di ujung rantai perjalanan ikut menentukan seberapa menarik transportasi massal sebagai pilihan sehari-hari — inilah yang menjadikan persoalan ini relevan dengan tema Mass Transportation Edition pada kompetisi ini.

WebGIS dapat menghubungkan informasi lokasi dengan kapasitas dan pola waktu. Dalam CrowdPark AI, peta menjadi ruang utama untuk melihat sebaran parkir, kondisi terbaru, estimasi pada jam kedatangan, dan jarak berjalan kaki ke stasiun. AI membantu menerjemahkan hasil analisis tersebut menjadi penjelasan dan rekomendasi yang mudah dipahami.

## 1.1 Rumusan Masalah

1. Bagaimana memetakan lokasi, kapasitas, status terbaru, dan akses berjalan kaki dari area parkir menuju stasiun dalam WebGIS interaktif?
2. Bagaimana menyusun estimasi keterisian berdasarkan lokasi, hari, jam, dan data terbaru yang tersedia?
3. Bagaimana menyampaikan keterbatasan dan waktu pembaruan data agar pengguna tidak menganggap seluruh informasi bersifat waktu nyata?
4. Bagaimana menggunakan AI untuk menjelaskan hasil analisis dan membandingkan pilihan parkir tanpa menghasilkan rekomendasi yang tidak didukung data?

Proposal ini membatasi MVP pada parkir yang dapat diverifikasi melalui pengelola, data sistem parkir, atau survei lapangan. Fokus tersebut memungkinkan tim menguji kualitas estimasi dan pengalaman pengguna sebelum memperluas cakupan lokasi.

---

# BAB II - SOLUSI YANG DIUSULKAN

## 2.1 Deskripsi Solusi dan Masalah yang Diselesaikan

CrowdPark AI adalah WebGIS pendukung keputusan untuk parkir di sekitar simpul transportasi massal. Pengguna memilih stasiun dan waktu kedatangan; sistem kemudian menampilkan lokasi parkir yang terdata, estimasi keterisian, jarak berjalan kaki, tarif jika tersedia, serta waktu pembaruan terakhir — menjawab langsung pertanyaan yang dibiarkan kosong oleh peta lokasi biasa.

Secara konkret, solusi ini dibangun untuk:
1. memetakan area parkir di sekitar stasiun studi kasus ke dalam WebGIS interaktif;
2. mengumpulkan data kapasitas dan sampel keterisian melalui sumber pengelola serta survei lapangan menggunakan MAPID Apps;
3. menyusun profil keterisian menurut lokasi, jenis hari, dan jam sebagai dasar estimasi waktu kedatangan;
4. menyediakan peta interaktif, filter waktu, informasi sumber data, dan waktu pembaruan; dan
5. menyediakan AI Insight yang merangkum kondisi dan membandingkan alternatif berdasarkan hasil analisis.

MVP difokuskan pada beberapa stasiun yang dapat dijangkau tim untuk survei. Pembatasan wilayah membuat proses pengumpulan data, validasi, dan evaluasi hasil lebih masuk akal selama kompetisi. Setelah alurnya terbukti, lokasi lain dapat ditambahkan dengan struktur data yang sama.

## 2.2 Sumber Data dan Cara Visualisasi dalam WebGIS

### 2.2.1 Data dari Ekosistem MAPID

1. **Community Maps**  
   Data ini berisi aktivitas pengguna berbasis lokasi, seperti judul, deskripsi, koordinat, foto, dan video. CrowdPark menggunakan data yang relevan sebagai konteks aktivitas di sekitar stasiun dan dokumentasi pendukung. Data ini tidak diperlakukan sebagai jejak pergerakan pengguna.

2. **Menu Go**  
   Menu Go mendokumentasikan tempat makan, jenis tempat, menu, harga, lokasi, dan kondisi pembeli saat kunjungan dilakukan. CrowdPark menggunakannya sebagai lapisan fasilitas sekitar dan konteks keramaian hasil observasi pada waktu pencatatan. Karena datanya bukan log transaksi dan bukan pencacahan arus orang, Menu Go tidak digunakan sebagai pengganti data keterisian parkir.

3. **Survey Activities melalui MAPID Apps**  
   Tim menggunakan Survey Activities untuk mencatat dan memvalidasi lokasi parkir, kapasitas, jumlah kendaraan terparkir saat observasi, jam survei, tarif, foto, serta catatan akses. Survei dilakukan pada sampel waktu yang telah ditentukan, bukan untuk memantau pengguna secara terus-menerus.

### 2.2.2 Data Pengelola dan Data Pendukung

1. **Data area parkir:** koordinat pintu masuk, kapasitas kendaraan, jam operasional, tarif, dan kontak atau identitas pengelola.
2. **Data keterisian:** jumlah kendaraan masuk dan keluar, jumlah slot terisi, atau keluaran sensor jika pengelola memiliki sistem tersebut.
3. **Jaringan jalan dan jalur pejalan kaki:** digunakan untuk menghitung jarak rute dari parkir menuju pintu masuk stasiun.
4. **Kalender:** jenis hari, hari libur, dan kegiatan khusus yang diketahui dapat dicatat sebagai konteks analisis.

Setiap dataset dicantumkan bersama sumber, tanggal pengambilan, cakupan, dan batas penggunaannya. Data yang tidak tersedia tidak akan diganti dengan asumsi tersembunyi.

Survei awal dilakukan pada setiap lokasi parkir yang masuk area studi. Tim mencatat kapasitas satu kali dan mengambil sampel keterisian pada beberapa periode, misalnya pagi, siang, dan sore. Formulir survei sekurang-kurangnya memuat identitas dan koordinat area parkir, kapasitas motor dan mobil, jumlah kendaraan terparkir saat observasi, tanggal dan jam pengamatan, tarif dan jam operasional, foto kondisi, catatan akses berjalan kaki, serta sumber data dan nama petugas survei. Data dari pengelola dibandingkan dengan hasil observasi pada waktu yang sama jika memungkinkan; perbedaan dicatat sebagai bahan evaluasi, bukan disembunyikan.

### 2.2.3 Cara Visualisasi dalam WebGIS

Seluruh dataset di atas divisualisasikan melalui peta interaktif berbasis MAPID MAPS dengan fitur:
1. **Peta parkir interaktif:** mendukung zoom, pencarian stasiun, klik objek, filter jenis kendaraan, tabel lokasi, dan kontrol layer — markers parkir diwarnai sesuai status keterisian.
2. **Pemilih waktu kedatangan:** pengguna memilih tanggal dan jam untuk melihat estimasi yang tersedia.
3. **Detail lokasi:** popup/panel yang menampilkan kapasitas, estimasi keterisian, jarak, tarif, sumber data, jumlah observasi, dan waktu pembaruan.
4. **Perbandingan parkir:** membandingkan beberapa lokasi dalam tabel atau kartu.
5. **Halaman metodologi:** menjelaskan sumber, cara pengolahan, keterbatasan, dan hasil validasi agar peta tidak ditafsirkan sebagai data waktu nyata di semua lokasi.

## 2.3 Metode Analisis Spasial dan Prediksi

### 2.3.1 Rasio Keterisian

Rasio keterisian menunjukkan bagian kapasitas yang sedang digunakan:

$$
\text{Rasio Keterisian} = \frac{\text{Jumlah Kendaraan Terparkir}}{\text{Kapasitas Total}} \times 100\%
$$

Nilai tersebut dikelompokkan menurut lokasi, jenis kendaraan, hari, dan jam, lalu ditampilkan dalam tiga kategori: rendah (kurang dari 50%), sedang (50–79%), dan tinggi (80% atau lebih). Batas kategori dapat disesuaikan setelah membandingkan hasil dengan kondisi lapangan.

### 2.3.2 Estimasi Waktu Kedatangan

Untuk waktu yang dipilih pengguna, sistem mencari pola historis pada lokasi, jenis hari, dan rentang jam yang sama, lalu menyesuaikannya dengan status terbaru jika tersedia. Pada tahap awal, metode yang digunakan dapat berupa median atau rata-rata bergerak karena mudah dijelaskan dan divalidasi; model yang lebih kompleks baru dipertimbangkan apabila jumlah data, rentang waktu, dan hasil evaluasi memang mendukung. Setiap estimasi menampilkan jumlah observasi, rentang data, dan tingkat keyakinan sederhana berdasarkan kelengkapan data. Jika datanya belum cukup, sistem menyatakan bahwa estimasi belum tersedia.

### 2.3.3 Analisis Jarak

Jarak dihitung mengikuti jaringan jalan atau jalur pejalan kaki dari pintu masuk parkir ke pintu masuk stasiun (bukan jarak garis lurus). Analisis ini membantu pengguna memahami konsekuensi dari memilih lokasi dengan kapasitas lebih longgar tetapi posisi lebih jauh.

### 2.3.4 Skor Prioritas Parkir

Skor Prioritas Parkir (SPP) digunakan untuk mengurutkan alternatif pada waktu kedatangan yang dipilih — bukan untuk menilai kelayakan pembangunan lahan parkir baru.

$$
\text{SPP} = 0{,}70 \times K + 0{,}30 \times J
$$

Keterangan: $K$ adalah estimasi persentase kapasitas yang masih tersedia (dinormalisasi 0 sampai 100), dan $J$ adalah nilai kedekatan 0 sampai 100 berdasarkan jarak berjalan kaki, di mana lokasi terdekat pada pilihan yang dibandingkan memperoleh nilai tertinggi. Tarif dan fasilitas tetap ditampilkan sebagai atribut agar pengguna dapat mempertimbangkannya, tetapi tidak dimasukkan ke dalam skor MVP karena preferensi tarif berbeda antarpengguna dan data fasilitas belum tentu lengkap.

## 2.4 Peran AI dalam Sistem

**Input.** AI Insight menerima hasil terstruktur dari lapisan analisis: estimasi keterisian, waktu pembaruan, jarak, tarif, jumlah observasi, dan Skor Prioritas Parkir untuk stasiun dan waktu yang sedang dipilih pengguna. AI tidak menerima foto mentah maupun data survei yang belum diproses.

**Proses.** AI membaca hasil analisis tersebut, merangkumnya menjadi bahasa yang mudah dipahami, membandingkan beberapa lokasi, dan menyusun alasan di balik suatu rekomendasi. AI tidak mengubah angka hasil analisis — jawaban harus selalu merujuk pada data kapasitas, estimasi keterisian, jarak, tarif, serta waktu pembaruan yang tampil di peta, sehingga jawabannya dapat diperiksa ulang oleh pengguna.

**Output.** AI menghasilkan (1) ringkasan kondisi parkir pada stasiun dan waktu terpilih, (2) perbandingan beberapa lokasi, (3) penjelasan alasan suatu lokasi direkomendasikan, dan (4) peringatan ketika data belum cukup atau sudah terlalu lama. Validasi dilakukan dengan membandingkan ringkasan AI terhadap tabel sumber menggunakan beberapa pertanyaan uji, untuk memastikan jawaban memakai angka yang benar, menyebut keterbatasan data, dan tidak mengarang lokasi atau kapasitas baru.

## 2.5 Output Utama: Insight dan Rekomendasi

### Tabel II.1: Output CrowdPark AI

| Output | Bentuk | Pengguna |
|---|---|---|
| Peta lokasi dan kapasitas parkir | Layer titik atau poligon | Komuter dan pengelola |
| Profil keterisian menurut waktu | Grafik dan atribut lokasi | Komuter dan pengelola |
| Estimasi pada waktu kedatangan | Simbol peta dan kartu detail | Komuter |
| Jarak berjalan kaki | Rute dan nilai jarak | Komuter |
| Ringkasan dan perbandingan AI | Panel di dalam WebGIS | Semua pengguna |
| Metadata dan kualitas data | Halaman metodologi | Pengelola, pemerintah, dan penilai |

Output-output ini dirancang agar langsung dapat dipakai untuk mengambil keputusan pada saat itu juga — misalnya rekomendasi "Parkir Swadaya B, 150 m, prediksi 42% penuh" — bukan sekadar tampilan data mentah yang pasif.

## 2.6 Integrasi Sistem End-to-End

Alur sistem menghubungkan seluruh komponen di atas menjadi satu rangkaian:
1. Tim memperoleh data dasar MAPID dan menentukan stasiun studi kasus.
2. Data parkir dibersihkan dan diseragamkan berdasarkan lokasi, waktu, jenis kendaraan, serta sumber.
3. Survey Activities melengkapi dan memvalidasi kapasitas serta keterisian pada waktu sampel.
4. Sistem menghitung rasio keterisian, profil waktu, estimasi kedatangan, jarak berjalan kaki, dan Skor Prioritas Parkir.
5. Hasil analisis disimpan sebagai layer dan atribut di GEO MAPID.
6. WebGIS menampilkan peta, filter, grafik, waktu pembaruan, dan pilihan parkir.
7. AI Insight membaca hasil terstruktur dan menyusun penjelasan atau perbandingan bagi pengguna.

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

AI Insight hanya menerima data hasil analisis yang dibutuhkan untuk pertanyaan pengguna. Pendekatan berlapis ini mengurangi risiko jawaban yang tidak sesuai dengan peta dan memudahkan proses validasi end-to-end, dari data mentah hingga rekomendasi yang dilihat pengguna.

---

# BAB III - POTENSI WEBGIS DAN MANFAAT

## 3.1 Target Pasar dan Skalabilitas

Target pengguna awal adalah komuter yang membawa motor atau mobil menuju stasiun, pengelola parkir, serta pengelola stasiun dan Dinas Perhubungan yang mengevaluasi kapasitas dan akses parkir. MVP kompetisi difokuskan pada beberapa stasiun studi kasus agar kualitas data dan estimasi dapat diuji secara nyata. Skalabilitas dirancang bertahap: Tahap 1 membangun dan menguji MVP pada stasiun studi kasus; Tahap 2 membuka integrasi data langsung dari pengelola (catatan kendaraan masuk-keluar atau keluaran sensor) begitu mereka bersedia berbagi data, sehingga status yang ditampilkan lebih mutakhir; dan Tahap 3 memperluas cakupan ke stasiun lain setelah format data dan kinerja MVP terbukti — dengan struktur data yang sama, arsitektur ini juga terbuka direplikasi ke jenis destinasi lain di luar simpul transit pada fase berikutnya.

## 3.2 Lanskap Kompetitif dan Keunggulan

Informasi parkir yang tersedia saat ini umumnya berupa titik lokasi statis di peta umum: tidak menunjukkan kapasitas, tidak memperkirakan keterisian, dan tidak menjelaskan alasan di balik sebuah rekomendasi. CrowdPark AI menonjol karena masalah yang diangkat nyata dan dirasakan hampir semua komuter kereta, rekomendasi AI Insight-nya actionable dan langsung dapat dipakai untuk keputusan — bukan sekadar ringkasan pasif, data strategy-nya konkret dengan tiga sumber MAPID (Community Maps, Menu Go, Survey Activities) yang saling memverifikasi dengan data pengelola, serta Skor Prioritas Parkir sebagai kerangka penilaian transparan yang membedakannya dari sekadar peta titik lokasi. Arsitektur data dan analisisnya pun dirancang dapat direplikasi ke stasiun lain, bahkan ke jenis destinasi lain, tanpa merombak sistem dari awal.

## 3.3 Manfaat

Bagi komuter, CrowdPark memberi informasi untuk memilih parkir sebelum berangkat beserta dasar rekomendasinya (status terbaru atau pola historis). Bagi pengelola, data keterisian dirangkum menjadi pola per jam dan hari yang membantu penjadwalan petugas serta evaluasi kebutuhan integrasi sistem. Bagi pemerintah, peta memberi gambaran awal lokasi, kapasitas, keterisian, dan akses pejalan kaki untuk mendukung survei lanjutan dan pembahasan kebijakan, tanpa menggantikan kajian teknis atau legal yang diperlukan. Dampak MVP diukur lewat indikator konkret: selisih estimasi terhadap observasi lapangan, persentase lokasi dengan data terverifikasi, kesesuaian rekomendasi AI dengan tabel sumber, serta waktu dan pemahaman pengguna pada uji kegunaan — jika hasil uji menunjukkan pengurangan perjalanan mencari parkir, dampak waktu dan emisi dapat dihitung dari jarak pencarian yang benar-benar tercatat.

---

# BAB IV - KELAYAKAN TEKNIS

## 4.1 Teknologi yang Digunakan

- **MAPID Apps:** pengumpulan dan dokumentasi data survei.
- **GEO MAPID:** pengelolaan layer, atribut, serta hasil analisis spasial.
- **MAPID MAPS:** peta dasar utama pada WebGIS.
- **Aplikasi web:** antarmuka responsif untuk peta, filter, grafik, perbandingan, dan AI Insight.
- **Basis data:** penyimpanan lokasi, waktu observasi, kapasitas, keterisian, jarak, dan metadata.
- **Layanan AI:** penyusunan ringkasan serta rekomendasi dari hasil analisis terstruktur.

Pemilihan kerangka aplikasi dan penyedia model AI dilakukan pada tahap pengembangan dengan mempertimbangkan dokumentasi MAPID, kemampuan tim, biaya, dan kemudahan publikasi. Diagram integrasi end-to-end dari data mentah hingga rekomendasi pengguna disajikan pada Bab II, Bagian Integrasi Sistem End-to-End.

## 4.2 Kebutuhan Implementasi

### 4.2.1 Data

- daftar area parkir pada stasiun studi kasus;
- kapasitas yang dikonfirmasi pengelola atau diukur melalui survei;
- sampel keterisian pada beberapa hari dan jam;
- jaringan akses menuju stasiun;
- data Community Maps dan minimal satu data mission sesuai ketentuan panitia; dan
- metadata sumber serta waktu pembaruan.

### 4.2.2 Sumber Daya Manusia

- analis GIS untuk pengolahan lokasi, rute, dan atribut;
- analis data untuk profil okupansi serta evaluasi estimasi;
- pengembang WebGIS untuk integrasi peta, data, dan AI Insight;
- perancang UI/UX untuk memastikan informasi mudah dibaca; dan
- surveyor untuk pengumpulan serta validasi data lapangan.

### 4.2.3 Infrastruktur

MVP membutuhkan basis data, layanan aplikasi web yang dapat diakses publik, dan layanan AI dengan batas penggunaan yang sesuai kebutuhan uji. Pemrosesan foto untuk deteksi kendaraan tidak diperlukan pada MVP ini, sehingga kebutuhan komputasinya relatif ringan.

## 4.3 Risiko dan Mitigasi

### Tabel IV.1: Risiko dan Mitigasi

| Risiko | Mitigasi |
|---|---|
| Data keterisian belum cukup panjang | Gunakan estimasi sederhana, tampilkan jumlah observasi, dan nyatakan jika data belum memadai |
| Pengelola tidak menyediakan data masuk dan keluar | Gunakan sampel survei berkala dan batasi klaim sebagai estimasi |
| Status sudah lama diperbarui | Tampilkan waktu pembaruan dan turunkan tingkat keyakinan |
| AI memberi penjelasan yang tidak sesuai | Batasi input pada hasil terstruktur dan uji jawaban terhadap tabel sumber |
| Jarak udara berbeda dari rute berjalan | Gunakan jaringan jalan atau jalur pejalan kaki dan validasi melalui survei |

---

# BAB V - KESIMPULAN

CrowdPark AI menawarkan WebGIS untuk membantu komuter memperkirakan kondisi parkir di sekitar stasiun sebelum tiba, dengan menggabungkan data kapasitas, sampel keterisian, waktu, dan jarak berjalan kaki. Informasi disajikan melalui peta interaktif, sedangkan AI Insight membantu pengguna memahami dan membandingkan pilihan yang tersedia tanpa pernah mengarang angka di luar data yang tercatat.

Rancangan MVP sengaja dibatasi pada lokasi dan data yang dapat diverifikasi. Menu Go digunakan sebagai konteks fasilitas kuliner dan kondisi keramaian, bukan sebagai data transaksi atau mobilitas; Survey Activities digunakan untuk pengumpulan serta validasi lapangan; dan status waktu nyata hanya diberikan pada lokasi yang memiliki sumber data langsung. Metode estimasi tidak dikunci pada satu algoritma sebelum data terkumpul — pendekatan awal menggunakan profil okupansi menurut lokasi, hari, dan jam karena hasilnya mudah diperiksa, sementara Skor Prioritas Parkir mengurutkan alternatif berdasarkan estimasi ketersediaan dan jarak.

Kombinasi antara masalah yang nyata dan dirasakan banyak komuter, pendekatan data yang jujur dan dapat diverifikasi, serta AI yang actionable dan dapat diperiksa ulang menjadikan CrowdPark AI solusi yang realistis untuk dikembangkan dalam waktu kompetisi sekaligus punya jalur pertumbuhan yang jelas ke tahap berikutnya. Dengan ruang lingkup yang terukur ini, tim KURAKURANINJA meyakini bahwa produk ini layak untuk melanjutkan ke tahap pengembangan selanjutnya.

---

# Daftar Pustaka

[1] Shoup, D. C. (2006). Cruising for parking. *Transport Policy*, 13(6), 479–486. https://doi.org/10.1016/j.tranpol.2006.05.005  
[2] Shoup, D. C. (2005). *The High Cost of Free Parking*. Chicago: Planners Press, American Planning Association.  
[3] MAPID. (2026). *Ketentuan Data & WebGIS MAPID WebGIS Competition 2026*.  
[4] MAPID. *MAPID Platform Documentation: GEO MAPID, MAPID MAPS, dan MAPID Apps*. https://docs.mapid.io  

---

# Lampiran

## Lampiran 1 - Assessment Tim

Seluruh anggota tim:
- Januarsyah Akbar
- Muhammad Fatih Al Fawwaz
- Nasauramecca Nour Haqqanshah Shodiqin
- Muhammad Abel Abhinaya Riananto
- Naila Zidna Ilma

1. **Framework atau library apa yang dikuasai untuk pengembangan frontend? (misalnya Leaflet.js, Mapbox GL JS, Maplibre JS, React JS, Vue JS, Angular JS, dll.)**  
   Tim menguasai React JS untuk membangun antarmuka web yang responsif (peta, filter, grafik, panel perbandingan, dan AI Insight sebagaimana dijabarkan pada Bab II), serta Leaflet.js untuk mengintegrasikan basemap MAPID MAPS dan menampilkan layer titik parkir, popup detail lokasi, serta radius zone di dalam peta interaktif.

2. **Apa bahasa pemrograman dan framework backend yang pernah digunakan? (misalnya Django, Flask, Express.js, Node.js, dll.)**  
   Tim menguasai JavaScript/TypeScript dengan Node.js dan Express.js untuk melayani API WebGIS (data lokasi, kapasitas, dan hasil AI Insight), serta Python untuk pipeline pengolahan data dan analisis yang dijelaskan pada Bagian 2.3, seperti perhitungan rasio keterisian, estimasi waktu kedatangan, dan Skor Prioritas Parkir.

3. **Apa jenis database yang pernah digunakan untuk menyimpan data geospasial? (misalnya PostgreSQL + PostGIS, MongoDB, dll.)**  
   Tim menguasai PostgreSQL dengan ekstensi PostGIS untuk menyimpan data spasial (koordinat parkir dan stasiun, jaringan jalan, radius zone) beserta atribut non-spasialnya (kapasitas, keterisian, waktu observasi, dan metadata sumber) sebagaimana dibutuhkan pada lapisan basis data di Bab IV.

---

## Lampiran 2 - Contoh Struktur Data Parkir

### Tabel V.1: Struktur Data Parkir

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

---

## Lampiran 3 - Contoh Penggunaan Skor Prioritas Parkir

Pada pukul 07.00, Parkir A diperkirakan memiliki 20 persen kapasitas tersisa dan berjarak 100 meter dari stasiun. Parkir B diperkirakan memiliki 60 persen kapasitas tersisa dan berjarak 250 meter. Sistem menormalisasi kedua nilai, menghitung skor, lalu menjelaskan komprominya. Parkir B dapat ditempatkan lebih tinggi karena peluang mendapatkan ruang lebih besar, meskipun pengguna harus berjalan lebih jauh.

Skor tidak menggantikan keputusan pengguna. Tarif, jenis kendaraan, waktu pembaruan, dan tingkat keyakinan tetap ditampilkan bersama rekomendasi.
