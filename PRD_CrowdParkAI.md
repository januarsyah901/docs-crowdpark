# Product Requirement Document (PRD)
# CrowdPark AI — Predictive Parking Advisor for Mass Transit Hubs

**Tim:** KURAKURANINJA — Universitas Gadjah Mada, Universitas Bina Nusantara, Institut Teknologi Sepuluh Nopember
**Kompetisi:** MAPID WebGIS Competition 2026 — Mass Transportation Edition
**Target Deadline Submission:** 14 September 2026
**Versi Dokumen:** 2.1 (Update Observasi Lapangan & Timeline 5 Minggu — 31 Agustus 2026)

---

## 1. Executive Summary

**Masalah:** Komuter yang membawa kendaraan pribadi ke stasiun kereta tidak punya cara untuk mengetahui kondisi ketersediaan parkir sebelum tiba di lokasi. Informasi parkir yang ada saat ini bersifat statis (titik lokasi di peta umum) dan tidak menunjukkan pola keterisian menurut waktu, sehingga pengguna sering *cruising for parking* — berputar mencari tempat parkir yang menambah waktu tempuh dan kemacetan lokal di sekitar simpul transit.

**Solusi:** CrowdPark AI adalah WebGIS pendukung keputusan yang memetakan lokasi parkir di sekitar stasiun, menghitung estimasi keterisian berdasarkan profil historis (lokasi × hari × jam), menampilkan jarak berjalan kaki menuju pintu masuk stasiun, dan menyajikan **AI Insight** (didukung Gemini API) yang merangkum kondisi serta merekomendasikan pilihan parkir tanpa mengarang angka di luar data yang tercatat.

**Objektif MVP:**
- Memvalidasi alur data → analisis → visualisasi → AI Insight end-to-end pada 2 stasiun studi kasus nyata.
- Membuktikan estimasi keterisian dan Skor Prioritas Parkir (SPP) cukup akurat & bisa diperiksa ulang pengguna.
- Menjadi dasar yang bisa diperluas ke stasiun lain pasca-kompetisi (jalur produk real, bukan cuma demo sekali pakai).

**Lokasi Studi Kasus MVP:**
1. Stasiun Lempuyangan, Yogyakarta
2. Stasiun Tugu, Yogyakarta

---

## 2. User Personas

| Persona | Deskripsi | Kebutuhan Utama |
|---|---|---|
| **Komuter (Andi, 28)** | Naik KA komuter/jarak jauh dari Tugu/Lempuyangan, bawa motor/mobil pribadi ke stasiun. | Tahu sebelum berangkat: parkir mana yang kemungkinan masih ada slot saat dia tiba, dan seberapa jauh jalan kakinya. |
| **Pengelola Parkir (Bu Sri)** | Mengelola area parkir swadaya/resmi di sekitar stasiun. | Memahami pola jam sibuk untuk penjadwalan petugas; tidak mau input data ribet. |
| **Surveyor Tim (Fatih)** | Anggota tim yang turun lapangan mencatat kapasitas & keterisian. | Formulir survei sederhana via MAPID Apps, data cepat masuk ke sistem. |
| **Dinas Perhubungan (Pak Bimo)** | Melihat data awal kapasitas & keterisian untuk evaluasi kebijakan. | Halaman metodologi yang transparan soal sumber data dan keterbatasannya. |

---

## 3. User Stories & Epics

### Epic 1 — Peta Parkir Interaktif
- Sebagai **komuter**, saya ingin melihat lokasi parkir di sekitar stasiun pilihan saya di peta, supaya saya tahu opsi apa saja yang ada.
- Sebagai **komuter**, saya ingin markers parkir diwarnai sesuai level keterisian (rendah/sedang/tinggi), supaya saya bisa cepat menilai kondisi tanpa buka detail satu-satu.
- Sebagai **komuter**, saya ingin klik marker untuk lihat detail (kapasitas, tarif, jarak, waktu update), supaya saya bisa ambil keputusan dengan data lengkap.

### Epic 2 — Estimasi Berbasis Waktu Kedatangan
- Sebagai **komuter**, saya ingin memilih tanggal & jam kedatangan saya, supaya sistem menampilkan estimasi keterisian yang relevan dengan waktu itu, bukan data generik.
- Sebagai **komuter**, saya ingin tahu berapa banyak observasi yang mendasari estimasi tersebut, supaya saya paham tingkat keyakinannya.

### Epic 3 — Perbandingan & Skor Prioritas Parkir
- Sebagai **komuter**, saya ingin membandingkan beberapa lokasi parkir dalam satu tabel/kartu, supaya saya tidak perlu buka satu-satu.
- Sebagai **komuter**, saya ingin sistem mengurutkan opsi berdasarkan Skor Prioritas Parkir (SPP), supaya rekomendasi mempertimbangkan trade-off ketersediaan vs jarak jalan kaki.

### Epic 4 — AI Insight
- Sebagai **komuter**, saya ingin AI merangkum kondisi parkir di stasiun & waktu yang saya pilih dalam bahasa natural, supaya saya tidak perlu menafsirkan angka mentah sendiri.
- Sebagai **komuter**, saya ingin AI menjelaskan *alasan* di balik rekomendasi (bukan cuma angka), supaya saya percaya dan bisa cek ulang ke data sumber.
- Sebagai **komuter**, saya ingin AI memberi peringatan kalau data sudah lama tidak diperbarui atau belum cukup, supaya saya tidak salah kira info itu real-time.

### Epic 5 — Manajemen Data (Tim Internal)
- Sebagai **surveyor**, saya ingin mencatat kapasitas & keterisian via MAPID Apps (Survey Activities), supaya data lapangan masuk ke sistem tanpa proses manual berlapis.
- Sebagai **tim data**, saya ingin mengimpor/mengoreksi data parkir langsung ke database (via CSV/manual entry — bukan dashboard admin di MVP ini), supaya proses tetap ringan sesuai skala kompetisi.

### Epic 6 — Transparansi Metodologi
- Sebagai **pengguna mana pun**, saya ingin ada halaman metodologi yang menjelaskan sumber data, cara hitung estimasi, dan keterbatasannya, supaya saya tidak salah anggap semua data real-time.

---

## 4. Functional Requirements

| ID | Requirement | Prioritas |
|---|---|---|
| FR-1 | Sistem menampilkan peta interaktif (Leaflet.js + basemap MAPID MAPS) dengan layer titik parkir untuk Stasiun Lempuyangan & Tugu. | Must |
| FR-2 | Markers parkir diberi warna berdasarkan kategori keterisian: rendah (<50% → hijau), sedang (50–79% → kuning), tinggi (≥80% → merah). Warna dipilih dengan mempertimbangkan aksesibilitas color-blind (ditambahkan ikon/pola sebagai pembeda tambahan). | Must |
| FR-3 | Popup/panel detail lokasi menampilkan: nama parkir, kapasitas total, estimasi keterisian (%), jarak jalan kaki ke pintu stasiun, tarif, tipe parkir (resmi/swadaya), sumber data, jumlah observasi, waktu update terakhir, dan label confidence level. | Must |
| FR-4 | Kontrol pemilih tanggal & jam kedatangan (time picker) yang men-trigger ulang kalkulasi estimasi keterisian & SPP secara real-time tanpa reload halaman penuh. | Must |
| FR-5 | Perhitungan Rasio Keterisian = (kendaraan terparkir / kapasitas total) × 100%, dikelompokkan per lokasi, jenis kendaraan (motor/mobil), hari dalam seminggu, dan rentang jam. | Must |
| FR-6 | Estimasi keterisian menggunakan median dari data historis pada kombinasi lokasi × hari × rentang jam yang sama. Confidence level ditentukan oleh jumlah observasi: **Rendah** (<3 observasi → badge merah), **Sedang** (3–9 observasi → badge kuning), **Tinggi** (≥10 observasi → badge hijau). Jika 0 observasi, tampilkan label "Estimasi belum tersedia — data belum cukup". | Must |
| FR-7 | Perhitungan jarak berjalan kaki mengikuti jaringan jalan/jalur pejalan kaki (road network routing via OSRM atau Leaflet Routing Machine), bukan jarak garis lurus (Euclidean). | Must |
| FR-8 | Perhitungan Skor Prioritas Parkir menggunakan formula **SPP = 0.70 × Skor_Kapasitas + 0.30 × Skor_Jarak** untuk mengurutkan alternatif parkir. Bobot 70/30 dipilih karena ketersediaan slot adalah blocker primer (parkir penuh = tidak bisa digunakan sama sekali), sedangkan jarak adalah faktor kenyamanan sekunder. Kedua komponen dinormalisasi 0–100 sebelum dikalikan bobot. | Must |
| FR-9 | Fitur perbandingan multi-lokasi: user memilih hingga 3 parkir untuk dibandingkan dalam tabel/kartu berdampingan (kapasitas, estimasi, SPP, jarak, tarif). | Should |
| FR-10 | Panel AI Insight (Gemini API) yang menerima payload terstruktur (estimasi keterisian, jarak, tarif, SPP, jumlah observasi, waktu update) dan menghasilkan: (1) ringkasan kondisi parkir, (2) perbandingan antar lokasi, (3) rekomendasi beserta alasan berbasis data, (4) peringatan jika data tidak memadai atau sudah usang (>48 jam tidak diperbarui). | Must |
| FR-11 | AI Insight **hanya** menerima output analisis terstruktur dari backend — tidak pernah menerima data mentah (foto, form survei, CSV mentah) — untuk mencegah halusinasi angka dan lokasi fiktif. | Must |
| FR-12 | Halaman Metodologi yang menjelaskan: sumber data, formula SPP, metode estimasi, definisi confidence level, dan keterbatasan data (survei periodik, bukan real-time). | Should |
| FR-13 | Ingest data parkir melalui CSV import atau entri langsung ke database PostgreSQL (tanpa dashboard admin & sistem login di MVP). | Must |
| FR-14 | Integrasi pipeline data dari Survey Activities (MAPID Apps): data yang disubmit otomatis masuk ke tabel staging database tanpa entri manual berulang. Community Maps digunakan sebagai konteks POI pendukung. | Should |
| FR-15 | Search bar dengan autocomplete untuk memilih stasiun, dan filter jenis kendaraan (motor/mobil) yang men-filter tampilan marker & estimasi. | Should |
| FR-16 | Landing page/halaman overview yang menampilkan: ringkasan status parkir kedua stasiun (berapa yang available/kritis), statistik data terkumpul, dan CTA ke peta utama. | Should |

---

## 5. Non-Functional Requirements

| Kategori | Ketentuan |
|---|---|
| **Performa** | Waktu muat peta awal < 3 detik pada koneksi 4G rata-rata (diukur via Lighthouse). Respons query estimasi & AI Insight < 3 detik setelah time picker diubah. |
| **Skalabilitas** | Skema database harus mendukung penambahan stasiun baru hanya dengan INSERT data — tanpa perubahan struktur tabel atau logika backend. |
| **Keamanan** | API key Gemini dan credential database disimpan di server sebagai environment variable, tidak pernah diekspos ke client. Tidak ada data pribadi pengguna yang dikumpulkan (aplikasi read-only untuk publik). |
| **Reliabilitas Data** | Setiap estimasi wajib disertai: (1) label confidence level, (2) jumlah observasi, (3) waktu update terakhir. Sistem tidak boleh menampilkan label "real-time" jika sumber datanya survei periodik. |
| **UI/UX** | Desain minimalis, mobile-first. Warna status keterisian mengikuti palet color-blind safe (bukan hanya merah-hijau murni — ditambahkan ikon/pola sebagai pembeda). |
| **Akurasi AI** | Sebelum submission, AI Insight wajib diuji dengan minimal 20 pertanyaan terhadap data sumber. Target: ≥90% jawaban konsisten dengan data — tidak mengarang lokasi, angka, atau kapasitas yang tidak ada. |
| **Ketersediaan** | Aplikasi dapat diakses publik selama periode penjurian. Target uptime: 99%. Platform hosting mendukung auto-restart jika crash. |
| **Kompatibilitas Browser** | Mendukung Chrome, Safari, Firefox versi terbaru — mobile & desktop. |
| **Deployment** | Seluruh komponen sistem (Frontend React JS, Backend Node.js, Pipeline Analisis Data / ML Python, dan PostgreSQL + PostGIS) di-deploy pada VPS (Virtual Private Server) mandiri menggunakan Docker dan Nginx Reverse Proxy dengan HTTPS (SSL/TLS). |

---

## 6. Metodologi Teknis

### Estimasi Keterisian

- **Metode:** Median dari seluruh observasi historis pada kombinasi `parking_lot_id × hari_dalam_seminggu × rentang_jam` (rentang jam = 1 jam, misal 07:00–08:00).
- **Rasio keterisian per observasi:** `(jumlah_kendaraan_terparkir / kapasitas_total) × 100%`
- **Fallback:** Jika tidak ada observasi pada rentang jam persis yang dipilih, sistem mencari rentang jam terdekat (±1 jam). Jika tetap tidak ada, tampilkan "Estimasi belum tersedia".

### Confidence Level

| Level | Jumlah Observasi (Hari × Jam) | Tampilan di UI |
|---|---|---|
| 🟢 **Tinggi** | ≥ 10 observasi | Badge hijau — "Keyakinan Tinggi" |
| 🟡 **Sedang** | 3 – 9 observasi | Badge kuning — "Keyakinan Sedang" |
| 🔴 **Rendah** | < 3 observasi | Badge merah — "Data Terbatas" |
| ⬛ **Tidak Tersedia** | 0 observasi | Label abu — "Estimasi belum tersedia" |

### Skor Prioritas Parkir (SPP)

**Formula:** `SPP = 0.70 × Skor_Kapasitas + 0.30 × Skor_Jarak`

**Normalisasi komponen:**
- `Skor_Kapasitas` = `(1 - estimasi_keterisian%) × 100` → parkir kosong = skor tinggi
- `Skor_Jarak` = `(1 - jarak_meter / jarak_maks_dalam_dataset) × 100` → parkir dekat = skor tinggi

**Justifikasi bobot 70/30:** Ketersediaan slot adalah blocker primer — parkir penuh tidak bisa digunakan sama sekali. Jarak adalah faktor kenyamanan sekunder; komuter umumnya bersedia berjalan 300–500m asalkan ada slot. Bobot dapat dikalibrasi ulang pasca-kompetisi berdasarkan feedback pengguna nyata.

### Routing Jarak Jalan Kaki

- **Metode:** OSRM mode `foot` atau Leaflet Routing Machine dengan jaringan OpenStreetMap.
- **Input:** Koordinat centroid area parkir → koordinat pintu masuk utama stasiun.
- **Validasi:** Hasil routing dibandingkan pengukuran lapangan; selisih ≤ 15% dianggap valid.

### Hasil Pemantauan dan Observasi Lapangan

Pemantauan kantong parkir di area **Stasiun Lempuyangan** menunjukkan adanya tekanan kapasitas akibat perbaikan lahan di seberang pintu masuk stasiun yang berlangsung sejak awal Agustus 2026, sehingga daya tampung kendaraan berkurang signifikan. Di sisi selatan luar stasiun, lahan sepanjang 405 meter (kapasitas maksimal ~480–505 motor atau 64–67 mobil) terpantau padat pada siang hari dengan 13 mobil dan 328 motor, lalu berangsur terisi sekitar 120 motor dan 20 mobil pada sore hari. Meski arus lalu lintas tetap lancar, masih ditemukan kendaraan yang parkir melebihi batas marka, melakukan *drop-off* sembarangan, hingga melawan arus.

Sementara itu, kantong parkir di kawasan **Malioboro (Jalan Perwakilan & sisi selatan DPRD DIY)** juga mencatatkan okupansi yang cukup padat dari sore hingga malam hari. Pada area kantong parkir seluas 124,46 m × 4 m berkapasitas ~250 motor, tercatat 160 motor terparkir pada pukul 17.00 WIB dengan operasional 24 jam bertarif flat Rp5.000 serta jaminan tanggung jawab penuh dari juru parkir. Memasuki malam hari, parkir motor di selatan DPRD DIY tetap ramai namun masih menyisakan ruang, sedangkan parkir paralel mobil sepanjang bahu jalan (142 meter) terisi 13 mobil pada pukul 19.00 WIB Selasa, 25 Agustus 2026 dengan sisa *space* hanya untuk 2–3 mobil.

---

## 7. Acceptance Criteria (Definition of Done)

| Fitur | Kriteria Selesai |
|---|---|
| **Peta Parkir** | Kedua stasiun (Lempuyangan, Tugu) menampilkan semua titik parkir yang berhasil disurvei, dengan warna status sesuai keterisian, bisa diklik untuk detail. |
| **Estimasi Keterisian** | Sistem menghasilkan estimasi + confidence level untuk lokasi ≥3 observasi; menampilkan "Estimasi belum tersedia" untuk <3 observasi. |
| **Confidence Level** | Label confidence terhitung otomatis dari jumlah observasi dan tampil di setiap panel detail marker. |
| **Jarak Jalan Kaki** | Selisih jarak sistem vs lapangan ≤ 15% untuk ≥5 titik uji. |
| **SPP** | Perhitungan SPP terverifikasi manual untuk ≥5 pasang lokasi; urutan hasil sesuai formula. |
| **Time Picker** | Mengubah jam/tanggal memperbarui estimasi, SPP, dan warna marker tanpa full page reload. |
| **AI Insight** | ≥90% dari 20 pertanyaan uji konsisten dengan data sumber; AI menampilkan peringatan untuk data terbatas/usang. |
| **Halaman Metodologi** | Live, menjelaskan sumber data, formula SPP, definisi confidence level, dan keterbatasan. |
| **Data Pipeline** | Data MAPID Apps masuk ke database tanpa entri manual berulang oleh tim developer. |
| **Submission** | Semua fitur Must-have stabil di Chrome/Safari mobile & desktop, siap demo sebelum 14 September 2026. |

---

## 8. Timeline & Milestone

Total durasi: **5 minggu** (10 Agustus – 14 September 2026)

| Minggu | Tanggal | Milestone | Deliverable Utama |
|---|---|---|---|
| **1** | 10–16 Agt | Kickoff & Riset | Pengumuman Top 50 (9 Agt), Kickoff tim (10 Agt), penyusunan PRD, analisis kebutuhan, pembagian peran. |
| **2** | 17–23 Agt | Desain & Metodologi | Perancangan arsitektur sistem, desain UI/UX WebGIS, pemodelan skema database (PostGIS), persiapan instrumen. |
| **3** | 24–30 Agt | Data Collection | Pengumpulan data lapangan, sinkronisasi Survey Activities (MAPID Apps), validasi rute OSRM, kompilasi dataset awal. |
| **4** | 31 Agt – 6 Sep | Backend & Frontend Dev | Mulai implementasi penuh: REST API Node.js/Express, modul kalkulasi Python, WebGIS Frontend React + Leaflet (time picker, marker, popup). |
| **5** | 7–14 Sep | AI, QA & Final Submit | Integrasi panel Gemini API, pengujian fungsional & akurasi, optimasi mobile, deploy VPS (Docker/Nginx), finalisasi demo. **Deadline: 14 Sep 2026.** |

---

## 9. Arsitektur Sistem & Alur Data

### Diagram Arsitektur

```mermaid
graph TD
    subgraph Client["CLIENT (Web Browser — React JS + Leaflet.js)"]
        C1["Peta Interaktif (Basemap MAPID MAPS)"]
        C2["Time Picker & Filter Kontrol"]
        C3["Panel AI Insight (Display Only)"]
        C4["Landing Page & Halaman Metodologi"]
    end

    subgraph Backend["BACKEND LAYER (Node.js + Express.js REST API)"]
        B1["GET /api/stations — Daftar stasiun & titik parkir"]
        B2["GET /api/parking/:id/estimate — Estimasi & SPP"]
        B3["POST /api/ai/insight — Request narasi AI"]
        B4["POST /api/data/import — CSV Data Pipeline"]
    end

    subgraph Analytics["ANALYTICS & AI SERVICES"]
        direction LR
        PY["Python Analysis Layer<br/>• Rasio Keterisian<br/>• Estimasi Median Jam/Hari<br/>• Skor Prioritas Parkir (SPP)<br/>• Label Confidence Level"]
        AI["Gemini API (Google AI)<br/>• Input: Payload JSON Terstruktur<br/>• Output: Narasi Rekomendasi<br/>• ⚠️ Tidak menerima raw data/foto"]
    end

    subgraph Database["DATABASE LAYER (PostgreSQL + PostGIS)"]
        D1[("stations (Point Geometry)")]
        D2[("parking_lots (Atribut, Kapasitas, Tarif)")]
        D3[("observations (Time-series Log Keterisian)")]
        D4[("walk_distances (Cache Routing OSRM)")]
    end

    subgraph Sources["DATA SOURCES & INGESTION"]
        S1["Survei Lapangan Tim (CSV / Direct Form)"]
        S2["Survey Activities (MAPID Apps → Staging)"]
        S3["Community Maps (Konteks POI Sekitar)"]
        S4["OpenStreetMap Road Network (Routing)"]
    end

    Client <==>|"HTTPS REST API (JSON)"| Backend
    Backend <==> PY
    Backend <==>|"JSON Payload / Prompt"| AI
    PY <==>|"SQL Query / Result"| Database
    Backend <==> Database
    Sources ==>|"Pipeline Ingest & Sync"| Database
```

### Alur Data Utama

1. **Survei lapangan** → tim input via MAPID Apps / CSV → tabel `observations`
2. **User buka peta** → `GET /api/stations` → backend query DB → return GeoJSON markers ke Leaflet
3. **User ubah time picker** → `GET /api/parking/:id/estimate?day=Senin&hour=08` → Python hitung estimasi + SPP → update marker & panel tanpa reload
4. **User klik AI Insight** → backend kumpulkan payload JSON terstruktur → POST ke Gemini API → narasi dikembalikan → tampil di panel

### Deployment

| Layer | Platform / Lingkungan | Keterangan |
|---|---|---|
| **Frontend (React JS)** | VPS (Nginx Web Server) | Static build, kompresi Gzip/Brotli, HTTP/2 |
| **Backend (Node.js + Express)** | VPS (Docker Container) | REST API server, internal network, auto-restart |
| **Machine Learning / Python Layer** | VPS (Docker Container) | Pipeline analisis okupansi, median, SPP, \& confidence level |
| **Database (PostgreSQL + PostGIS)** | VPS (Dedicated PostgreSQL Container) | Self-hosted PostGIS, volume persistensi SSD, latensi rendah |
| **Reverse Proxy & Security** | VPS (Nginx + Let's Encrypt) | SSL/TLS (HTTPS otomatis), reverse proxy, routing port |

---

## 10. Risiko & Mitigasi

| ID | Risiko | Dampak | Probabilitas | Mitigasi |
|---|---|---|---|---|
| **R1** | **Data survei tidak cukup** — Observasi per kombinasi jam-hari < 3 | Tinggi | Tinggi | Fokus survei di jam sibuk (06–09, 16–19); jadwal survei ulang ≥3 titik waktu berbeda; tampilkan confidence jujur di UI |
| **R2** | **Akurasi estimasi rendah** — Data historis terbatas → underfitting | Sedang | Sedang | Pakai median (robust terhadap outlier); tampilkan confidence level jujur; jangan overclaim akurasi |
| **R3** | **AI Insight halusinasi** — Gemini mengarang angka/lokasi tidak ada di data | Tinggi | Sedang | FR-11 wajib dipenuhi; system prompt ketat ("jawab hanya dari data yang diberikan"); uji 20 pertanyaan sebelum rilis |
| **R4** | **Ketergantungan platform MAPID** — Limitasi teknis baru diketahui tengah development | Sedang | Sedang | Kenali constraint platform di Minggu 1; siapkan fallback OSM tiles untuk basemap |
| **R5** | **Pengelola parkir swadaya menolak survei** | Rendah | Sedang | Pendekatan informal; jelaskan bahwa data untuk promosi visibilitas mereka, bukan penertiban |
| **R6** | **Data berubah cepat** — Parkir buka/tutup sewaktu-waktu | Sedang | Tinggi | Tandai data dengan "terakhir diverifikasi [tanggal]"; peringatan jika data > 48 jam tidak diperbarui |
| **R7** | **Waktu tidak cukup untuk Should-have** | Sedang | Sedang | Prioritaskan Must-have di Minggu 1–4; Should-have dikerjakan di Minggu 5 hanya jika Must-have sudah stabil |
| **R8** | **Downtime saat penjurian** | Tinggi | Rendah | Pilih platform dengan auto-restart; load test sebelum submission; siapkan video demo sebagai backup |

---

## 11. Out of Scope (MVP Kompetisi)

- Dashboard admin dengan sistem login/role management (Tahap 2 roadmap produk).
- Integrasi data real-time dari sensor/CCTV (Tahap 2).
- Computer vision untuk deteksi kendaraan dari foto (Tahap 2).
- Ekspansi ke stasiun selain Lempuyangan & Tugu (Tahap 3).
- Sistem pembayaran atau reservasi slot parkir.
- Aplikasi mobile native (MVP berbasis web responsif).
- Notifikasi push / real-time alert ke pengguna.
- Personalisasi / preferensi per akun pengguna.
- Natural language query input dari pengguna ke AI.

---

## Lampiran — Referensi Teknis

### Stack Teknologi

| Layer | Teknologi | Keterangan |
|---|---|---|
| **Frontend** | React JS + Leaflet.js | Basemap: MAPID MAPS tiles |
| **Backend API** | Node.js + Express.js | REST API, proxy ke Gemini & Python layer |
| **Analisis Data / ML** | Python (pandas, numpy, scikit-learn) | Kalkulasi estimasi, SPP, confidence level, clustering pola |
| **Database** | PostgreSQL + PostGIS | Spatial query untuk routing & proximity |
| **AI Layer** | Gemini API (Google) | Hanya menerima payload JSON terstruktur |
| **Routing** | OSRM / Leaflet Routing Machine | Mode `foot`, network OpenStreetMap |
| **Deployment** | Dedicated VPS + Docker | Unified VPS host (FE, BE, Python/ML, PostGIS), SSL/HTTPS |

### Sumber Data

| Sumber | Tipe | Kegunaan di MVP |
|---|---|---|
| **Survei Lapangan Tim** | Data primer | Kapasitas, keterisian snapshot, kondisi fisik |
| **Survey Activities (MAPID Apps)** | Data primer | Pipeline observasi lapangan ke database |
| **Community Maps (MAPID)** | Data sekunder | Konteks POI sekitar stasiun |
| **Menu Go (MAPID)** | Data sekunder | Konteks aktivitas ekonomi kawasan *(akan didiskusikan lebih lanjut)* |
| **OpenStreetMap** | Data terbuka | Jaringan jalan untuk routing jarak kaki |

### Struktur Database (Ringkasan)

```sql
-- Stasiun transit
stations (id, nama, kota, geom POINT)

-- Kantong parkir
parking_lots (id, station_id, nama, tipe, kapasitas_motor, kapasitas_mobil,
              tarif_motor, tarif_mobil, jam_operasional, geom POINT)

-- Data observasi lapangan (append-only)
observations (id, lot_id, observed_at TIMESTAMPTZ,
              jumlah_motor, jumlah_mobil, sumber TEXT, catatan TEXT)

-- Cache jarak routing
walk_distances (id, lot_id, station_id, jarak_meter, metode, dihitung_at)
```

---

*Dokumen ini disusun sebagai dasar eksekusi teknis dan referensi evaluasi untuk tim developer KURAKURANINJA, merujuk pada proposal ide "CrowdPark AI" untuk MAPID WebGIS Competition 2026. Versi 2.0 — diperbarui 22 Agustus 2026.*

---

## 1. Executive Summary

**Masalah:** Komuter yang membawa kendaraan pribadi ke stasiun kereta tidak punya cara untuk mengetahui kondisi ketersediaan parkir sebelum tiba di lokasi. Informasi parkir yang ada saat ini bersifat statis (titik lokasi di peta umum) dan tidak menunjukkan pola keterisian menurut waktu, sehingga pengguna sering *cruising for parking* — berputar mencari tempat parkir yang menambah waktu tempuh dan kemacetan lokal di sekitar simpul transit.

**Solusi:** CrowdPark AI adalah WebGIS pendukung keputusan yang memetakan lokasi parkir di sekitar stasiun, menghitung estimasi keterisian berdasarkan profil historis (lokasi × hari × jam), menampilkan jarak berjalan kaki menuju pintu masuk stasiun, dan menyajikan **AI Insight** (didukung Gemini API) yang merangkum kondisi serta merekomendasikan pilihan parkir tanpa mengarang angka di luar data yang tercatat.

**Objektif MVP:**
- Memvalidasi alur data → analisis → visualisasi → AI Insight end-to-end pada 2 stasiun studi kasus nyata.
- Membuktikan estimasi keterisian dan Skor Prioritas Parkir (SPP) cukup akurat & bisa diperiksa ulang pengguna.
- Menjadi dasar yang bisa diperluas ke stasiun lain pasca-kompetisi (jalur produk real, bukan cuma demo sekali pakai).

**Lokasi Studi Kasus MVP:**
1. Stasiun Lempuyangan, Yogyakarta
2. Stasiun Tugu (Yogyakarta), Yogyakarta

---

## 2. User Personas

| Persona | Deskripsi | Kebutuhan Utama |
|---|---|---|
| **Komuter (Andi, 28)** | Naik KA komuter/jarak jauh dari Tugu/Lempuyangan, bawa motor/mobil pribadi ke stasiun. | Tahu sebelum berangkat: parkir mana yang kemungkinan masih ada slot saat dia tiba, dan seberapa jauh jalan kakinya. |
| **Pengelola Parkir (Bu Sri)** | Mengelola area parkir swadaya/resmi di sekitar stasiun. | Memahami pola jam sibuk untuk penjadwalan petugas; tidak mau input data ribet. |
| **Surveyor Tim (Fatih)** | Anggota tim yang turun lapangan mencatat kapasitas & keterisian. | Formulir survei sederhana via MAPID Apps, data cepat masuk ke sistem. |
| **Dinas Perhubungan (Pak Bimo)** | Melihat data awal kapasitas & keterisian untuk evaluasi kebijakan. | Halaman metodologi yang transparan soal sumber data dan keterbatasannya. |

---

## 3. User Stories & Epics

### Epic 1 — Peta Parkir Interaktif
- Sebagai **komuter**, saya ingin melihat lokasi parkir di sekitar stasiun pilihan saya di peta, supaya saya tahu opsi apa saja yang ada.
- Sebagai **komuter**, saya ingin markers parkir diwarnai sesuai level keterisian (rendah/sedang/tinggi), supaya saya bisa cepat menilai kondisi tanpa buka detail satu-satu.
- Sebagai **komuter**, saya ingin klik marker untuk lihat detail (kapasitas, tarif, jarak, waktu update), supaya saya bisa ambil keputusan dengan data lengkap.

### Epic 2 — Estimasi Berbasis Waktu Kedatangan
- Sebagai **komuter**, saya ingin memilih tanggal & jam kedatangan saya, supaya sistem menampilkan estimasi keterisian yang relevan dengan waktu itu, bukan data generik.
- Sebagai **komuter**, saya ingin tahu berapa banyak observasi yang mendasari estimasi tersebut, supaya saya paham tingkat keyakinannya.

### Epic 3 — Perbandingan & Skor Prioritas Parkir
- Sebagai **komuter**, saya ingin membandingkan beberapa lokasi parkir dalam satu tabel/kartu, supaya saya tidak perlu buka satu-satu.
- Sebagai **komuter**, saya ingin sistem mengurutkan opsi berdasarkan Skor Prioritas Parkir (SPP = 0.70×Kapasitas + 0.30×Jarak), supaya rekomendasi mempertimbangkan trade-off ketersediaan vs jarak jalan kaki.

### Epic 4 — AI Insight
- Sebagai **komuter**, saya ingin AI merangkum kondisi parkir di stasiun & waktu yang saya pilih dalam bahasa natural, supaya saya tidak perlu menafsirkan angka mentah sendiri.
- Sebagai **komuter**, saya ingin AI menjelaskan *alasan* di balik rekomendasi (bukan cuma angka), supaya saya percaya dan bisa cek ulang ke data sumber.
- Sebagai **komuter**, saya ingin AI memberi peringatan kalau data sudah lama tidak diperbarui atau belum cukup, supaya saya tidak salah kira info itu real-time.

### Epic 5 — Manajemen Data (Tim Internal)
- Sebagai **surveyor**, saya ingin mencatat kapasitas & keterisian via MAPID Apps (Survey Activities), supaya data lapangan masuk ke sistem tanpa proses manual berlapis.
- Sebagai **tim data**, saya ingin mengimpor/mengoreksi data parkir langsung ke database (via CSV/manual entry — bukan dashboard admin di MVP ini), supaya proses tetap ringan sesuai skala kompetisi.

### Epic 6 — Transparansi Metodologi
- Sebagai **pengguna mana pun**, saya ingin ada halaman metodologi yang menjelaskan sumber data, cara hitung estimasi, dan keterbatasannya, supaya saya tidak salah anggap semua data real-time.

---

## 4. Functional Requirements

| ID | Requirement | Prioritas |
|---|---|---|
| FR-1 | Sistem menampilkan peta interaktif (Leaflet.js + basemap MAPID MAPS) dengan layer titik parkir untuk Stasiun Lempuyangan & Tugu. | Must |
| FR-2 | Markers parkir diberi warna berdasarkan kategori keterisian: rendah (<50%), sedang (50–79%), tinggi (≥80%). | Must |
| FR-3 | Popup/panel detail lokasi menampilkan: nama parkir, kapasitas, estimasi keterisian, jarak jalan kaki ke pintu stasiun, tarif, sumber data, jumlah observasi, waktu update terakhir. | Must |
| FR-4 | Kontrol pemilih tanggal & jam kedatangan yang men-trigger ulang estimasi keterisian & SPP. | Must |
| FR-5 | Perhitungan Rasio Keterisian = (kendaraan terparkir / kapasitas total) × 100%, dikelompokkan per lokasi, jenis kendaraan, hari, jam. | Must |
| FR-6 | Estimasi waktu kedatangan menggunakan median/rata-rata bergerak dari data historis pada lokasi & rentang jam yang sama; menampilkan tingkat keyakinan sederhana. Jika data tidak cukup, tampilkan "estimasi belum tersedia". | Must |
| FR-7 | Perhitungan jarak berjalan kaki mengikuti jaringan jalan/jalur pejalan kaki (routing), bukan jarak garis lurus. | Must |
| FR-8 | Perhitungan Skor Prioritas Parkir (SPP = 0.70×K + 0.30×J) untuk mengurutkan alternatif parkir pada waktu yang dipilih. | Must |
| FR-9 | Fitur perbandingan multi-lokasi dalam bentuk tabel/kartu berdampingan. | Should |
| FR-10 | Panel AI Insight (Gemini API) yang menerima output terstruktur (estimasi, jarak, tarif, SPP, waktu update) dan menghasilkan: (1) ringkasan kondisi, (2) perbandingan lokasi, (3) alasan rekomendasi, (4) peringatan data tidak memadai/usang. | Must |
| FR-11 | AI Insight tidak menerima data mentah (foto, survei belum diproses) — hanya hasil analisis terstruktur, untuk mencegah halusinasi angka. | Must |
| FR-12 | Halaman metodologi yang menjelaskan sumber data, cara pengolahan, dan keterbatasan. | Should |
| FR-13 | Ingest data parkir manual melalui CSV import / entri langsung ke database (tanpa dashboard admin & login di MVP ini). | Must |
| FR-14 | Integrasi data dari Survey Activities (MAPID Apps) dan opsional Community Maps sebagai konteks pendukung. | Should |
| FR-15 | Pencarian stasiun & filter jenis kendaraan (motor/mobil) pada peta. | Should |

---

## 5. Non-Functional Requirements

| Kategori | Ketentuan |
|---|---|
| **Performa** | Waktu muat peta awal < 3 detik pada koneksi 4G rata-rata; respons query estimasi < 2 detik. |
| **Skalabilitas** | Skema data & arsitektur harus mendukung penambahan stasiun baru tanpa perombakan struktur (Tahap 2–3 roadmap pasca-kompetisi). |
| **Keamanan** | Koneksi API Gemini menggunakan API key tersimpan di server/environment variable, tidak pernah diekspos ke client. Tidak ada data pribadi pengguna komuter yang dikumpulkan (aplikasi read-only untuk publik). |
| **Reliabilitas Data** | Setiap estimasi wajib menampilkan waktu update & jumlah observasi — sistem tidak boleh menyatakan data sebagai real-time jika sumbernya survei periodik. |
| **UI/UX** | Desain minimalis, mobile-first (mayoritas komuter akses via HP), warna status keterisian harus jelas dibedakan (color-blind friendly). |
| **Akurasi AI** | AI Insight wajib divalidasi lewat pertanyaan uji terhadap tabel sumber sebelum rilis — tidak boleh mengarang lokasi/kapasitas yang tidak ada di data. |
| **Ketersediaan** | Aplikasi web dapat diakses publik selama periode penjurian kompetisi (target uptime kompetisi: 99%). |
| **Kompatibilitas Browser** | Mendukung Chrome, Safari, Firefox versi terbaru (mobile & desktop). |

---

## 6. Acceptance Criteria (Definition of Done)

| Fitur | Kriteria Selesai |
|---|---|
| Peta Parkir | Kedua stasiun (Lempuyangan, Tugu) menampilkan minimal seluruh titik parkir yang berhasil disurvei tim, dengan warna status yang sesuai kategori keterisian. |
| Estimasi Keterisian | Untuk setiap lokasi dengan ≥3 observasi pada kombinasi hari-jam yang sama, sistem menghasilkan estimasi + confidence level; untuk data <3 observasi, sistem menyatakan "belum cukup data". |
| Jarak Jalan Kaki | Selisih jarak hasil sistem vs pengukuran manual di lapangan ≤ 15%. |
| SPP | Perhitungan SPP terverifikasi manual untuk minimal 5 pasang lokasi contoh, hasil urutan sesuai formula. |
| AI Insight | Minimal 90% dari 20 pertanyaan uji menghasilkan jawaban yang cocok dengan tabel sumber (tidak mengarang angka/lokasi). |
| Metodologi | Halaman metodologi live dan menjelaskan seluruh sumber data yang dipakai di MVP. |
| Data Pipeline | Data dari Survey Activities berhasil masuk ke database dan tervisualisasi di peta tanpa proses manual entry berulang. |
| Submission | Seluruh fitur Must-have berjalan stabil dan siap didemokan sebelum deadline September 2026. |

---

## 7. Out of Scope (MVP Kompetisi)

- Dashboard admin dengan sistem login/role management untuk pengelola parkir (ditunda ke Tahap 2 roadmap produk).
- Integrasi data real-time langsung dari sensor/CCTV pengelola parkir (baru masuk saat pengelola bersedia berbagi akses — Tahap 2).
- Deteksi kendaraan otomatis dari foto/video (computer vision) — tidak dibutuhkan karena data berasal dari survei manual & input pengelola.
- Ekspansi ke stasiun selain Lempuyangan & Tugu (masuk Tahap 3: perluasan cakupan setelah MVP terbukti).
- Sistem pembayaran/reservasi slot parkir.
- Aplikasi mobile native (MVP berbasis web responsif saja).
- Notifikasi push/real-time alert ke pengguna.
- Personalisasi/preferensi tersimpan per pengguna (tidak ada akun pengguna komuter di MVP).

---

## Lampiran — Referensi Teknis (dari Tim)

- **Frontend:** React JS + Leaflet.js (basemap MAPID MAPS)
- **Backend:** Node.js + Express.js (API WebGIS), Python (pipeline analisis: rasio keterisian, estimasi, SPP)
- **Database:** PostgreSQL + PostGIS
- **AI Layer:** Gemini API — menerima hanya output terstruktur dari lapisan analisis, tidak pernah data mentah.
- **Sumber Data:** Data pengelola, Survey Activities (MAPID Apps), Community Maps (konteks), Menu Go (konteks fasilitas sekitar, bukan data keterisian).

---

*Dokumen ini disusun sebagai dasar eksekusi teknis untuk tim developer KURAKURANINJA, merujuk pada proposal ide "CrowdPark AI" untuk MAPID WebGIS Competition 2026.*
