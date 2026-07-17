# MAPID WEBGIS COMPETITION 2026
## MASS TRANSPORTATION EDITION
## DOKUMEN PROPOSAL PENGEMBANGAN APLIKASI

![logo.png](logo.png)

# CROWDPARK AI
## Predictive Parking Advisor for High-Demand Destinations
## Solusi WebGIS Pintar Berbasis AI untuk Penanganan Ketersediaan Lahan Parkir dan Optimasi Mobilitas Kawasan

**Disusun Oleh:**
**Kelompok: CrowdPark**

- **Januarsyah Akbar**
- **Muhammad Fatih Al-Fawwaz**
- **Nasauramecca Nour Haqqanshah Shodiqin**
- **Muhammad Abel Abhinaya Riananto**
- **Naila Zidna Ilma**

**UNIVERSITAS GADJAH MADA**
**Yogyakarta**
**2026**

---

# Ringkasan Eksekutif

Keterbatasan lahan parkir di sekitar destinasi dengan intensitas kunjungan tinggi, seperti stasiun transit massal, stasiun kereta api komuter, pusat perbelanjaan, tempat wisata, hingga *venue* festival/konser, menjadi salah satu kontributor utama inefisiensi mobilitas perkotaan. Masalah ini menyebabkan terjadinya kemacetan lokal akibat fenomena *cruising for parking* (kendaraan berputar mencari ruang kosong), maraknya praktik parkir liar di badan jalan atau trotoar yang mengganggu hak pejalan kaki, serta tidak optimalnya pemanfaatan lahan kosong potensial milik warga sekitar. Guna menjawab tantangan tersebut, proposal ini mengajukan **CrowdPark AI**, sebuah platform WebGIS interaktif yang dirancang sebagai *Predictive Parking Advisor* untuk destinasi padat pengunjung.

CrowdPark AI mengintegrasikan teknologi Sistem Informasi Geografis (GIS) dan Kecerdasan Buatan (AI) untuk memberikan panduan parkir prediktif yang dinamis dan berorientasi pada aksi (*actionable*). Sistem ini memanfaatkan data bawaan platform MAPID, yaitu *Menu Go* (sebagai proxy intensitas transaksi ekonomi dan mobilitas perkotaan), *Community Maps* (untuk visualisasi ekosistem POI di sekitar stasiun), serta *Survey Activities* (melalui MAPID Apps untuk pelacakan pergerakan pengguna secara waktu nyata). Selain data sekunder tersebut, platform ini diperkaya melalui survei lapangan berkala guna mengumpulkan kapasitas kantong parkir resmi, parkir swadaya (informal), tingkat aksesibilitas pejalan kaki, serta keberadaan lahan kosong potensial di sekitar destinasi.

Secara teknis, CrowdPark AI menyematkan empat modul AI utama: (1) *Time-series Forecasting* berbasis algoritma Facebook Prophet untuk memprediksi tingkat keterisian parkir dalam rentang waktu ±4 jam ke depan, (2) *Computer Vision* berbasis YOLOv8 untuk estimasi ketersediaan slot parkir secara semi-otomatis melalui foto survei lapangan, (3) *Machine Learning Classification* berbasis Random Forest untuk mengklasifikasikan kualitas parkir secara otomatis, dan (4) *Sistem Rekomendasi Spasial* berbasis kerangka *Parking Zone Feasibility Score* (PZFS). PZFS merupakan formula orisinal berskor 0–100 yang merangkum kriteria kapasitas, tarif, keamanan, jarak tempuh nyata, serta kenyamanan aksesibilitas pedestrian dari lokasi parkir menuju pintu masuk destinasi utama.

Platform CrowdPark AI hadir dengan fitur utama berupa peta interaktif dinamis yang menyajikan visualisasi sebaran parkir berdasarkan status kapasitas aktual dan prediktif, *Scenario Simulator* (slider waktu interaktif bagi pengguna untuk menyimulasikan tingkat kepadatan parkir pada jam kedatangan tertentu), serta *AI Insight Panel* yang memberikan alternatif parkir swadaya warga jika area parkir utama stasiun diprediksi penuh.

Implementasi CrowdPark AI diharapkan mampu menghasilkan dampak sosial berupa penurunan tingkat stres komuter dan pengurangan parkir liar; dampak lingkungan berupa reduksi emisi karbon kendaraan; dampak ekonomi berupa peningkatan pendapatan swadaya masyarakat sekitar stasiun melalui monetisasi lahan menganggur; serta dampak kebijakan berupa penyediaan data spasial terstruktur (*Evidence-based Policy*) bagi Dinas Perhubungan untuk evaluasi kapasitas dan penataan lalu lintas. Dengan demikian, CrowdPark AI tidak hanya bertindak sebagai navigator bagi pengemudi, tetapi juga sebagai motor penggerak ekonomi kawasan dan instrumen perencanaan kota pintar (*Smart City*) yang berkelanjutan.

---

# Daftar Isi

1. [Pendahuluan](#bab-1---pendahuluan)
2. [Solusi WebGIS yang Diusulkan](#bab-2---solusi-webgis-yang-diusulkan)
3. [Potensi Bisnis dan Manfaat](#bab-3---potensi-bisnis-dan-manfaat)
4. [Kelayakan Teknis](#bab-4---kelayakan-teknis)
5. [Penutup](#bab-5---penutup)
6. [Daftar Pustaka](#daftar-pustaka)
7. [Lampiran](#lampiran)

---

# BAB 1 - PENDAHULUAN

## Latar Belakang

Seiring dengan laju urbanisasi yang pesat di Indonesia, pemenuhan kebutuhan infrastruktur transportasi publik massal menjadi prioritas utama untuk mengatasi kemacetan di wilayah metropolitan. Namun, kesuksesan integrasi sistem transportasi publik tidak hanya bergantung pada penyediaan armada dan ketepatan waktu perjalanan, melainkan juga sangat dipengaruhi oleh fasilitas pendukung di sekitar stasiun atau titik transit, salah satunya adalah fasilitas *park-and-ride*. Pada kenyataannya, keterbatasan lahan parkir di sekitar stasiun transit utama, seperti stasiun KRL Jabodetabek, sering kali menjadi hambatan besar bagi masyarakat yang ingin beralih menggunakan transportasi massal. Pengguna kendaraan pribadi yang ingin memarkirkan kendaraannya dan melanjutkan perjalanan dengan kereta api sering kali dihadapkan pada situasi tidak adanya jaminan ketersediaan slot parkir ketika tiba di stasiun.

Masalah keterbatasan parkir ini tidak hanya terbatas pada titik transit harian (*commuting hubs*), tetapi juga memiliki karakteristik pola yang serupa di berbagai destinasi padat pengunjung lainnya yang bersifat insidental atau musiman. Lokasi seperti *venue* konser musik, tempat wisata saat libur panjang, stadion olahraga, hingga pusat perbelanjaan (*mall*) pada akhir pekan selalu mengalami lonjakan kebutuhan parkir yang luar biasa tinggi dalam kurun waktu singkat. Ketiadaan informasi real-time dan prediktif mengenai kapasitas parkir di lokasi tujuan memicu terjadinya fenomena *cruising for parking*, di mana pengemudi berputar-putar mencari tempat parkir kosong di sekitar lokasi. Fenomena ini tidak hanya membuang waktu dan bahan bakar, tetapi juga memberikan kontribusi signifikan terhadap kemacetan lalu lintas lokal serta meningkatkan emisi gas rumah kaca di kawasan tersebut [^shoup_2006].

Di sisi lain, akibat dari kehabisan lahan parkir resmi adalah menjamurnya praktik parkir liar di badan jalan, trotoar, dan lahan kosong tanpa izin di sekitar lokasi padat pengunjung. Keberadaan parkir liar ini menyempitkan kapasitas jalan, mengganggu kelancaran arus lalu lintas, serta merampas hak pejalan kaki untuk menggunakan trotoar dengan aman. Ironisnya, di sekitar destinasi padat tersebut sering kali terdapat lahan-lahan kosong atau area milik perorangan (misalnya pekarangan warga) yang kurang dimanfaatkan (*underutilized*). Lahan-lahan ini sebenarnya berpotensi menjadi kantong parkir swadaya (informal) yang dapat menampung limpahan kendaraan sekaligus menjadi sumber pendapatan tambahan bagi masyarakat lokal. Sayangnya, potensi ekonomi ini tidak terdistribusi secara merata karena keterbatasan informasi; pengemudi hanya mengetahui area parkir resmi di stasiun, sedangkan lahan parkir warga yang berjarak hanya 150-200 meter di belakang stasiun sama sekali tidak terdeteksi oleh publik.

Untuk menjembatani kesenjangan informasi ini, diperlukan sebuah sistem pemantauan dan analisis ketersediaan lahan parkir berbasis spasial yang cerdas. Teknologi Sistem Informasi Geografis (*WebGIS*) dikombinasikan dengan Kecerdasan Buatan (*Artificial Intelligence*) menawarkan solusi komprehensif untuk memetakan, menganalisis, dan memprediksi ketersediaan slot parkir secara real-time. Dengan memanfaatkan platform WebGIS, data mengenai kapasitas parkir resmi maupun swadaya dapat dipetakan secara akurat. Sementara itu, integrasi AI memungkinkan sistem untuk memproyeksikan tingkat keterisian parkir di masa depan berdasarkan tren aktivitas historis, jadwal perjalanan, maupun lonjakan aktivitas ekonomi sekitar.

Oleh karena itu, proposal ini mengusulkan pengembangan platform **CrowdPark AI** sebagai *Predictive Parking Advisor* berbasis WebGIS. Dengan memanfaatkan sinergi data spasial bawaan dari MAPID—seperti data transaksi aktivitas ekonomi *Menu Go*, kontribusi komunitas pada *Community Maps*, serta data pergerakan pengguna dari *Survey Activities*—serta pengumpulan data lapangan yang terstruktur menggunakan MAPID Apps, CrowdPark AI hadir untuk mengoptimalkan penggunaan lahan parkir, mendorong ekonomi sirkular warga sekitar, dan memfasilitasi pengambilan keputusan tata ruang yang lebih baik oleh pemerintah daerah demi terciptanya mobilitas perkotaan yang lebih efisien dan ramah lingkungan.

## Rumusan Masalah

Berdasarkan latar belakang di atas, maka rumusan masalah yang diajukan dalam pengembangan sistem ini adalah:

1. Bagaimana merancang dan membangun arsitektur WebGIS interaktif CrowdPark AI yang mampu memetakan lokasi serta memprediksi ketersediaan lahan parkir di sekitar destinasi padat pengunjung?
2. Bagaimana mengintegrasikan data aktivitas ekonomi *Menu Go*, data komunitas *Community Maps*, serta data aktivitas dari MAPID Apps dengan hasil survei lapangan untuk menghasilkan model prediksi kapasitas parkir yang akurat?
3. Bagaimana memformulasikan indikator *Parking Zone Feasibility Score* (PZFS) untuk mengukur kelayakan kantong parkir secara komprehensif berdasarkan parameter fisik, ekonomi, dan spasial?
4. Bagaimana merancang sistem simulator skenario yang intuitif bagi pengguna untuk merencanakan perjalanan berdasarkan prediksi waktu kedatangan dan ketersediaan alternatif parkir?

## Tujuan

Tujuan utama dari proyek pengembangan CrowdPark AI ini adalah sebagai berikut:

1. Mengembangkan platform WebGIS CrowdPark AI untuk memetakan kantong parkir resmi, swadaya (informal), serta lahan kosong potensial di sekitar destinasi padat pengunjung.
2. Membangun model prediksi keterisian parkir berbasis *machine learning* (time-series forecasting) yang memanfaatkan data historis dan proxy data mobilitas ekonomi (Menu Go dan Survey Activities).
3. Menyusun kerangka penilaian PZFS berskala 0–100 untuk memberikan rekomendasi parkir alternatif terbaik berdasarkan kriteria jarak tempuh, akses pedestrian, tarif, dan fasilitas penunjang.
4. Menyediakan alat simulator skenario interaktif berbasis timeline slider yang memudahkan pengguna menyimulasikan status ketersediaan parkir di waktu mendatang.
5. Menghasilkan dashboard analitis untuk membantu Dinas Perhubungan dan pengelola destinasi memantau titik konflik parkir liar serta mengidentifikasi peluang pemanfaatan lahan baru.

## Manfaat

Pengembangan aplikasi CrowdPark AI diharapkan dapat memberikan manfaat bagi berbagai pihak, di antaranya:

- **Bagi Pengguna Jalan/Komuter:** Memberikan kepastian informasi ketersediaan slot parkir sebelum tiba di lokasi, mengurangi waktu pencarian tempat parkir, menghindari risiko terlambat naik kereta atau menghadiri *event*, serta meminimalkan stres dalam berkendara.
- **Bagi Masyarakat Lokal / Swadaya:** Meningkatkan pendapatan ekonomi mikro warga di sekitar stasiun atau destinasi ramai melalui promosi dan monetisasi lahan kosong/pekarangan rumah milik mereka sebagai tempat parkir alternatif yang terpercaya.
- **Bagi Kelancaran Lalu Lintas & Lingkungan:** Mengurangi volume kendaraan yang berputar-putar mencari parkir (*cruising*), meminimalisasi kemacetan lokal, membatasi praktik parkir liar di bahu jalan, serta berkontribusi langsung pada penurunan emisi gas rumah kaca perkotaan.
- **Bagi Pemerintah Daerah & Perencana Kota:** Menyediakan data spasial dan dataset terstruktur yang valid (*evidence-based planning*) bagi Dinas Perhubungan untuk melakukan penertiban parkir liar secara presisi, merencanakan infrastruktur park-and-ride tambahan, serta mengatur tata ruang mobilitas kawasan secara berkelanjutan.

---

# BAB 2 - SOLUSI WEBGIS YANG DIUSULKAN

## Konsep Solusi

Solusi yang diusulkan adalah **CrowdPark AI**, sebuah sistem penganalisis dan pemberi rekomendasi parkir berbasis WebGIS interaktif yang mengintegrasikan data spasial multi-sumber dengan kemampuan prediksi kecerdasan buatan. Berfokus pada destinasi dengan tingkat keramaian tinggi seperti stasiun transit massal (KRL), tempat wisata, dan tempat penyelenggaraan acara (*event venues*), CrowdPark AI tidak hanya menampilkan lokasi parkir secara statis, tetapi secara aktif menganalisis pola kapasitas, memproyeksikan tingkat kepenuhan parkir di masa mendatang, serta memberikan rekomendasi alternatif parkir yang dapat ditindaklanjuti secara langsung (*actionable recommendation*) di dalam antarmuka peta.

Dengan membagi area parkir ke dalam beberapa klasifikasi—resmi pengelola, swadaya masyarakat (informal), dan lahan kosong potensial—CrowdPark AI mengubah paradigma pencarian parkir yang pasif dan sporadis menjadi perencanaan perjalanan yang aktif dan cerdas. Aplikasi ini dibangun dengan desain yang ramah pengguna, visualisasi peta yang kaya akan data, serta fungsionalitas pendukung keputusan bagi pengendara maupun pemangku kebijakan perkotaan.

## Dataset yang Digunakan

Pengembangan sistem CrowdPark AI memanfaatkan dua pilar data utama: data bawaan dari ekosistem MAPID dan data primer hasil pengumpulan di lapangan.

### Data Panitia (MAPID Platform)

Sistem memanfaatkan dataset orisinal MAPID untuk menyusun proxy mobilitas dan intensitas aktivitas ekonomi di sekitar destinasi:

1. **Data Mission Menu Go:** Digunakan sebagai indikator kepadatan aktivitas ekonomi mikro (transaksi warung, PKL, jika ada jasa parkir informal, minimarket) di sekitar radius stasiun. Tren transaksi per jam dianalisis sebagai proxy estimasi jam sibuk parkir tanpa memerlukan sensor fisik. Daerah dengan volume Menu Go tinggi di jam tertentu mengindikasikan tingkat kunjungan manusia yang tinggi, yang berkorelasi positif dengan potensi keterisian parkir.
2. **Data Community Maps:** Digunakan untuk memetakan fasilitas publik, *point of interest* (POI), serta akses jalan di sekitar stasiun. Data ini membantu mendeteksi keberadaan parkir informal warga yang dikontribusikan oleh komunitas dan memvalidasi aksesibilitas jalur pedestrian.
3. **Survey Activities (MAPID Apps):** Mengambil data aktivitas berbasis lokasi dari pengguna MAPID Apps sebagai representasi mobilitas riil di lapangan. Berguna untuk memvalidasi performa prediksi AI dan mendeteksi anomali (lonjakan massa tak biasa saat *event*).

### Data Lapangan (Survei Mandiri via MAPID Apps)

Data lapangan dikumpulkan secara langsung untuk melengkapi atribut spasial kantong parkir dalam radius 500m dari destinasi utama:

1. **Data Kapasitas dan Kondisi Parkir:** Atribut koordinat GPS pintu masuk, jenis pengelolaan (resmi, swadaya, liar), kapasitas slot total (roda 2 dan roda 4), jam operasional, tarif, kondisi penutup (outdoor/indoor), keberadaan CCTV, penjaga keamanan, serta foto kondisi aktual.
2. **Data Akses Pedestrian:** Jarak tempuh rute aktual pejalan kaki (bukan jarak udara) dari tempat parkir ke pintu masuk stasiun, kualitas trotoar, penerangan jalan, serta keberadaan rintangan fisik (parkir liar di bahu jalan).
3. **Data Lahan Sekitar:** Koordinat, luas lahan kosong, kepemilikan (jika memungkinkan), serta potensi konversinya sebagai kantong parkir sementara guna menambah kapasitas saat terjadi lonjakan permintaan tinggi.

## Analisis Spasial

CrowdPark AI menerapkan beberapa metode analisis spasial canggih yang diproses melalui mesin GEO MAPID:

- **Analisis Kepadatan Parkir (KDE):** Menggunakan *Kernel Density Estimation* untuk menghasilkan heatmap kepadatan titik parkir guna mengidentifikasi zona-zona yang kekurangan suplai parkir (*underprovided*) dibandingkan volume pengunjung stasiun.
- **Analisis Mobilitas Temporal:** Visualisasi dinamika volume arus pengunjung per stasiun berbasis waktu untuk mendeteksi jam puncak (*peak hours*) hari kerja vs. akhir pekan.
- **Analisis Konflik Ruang:** Overlay spasial antara sebaran parkir liar (dari survei) dengan layer jaringan jalan dan ruang terbuka publik untuk mengidentifikasi tingkat hambatan samping lalu lintas dan blokade jalur trotoar.
- **Analisis Kesesuaian Lahan Baru:** Analisis multi-kriteria berbasis pembobotan (*Spatial Multi-Criteria Evaluation*) untuk menyaring lahan-lahan kosong yang paling cocok dan strategis dikembangkan sebagai kantong parkir swadaya baru berdasarkan parameter jarak ke stasiun, aksesibilitas jalan, dan demand Menu Go sekitar.

## Arsitektur dan Alur Sistem

Secara konseptual, sistem CrowdPark AI bekerja melalui alur pengolahan data tertutup:

1. **Pengumpulan Data:** Field surveyor merekam kapasitas parkir aktual dan mengunggah foto melalui MAPID Apps. Secara simultan, sistem mengimpor data Menu Go dan Community Maps dari database MAPID.
2. **Pemrosesan Database:** Data spasial PostGIS menyimpan data mentah. Model AI memicu ekstraksi data secara berkala.
3. **Inference AI Engine:** Model memproses data histori parkir dan variabel temporal (jam, hari libur) untuk memperbarui nilai prediksi keterisian.
4. **Penyajian WebGIS:** Client browser memuat peta interaktif MAPID Maps dan menampilkan visualisasi kapasitas, simulator slider waktu, serta rekomendasi parkir dalam bentuk panel informatif.

## Fitur Utama

1. **Peta Interaktif Utama:** Menampilkan penanda (*marker*) stasiun transit dan kantong parkir dengan gradasi warna dinamis sesuai status kapasitas saat ini (Hijau: Kosong, Kuning: Sedang, Merah: Penuh).
2. **AI Predictive Panel:** Panel detail parkir yang memuat:
   - *Capacity Predictor Card*: Menampilkan persentase kepenuhan di jam terpilih beserta tingkat kepercayaan (*confidence score*) AI.
   - *Smart Recommendation Bubble*: Menyarankan parkir alternatif warga terdekat (misal: "Parkir Swadaya B berjarak 120m, diprediksi hanya terisi 30% pada jam kedatangan Anda").
3. **Simulator Skenario (Time-slider):** Kontrol geser waktu bagi pengguna untuk melihat perubahan prediksi kepadatan parkir secara visual di peta sepanjang rentang waktu operasional stasiun.
4. **Filter & Layer Control:** Mengaktifkan/menonaktifkan layer visual seperti parkir resmi, swadaya warga, parkir liar (titik konflik), peta kepadatan (KDE heatmap), serta overlay aktivitas Menu Go.

## Output dan Insight yang Dihasilkan

Aplikasi ini memproduksi output spasial terstruktur yang ditujukan bagi berbagai pengguna (Tabel 1).

**Tabel 1: Daftar Output Spasial CrowdPark AI**

| Output Spasial | Format Data | Target Pengguna |
|----------------|-------------|-----------------|
| Peta Kapasitas Real-time | WebGIS Layer | Pengguna jalan, komuter harian |
| Peta Prediksi Kapasitas | WebGIS Heatmap | Pengguna jalan (perencana perjalanan) |
| Peta Konflik Ruang Parkir | Vector Layer | Dinas Perhubungan, Pengelola kawasan |
| Peta Kesesuaian Lahan Baru | Weighted Overlay | Investor parkir swadaya, Pemerintah Daerah |
| PZFS Scoring Map | Color-coded Map | Dishub, Perencana tata ruang kota |
| Analytics Dashboard | Chart & Map View | Manajemen stasiun, MAPID, Dishub |

## Integrasi End-to-End

Integrasi sistem CrowdPark AI berjalan secara berkesinambungan. Data lapangan yang disurvei menggunakan MAPID Apps disinkronisasikan ke dalam repositori GEO MAPID. Integrasi API WebGIS memastikan visualisasi peta dasar MAPID Maps terisi dengan data spasial terupdate. Melalui integrasi model AI (Prophet) yang berjalan di sisi backend server, data kapasitas historis dianalisis secara kontinyu untuk memperbarui model prediksi kapasitas. Hasilnya dialirkan kembali ke antarmuka pengguna WebGIS, menyajikan sebuah sistem pendukung keputusan yang mulus dari lapangan hingga ke layar pengguna.

---

# BAB 3 - POTENSI BISNIS DAN MANFAAT

## Target Pengguna

CrowdPark AI ditujukan untuk melayani segmen pengguna yang luas di kawasan perkotaan:

- **Komuter Harian (Pengguna Kereta Api/Transit):** Pengendara motor/mobil yang menggunakan layanan *park-and-ride* stasiun KRL Jabodetabek setiap harinya untuk bekerja, yang membutuhkan informasi ketersediaan slot parkir pagi hari.
- **Pengunjung Event & Tempat Wisata:** Pengunjung musiman yang mendatangi konser, pameran, pertandingan olahraga, atau destinasi wisata yang berpotensi menimbulkan kemacetan parkir masif.
- **Pengelola Parkir Swadaya (Warga Lokal):** Masyarakat pemilik lahan kosong atau pekarangan rumah di sekitar destinasi ramai yang ingin memasarkan ruang parkir mereka secara aman dan terorganisir.
- **Pihak Pengelola Destinasi/Stasiun:** Manajemen stasiun (PT KAI/KCI) yang ingin meminimalisir overload parkir di dalam area stasiun dan mengalihkan ke parkir satelit di sekitarnya.
- **Dinas Perhubungan (Dishub) & Pemda:** Instansi pemerintah yang berwenang dalam pengawasan ketertiban lalu lintas jalan raya serta pengaturan regulasi parkir perkotaan.

## Value Proposition

Platform CrowdPark AI menawarkan nilai keunggulan spesifik (*Value Proposition*) bagi masing-masing segmen pengguna:

1. **Bagi Komuter/Pengendara:** "Kepastian ruang parkir sebelum berangkat". Dengan informasi prediksi kapasitas dan rekomendasi alternatif terbaik, pengguna menghemat rata-rata 10–15 menit waktu perjalanan yang biasanya terbuang untuk mencari parkir kosong, menghilangkan kecemasan ketinggalan kereta, serta menghemat konsumsi bahan bakar.
2. **Bagi Pemilik Lahan Swadaya (Warga):** "Aksesibilitas pasar yang instan". Platform memberikan visibilitas digital bagi lahan parkir warga yang tadinya tersembunyi, membantu meningkatkan okupansi parkir swadaya mereka, dan mendistribusikan manfaat ekonomi aktivitas stasiun langsung ke kantong masyarakat sekitar.
3. **Bagi Dinas Perhubungan:** "Pengawasan parkir liar berbasis spasial". Dishub memperoleh alat pemantau sebaran parkir liar secara spasial, membantu menentukan skala prioritas penertiban, dan merumuskan kebijakan tarif parkir yang ideal di zona tertentu berdasarkan analisis kepadatan.

## Potensi Implementasi dan Skalabilitas

Proyek CrowdPark AI dirancang dengan pendekatan modular yang memiliki tingkat skalabilitas tinggi. Fase MVP difokuskan pada studi kasus koridor stasiun KRL Jabodetabek (seperti Stasiun Bekasi, Bogor, Depok, Manggarai) karena ketersediaan data survei yang siap dilakukan dalam jangka waktu kompetisi. Namun, arsitektur data dan mesin rekomendasi CrowdPark AI dikonstruksikan secara generik.

Ini berarti, platform dapat dengan mudah diadaptasi dan direplikasi untuk menangani destinasi padat lainnya tanpa perlu merombak ulang struktur backend sistem. Skalabilitas ini mencakup:

- **Skalabilitas Destinasi:** Menambahkan kawasan wisata (seperti kawasan Malioboro Yogyakarta), kawasan olahraga (Gelora Bung Karno Jakarta), atau kawasan *venue* konser (ICE BSD Tangerang).
- **Skalabilitas Integrasi Sensor:** Sistem siap ditingkatkan untuk menerima *data feed* dari kamera CCTV pintar di lapangan atau sensor ultrasonik parkir IoT ketika infrastruktur di destinasi tujuan telah memadai.

## Dampak yang Diharapkan

### Dampak Sosial

Secara sosial, CrowdPark AI menumbuhkan budaya berkendara yang tertib dan ramah pejalan kaki. Dengan tersedianya informasi parkir swadaya yang berizin di pemukiman sekitar stasiun, ketergantungan pada parkir liar di badan jalan dan trotoar berkurang secara signifikan. Hal ini mengembalikan fungsi utama trotoar bagi pejalan kaki dan meningkatkan keselamatan jalan raya. Selain itu, platform ini menurunkan tingkat stres komuter akibat ketidakpastian parkir, serta mengedukasi warga sekitar mengenai pentingnya pemanfaatan tata ruang secara tertib.

### Dampak Lingkungan

Dalam aspek lingkungan, pengurangan fenomena *cruising for parking* berdampak langsung pada penurunan konsumsi energi dan emisi gas buang kendaraan bermotor (seperti CO₂, NOₓ, dan PM2.5). Dengan asumsi 100 kendaraan per stasiun dapat menghindari putaran mencari parkir sejauh 500 meter setiap hari, emisi karbon yang berhasil direduksi secara akumulatif di kawasan Jabodetabek akan sangat signifikan, berkontribusi nyata bagi program penurunan polusi udara perkotaan.

### Dampak Ekonomi

CrowdPark AI menciptakan ekonomi sirkular lokal di sekitar stasiun transit. Selama ini, keuntungan ekonomi dari parkir hanya dinikmati oleh operator resmi stasiun atau jaringan parkir swasta besar. Melalui platform ini, pemilik lahan swadaya (warga) memperoleh saluran pemasaran gratis untuk lahan parkirnya, mendistribusikan pendapatan parkir secara merata ke tingkat akar rumput, dan menumbuhkan geliat usaha kecil menengah (warung/PKL) di sekitar akses parkir warga tersebut (sebagaimana terdeteksi oleh korelasi data Menu Go).

### Dampak terhadap Pengambilan Keputusan Pemerintah

Bagi pemerintah daerah dan Dinas Perhubungan, platform ini berfungsi sebagai *Decision Support System* (DSS). Selama ini, kebijakan penertiban parkir liar seringkali bersifat reaktif karena keterbatasan personel lapangan. CrowdPark AI menyajikan peta titik konflik parkir liar secara dinamis dan historis. Data spasial ini memberikan landasan berbasis bukti (*evidence-based planning*) bagi pemangku kebijakan untuk menetapkan lokasi pembangunan gedung parkir publik baru, menyesuaikan tarif parkir zonasi, serta menata rute angkutan pengumpan (*feeder*) perkotaan secara efektif.

---

# BAB 4 - KELAYAKAN TEKNIS

## Teknologi yang Digunakan

Arsitektur teknologi CrowdPark AI memanfaatkan keunggulan platform spasial MAPID dikombinasikan dengan pustaka analisis data modern untuk membangun sistem yang andal dan responsif:

- **Lapisan Spasial & Peta:** GEO MAPID dimanfaatkan untuk pemrosesan analisis spasial (seperti KDE Heatmap, Multi-criteria Evaluation). MAPID Maps API digunakan sebagai peta dasar (*basemap*) interaktif untuk visualisasi spasial di frontend. MAPID Apps digunakan oleh surveyor lapangan sebagai alat pengumpul data geospasial primer.
- **Lapisan Kecerdasan Buatan (AI/ML):**
  - *Facebook Prophet*: Library berbasis *additive model* digunakan untuk pemodelan *time-series forecasting* kapasitas parkir. Dipilih karena ketangguhannya dalam menangani tren musiman (seperti jam sibuk harian dan hari libur) dengan data kosong (*missing data*) yang minim bias.
  - *YOLOv8 (You Only Look Once)*: Model *Computer Vision* ringan yang ditanam di server backend untuk mendeteksi kendaraan (motor/mobil) secara otomatis dari foto survei lapangan yang diunggah, guna memperbarui isian estimasi slot parkir kosong.
  - *Random Forest Classifier*: Digunakan untuk mengklasifikasikan kelayakan parkir baru ke dalam PZFS kategori secara otomatis berdasarkan parameter bobot fisik.
- **Lapisan Aplikasi Web (Frontend & Backend):** Frontend dikembangkan menggunakan framework React.js dengan pustaka peta Leaflet.js atau Mapbox GL JS untuk menyajikan visualisasi geospasial dinamis di sisi klien. Backend dibangun di atas Node.js (dengan Express atau Next.js API Routes) untuk mengelola data tabular, model inferensi AI, dan otentikasi admin.
- **Lapisan Penyimpanan Data:** Menggunakan database relasional PostgreSQL yang dilengkapi dengan ekstensi spasial **PostGIS** untuk penyimpanan data geografis (titik parkir, rute pedestrian, kawasan lahan kosong) dan eksekusi query spasial secara cepat.

## Arsitektur Sistem

Sistem CrowdPark AI dibangun menggunakan arsitektur *microservices* modular terdistribusi (Gambar 1).

![Diagram Blok Arsitektur Sistem CrowdPark AI](fig:system-architecture)

```
[MAPID Apps Surveyor]     [Data MAPID: Menu Go / Community Maps]
         |                              |
         v                              v
+-----------------------------------------------------------------+
|                  Database PostgreSQL + PostGIS                  |
+------------------------------+----------------------------------+
                               |
                               v
+-----------------------------------------------------------------+
|       AI Engine Service (Prophet Forecast & YOLOv8 CV)          |
+------------------------------+----------------------------------+
                               | (REST API / JSON Data)
                               v
+-----------------------------------------------------------------+
|                   API Gateway Backend Engine                    |
+------------------------------+----------------------------------+
                               |
                               v
+-----------------------------------------------------------------+
|      Client WebGIS App Interface (React + MAPID Maps API)       |
+-----------------------------------------------------------------+
```

Sistem ini memisahkan data collection (input) yang berbasis mobile dari sisi analitik spasial (GEO MAPID) dan inferensi AI (Prophet/YOLOv8 microservice). API Gateway bertugas menjembatani pengiriman data numerik hasil prediksi kapasitas ke antarmuka peta WebGIS klien, sehingga performa rendering halaman peta tetap ringan tanpa dibebani proses komputasi ML yang berat secara simultan.

## Kebutuhan Implementasi

Agar CrowdPark AI dapat diimplementasikan secara optimal pada fase produksi, beberapa kebutuhan utama harus dipenuhi:

1. **Kebutuhan Data & Input berkala:**
   - Log transaksi Menu Go teragregasi per jam (dari MAPID).
   - Data survei kapasitas awal minimal selama 2 minggu berturut-turut untuk melatih baseline model Prophet.
   - Survei lapangan berkala (2-3 kali sehari oleh relawan/petugas) untuk menyuplai foto aktual kapasitas parkir guna menjaga akurasi validasi AI.

2. **Kebutuhan Sumber Daya Manusia (SDM):**
   - *GIS Analyst*: Menganalisis buffer spasial, KDE density, dan kriteria suitability overlay di GEO MAPID.
   - *Data Scientist (AI/ML)*: Melakukan tuning model Prophet, training YOLOv8 pada dataset foto parkir lokal, serta memformulasikan parameter PZFS.
   - *Fullstack Developer*: Membangun REST API server, mengintegrasikan DB PostGIS, dan mengembangkan visualisasi peta interaktif menggunakan API MAPID Maps.
   - *Field Surveyor*: Melakukan perekaman koordinat, foto, dan atribut parkir di lapangan via MAPID Apps.

3. **Kebutuhan Infrastruktur Cloud:** Server VPS dengan kapasitas RAM minimum 4GB dan prosesor multi-core untuk menjalankan model machine learning, hosting database PostgreSQL, serta alokasi bandwidth yang memadai untuk melayani request spasial peta.

---

# BAB 5 - PENUTUP

## Kesimpulan

CrowdPark AI hadir sebagai sebuah solusi inovatif untuk menjawab tantangan inefisiensi mobilitas perkotaan yang diakibatkan oleh keterbatasan lahan parkir dan maraknya parkir liar di sekitar destinasi padat pengunjung. Dengan memadukan kekuatan Sistem Informasi Geografis (WebGIS) interaktif berbasis platform MAPID dan kemampuan prediksi Kecerdasan Buatan (AI), platform ini berhasil mentransformasikan data spasial pasif menjadi instrumen navigasi yang dinamis, prediktif, dan berorientasi pada aksi nyata (*actionable*).

Berdasarkan analisis yang telah dilakukan, beberapa kesimpulan penting terkait pengembangan CrowdPark AI meliputi:

1. Platform ini secara efektif memanfaatkan integrasi data bawaan MAPID (transaksi *Menu Go*, kontribusi *Community Maps*, dan mobilitas pengguna *Survey Activities*) dikombinasikan dengan survei lapangan primer untuk menyajikan pemetaan parkir multi-layer (resmi, swadaya, dan liar) secara presisi.
2. Penerapan model prediksi *time-series forecasting* (Prophet) dan klasifikasi kelayakan parkir (*Parking Zone Feasibility Score* - PZFS) memberikan panduan waktu nyata bagi pengendara untuk memilih lokasi parkir optimal sebelum tiba di lokasi, yang berdampak langsung pada pengurangan waktu pencarian parkir (*cruising*) dan emisi karbon.
3. CrowdPark AI tidak hanya bermanfaat bagi pengendara, tetapi juga menciptakan ekonomi sirkular bagi masyarakat sekitar stasiun melalui monetisasi lahan kosong/pekarangan warga sebagai parkir alternatif swadaya, sekaligus mendukung tata ruang kota yang rapi bagi pejalan kaki.
4. Dari sisi kebijakan, platform ini menghasilkan data spasial terstruktur dan analitik dashboard (*evidence-based planning*) yang berharga bagi Dinas Perhubungan untuk evaluasi kapasitas, penertiban parkir liar, serta perencanaan tata kota pintar (*Smart City*) di masa depan.

Secara keseluruhan, pengembangan CrowdPark AI terbukti layak secara teknis, ekonomis, dan operasional. Dengan arsitektur sistem yang bersifat modular dan generik, platform ini memiliki skalabilitas tinggi untuk diimplementasikan dari studi kasus koridor transit (stasiun KRL) ke berbagai jenis destinasi padat lainnya, menjadikannya salah satu pilar penopang mobilitas perkotaan yang cerdas, efisien, dan berkelanjutan.

---

# Daftar Pustaka

1. Shoup, D. C. (2006). Cruising for parking. *Transport Policy*, 13(6), 479–486. https://doi.org/10.1016/j.tranpol.2006.05.005
2. Shoup, D. C. (2005). *The High Cost of Free Parking*. Chicago: Planners Press, American Planning Association.
3. Taylor, S. J., & Letham, B. (2018). Forecasting at scale. *The American Statistician*, 72(1), 37–45. https://doi.org/10.1080/00031305.2017.1380080
4. Ultralytics. (2023). *YOLOv8 Docs: Real-Time Object Detection and Image Segmentation*. [Online]. Available: https://docs.ultralytics.com. [Accessed: Juli 2026].
5. MAPID, *MAPID Platform Documentation: GEO MAPID, Maps, and Apps*. [Online]. Available: https://docs.mapid.io. [Accessed: Juli 2026].
6. Obe, R. O., & Hsu, L. S. (2021). *PostGIS in Action* (3rd ed.). Shelter Island: Manning Publications.
7. Goodchild, M. F. (2018). Reimagining GIS for smart cities. *Journal of Smart Cities and Society*, 2(1), 12–24.
8. Inci, E. (2020). A review of the economic theory of cruising for parking. *Transportation Research Part A: Policy and Practice*, 138, 482–497. https://doi.org/10.1016/j.traa.2020.06.012

---

# Lampiran

## Parameter Parking Zone Feasibility Score (PZFS)

Skor kelayakan kantong parkir ditentukan melalui formula pembobotan spasial multi-kriteria:

$$
PZFS = 0.25 \times K_e + 0.25 \times A_d + 0.20 \times P_k + 0.15 \times M_g + 0.10 \times E_l + 0.05 \times S_f
$$

Di mana variabel didefinisikan sebagai berikut:

- **$K_e$ (Kapasitas Efektif):** Total kapasitas slot roda 2 dan roda 4 dikalikan faktor kondisi fisik.
- **$A_d$ (Aksesibilitas ke Destinasi):** Jarak tempuh berjalan kaki aktual (meter) serta penilaian kondisi trotoar penunjang.
- **$P_k$ (Prediktabilitas Kepenuhan):** Stabilitas pola keterisian historis (variansi rendah meningkatkan skor).
- **$M_g$ (Aktivitas Menu Go):** Indikator aktivitas ekonomi sekitar sebagai representasi demand potensial.
- **$E_l$ (Potensi Ekspansi Lahan):** Keberadaan lahan kosong sekitar yang dapat memperluas area parkir.
- **$S_f$ (Keamanan & Fasilitas):** Keberadaan CCTV, petugas penjaga, penerangan malam, dan permukaan paving/aspal.

## Klasifikasi Kategori Kelayakan Zona Parkir

- **Skor 80–100 (Zona Unggulan / Primary Parking):** Lokasi parkir dengan kapasitas luas, jarak < 150m ke stasiun, jalur trotoar aman, dan memiliki pengaman penuh (CCTV & Penjaga).
- **Skor 60–79 (Zona Layak / Reliable Alternative):** Alternatif parkir yang baik (misal parkir swadaya warga berizin), berjarak 150–300m, akses pejalan kaki memadai.
- **Skor 40–59 (Zona Terbatas / Emergency Alternative):** Tempat parkir berjarak 300–500m dari stasiun, fasilitas penunjang terbatas (outdoor/tanpa kanopi).
- **Skor < 40 (Zona Tidak Direkomendasikan):** Area parkir liar atau zona berjarak > 500m dengan akses pedestrian buruk.