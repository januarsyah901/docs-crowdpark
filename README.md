# Docs CrowdPark AI

Dokumentasi proyek **CrowdPark AI** (*Predictive Parking Advisor for Mass Transit Hubs*) untuk **MAPID WebGIS Competition 2026 - Mass Transportation Edition** oleh Tim **KURAKURANINJA** (Universitas Gadjah Mada).

## Struktur Dokumen

- `concept.md`: Dokumen konsep utama arsitektur dan ide produk WebGIS.
- `porposal/`: Berkas proposal resmi kompetisi:
  - `proposal.tex`: Source code LaTeX proposal (15 halaman, standar A4, Times New Roman, struktur resmi Bab I-V + Lampiran).
  - `proposal.pdf`: Dokumen PDF proposal hasil kompilasi LaTeX (`pdflatex`).
  - `proposal.md`: Versi markdown dari dokumen proposal.
- `prd/`: Product Requirement Document (PRD) versi 2.1:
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