# csix-iso27001-assessor

![csix-iso27001-assessor banner](assets/banner.png)

**Basis belajar ISO 27001 Lead Assessor gratis dua bahasa (EN/ID) — audit ISMS, prinsip ISO 19011, audit Stage 1 & Stage 2, akreditasi, dan jalur karier assessor.**

[![CI](https://github.com/siedysoes/csix-iso27001-assessor/actions/workflows/ci.yml/badge.svg)](https://github.com/siedysoes/csix-iso27001-assessor/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Pages](https://img.shields.io/badge/GitHub%20Pages-live-22d3ee)](https://siedysoes.github.io/csix-iso27001-assessor/)
[![ISO/IEC 27001](https://img.shields.io/badge/ISO%2FIEC%2027001-2022-22d3ee)](https://www.iso.org/standard/27001)
[![ISO 19011](https://img.shields.io/badge/ISO%2019011-2026-22d3ee)](https://www.iso.org/standard/19011)

`csix-iso27001-assessor` adalah basis pengetahuan yang terstruktur dan ramah
pemula untuk memahami cara audit ISO/IEC 27001 berjalan — dan membangun karier
sebagai auditor ISMS / lead assessor. Artikel pendek, praktis, dan saling
terhubung yang menjelaskan prinsip audit (ISO 19011), tahap audit sertifikasi,
akreditasi, dan jalur kredensial Lead Assessor / Lead Auditor.

> ⚠️ **Sumber belajar independen.** Kredensial "Lead Assessor" dan "Lead
> Auditor" diterbitkan lembaga pelatihan/sertifikasi independen (tidak ada
> satu kualifikasi ISO resmi tunggal). Standar ISO berhak cipta ISO. Situs ini
> independen dan tidak resmi — selalu konfirmasi detail kursus, format ujian,
> harga, dan syarat ke lembaga penerbit.

> 🌐 **Baca di web:** **https://siedysoes.github.io/csix-iso27001-assessor/**

## Catatan versi (per November 2026)

- **ISO 19011 (panduan audit sistem manajemen) saat ini edisi 2026** —
  diverifikasi di [iso.org](https://www.iso.org/standard/19011); riwayat:
  1990 (sebagai ISO 10011-1) → 2002 → 2011 → 2018 → **2026**.
- Standar yang diaudit adalah **ISO/IEC 27001:2022 + Amendemen 1:2024** (lihat
  [csix-iso27001](https://siedysoes.github.io/csix-iso27001/) untuk standar
  itu sendiri).
- Badan sertifikasi beroperasi di bawah **ISO/IEC 17021-1** (umum) dan
  **ISO/IEC 27006-1** (khusus ISMS); sertifikat terakreditasi bisa dicek di
  **IAF CertSearch**. IAF berhenti beroperasi 1 Januari 2026 — perannya
  dilanjutkan **Global Accreditation Cooperation Incorporated (GAC)**.
- Kredensial pribadi (mis. PECB, CQI/IRCA, TRECCERT) punya silabus, ujian, dan
  syarat pengalaman masing-masing — **verifikasi ke lembaga penerbit sebelum
  mendaftar**.

## Isi

### Dasar Audit (4 artikel)

| Artikel | Yang akan Anda pelajari |
|---------|-------------------------|
| [Apa Itu Audit ISMS](id/fundamentals/what-is-isms-auditing.md) | Tujuan, audit pihak 1/2/3, audit vs assessment |
| [Auditor, Team Leader & Asesor](id/fundamentals/audit-roles.md) | Peran, independensi, kompetensi, variasi istilah |
| [Prinsip Audit & ISO 19011](id/fundamentals/audit-principles.md) | Tujuh prinsip, edisi ISO 19011 terkini |
| [Proses Audit](id/fundamentals/audit-process.md) | Perencanaan → pelaksanaan → pelaporan → tindak lanjut |

### Audit Sertifikasi (5 artikel)

| Artikel | Yang akan Anda pelajari |
|---------|-------------------------|
| [Stage 1: Tinjauan Kesiapan](id/implementation/stage-1.md) | Pemeriksaan kesiapan, tinjauan dokumen |
| [Stage 2: Audit Kepatuhan](id/implementation/stage-2.md) | Pengujian kepatuhan berbasis bukti secara mendalam |
| [Surveillance & Sertifikasi Ulang](id/implementation/surveillance-recert.md) | Surveillance 12 bulan, siklus sertifikasi 3 tahun |
| [Nonkonformitas & Tindakan Korektif](id/implementation/nonconformity.md) | NC, rencana koreksi, verifikasi & penutupan |
| [Badan Sertifikasi & Akreditasi](id/implementation/accreditation.md) | 17021-1, 27006-1, akreditasi nasional, IAF CertSearch, GAC |

### Karier Lead Assessor (4 artikel)

| Artikel | Yang akan Anda pelajari |
|---------|-------------------------|
| [Sertifikasi Lead Assessor](id/certification/lead-assessor-cert.md) | Lembaga penerbit, designations, skema ISO 17024 |
| [Kursus & Ujian Lead Auditor](id/certification/lead-assessor-course.md) | Format ~5 hari, prasyarat, hari ujian |
| [Skill Audit Inti](id/certification/audit-skills.md) | Wawancara, sampling, menulis laporan, atribut profesional |
| [Karier untuk Lead Assessors](id/certification/assessor-careers.md) | Auditor CB, auditor internal, konsultan — & aturan independensi |

Setiap artikel tersedia dalam **English** (`en/`) dan **Bahasa Indonesia** (`id/`).

## Baca di web

Situsnya adalah aplikasi statis satu halaman (tanpa server, tanpa pelacakan)
yang dijalankan GitHub Pages — merender file Markdown dari repo ini secara langsung:

- 🌐 **https://siedysoes.github.io/csix-iso27001-assessor/**
- Tombol ganti bahasa **EN ↔ ID** di bar atas
- Kotak pencarian memfilter topik saat Anda mengetik
- Link di dalam artikel navigasi tanpa reload halaman

## Struktur repositori

```
csix-iso27001-assessor/
├── index.html        # cangkang aplikasi web
├── app.js            # router + pencarian + ganti bahasa
├── style.css         # tema gelap
├── topics.json       # manifest topik (judul + jalur, EN/ID)
├── assets/           # banner
├── en/               # artikel English
│   ├── fundamentals/
│   ├── implementation/
│   └── certification/
├── id/               # artikel Indonesia
│   ├── fundamentals/
│   ├── implementation/
│   └── certification/
└── .github/workflows # CI: validasi link + manifest
```

## Situs pendamping

- **[csix-iso27001](https://siedysoes.github.io/csix-iso27001/)** — standar
  itu sendiri: klausul, kontrol Annex A, manajemen risiko, dan proses
  sertifikasi dari sudut pandang organisasi.

## Berkontribusi

1. Fork, lalu tambah/ubah Markdown di `en/` (dan terjemahkan di `id/`).
2. Daftarkan topik baru di `topics.json` (kedua bahasa).
3. Buka pull request — CI memastikan semua link dan entri manifest valid.

Gaya artikel: Markdown murni, tanpa front matter, baris pertama `# Judul`,
diakhiri satu bagian `## Lihat juga` berisi link relatif.

## Bahasa

- [English](README.md)
- Bahasa Indonesia (file ini)

## Lisensi

MIT — lihat [LICENSE](LICENSE). Konten bebas dipelajari, dibagikan, dan
diadaptasi dengan atribusi. Standar ISO diterbitkan ISO; proyek ini adalah
sumber belajar independen tidak resmi — detail sertifikasi bervariasi per
lembaga, jadi verifikasi semuanya ke penerbit.
