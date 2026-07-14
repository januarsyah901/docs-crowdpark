# BAB III — ANALISIS DAN DESAIN SISTEM

## 3.1 Teknologi yang Digunakan (Tech Stack)

Proyek Somnia — Penganalisis Jurnal Mimpi berbasis kecerdasan buatan — dibangun menggunakan arsitektur modern yang memisahkan logika backend (analisis AI, penyimpanan data, autentikasi) dari lapisan presentasi (antarmuka pengguna). Kedua aplikasi (backend dan frontend) di-deploy sebagai kontainer terpisah di atas Docker Swarm melalui CapRover.

---

### 3.1.1 Backend API — Somnia API

Backend Somnia berperan sebagai pusat pemrosesan data mimpi, penyedia layanan analisis kecerdasan buatan, manajemen autentikasi pengguna, serta penyimpanan dan pengelolaan konten komunitas. Backend diimplementasikan sebagai Next.js Application yang juga berfungsi sebagai API server (Backend-as-a-Service).

#### 3.1.1.1 Framework & Runtime

| Komponen | Teknologi | Versi | Peran |
|---|---|---|---|
| Framework | Next.js (App Router) | 15.1 | Full-stack framework dengan dukungan API Routes, Server Components, dan Static Site Generation |
| Runtime | Node.js | 20 (Alpine Linux) | Lingkungan eksekusi JavaScript di sisi server |
| Bahasa Pemrograman | TypeScript | 5.7 | Penulisan kode dengan tipe statis untuk meningkatkan kualitas dan maintainability |

Next.js dipilih karena kemampuannya menggabungkan server-side rendering (SSR) dan API Routes dalam satu kodebase, sehingga backend dapat melayani permintaan REST API dan halaman web secara bersamaan tanpa perlu framework terpisah. App Router (konvensi folder `app/api/...`) menyediakan struktur modular untuk setiap endpoint API.

#### 3.1.1.2 Database & ORM

| Komponen | Teknologi | Versi | Peran |
|---|---|---|---|
| Database | PostgreSQL | 14.5 | Database relasional utama untuk penyimpanan data pengguna, mimpi, komunitas, dan riwayat AI |
| ORM | Prisma Client | 6.2 | Object-Relational Mapping yang menyediakan type-safe queries dan automatic migration |
| Skema | Prisma Schema (PostgreSQL provider) | — | Definisi 10+ model: User, Session, Dream, Analysis, Symbol, Emotion, CommunityPost, Comment, Reaction, Notification, Report, Bookmark, ContentReport, AuditLog |

PostgreSQL dipilih karena kehandalannya (ACID compliance), performa query yang optimal untuk data terstruktur, dan dukungan fitur advanced seperti full-text search dan JSON operations. Prisma digunakan sebagai ORM untuk menghasilkan type-safe database queries secara otomatis berdasarkan skema yang didefinisikan, mengurangi risiko kesalahan tipe data dan meningkatkan produktivitas pengembangan.

Skema database mendukung fitur-fitur kunci seperti:
- Soft delete pada tabel Dream (field `deletedAt`) untuk pemulihan data
- Index pada field `userId` untuk optimalisasi query per-user
- Foreign key cascade delete untuk integritas referensial
- Field timestamp otomatis (`createdAt`, `updatedAt`)

#### 3.1.1.3 Autentikasi & Keamanan

| Komponen | Teknologi | Versi | Peran |
|---|---|---|---|
| Password Hashing | bcryptjs | 3.0 | Hashing password dengan salt rounds untuk keamanan penyimpanan kredensial |
| Session Management | Custom token-based session | — | Generate random 32-byte hex token, simpan di database Session model, expiry 30 hari |
| Cookie | HttpOnly Cookie (`djs_session`) | — | Menyimpan session token untuk akses same-origin |
| Bearer Token | Authorization Header | — | Menyimpan session token untuk akses cross-origin (frontend SPA) |
| Rate Limiting | Custom in-memory limiter | — | Maksimal 8 request per 60 detik per IP pada endpoint autentikasi |
| Input Validation | Zod | 3.24 | Schema validation untuk semua payload request (register, login, dream, community, dll.) |
| Audit Logging | Custom audit service | — | Pencatatan semua aktivitas autentikasi dan tindakan sensitif |

Sistem autentikasi menggunakan pendekatan hybrid: cookie HttpOnly untuk akses dari aplikasi yang sama (same-origin) dan Bearer token di header Authorization untuk akses dari frontend yang terpisah (cross-origin). Setiap login menghasilkan token session baru yang disimpan dalam tabel `Session` dengan expiry 30 hari. Rate limiting diterapkan pada endpoint login untuk mencegah brute force attack.

#### 3.1.1.4 Kecerdasan Buatan (AI)

| Komponen | Teknologi | Versi | Peran |
|---|---|---|---|
| AI Engine Utama | Gemini (Google Gen AI SDK) | — | Analisis mimpi, deteksi emosi, identifikasi simbol, dan analisis pola |
| AI Alternatif | Claude (Anthropic API) | — | Fallback provider dengan kualitas analisis setara atau lebih tinggi |
| AI Gratis | Pollinations.ai | — | Provider tanpa API key untuk mode demo dan akses gratis |
| AI Demo Lokal | Local engine (rule-based + lexicon) | — | Mesin analisis berbasis kamus bilingual tanpa依赖 API eksternal |
| AI Image Generation | Pollinations.ai | — | Generasi gambar ilustrasi mimpi dari deskripsi teks |
| NLP Lexicon | Bilingual Symbol Lexicon | 359+ entri | Kamus simbol mimpi bilingual (Inggris-Indonesia) untuk deteksi keyword dan interpretasi |
| Mental Health Detection | Custom service | — | Deteksi pola emosional negatif untuk peringatan dini |

Sistem AI menggunakan arsitektur provider-agnostic (polymorphic) yang memungkinkan switching provider secara dinamis berdasarkan konfigurasi environment:
1. **Gemini** — aktif jika `GEMINI_API_KEY` tersedia (prioritas pertama)
2. **Claude/Anthropic** — aktif jika `ANTHROPIC_API_KEY` tersedia
3. **Free Hybrid** — default: Pollinations untuk companion chat + local engine untuk analisis terstruktur
4. **Local** — mode fully offline (AI_MODE=local)

Struktur output AI terstandardisasi melalui interface `DreamAnalysisResult` yang mencakup: summary naratif, dominantEmotion, emotionIntensity (0-100), daftar emosi terdeteksi dengan penjelasan, simbol teridentifikasi, tema utama, refleksi, rekomendasi, dan suggestedQuestions. Sistem juga menyediakan context history (20 mimpi terbaru + agregasi simbol & emosi) untuk analisis yang lebih kontekstual.

Kamus simbol (lexicon) terdiri dari 359+ entri dengan keyword matching bilingual (Inggris dan Indonesia), kategorisasi (Nature, Creature, Action, Place, Object, People, Event), serta mapping ke emosi yang terkait.

#### 3.1.1.5 Struktur API & Layanan

Backend menyediakan 40+ endpoint API terorganisir dalam route handler Next.js:

| Kelompok API | Endpoint | Fungsi |
|---|---|---|
| Auth | `/api/auth/login`, `/register`, `/logout`, `/session` | Manajemen autentikasi dan session |
| User | `/api/user/onboard`, `/user/profile` | Onboarding dan profil pengguna |
| Dreams | `/api/dreams`, `/api/dreams/[id]/analysis`, `/archive`, `/image`, `/visualization` | CRUD mimpi, analisis AI, arsip, gambar, visualisasi |
| Dashboard | `/api/dashboard` | Ringkasan statistik dan data dashboard |
| Trends | `/api/trends` | Analisa tren mimpi per periode |
| Reports | `/api/reports`, `/api/reports/[id]` | Generasi laporan berkala (mingguan/bulanan/tahunan) |
| Community | `/api/community/posts`, `/comments`, `/reactions`, `/report` | Posting komunitas, komentar, reaksi, pelaporan konten |
| Companion | `/api/companion/suggestions` | Saran percakapan AI companion |
| Conversations | `/api/conversations`, `/messages` | Riwayat percakapan AI companion |
| Symbols | `/api/symbols`, `/bookmark` | Pustaka simbol dan bookmark |
| Gallery | `/api/gallery` | Galeri ilustrasi mimpi |
| Files | `/api/files/[...path]` | Penyimpanan dan pengiriman file (upload gambar) |
| Notifications | `/api/notifications`, `/[id]` | Sistem notifikasi pengguna |
| Admin | `/api/admin/overview`, `/reports/[id]` | Dashboard dan manajemen admin |
| Health | `/api/health` | Health check endpoint |

#### 3.1.1.6 Deployment & Infrastruktur Backend

| Komponen | Teknologi | Detail |
|---|---|---|
| Container Runtime | Docker Engine (Docker Swarm) | Container orchestration |
| Application Platform | CapRover | Manajemen aplikasi berbasis Docker Swarm |
| Base Image | node:20-alpine | Container image minimal untuk Node.js |
| Reverse Proxy | Nginx (CapRover) | Load balancing dan SSL termination |
| SSL/TLS | Let's Encrypt (certbot) | Sertifikat SSL otomatis |
| Domain | be-somnia.hallojanu.xyz | Subdomain backend melalui Cloudflare DNS |
| Container Image | img-captain-somnia-api:24 | Docker image versi 24 |
| Port Internal | 3000 | Port aplikasi di dalam kontainer |
| Cloudflare Tunnel | cloudflared | Ekspos layanan ke internet tanpa buka port fisik |

Build pipeline Dockerfile: install dependencies → generate Prisma Client → build Next.js production → jalankan `prisma db push` otomatis → start server. Environment variables (`DATABASE_URL`, API keys, dll.) dikonfigurasi melalui CapRover dashboard.

---

### 3.1.2 Frontend — Somnia Frontend

Frontend Somnia adalah Single Page Application (SPA) yang dibangun dengan pendekatan static-first dan client-side rendering, berkomunikasi dengan backend API melalui HTTP REST.

#### 3.1.2.1 Framework & Runtime

| Komponen | Teknologi | Versi | Peran |
|---|---|---|---|
| Framework | Next.js (App Router) | 15.1 | Full-stack framework untuk rendering halaman dan routing |
| Runtime | Node.js | — | Lingkungan eksekusi JavaScript |
| Bahasa Pemrograman | TypeScript | 5.7 | Penulisan kode dengan tipe statis |

Frontend juga menggunakan Next.js dengan App Router, memanfaatkan fitur Route Groups untuk organisasi struktur halaman: `(auth)` untuk halaman login/register dan `(app)` untuk halaman yang memerlukan autentikasi (dashboard, mimpi, komunitas, dll.).

#### 3.1.2.2 Styling & Visual

| Komponen | Teknologi | Versi | Peran |
|---|---|---|---|
| Utility CSS Framework | Tailwind CSS | 4.0 | Styling berbasis utility class |
| PostCSS Plugin | @tailwindcss/postcss | 4.0 | Integrasi Tailwind dengan build system Next.js |
| Class Merging | tailwind-merge | 3.6 | Penggabungan class Tailwind tanpa konflik |

Tailwind CSS v4 dipilih karena pendekatan utility-first yang memungkinkan rapid prototyping tanpa menulis CSS custom, serta performa build yang optimal dengan PostCSS. Sistem mendukung dua tema (dark/light) yang dapat diubah oleh pengguna.

#### 3.1.2.3 State Management & Data Fetching

| Komponen | Teknologi | Versi | Peran |
|---|---|---|---|
| Data Fetching | SWR | 2.4 | React hook untuk data fetching dengan caching dan revalidation |
| API Cache | Custom cache layer | — | Manajemen cache API client-side untuk mengurangi request ke server |
| State Management | Custom hooks (use-api, use-mutation) | — | Abstraksi fetch dan mutation tanpa library state management berat |
| Prefetching | Custom prefetch | — | Pre-fetch data sebelum navigasi halaman untuk UX yang responsif |

Sistem menggunakan pendekatan lightweight: SWR untuk data fetching dan caching, combined dengan custom hooks `useApi` dan `useMutation` untuk operasi read/write ke backend. Tidak ada Redux atau Zustand karena kompleksitas state yang tidak memerlukan state management global.

#### 3.1.2.4 Autentikasi Frontend

| Komponen | Teknologi | Detail |
|---|---|---|
| Token Storage | localStorage (`somnia_token`) | Menyimpan Bearer token untuk cross-origin auth |
| API Integration | Bearer token di header Authorization | Setiap request ke backend menyertakan token |
| Auto-redirect | 401 → /login | Redirect otomatis ke login jika token invalid/expired |
| API Wrapper | Custom `api()` client | Envelope pattern: `{ success, data, message, errors }` |

Frontend menggunakan Bearer token yang disimpan di localStorage untuk autentikasi cross-origin ke backend API. Setiap request otomatis menyertakan token di header `Authorization: Bearer <token>`. Jika server mengembalikan 401, token dibersihkan dan user di-redirect ke halaman login.

#### 3.1.2.5 UI Components & Layout

| Komponen | Teknologi | Peran |
|---|---|---|
| Icon Library | Lucide React | 0.468 — Ikon vektor konsisten untuk seluruh aplikasi |
| Chart Library | Recharts | 2.15 — Visualisasi data mimpi (tren emosi, distribusi simbol, statistik) |
| Date Formatting | date-fns | 4.1 — Format dan manipulasi tanggal mimpi |

Komponen UI kustom dibangun secara modular:
- **Base Components**: Button, Card, Badge, Input, Modal, SearchBar, SegmentedControl, Skeleton, Toast, EmptyState
- **Layout Components**: Sidebar, ThemeApplier, PageHeader, Stars (dekoratif)
- **Feature Components**: DreamCard, DreamForm, AnalysisPanel, VisualizationPanel, CompanionChat, GenerateReport, NotificationList, TrendCharts, SettingsForm (Profile/Preferences/Security/DangerZone sections)

#### 3.1.2.6 Halaman & Fitur

Frontend memiliki 30+ halaman terorganisir dalam route groups:

| Route Group | Halaman | Fungsi |
|---|---|---|
| `(auth)` | `/login`, `/register` | Autentikasi pengguna |
| `(app)` | `/` (dashboard) | Ringkasan statistik, mimpi terbaru, quick actions |
| `(app)` | `/onboarding` | Setup awal akun (avatar, preferensi) |
| `(app)` | `/dreams` (list, new, edit) | CRUD jurnal mimpi |
| `(app)` | `/companion` | Percakapan AI companion |
| `(app)` | `/community` (list, detail) | Forum komunitas |
| `(app)` | `/calendar` | Kalender mimpi |
| `(app)` | `/gallery` | Galeri ilustrasi AI |
| `(app)` | `/reports` (list, detail) | Laporan berkala |
| `(app)` | `/trends` | Analisis tren mimpi |
| `(app)` | `/symbols` (list, detail) | Pustaka simbol mimpi |
| `(app)` | `/notifications` | Daftar notifikasi |
| `(app)` | `/settings` | Preferensi, profil, keamanan |
| `(app)` | `/admin` | Dashboard dan moderasi admin |

#### 3.1.2.7 Deployment & Infrastruktur Frontend

| Komponen | Teknologi | Detail |
|---|---|---|
| Container Runtime | Docker Engine (Docker Swarm) | Container orchestration |
| Application Platform | CapRover | Manajemen aplikasi berbasis Docker Swarm |
| Reverse Proxy | Nginx (CapRover) | Load balancing dan SSL termination |
| SSL/TLS | Let's Encrypt (certbot) | Sertifikat SSL otomatis |
| DNS | Cloudflare | Manajemen DNS dan CDN |
| Cloudflare Tunnel | cloudflared | Ekspos layanan ke internet |
| Image Optimization | Disabled (unoptimized) | Gambar dilayani langsung oleh backend API |

Frontend terhubung ke backend melalui Next.js Rewrites: semua request ke `/api/*` di-rewrite ke `https://be-somnia.hallojanu.xyz/api/*` sehingga frontend dan backend terlihat seperti satu domain dari sisi pengguna.

---

### 3.1.3 Diagram Arsitektur Teknologi

```
┌─────────────────────────────────────────────────────────────────┐
│                        Cloudflare                                │
│                     (DNS + CDN + Tunnel)                         │
└───────────────┬──────────────────────────────┬──────────────────┘
                │                              │
    ┌───────────▼──────────┐      ┌───────────▼──────────┐
    │  somnia.hallojanu.xyz │      │  be-somnia.hallojanu.xyz│
    │  (Frontend Domain)    │      │  (Backend API Domain)   │
    └───────────┬──────────┘      └───────────┬──────────┘
                │                              │
    ┌───────────▼──────────┐      ┌───────────▼──────────┐
    │  srv-captain--        │      │  srv-captain--        │
    │  somnia-fe (Next.js)  │      │  somnia-api (Next.js) │
    │  Port: 3000           │      │  Port: 3000           │
    │  Container: img-      │      │  Container: img-      │
    │  captain-somnia-fe    │      │  captain-somnia-api   │
    └───────────────────────┘      └───────────┬──────────┘
                        │                     │
                        │         ┌───────────┴──────────┐
                        │         │  srv-captain--        │
                        │         │  somnia-db            │
                        │         │  PostgreSQL 14.5      │
                        │         │  Port: 5432           │
                        │         └───────────────────────┘
                        │
                ┌───────┴────────┐
                │  CapRover       │
                │  Nginx Proxy    │
                │  (Port 80/443)  │
                └────────────────┘
```

---

### 3.1.4 Rangkuman Teknologi

| Lapisan | Teknologi Utama |
|---|---|
| **Backend Framework** | Next.js 15 (App Router) + TypeScript 5.7 |
| **Frontend Framework** | Next.js 15 (App Router) + TypeScript 5.7 |
| **Database** | PostgreSQL 14.5 |
| **ORM** | Prisma Client 6.2 |
| **AI/ML** | Gemini (Google Gen AI), Claude/Anthropic, Pollinations.ai, Local Engine |
| **Autentikasi** | Custom session tokens (cookie + Bearer), bcryptjs 3.0 |
| **Validasi** | Zod 3.24 |
| **Styling** | Tailwind CSS 4.0 |
| **Charting** | Recharts 2.15 |
| **Icons** | Lucide React 0.468 |
| **Deployment** | CapRover + Docker Swarm |
| **Reverse Proxy** | Nginx (CapRover) |
| **SSL** | Let's Encrypt (certbot) |
| **DNS/CDN** | Cloudflare |
| **Networking** | Cloudflare Tunnel (cloudflared) |
| **Build Tool** | SWC (Next.js compiler) |
| **Container Base** | node:20-alpine |
| **Language** | TypeScript |

---

*Catatan: Seluruh teknologi dipilih berdasarkan pertimbangan performa, maintainability, ekosistem TypeScript yang matang, serta kompatibilitas dengan infrastruktur container-based (Docker Swarm/CapRover) yang sudah ada.*
