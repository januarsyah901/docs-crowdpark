# Docs CrowdPark AI

Dokumentasi proyek **CrowdPark AI** (*Predictive Parking Advisor for Mass Transit Hubs*) untuk **MAPID WebGIS Competition 2026 - Mass Transportation Edition** oleh Tim **KURAKURANINJA** (Universitas Gadjah Mada).

> **Update v3.0 (12 September 2026):** Arsitektur proyek telah bermigrasi penuh ke stack serverless. Frontend diimplementasikan menggunakan SvelteKit (bukan React JS). Backend Express.js digantikan sepenuhnya oleh Supabase Auth dan Supabase Edge Functions (runtime Deno). Database di-host di Supabase cloud region ap-southeast-1. Frontend di-deploy via CapRover menggunakan Dockerfile multi-stage.

> [!NOTE]
> **Catatan Penggunaan Data:** Seluruh data observasi keterisian, volume kendaraan, dan estimasi waktu saat ini menggunakan data dummy (data sintetis). Keterbatasan durasi kompetisi dan keterbatasan sumber daya manusia (SDM) untuk survei lapangan berskala penuh menjadi alasan utama penggunaan data simulasi ini. Sistem tetap memvalidasi alur end-to-end mulai dari basis data spasial, kalkulasi skor prioritas, hingga narasi rekomendasi AI.

## Arsitektur Aktual (v3.0)

| Layer | Teknologi Aktual |
|---|---|
| **Frontend** | SvelteKit + Svelte 5 Runes + Tailwind CSS v4 + shadcn-svelte + Leaflet.js |
| **Auth** | Supabase Auth (signIn, signUp, signOut, verifyOtp) |
| **Database** | Supabase PostgreSQL + PostGIS (`cdmhqekvljkozvifgkxr`, ap-southeast-1) |
| **Backend / API** | Supabase Edge Functions (Deno): `parking-estimate`, `ai-insight` |
| **ML Service** | Python FastAPI (service terpisah, dipanggil dari Edge Functions via `ML_SERVICE_URL`) |
| **Deployment** | CapRover (Dockerfile multi-stage + `captain-definition`) |

## Struktur Dokumen

- `concept.md`: Dokumen konsep utama arsitektur dan ide produk WebGIS. Bagian akhir (Seksi 15) merangkum implementasi aktual vs rencana awal.
- `porposal/`: Berkas proposal resmi kompetisi:
  - `proposal.tex`: Source code LaTeX proposal (15 halaman, standar A4, Times New Roman, struktur resmi Bab I-V + Lampiran).
  - `proposal.pdf`: Dokumen PDF proposal hasil kompilasi LaTeX (`pdflatex`).
  - `proposal.md`: Versi markdown dari dokumen proposal.
- `prd/`: Product Requirement Document (PRD) versi 3.0:
  - `prd.tex`: Source code LaTeX PRD.
  - `prd.pdf`: Dokumen PDF PRD hasil kompilasi LaTeX (`pdflatex`).
  - `prd.md`: Versi markdown dari dokumen PRD.

## Anggota Tim KURAKURANINJA

1. Januarsyah Akbar (`januarsyahakbar791@gmail.com`)
2. Muhammad Fatih Al Fawwaz (`fatihfwz87@gmail.com`)
3. Nasauramecca Nour Haqqanshah Shodiqin (`nasauramecca@gmail.com`)
4. Muhammad Abel Abhinaya Riananto (`muhamadabelugm@gmail.com`)
5. Naila Zidna Ilma (`nailazidnailma@mail.ugm.ac.id`)

## Cara Build Dokumen PDF

Untuk melakukan kompilasi berkas LaTeX:

```bash
# Build Proposal
cd porposal && pdflatex -interaction=nonstopmode proposal.tex

# Build PRD
cd prd && pdflatex -interaction=nonstopmode prd.tex
```