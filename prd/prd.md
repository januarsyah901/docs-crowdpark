# Product Requirement Document (PRD)
# CrowdPark AI — Predictive Parking Advisor for Mass Transit Hubs

**Tim:** KURAKURANINJA — Universitas Gadjah Mada, Universitas Bina Nusantara, Institut Teknologi Sepuluh Nopember
**Kompetisi:** MAPID WebGIS Competition 2026 — Mass Transportation Edition
**Target Deadline Submission:** 14 September 2026
**Versi Dokumen:** 3.0 (Update Arsitektur Serverless Supabase + SvelteKit — 12 September 2026)

---

> **Update v3.0 (12 Sep 2026):** Arsitektur diubah menjadi fully serverless berbasis Supabase. Frontend diimplementasikan menggunakan SvelteKit (bukan React JS). Backend Express.js digantikan Supabase Auth dan Edge Functions (Deno). Database di-host di Supabase cloud (ap-southeast-1). Deploy frontend via CapRover.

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
| **Deployment** | Frontend SvelteKit di-deploy via **CapRover** (Dockerfile multi-stage + `captain-definition`). Supabase mengelola database, auth, dan Edge Functions di cloud region `ap-southeast-1`. ML service Python FastAPI di-deploy terpisah. |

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

> **Update v3.0:** Arsitektur telah bermigrasi penuh ke serverless. Diagram dan tabel di bawah ini mencerminkan implementasi aktual (12 Sep 2026), bukan rencana awal.

### Diagram Arsitektur

```mermaid
graph TD
    subgraph Client["CLIENT (Web Browser — SvelteKit + Leaflet.js)"]
        C1["Peta Interaktif (Leaflet.js via npm)"]
        C2["Time Picker & Filter Kontrol"]
        C3["Panel AI Insight (Display Only)"]
        C4["Auth Screens (Login, Register, OTP)"]
    end

    subgraph SupabaseLayer["SUPABASE (Serverless Backend — ap-southeast-1)"]
        SA["Supabase Auth\nsignIn / signUp / signOut / verifyOtp"]
        EF1["Edge Function: parking-estimate\n• Input: lot_id, day, hour, vehicle\n• Query: parking_lots_geo view\n• Panggil ML Service\n• Output: ParkingSpot object"]
        EF2["Edge Function: ai-insight\n• Input: lot_ids, day, hour, vehicle\n• Parallel ML calls\n• Panggil Gemini API\n• Output: { narasi, lots }"]
        DB[("Supabase PostgreSQL + PostGIS\nstations, parking_lots, observations\nwalk_distances, user_saved_spots\nuser_vehicles, parking_lots_geo view")]
    end

    subgraph MLService["ML SERVICE (Python FastAPI — Terpisah)"]
        ML["FastAPI\n• Hitung estimasi keterisian\n• Hitung SPP\n• Label confidence level"]
    end

    subgraph ExternalAI["EXTERNAL AI"]
        Gemini["Gemini API (Google AI)\n• Input: Payload JSON Terstruktur\n• Output: Narasi Rekomendasi\n• Tidak menerima raw data/foto"]
    end

    subgraph Sources["DATA SOURCES & INGESTION"]
        S1["Survei Lapangan Tim (Direct DB Insert)"]
        S2["Survey Activities (MAPID Apps)"]
        S3["OpenStreetMap Road Network (Routing)"]
    end

    Client <===>|"Supabase SDK (supabase-js)"| SA
    Client <===>|"Supabase SDK — invoke Edge Function"| EF1
    Client <===>|"Supabase SDK — invoke Edge Function"| EF2
    EF1 <===>|"SQL Query / RLS"| DB
    EF2 <===>|"SQL Query / RLS"| DB
    EF1 <===>|"HTTP (ML_SERVICE_URL secret)"| ML
    EF2 <===>|"HTTP (ML_SERVICE_URL secret)"| ML
    EF2 <===>|"JSON Payload / Prompt"| Gemini
    Sources ==>|"Direct Insert / Sync"| DB
```

### Alur Data Utama

1. **Survei lapangan** → tim insert langsung ke tabel `observations` di Supabase (via Supabase dashboard atau script)
2. **User buka peta** → Supabase SDK query tabel `parking_lots` dengan RLS → return data GeoJSON ke Leaflet
3. **User ubah time picker** → invoke Edge Function `parking-estimate` dengan parameter `lot_id, day, hour, vehicle` → Edge Function query `parking_lots_geo`, panggil ML service, kembalikan estimasi + SPP → update marker dan panel tanpa reload halaman
4. **User klik AI Insight** → invoke Edge Function `ai-insight` dengan parameter `lot_ids, day, hour, vehicle` → Edge Function query semua lot, panggil ML service secara paralel, kirim payload terstruktur ke Gemini API → narasi dikembalikan → tampil di panel

### Deployment

| Layer | Platform / Lingkungan | Keterangan |
|---|---|---|
| **Frontend (SvelteKit)** | CapRover | Dockerfile multi-stage (Node build + runtime), `captain-definition` untuk CapRover deployment |
| **Auth** | Supabase Auth (cloud) | Managed service, region `ap-southeast-1`, tidak ada server auth mandiri |
| **Edge Functions** | Supabase Edge Functions (cloud) | Deno runtime, `parking-estimate` + `ai-insight`, region `ap-southeast-1` |
| **Database (PostgreSQL + PostGIS)** | Supabase PostgreSQL (cloud) | Managed PostGIS, RLS aktif di semua tabel, project ID `cdmhqekvljkozvifgkxr` |
| **ML Service (Python FastAPI)** | Server terpisah | Dipanggil dari Edge Functions via environment secret `ML_SERVICE_URL` |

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
| **Frontend** | SvelteKit + Svelte 5 + Tailwind CSS v4 + Leaflet.js | shadcn-svelte sebagai komponen UI; `@sveltejs/adapter-node` |
| **Auth** | Supabase Auth | signIn, signUp, signOut, verifyOtp; tidak ada server auth mandiri |
| **Backend API** | Supabase Edge Functions (Deno) | `parking-estimate` dan `ai-insight`, region `ap-southeast-1` |
| **Analisis Data / ML** | Python FastAPI | Kalkulasi estimasi keterisian, SPP, confidence level; service terpisah |
| **Database** | Supabase PostgreSQL + PostGIS | Cloud managed, RLS di semua tabel, view `parking_lots_geo` |
| **AI Layer** | Gemini API (Google) | Dipanggil dari dalam Edge Function `ai-insight`; hanya menerima payload JSON terstruktur |
| **Routing** | OSRM / Leaflet Routing Machine | Mode `foot`, network OpenStreetMap; hasil di-cache di tabel `walk_distances` |
| **Deployment** | CapRover + Supabase cloud | Frontend via CapRover (Dockerfile), backend/DB/auth via Supabase managed |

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

### Contoh Perhitungan SPP

Pada pukul 07.00 Senin pagi, sistem memiliki data sebagai berikut (jarak maks dataset = 250 m):

| Parkir | Est. Keterisian | Jarak | Skor $K$ | Skor $J$ | SPP |
|---|---|---|---|---|---|
| **Parkir A** | 80% | 100 m | 20 | 60 | **32,0** |
| **Parkir B** | 40% | 250 m | 60 | 0 | **42,0** |

Sistem merekomendasikan **Parkir B** (SPP = 42,0) karena peluang mendapat slot jauh lebih besar, meskipun pengguna harus berjalan lebih jauh. Tarif, jenis kendaraan, waktu pembaruan, dan *confidence level* tetap ditampilkan bersama rekomendasi agar pengguna dapat mempertimbangkan sendiri.

---

*Dokumen ini disusun sebagai dasar eksekusi teknis dan referensi evaluasi untuk tim developer KURAKURANINJA, merujuk pada proposal ide "CrowdPark AI" untuk MAPID WebGIS Competition 2026. Versi 3.0 — diperbarui 12 September 2026 (migrasi arsitektur serverless Supabase + SvelteKit).*
