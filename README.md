<div align="center">

# 🤖 AutoBot — AI WhatsApp Customer Service & Auto-Reply

**Platform otomatisasi balasan WhatsApp berbasis AI dengan serah terima mulus ke admin (*human-in-the-loop*), manajemen basis pengetahuan multi-format, dan arsitektur terisolasi siap produksi.**

[![Next.js](https://img.shields.io/badge/Next.js-16-000000?style=flat-square&logo=nextdotjs&logoColor=white)](https://nextjs.org/)
[![React](https://img.shields.io/badge/React-19-61DAFB?style=flat-square&logo=react&logoColor=black)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-Strict-3178C6?style=flat-square&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Node.js](https://img.shields.io/badge/Node.js-22-339933?style=flat-square&logo=nodedotjs&logoColor=white)](https://nodejs.org/)
[![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?style=flat-square&logo=docker&logoColor=white)](https://www.docker.com/)
[![SQLite](https://img.shields.io/badge/SQLite-better--sqlite3-003B57?style=flat-square&logo=sqlite&logoColor=white)](https://www.sqlite.org/)

<br />

![Dashboard AutoBot](docs/screenshots/desktop-light_dashboard.png)

</div>

---

## ✨ Tentang Proyek

**AutoBot** dirancang untuk membantu bisnis dan tim operasional menangani pesan WhatsApp pelanggan secara otomatis 24/7 tanpa kehilangan sentuhan manusia. Berbeda dari bot konvensional yang kaku, AutoBot memadukan **LLM (Claude AI)** dengan **basis pengetahuan bisnis** (dokumen & Google Sheets), serta dilengkapi panel kendali web modern untuk memantau performa, menguji jawaban, hingga mengambil alih percakapan secara *real-time*.

Dibangun dengan fokus pada **keamanan dan keandalan produksi**, AutoBot memisahkan panel web (`apps/web`) dari mesin bot WhatsApp (`apps/worker`) sehingga sesi WhatsApp, API key AI, dan kredensial Google tidak pernah terekspos ke lapisan UI.

---

## 🚀 Fitur Utama

- **📊 Dashboard & Analitik Harian**
  Pantau metrik kunci secara sekilas: total pesan hari ini, persentase balasan otomatis bot, percakapan yang diserahkan ke admin, jumlah *lead*, serta kartu **Mulai Cepat** (saklar bot & *checklist* 4 langkah).
- **💬 Manajemen Pesan & *Human-in-the-Loop***
  Filter percakapan berdasarkan status (**Semua / Butuh admin / Bot / Diambil alih**). Admin dapat menekan **Ambil alih** untuk membalas langsung dari panel, lalu **Kembalikan ke bot** kapan saja.
- **📚 Basis Pengetahuan Multi-Format & Google Sheets**
  Unggah dokumen bisnis (**PDF, DOCX, XLSX**), sinkronkan langsung dari **Google Sheets**, atau uji coba cepat menggunakan fitur *"Pakai data contoh"*.
- **🧪 Sandbox Uji Jawaban & Audit Log Transparan**
  Simulasikan percakapan ala WhatsApp sebelum bot aktif ke pelanggan, lengkap dengan halaman **Log** yang menampilkan sumber pengetahuan dan alasan di balik setiap balasan AI.
- **🔐 Keamanan Tingkat Produksi**
  Model *single-owner* dengan *hashing* password **Argon2**, autentikasi dua faktor (**TOTP Authenticator**) + 10 kode pemulihan, verifikasi **OTP WhatsApp** saat *onboarding*, dan isolasi rahasia antar layanan.
- **🌓 UI Responsif & Mode Gelap**
  Pengalaman optimal di **Desktop** maupun **Mobile** (navigasi bar bawah: Beranda, Pesan, Uji, Lainnya) dengan dukungan tema terang dan gelap.

---

## 🖼️ Galeri Tampilan

> *Catatan: Data pada tangkapan layar menggunakan data fiktif (nomor `62800000010x` dan pelanggan contoh).*

### Desktop

| Pesan: filter status, lencana & serah ke admin | Pengetahuan: berkas, Google Sheet & data contoh |
| :---: | :---: |
| ![Pesan](docs/screenshots/desktop-light_pesan-percakapan.png) | ![Pengetahuan](docs/screenshots/desktop-light_pengetahuan.png) |
| **Uji Jawaban: simulasi gaya WhatsApp** | **Log: sumber & alasan tiap balasan AI** |
| ![Uji Jawaban](docs/screenshots/desktop-light_uji.png) | ![Log](docs/screenshots/desktop-light_log.png) |
| **Connector: WhatsApp, saklar bot & status layanan** | **Mode Gelap (Dark Theme)** |
| ![Connector](docs/screenshots/desktop-light_connector.png) | ![Dashboard Gelap](docs/screenshots/desktop-dark_dashboard.png) |

### Mobile

<p align="center">
  <img src="docs/screenshots/mobile-light_dashboard.png" width="240" alt="Beranda mobile" />
  <img src="docs/screenshots/mobile-light_pesan-percakapan.png" width="240" alt="Percakapan mobile" />
  <img src="docs/screenshots/mobile-dark_dashboard.png" width="240" alt="Beranda mobile gelap" />
</p>

---

## 🏗️ Arsitektur & Tech Stack

AutoBot menggunakan arsitektur **monorepo terpisah** (*privilege separation*) di balik *reverse proxy* **Caddy**:

```mermaid
flowchart LR
    User["👤 Pemilik / Admin"] -->|HTTPS| Caddy["Caddy Proxy"]
    Caddy --> Web["apps/web\n(Next.js 16 • UI, Auth, TOTP)"]
    Web <-->|Internal RPC + SSE\npackages/contracts| Worker["apps/worker\n(Node.js 22 • Baileys, AI, Knowledge)"]
    Worker <--> WA["📱 WhatsApp"]
    Worker <--> AI["🧠 Anthropic Claude"]
    Worker <--> Sheets["📄 Google Sheets & Docs"]
```

### Struktur Monorepo

```text
apps/web             Panel web: login, wizard setup, UI (tidak menyimpan sesi WA, API key, atau kunci Google)
apps/worker          Mesin bot: WhatsApp (Baileys), pipeline AI, parser dokumen, sinkron Google Sheets & rahasia bot
packages/contracts   Kontrak bersama (nama RPC, skema validasi Zod, dan tipe TypeScript)
deploy/              Dockerfile, docker-compose, Caddyfile, skrip init/backup/restore/reset, & uji E2E Docker
```

### Teknologi yang Digunakan

| Lapisan | Teknologi |
| :--- | :--- |
| **Frontend & Panel Web** | Next.js 16, React 19, TypeScript, Bootstrap 5, Bootstrap Icons |
| **Bot Engine & AI** | Node.js 22, `@whiskeysockets/baileys`, `@anthropic-ai/sdk`, Pino |
| **Knowledge Parser** | `pdf-parse` (PDF), `mammoth` (DOCX), `read-excel-file` (XLSX), Google Sheets Sync |
| **Database & Validasi** | SQLite (`better-sqlite3`), Zod |
| **Keamanan & Auth** | Argon2 (`@node-rs/argon2`), TOTP 2FA, Recovery Codes, WhatsApp OTP |
| **Infrastruktur & Testing** | Docker Compose, Caddy, Vitest, Testing Library, End-to-End Docker Suite |

---

## ⚡ Mulai Cepat

### 1. Pengembangan Lokal (Tanpa Docker)

Membutuhkan **Node.js 22**.

```bash
npm install
npm run dev
```

Buka `http://localhost:3000`. Salin **Token setup** yang tercetak di terminal ke langkah pertama wizard.  
Data dan rahasia lokal tersimpan di `.local-data/` (diabaikan git) — hapus folder tersebut untuk memulai ulang dari awal.

### 2. Menjalankan dengan Docker (Web + Worker + Caddy)

```bash
npm run docker:init     # Sekali saja: membuat 3 rahasia di deploy/secrets/ (jangan di-commit)
npm run docker:up       # Membangun image dan menjalankan layanan
npm run docker:logs     # Melihat log & menyalin Token setup dari log web
```

Buka `http://localhost:3000` (akses lokal). Untuk menggunakan port lain: `CADDY_HTTP_PORT=3100 npm run docker:up`.  
Menghentikan layanan: `npm run docker:down` *(data tetap tersimpan di volume Docker)*.

### Alur Wizard Setup

1. Masukkan **Token setup**
2. Masukkan **nomor WhatsApp pemilik** *(harus berbeda dari nomor bot)*
3. Pindai **QR Code** untuk menautkan nomor bot
4. Verifikasi **kode OTP WhatsApp** yang dikirim ke nomor pemilik
5. Buat **username & password**
6. Aktifkan **Authenticator (TOTP)** dan simpan **10 kode pemulihan**

> ⚠️ Nomor WhatsApp dimasukkan langsung melalui formulir wizard — jangan ditulis di berkas, commit, atau chat.

---

## 🛠️ Pemulihan Akun & Pengujian

### Reset Akun (Lupa Username / Authenticator)
Jika lupa password, gunakan tautan **"Lupa password?"** di halaman login. Jika lupa username atau kehilangan authenticator & kode pemulihan:

```bash
npm run reset-account          # Mode lokal (hentikan npm run dev terlebih dahulu)
npm run docker:reset-account   # Mode Docker
```

Perintah ini hanya menghapus kredensial akun; sesi WhatsApp, basis pengetahuan, dan pengaturan tetap aman.

### Menjalankan Pengujian

```bash
npm run typecheck           # Pemeriksaan tipe TypeScript
npm test                    # Unit & integration test (Vitest: web + worker)
bash deploy/test/run.sh     # E2E Docker: wizard, login, sesi, SSE via Caddy (worker tiruan)
```

---

## 📖 Dokumentasi Lanjutan

- **Panduan Operasi & Deploy Publik:** [`docs/nextjs-refactor/operations.md`](docs/nextjs-refactor/operations.md)
- **Rancangan Arsitektur:** [`docs/nextjs-refactor/architecture-plan.md`](docs/nextjs-refactor/architecture-plan.md)
- **Release Gate Evidence:** [`docs/nextjs-refactor/release-gate-evidence.md`](docs/nextjs-refactor/release-gate-evidence.md) *(pastikan seluruh gerbang lulus sebelum membuka panel ke publik)*

---

<div align="center">
  Dibuat oleh <strong>Kerabat Koding</strong>
</div>
