# CrowdPark AI — Predictive Parking Advisor for High-Demand Destinations
### MAPID WebGIS Competition 2026 | Mass Transportation Edition

---

## 1. Konsep Utama

**"Parkir Cerdas Berbasis AI untuk Destinasi Padat Pengunjung"**

Sebuah WebGIS interaktif berbasis AI yang membantu orang menemukan dan merencanakan parkir di sekitar **destinasi mana pun yang berpotensi ramai** — secara real-time dan prediktif. Destinasi ini sifatnya umum: bisa titik transit (stasiun, terminal, halte), tapi bisa juga venue konser/event, tempat wisata, stadion olahraga, mall saat weekend/sale, sampai lokasi acara musiman lainnya. Benang merahnya sama: ada lonjakan kebutuhan parkir yang sulit diprediksi orang awam sebelum mereka tiba di lokasi.

Sistem ini tidak hanya menampilkan lokasi parkir, tetapi secara aktif menganalisis pola kapasitas, memprediksi kepenuhan di masa depan, dan memberikan rekomendasi alternatif parkir yang actionable — langsung di dalam interface peta.

Produk ini berada di irisan antara **mobilitas masyarakat**, **urban planning**, dan **ekonomi kawasan**: menjawab inefisiensi penggunaan lahan di sekitar titik-titik keramaian yang selama ini tidak terdata dengan baik.

> **Catatan cakupan:** Studi kasus MVP di dokumen ini banyak memakai contoh stasiun KRL (karena datanya paling siap disurvei dalam waktu kompetisi), tapi ini murni contoh, bukan batasan. Logika dan arsitektur produknya generik untuk **destinasi apa pun yang punya pola keramaian** — mulai dari transit hub, venue konser, tempat wisata, sampai stadion — sehingga bisa direplikasi ke kasus lain tanpa ubah arsitektur besar.

---

## 2. Masalah Nyata

Setiap kali ada destinasi yang mendadak ramai — mau itu naik kereta di jam sibuk, nonton konser, jalan-jalan ke tempat wisata pas long weekend, atau nonton pertandingan olahraga — orang sering menghadapi satu masalah yang tampak sederhana namun berdampak besar:

> **Mereka kehabisan lahan parkir di titik tujuan saat momen ramai.**

Akibat yang ditimbulkan bukan sekadar ketidaknyamanan:

- Keterlambatan (ketinggalan kereta, telat masuk venue, telat sesi tur) karena harus mencari parkir alternatif secara manual
- Parkir liar di badan jalan, trotoar, dan lahan kosong tanpa izin di sekitar lokasi ramai
- Lahan kosong potensial di sekitar destinasi tidak dioptimalkan karena tidak ada informasi
- Potensi ekonomi parkir swadaya tidak terdistribusi merata — yang dekat lokasi selalu penuh, yang 200 meter di belakang tidak diketahui siapa pun
- Tidak ada sistem prediksi — pengunjung tiba di lokasi dulu, baru tahu parkir penuh, terutama untuk event yang sifatnya musiman/insidental (konser, festival, hari libur wisata)

Masalah ini sama persis pola-nya baik untuk perjalanan harian (commuting) maupun perjalanan sesekali (leisure, event) — bedanya cuma jenis lonjakan dan seberapa bisa diprediksi jadwalnya.

*(Contoh ilustratif yang dipakai di sepanjang dokumen ini banyak mengambil kasus stasiun KRL, tapi pola masalah yang sama berlaku untuk venue konser, tempat wisata, dan lokasi event lainnya.)*

---

## 3. Pertanyaan Utama Produk

Produk ini dibangun untuk menjawab tiga pertanyaan inti — berlaku untuk destinasi apa pun, entah itu titik transit harian atau lokasi event sesekali:

**P1 — Situasi Saat Ini:**
> "Parkir mana yang masih tersedia di sekitar lokasi X sekarang?"

**P2 — Prediksi Ke Depan:**
> "Kalau saya datang jam 19:00 nanti malam (mau nonton konser/naik kereta/jalan-jalan), apakah parkir di sana bakal penuh?"

**P3 — Rekomendasi Alternatif:**
> "Jika penuh, di mana parkir alternatif terdekat yang masih punya kapasitas, dan berapa jaraknya dari pintu masuk lokasi?"

Ketiga pertanyaan ini dijawab oleh AI secara otomatis dan interaktif, langsung dari dalam interface peta — bukan hanya dari data mentah yang ditampilkan pasif.

---

## 4. Data Panitia yang Digunakan

### A. Data Mission Menu Go — Data Utama

**Menu Go** menjadi tulang punggung data ekonomi kawasan di sekitar destinasi dalam produk ini.

- **Yang diambil:** Data transaksi dan aktivitas ekonomi (warung, PKL, jasa parkir informal, minimarket) di sekitar radius destinasi/lokasi ramai
- **Relevansi:** Distribusi aktivitas ekonomi berbasis lokasi mencerminkan kepadatan manusia dan pola mobilitas — baik itu pola harian (commuting) maupun lonjakan insidental (event)
- **Cara pakai:**
  - Identifikasi zona dengan aktivitas tinggi Menu Go → indikasi kepadatan manusia di jam/hari tertentu
  - Korelasikan dengan kapasitas parkir → area ekonomi aktif = potensi parkir penuh
  - Analisis tren transaksi per jam/tanggal → proxy untuk estimasi jam sibuk parkir tanpa perlu sensor fisik, termasuk lonjakan mendadak saat ada event
  - Deteksi lahan kosong potensial (zona rendah aktivitas Menu Go namun dekat destinasi) → kandidat parkir baru

**Insight yang bisa dihasilkan (contoh kasus stasiun):**
- "Zona di sekitar Stasiun Bekasi memiliki aktivitas Menu Go tertinggi antara 07:00–09:00 → prediksi kebutuhan parkir meningkat 80% di jam ini"
- "Ada 3 titik aktivitas Menu Go rendah di radius 300m → potensi lahan parkir yang belum dimanfaatkan"

---

### B. Data Community Maps

- **Yang diambil:** Data POI (point of interest) yang dikontribusi komunitas — termasuk fasilitas, landmark, dan area publik di sekitar destinasi
- **Cara pakai:**
  - Pemetaan ekosistem sekitar destinasi: pintu keluar/masuk, halte, pedagang, jalan akses
  - Identifikasi "choke points" — titik penyempitan yang mempengaruhi arus ke parkir
  - Overlay dengan data kapasitas parkir untuk analisis aksesibilitas multi-layer
  - Validasi keberadaan parkir swadaya yang belum terdaftar resmi

---

### C. Survey Activities (MAPID Apps)

- **Yang diambil:** Data activity berbasis lokasi dari pengguna MAPID Apps
- **Cara pakai:**
  - Pola check-in dan aktivitas di sekitar destinasi → proxy real-world mobility
  - Estimasi kepadatan pengunjung per jam berdasarkan volume activity
  - Validasi prediksi AI: apakah volume activity berkorelasi dengan kapasitas parkir penuh?
  - Deteksi anomali: hari/tanggal tertentu atau event yang menyebabkan lonjakan aktivitas di luar pola normal — ini penting khusus untuk destinasi non-harian seperti venue event atau tempat wisata musiman

---

## 5. Data Lapangan yang Perlu Dikumpulkan

### A. Data Kapasitas dan Kondisi Parkir

**Target objek survei:** Semua kantong parkir dalam radius 500m dari destinasi target

**Yang didata:**
- Nama dan tipe parkir (resmi pengelola, swadaya warga, privat gedung, liar)
- Koordinat GPS pintu masuk dan area parkir
- Kapasitas total (jumlah slot kendaraan roda 2 dan roda 4)
- Jam operasional
- Tarif (per jam atau flat, termasuk tarif khusus saat event kalau ada)
- Kondisi fisik: covered/outdoor, permukaan (aspal, tanah, paving), CCTV ada/tidak, penjaga ada/tidak
- Foto kondisi aktual (diupload via MAPID Apps)
- Kapasitas aktual pada beberapa snapshot waktu (pagi, siang, sore, malam — dan idealnya juga snapshot pas ada event, jika destinasi termasuk kategori event/wisata)

**Tools:** MAPID Apps survey form + foto geotagged

---

### B. Data Akses dan Konektivitas ke Destinasi

**Target:** Jalur dari parkir ke pintu masuk destinasi

**Yang didata:**
- Jarak tempuh sebenarnya (bukan garis lurus) dari parkir ke pintu masuk
- Kondisi jalur: trotoar ada/tidak, kondisi trotoar, penerangan, keamanan
- Moda micro-mobility yang tersedia: ojek, becak, jalan kaki, shuttle
- Titik konflik: area parkir liar yang menghalangi akses ke destinasi
- Aksesibilitas difabel: ada/tidak ramp, guiding block, dll

**Relevansi:** Jarak + kondisi akses menentukan "nilai nyata" sebuah kantong parkir — parkir 300m dengan trotoar baik lebih bernilai dari parkir 100m tanpa akses yang layak

---

### C. Data Lingkungan dan Lahan Sekitar Destinasi

**Target:** Lahan kosong dan semi-kosong dalam radius 500m

**Yang didata:**
- Keberadaan lahan kosong: koordinat, luas estimasi, status penggunaan saat ini
- Kepemilikan lahan (publik/privat) jika bisa diidentifikasi secara visual
- Hambatan fisik: banjir, konstruksi, pagar permanen
- Potensi konversi: apakah secara fisik bisa dijadikan kantong parkir sementara atau permanen (termasuk parkir dadakan khusus event)
- Kondisi lingkungan: keamanan, pencahayaan malam, akses kendaraan

**Relevansi:** Untuk analisis peluang ekspansi kapasitas parkir berbasis spasial (rekomendasi jangka menengah, bukan hanya navigasi real-time)

---

## 6. Analisis Spasial

### A. Analisis Kepadatan Parkir per Zona Destinasi

**Metode:** Kernel Density Estimation (KDE) di GEO MAPID

- Buat density map dari titik-titik parkir yang tersedia per destinasi
- Identifikasi zona dengan konsentrasi parkir tinggi vs rendah
- Overlay dengan data volume pengunjung destinasi (data penumpang/pengunjung jika tersedia)
- Output: Heatmap ketersediaan parkir per destinasi — mana yang "underprovided" vs "overprovided"

**Insight (contoh kasus stasiun):** "Stasiun A memiliki 12 kantong parkir dalam radius 300m, namun Stasiun B hanya punya 2 — padahal volume penumpangnya hampir sama"

---

### B. Analisis Arus Pengunjung dan Pola Mobilitas

**Metode:** Temporal flow analysis berdasarkan data Menu Go + Survey Activities

- Visualisasi volume aktivitas per jam/tanggal di sekitar setiap destinasi
- Identifikasi jam/hari puncak dan durasi rata-rata kepadatan
- Korelasi antara volume aktivitas dengan kepenuhan parkir (dari data survei lapangan)
- Proyeksi: "Pola hari biasa vs akhir pekan vs hari event berbeda signifikan di destinasi mana?"

**Output:** Timeline visualisasi pola mobilitas per destinasi — digunakan sebagai input model prediksi AI

---

### C. Analisis Konflik Ruang: Parkir Liar vs Ruang Publik

**Metode:** Overlay spatial + field photo tagging

- Overlay lokasi parkir liar (dari survei) dengan data ruang publik (trotoar, badan jalan, RTH)
- Identifikasi titik-titik di mana parkir liar mengokupasi ruang yang seharusnya publik
- Kuantifikasi: berapa meter trotoar terblokir, berapa persen badan jalan terpakai, dll
- Analisis downstream: apakah konflik ruang ini mempengaruhi arus masuk ke destinasi?

**Output:** Peta konflik ruang dengan scoring — "Titik konflik kritis" untuk diprioritaskan dalam rekomendasi

---

### D. Analisis Peluang Ekonomi Kantong Parkir Baru

**Metode:** Suitability analysis berbasis multi-kriteria (GEO MAPID)

Kriteria:
- Kedekatan dengan destinasi (< 500m)
- Lahan kosong atau underutilized (dari survei lapangan)
- Aksesibilitas kendaraan (ada jalan masuk)
- Rendah konflik ruang publik
- Korelasi aktivitas Menu Go di sekitarnya (potensi demand)

**Output:** Peta peluang lahan → "Titik X berpotensi dijadikan kantong parkir swadaya dengan demand estimasi 40–60 kendaraan/hari (atau per event, untuk destinasi non-harian)"

---

## 7. Skor Kelayakan Zona Parkir

Setiap kantong parkir dinilai dengan **Parking Zone Feasibility Score (PZFS)** — skor 0–100 yang mencerminkan kualitas dan nilai sebuah zona parkir untuk pengunjung suatu destinasi.

### Komponen Skor

| Komponen | Bobot | Indikator |
|----------|-------|-----------|
| **Kapasitas Efektif** | 25% | Total slot × kondisi fisik (full-covered = 100%, liar tanpa fasilitas = 40%) |
| **Aksesibilitas ke Destinasi** | 25% | Jarak nyata (bukan garis lurus) + kualitas jalur akses |
| **Prediktabilitas Kepenuhan** | 20% | Seberapa konsisten pola kapasitasnya (rendah variance = lebih reliable) |
| **Aktivitas Ekonomi Sekitar** | 15% | Proxy dari data Menu Go — zona aktif = demand tinggi tapi juga potensi alternatif |
| **Potensi Ekspansi** | 10% | Lahan kosong di sekitar, peluang tambah kapasitas |
| **Keamanan & Fasilitas** | 5% | CCTV, penjaga, penerangan malam |

### Klasifikasi Zona

- **Skor 80–100:** Zona Unggulan (Primary Parking Zone)
- **Skor 60–79:** Zona Layak (Reliable Alternative)
- **Skor 40–59:** Zona Terbatas (Emergency Alternative)
- **Skor < 40:** Zona Tidak Direkomendasikan

Skor ini ditampilkan secara visual di peta (warna hijau gradasi → merah) dan digunakan AI sebagai salah satu input utama dalam sistem rekomendasi.

---

## 8. Kecerdasan Buatan yang Diterapkan

### A. Deteksi Kapasitas dari Foto Survei

**Teknik:** Computer Vision — Object Detection (YOLOv8 atau MobileNet)

- Input: Foto kondisi parkir dari survei lapangan (geotagged via MAPID Apps)
- Output: Estimasi jumlah kendaraan + estimasi slot kosong dari foto
- Proses: Model mendeteksi kendaraan parkir dalam foto → hitung rasio terisi/kosong → kalibrasikan dengan kapasitas total yang diinput manual
- Use case: Validasi data kapasitas survei, deteksi kondisi aktual saat update lapangan

**Catatan untuk tim:** Model CV tidak harus real-time dari kamera; cukup dari foto yang diunggah periodik via MAPID Apps.

---

### B. Prediksi Arus dan Kepenuhan Berbasis Waktu

**Teknik:** Time-series Forecasting (Facebook Prophet atau LSTM sederhana)

- Input: Historical capacity data (dari survei berulang) + timestamp + hari/jam/hari libur/jadwal event
- Output: Prediksi kapasitas % untuk jam tertentu di masa depan (±4 jam ke depan untuk pola harian; bisa juga prediksi H-1 untuk event terjadwal)
- Feature utama: Jam, hari dalam seminggu, hari libur nasional, ada-tidaknya event di sekitar lokasi, cuaca (opsional)
- Validasi: Bandingkan prediksi vs data survei aktual di hari/event berikutnya

**Output di interface:** "Prediksi jam 19:00: 91% penuh (confidence: 87%)"

---

### C. Klasifikasi Tipe dan Kualitas Parkir

**Teknik:** Multi-class Classification (Random Forest atau Gradient Boosting)

- Input: Fitur parkir dari survei (luas, tipe, fasilitas, jarak, aksesibilitas, tarif)
- Output: Label tipe parkir → Unggulan / Layak / Terbatas / Tidak Direkomendasikan
- Selaras dengan PZFS (Parking Zone Feasibility Score)
- Digunakan untuk auto-classify parkir baru yang ditambahkan ke database tanpa perlu re-scoring manual

---

### D. Sistem Rekomendasi Zona Parkir

**Teknik:** Rule-based + Collaborative Scoring

- Input: Destinasi tujuan user + jam/tanggal kedatangan + preferensi (jarak, harga, tipe)
- Logic:
  1. Ambil semua parkir dalam radius 500m dari destinasi target
  2. Predict kapasitas masing-masing untuk jam/tanggal yang dipilih
  3. Rank berdasarkan PZFS + prediksi kapasitas + jarak
  4. Filter berdasarkan preferensi user
  5. Output Top 3 rekomendasi dengan reasoning
- **Output di interface:** "Kami rekomendasikan Parkir Swadaya B (150m, prediksi 42% penuh, Rp1.500/jam, Skor 78/100)"

---

### E. AI Insight Panel dalam Interface

**Ini yang wajib visible langsung di WebGIS — bukan background process.**

Komponen AI Insight yang tampil di interface:

1. **Capacity Predictor Card:**
   > "🤖 Parkir ini diprediksi **92% penuh** jam 19:00 nanti. Confidence: 88%."

2. **Smart Recommendation Bubble:**
   > "Parkir utama diprediksi penuh. Alternatif terbaik: Parkir Swadaya B — 150m dari pintu masuk, 42% penuh, Rp1.500/jam."

3. **Zone Insight Summary:**
   > "Zona destinasi ini memiliki 7 kantong parkir. Jam sibuk terpadat: 07:00–09:00 & 17:30–19:30. Rata-rata tersisa 2 dari 7 parkir di jam sibuk."

4. **Natural Language Query (Opsional):**
   > User ketik: "Parkir mana yang paling aman untuk motor di sekitar Stasiun Bekasi?"
   > AI jawab: "[Parkir A] adalah pilihan terbaik — ada CCTV, penjaga, covered, 200m dari pintu masuk."

---

## 9. Bentuk WebGIS

### Halaman Overview (Landing Page)

Halaman pertama yang dilihat user. Berisi:
- Ringkasan kondisi parkir destinasi-destinasi utama hari ini: berapa yang available vs full
- Stats nasional/regional: Total destinasi terpantau, total kapasitas terdokumentasi, jam/hari paling kritis
- CTA langsung ke peta: "Cek Parkir di Lokasi Tujuan Saya"
- Brief tentang bagaimana AI bekerja di balik platform ini

---

### Peta Utama (Core WebGIS Page)

Halaman inti aplikasi. Terdiri dari tiga panel:

**Panel Kiri — Search & Filter:**
- Search bar autocomplete (cari destinasi atau nama parkir)
- Filter: tipe parkir, status kapasitas, jarak, fasilitas
- Time picker: "Prediksi untuk jam/tanggal berapa?"

**Panel Tengah — Peta Interaktif (MAPID MAPS basemap):**
- Markers destinasi (biru) + markers parkir (warna berdasarkan status kapasitas)
- Hover marker → tooltip preview kapasitas
- Click marker → buka panel kanan
- Distance ring visualization saat destinasi dipilih (radius 200m, 500m)
- Layer toggle: parkir resmi / swadaya / lahan potensial / konflik ruang

**Panel Kanan — Detail & AI Recommendation:**
- Nama, alamat, foto parkir
- Real-time capacity bar + status badge
- PZFS Score visual
- AI Predictive Panel (interaktif) — inti dari interface
- List rekomendasi alternatif jika parkir target prediksi penuh

---

### Filter & Layer Control

Layer yang bisa di-toggle user:
- Parkir Resmi (pengelola destinasi)
- Parkir Swadaya
- Parkir Liar (titik konflik)
- Lahan Potensial (hasil analisis peluang)
- Heatmap Kepadatan (volume parkir per zona)
- Radius Zone (200m / 500m dari destinasi)
- Data Menu Go Overlay (aktivitas ekonomi kawasan)

---

### Simulator Skenario

Fitur khusus untuk user yang ingin merencanakan perjalanan:

- **Input:** Pilih destinasi tujuan + hari/tanggal + jam kedatangan
- **Output:** Simulasi kondisi parkir untuk skenario tersebut
  - Prediksi kapasitas semua parkir sekitar destinasi
  - Ranking rekomendasi dinamis berdasarkan input
  - Visual: Color-coded markers berubah sesuai prediksi jam yang dipilih
  - Timeline slider: Geser jam → lihat perubahan prediksi kapasitas secara visual
- **Use case:** "Gw mau ke konser jam 19:00, atau naik kereta jam 06:30 vs 08:00 — parkir mana yang masih kosong?"

---

## 10. Output Spasial Akhir

Produk ini menghasilkan beberapa output spasial yang bisa diakses publik dan digunakan stakeholder:

| Output | Format | Audience |
|--------|--------|----------|
| **Peta Kapasitas Parkir Real-time** | WebGIS interaktif | Pengunjung, pengguna harian |
| **Peta Prediksi Kapasitas** | WebGIS + heatmap | Pengunjung yang mau planning |
| **Peta Konflik Ruang Parkir** | Layer WebGIS | Pemda, Dinas Perhubungan, pengelola destinasi |
| **Peta Peluang Lahan Parkir Baru** | Layer WebGIS + laporan | Pengelola destinasi, investor, pemda |
| **PZFS Scoring Map** | WebGIS layer | Pengelola destinasi, pengelola parkir, policy maker |
| **Trend Analysis Dashboard** | Dashboard analytics | Pengelola destinasi, Dishub, MAPID, perencana kota |
| **Dataset Parkir Terstruktur** | GEO MAPID + metadata | Peneliti, policy maker |

Output spasial ini dirancang agar langsung bisa digunakan dalam pengambilan keputusan — bukan hanya visualisasi dekoratif.

---

## 11. Validasi

### A. Validasi Kecerdasan Buatan

- **Prediksi kapasitas:** Bandingkan prediksi model dengan observasi lapangan di hari dan jam berbeda (minimal 3 titik waktu berbeda per parkir)
- **Metrik:** Mean Absolute Error (MAE) kapasitas prediksi vs aktual; target MAE < 10%
- **Deteksi objek CV:** Bandingkan hitungan AI dari foto vs hitungan manual observasi
- **Threshold minimum:** AI baru digunakan di interface jika confidence ≥ 70%
- **Fallback:** Jika data tidak cukup untuk model, AI panel tampilkan "Data terbatas — prediksi tidak tersedia, gunakan data historis terdekat"

---

### B. Validasi Spasial

- **Akurasi koordinat:** Semua titik parkir diverifikasi koordinatnya melalui field survey (GPS MAPID Apps) — tidak hanya berdasarkan estimasi visual
- **Konsistensi radius:** Analisis jarak ke destinasi menggunakan actual road distance (Leaflet routing), bukan Euclidean distance
- **PZFS cross-check:** Skor kelayakan divalidasi dengan feedback dari pengunjung aktual destinasi (apakah parkir yang skor tinggi memang dirasakan lebih baik?)
- **Layer overlay accuracy:** Pastikan tidak ada spatial mismatch antara layer parkir, konflik ruang, dan lahan potensial

---

### C. Validasi Sosial

- **User testing mini:** Demonstrasikan kepada minimal 5 pengunjung aktual, kumpulkan feedback apakah rekomendasi AI terasa relevan dan dipercaya
- **Peer validation:** Libatkan pengelola parkir atau petugas destinasi untuk konfirmasi akurasi data kapasitas yang diinput
- **Ethics check:** Pastikan data parkir liar yang ditampilkan tidak digunakan untuk tindakan penertiban tanpa proses proper — produk ini bersifat informatif dan rekomendatif, bukan regulatory
- **Privacy:** Tidak ada data identitas personal yang dikumpulkan atau ditampilkan — hanya data agregat dan lokasi

---

## 12. Risiko Konsep

### Risiko Terbesar: Dianggap Alat Penertiban Parkir Liar

**Deskripsi risiko:** Peta yang menampilkan titik parkir liar dan konflik ruang dapat disalahartikan — atau benar-benar digunakan — sebagai tools untuk menertibkan parkir liar, yang berpotensi merugikan pihak yang mengandalkan parkir informal (pengelola swadaya, komunitas setempat).

**Mitigasi:**
- Framing produk selalu sebagai **advisory tool untuk pengunjung** — bukan regulatory tool
- Layer "parkir liar/konflik ruang" diberi label informatif: "Titik ini memiliki potensi gangguan aksesibilitas — disarankan cari alternatif" — bukan "parkir ilegal"
- Sertakan disclaimer jelas di interface: "Data ini bersifat informatif. Produk ini tidak berafiliasi dengan proses penertiban"
- Libatkan perspektif komunitas dalam validasi sosial sebelum launch

---

### Risiko Lain

**R2 — Data Survei Tidak Cukup:**
- Survei lapangan terbatas waktu dan anggota tim
- Mitigasi: Fokus pada 3–5 destinasi prioritas saja; kedalaman lebih penting dari cakupan luas
- Gunakan data Menu Go sebagai proxy untuk estimasi zona yang belum tersurvei

**R3 — Model AI Akurasi Rendah (Underfitting):**
- Historical capacity data mungkin terbatas (baru dikumpulkan saat kompetisi), apalagi untuk destinasi event yang jadwalnya jarang
- Mitigasi: Kombinasikan ML model dengan rule-based logic; sertakan confidence level yang jujur di interface
- Transparansi: Tampilkan "Prediksi berdasarkan X data poin" agar juri dan user tahu limitasinya

**R4 — Ketergantungan pada Platform MAPID:**
- GEO MAPID, MAPID Maps, MAPID Apps wajib digunakan — keterbatasan platform bisa jadi hambatan teknis
- Mitigasi: Kenali constraint platform lebih awal di minggu pertama; pastikan tim developer familiar sebelum development dimulai

**R5 — Parkir Swadaya Tidak Mau Didata:**
- Beberapa pengelola parkir informal mungkin tidak terbuka untuk disurvei
- Mitigasi: Pendekatan informal, jelaskan bahwa data digunakan untuk promosi parkir mereka (bukan penertiban); tawarkan mereka visibilitas di platform

**R6 — Kapasitas Data Berubah Cepat / Musiman:**
- Parkir swadaya bisa buka-tutup kapan saja, kapasitas bisa berubah; destinasi event pun jadwalnya tidak selalu tetap
- Mitigasi: Tandai data dengan "terakhir diverifikasi [tanggal]"; buat mekanisme update mudah via MAPID Apps untuk tim lapangan

---

## 13. Ruang Lingkup yang Realistis

Mengingat waktu development 7 minggu (7 Agustus – 14 September 2026) dan kapasitas tim, MVP difokuskan pada **satu jenis destinasi sebagai studi kasus utama (stasiun KRL Jabodetabek)**, dengan arsitektur yang tetap generik agar bisa diperluas ke jenis destinasi lain (venue event, tempat wisata, dsb) di fase berikutnya.

> **Catatan Update v3.0 (12 Sep 2026):** Status di bawah ini diperbarui untuk mencerminkan implementasi aktual dengan stack SvelteKit + Supabase (bukan rencana awal React + Express + VPS).

### Yang PASTI Bisa Dikerjakan (MVP)
- ✅ Survei 2 stasiun di Yogyakarta: Stasiun Tugu dan Stasiun Lempuyangan *(cakupan disesuaikan dari rencana awal 3–5 stasiun Jabodetabek)*
- ✅ Database parkir terdata dengan kapasitas: tabel `parking_lots`, `stations`, `observations`, `walk_distances` di Supabase
- ✅ WebGIS interaktif menggunakan Leaflet.js (via npm package) di dalam SvelteKit
- ✅ Estimasi keterisian berbasis data historis observasi
- ✅ AI Insight panel (Gemini API via Edge Function `ai-insight`) yang menghasilkan narasi rekomendasi
- ✅ Rekomendasi alternatif otomatis dari AI dengan pengurutan SPP
- ✅ Responsive desktop + mobile
- ✅ Auth pengguna: Login, Register, OTP Verification (Supabase Auth)
- ✅ Fitur saved spots per pengguna (`user_saved_spots`)
- ✅ Fitur kendaraan per pengguna (`user_vehicles`)
- ✅ Deploy frontend via CapRover (Dockerfile multi-stage)
- ✅ Edge Functions aktif di Supabase: `parking-estimate`, `ai-insight`

### Yang MUNGKIN Dikerjakan (Jika Waktu Memungkinkan)
- ⭐ Computer Vision sederhana untuk estimasi kapasitas dari foto
- ⭐ Natural language query panel
- ⭐ Push notification untuk kapasitas kritis
- ⭐ Export data / sharing fitur
- ⭐ Pilot tambahan di 1 destinasi non-transit (mis. tempat wisata atau venue event) untuk membuktikan generalisasi konsep

### Yang TIDAK Akan Dikerjakan di Fase Ini
- ❌ Booking dan payment integration
- ❌ Real-time sensor feed (membutuhkan hardware)
- ❌ Coverage seluruh Indonesia atau seluruh Jabodetabek
- ❌ Native mobile app (web responsif sudah cukup)
- ❌ Multi-language (Bahasa Indonesia saja)
- ❌ Admin dashboard manual update capacity (digantikan alur survei + Supabase direct ingest)

---

## 14. Kekuatan dan Kelemahan Ide

### Kekuatan

| # | Kekuatan | Dampak |
|---|----------|--------|
| **K1** | **Problem nyata dan sangat relatable** — Semua orang pernah kesulitan cari parkir, entah mau naik kereta, nonton konser, atau jalan-jalan | Juri mudah empati, narasi kuat |
| **K2** | **AI yang actionable, bukan dekoratif** — Rekomendasi langsung bisa dipakai untuk keputusan saat itu juga | Sesuai penilaian: Kualitas AI & Insight |
| **K3** | **Irisan tema kuat** — Mobilitas masyarakat + urban planning + ekonomi kawasan sekaligus | Nilai lebih di kriteria Relevansi Ide |
| **K4** | **Data strategy yang konkret** — Menu Go, Community Maps, Survey Activities semua ada use case-nya | Juri lihat tim tahu cara pakai data MAPID |
| **K5** | **Output spasial yang beragam** — Dari peta pengunjung sampai rekomendasi policy maker | Potensi implementasi luas |
| **K6** | **PZFS Scoring** — Original framework yang bisa jadi differentiator dibanding tim lain | Menunjukkan analytical depth |
| **K7** | **Simulator skenario** — UX yang intuitif dan powerful, mudah dipresentasikan ke juri | Nilai lebih di Interaktivitas WebGIS |
| **K8** | **Konsep generik lintas jenis destinasi** — Tidak terkunci hanya di transportasi massal, bisa dipakai untuk parkir event, wisata, atau lokasi ramai apa pun | Menunjukkan skalabilitas & orisinalitas ide ke juri |

---

### Kelemahan

| # | Kelemahan | Mitigasi |
|---|-----------|----------|
| **L1** | **Data awal sangat terbatas** — Model AI perlu data historis yang cukup, sementara tim baru mulai survei | Gunakan rule-based logic sebagai fallback; training data dari proxy Menu Go |
| **L2** | **Ketergantungan pada update manual** — Real-time capacity bergantung pada tim yang update secara berkala | Buat admin update interface yang mudah; jadwalkan update rutin 2–3x/hari |
| **L3** | **Coverage terbatas** — Hanya 3–5 destinasi, tidak representatif seluruh jenis destinasi ramai | Framing sebagai pilot project yang scalable; fokus kedalaman, bukan luas |
| **L4** | **Akurasi prediksi AI bisa dipertanyakan** — Dengan data terbatas, model mungkin underfit, apalagi untuk destinasi event yang datanya jarang | Tampilkan confidence level jujur; jangan overclaim akurasi |
| **L5** | **Kompleksitas teknis tinggi** — CV + time-series + geospatial + WebGIS dalam satu produk, butuh skill developer handal | Prioritaskan fitur bertahap; mulai dari yang paling kuat impact-nya |
| **L6** | **Risiko sosial** — Persepsi sebagai alat penertiban parkir liar | Framing dan disclaimer yang hati-hati sejak desain awal |

---

## 15. Implementasi Aktual

> Seksi ini ditambahkan pada **12 September 2026** untuk mendokumentasikan kondisi implementasi nyata di akhir periode kompetisi, dibandingkan dengan rencana awal di dokumen konsep ini.

### 15.1 Perbandingan Arsitektur: Rencana vs Aktual

| Komponen | Rencana Awal (Dokumen Konsep) | Implementasi Aktual |
|---|---|---|
| **Frontend** | React JS + Leaflet.js | **SvelteKit** + Svelte 5 Runes + Leaflet.js via npm |
| **UI Library** | Tidak dispesifikasi | **shadcn-svelte** + Tailwind CSS v4 |
| **Backend API** | Node.js + Express.js REST API | **Supabase Edge Functions** (Deno runtime) — tidak ada Express |
| **Auth** | Tidak ada (MVP tanpa login) | **Supabase Auth**: signIn, signUp, signOut, verifyOtp (OTP via email) |
| **Database Host** | PostgreSQL + PostGIS di VPS mandiri | **Supabase PostgreSQL + PostGIS** (cloud, `ap-southeast-1`) |
| **ML/Analisis** | Python layer dipanggil dari Express | **Python FastAPI** terpisah, dipanggil dari Edge Functions via `ML_SERVICE_URL` |
| **Deployment** | VPS + Docker + Nginx | **CapRover** (Dockerfile multi-stage + `captain-definition`) |

### 15.2 Stack Teknologi Aktual

**Frontend:**
- SvelteKit dengan `@sveltejs/adapter-node`
- Svelte 5 menggunakan Runes: `$state`, `$derived`, `$effect`
- Tailwind CSS v4
- shadcn-svelte sebagai komponen UI
- Leaflet.js via package npm untuk peta interaktif
- `@supabase/ssr` untuk Supabase client di SvelteKit

**Backend (Serverless):**
- Supabase Auth untuk seluruh alur autentikasi
- Dua Supabase Edge Functions (Deno), di-deploy ke region `ap-southeast-1`:
  - `parking-estimate`: menerima `lot_id, day, hour, vehicle`, query view `parking_lots_geo`, panggil ML service, kembalikan objek `ParkingSpot`
  - `ai-insight`: menerima `lot_ids, day, hour, vehicle`, query data lot-lot parkir secara paralel, panggil ML service, panggil Gemini API untuk narasi, urutkan hasil berdasarkan SPP, kembalikan `{ narasi, lots }`
- Semua API call dilakukan melalui Supabase SDK langsung dari browser — tidak ada server HTTP terpisah

**ML Service:**
- Python FastAPI, berjalan sebagai service terpisah
- Dipanggil dari Edge Functions via environment secret `ML_SERVICE_URL`

### 15.3 Skema Database Aktual (Supabase)

Database aktif di project Supabase `cdmhqekvljkozvifgkxr` (region `ap-southeast-1`). Tabel dan view yang ada:

| Nama | Tipe | Keterangan |
|---|---|---|
| `stations` | Tabel | Data titik stasiun transit (PostGIS GEOGRAPHY) |
| `parking_lots` | Tabel | Data kantong parkir dengan geometry, kapasitas, tarif |
| `observations` | Tabel | Log observasi keterisian berbasis waktu (append-only) |
| `walk_distances` | Tabel | Cache jarak berjalan kaki pra-komputasi |
| `user_saved_spots` | Tabel | Spot parkir yang disimpan per pengguna (terhubung ke `auth.users`) |
| `user_vehicles` | Tabel | Kendaraan terdaftar per pengguna |
| `parking_lots_geo` | View | Join `parking_lots` + `walk_distances`, mengekspos kolom `lat` dan `lng` sebagai float dari geography |

Row Level Security (RLS) diberlakukan pada semua tabel. Data seed awal mencakup: Stasiun Yogyakarta (Tugu) dan Parkir Timur Lempuyangan.

### 15.4 Alur Auth yang Diimplementasikan

Tiga layar auth telah dibuat:
- **LoginScreen.svelte**: form email + password, terhubung ke `supabase.auth.signInWithPassword`
- **RegisterScreen.svelte**: form registrasi, terhubung ke `supabase.auth.signUp`
- **OtpScreen.svelte**: verifikasi OTP via email, terhubung ke `supabase.auth.verifyOtp`

Seluruh state auth dikelola melalui Supabase SDK, tidak ada sesi server manual.

### 15.5 Layer API Frontend

Satu file `api.ts` mengekspor semua fungsi untuk:
- Auth (signIn, signUp, signOut, verifyOtp)
- Data parkir (query lot, estimasi keterisian via Edge Function)
- AI Insight (panggil Edge Function `ai-insight`)
- Saved spots (CRUD via Supabase SDK)
- Vehicles (CRUD via Supabase SDK)

Tidak ada panggilan HTTP langsung ke backend server manapun dari frontend — semua melalui supabase-js.

### 15.6 Fitur yang Tidak Terealisasi di MVP Ini

Dibandingkan rencana awal di dokumen konsep, beberapa fitur tidak diimplementasikan di MVP kompetisi ini:

- PZFS Scoring otomatis (implementasi parsial, tidak live di UI)
- Simulator skenario dengan timeline slider visual
- Analytics dashboard (admin view)
- Layer toggle untuk parkir liar dan lahan potensial
- Computer Vision untuk estimasi kapasitas dari foto
- Capacity trend chart per parkir

Ketidaktersediaan fitur-fitur ini disebabkan perubahan arsitektur yang terjadi di tengah periode development dan prioritas untuk memastikan alur data inti (estimasi + AI Insight) berjalan stabil sebelum deadline.

---

*Concept Document — CrowdPark AI: Predictive Parking Advisor for High-Demand Destinations*
*MAPID WebGIS Competition 2026 | Mass Transportation Edition*
*Dokumen ini adalah panduan konsep internal tim untuk pengembangan produk dan proposal submission.*
*Terakhir diperbarui: 12 September 2026 (v3.0 — Implementasi Aktual)*
