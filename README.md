# Tugas Rekayasa Perangkat Lunak – Kelompok 2

**Proyek: TukangDekat** — Platform Pemesanan Jasa Lokal untuk Kecamatan Bojongloa Kaler.

Repositori ini memuat **dokumen tugas kelompok** mata kuliah Rekayasa Perangkat Lunak.
Isinya mencakup analisis, desain, dan kontrak sistem untuk proyek *TukangDekat*,
sebuah aplikasi mobile + REST API untuk menghubungkan warga dengan tukang/teknisi lokal.

> Repo ini bersifat dokumen. Implementasi aplikasinya ada di
> [Fajar1180/Project-Aplikasi-Tukang-Dekat.io](https://github.com/Fajar1180/Project-Aplikasi-Tukang-Dekat.io).

---

## Anggota Kelompok

| No | Nama | NIM |
|----|------|-----|
| 1 | Muhammad Fajar Nurjaman | 20241320059 |
| 2 | Nabilah Asana Alecia | 20241320076 |
| 3 | Nabil Ramadhan | 20241320068 |
| 4 | Aldy Ramadany | 20241320050 |
| 5 | R. Elsa Balqis Khoerunnisa S | 20241320062 |
| 6 | Tetep Safarudin | 20241320065 |
| 7 | Fatin Asyifa Nurrizky JenPutri | 20241320073 |
| 8 | Fazna Laisal Ramadhan | 20241320081 |

---

## Milestone

- **UTS — Analisis & Desain:** SRS, Business Process, UML (Class/Sequence),
  Arsitektur (Component/Deployment), dan Kontrak API. *(disediakan di repo ini)*
- **UAS — Implementasi & Integrasi:** Backend Laravel (API-only), Flutter,
  Docker + Docker Compose, integrasi pembayaran QRIS, notifikasi n8n, dan hosting.

---

## Daftar Dokumen (Table of Contents)

| Dokumen | Path | Isi |
|---------|------|-----|
| SRS | [`docs/srs/SRS_TukangDekat_v1.1.md`](docs/srs/SRS_TukangDekat_v1.1.md) | Spesifikasi kebutuhan perangkat lunak versi 1.1 |
| Business Process | [`docs/srs/BUSINESS_PROCESS_TukangDekat_v1.0.md`](docs/srs/BUSINESS_PROCESS_TukangDekat_v1.0.md) | Alur kerja utama per aktor (Customer, Provider, Admin, Bendahara) |
| Class Diagram | [`docs/srs/CLASS_DIAGRAM_SPEC_TukangDekat_v1.0.md`](docs/srs/CLASS_DIAGRAM_SPEC_TukangDekat_v1.0.md) | Spesifikasi kelas & atribut untuk digambar di StarUML/draw.io |
| Sequence Diagrams | [`docs/srs/SEQUENCE_DIAGRAMS_TukangDekat_v1.0.md`](docs/srs/SEQUENCE_DIAGRAMS_TukangDekat_v1.0.md) | Diagram sekuens proses utama (langkah + Mermaid) |
| Component Diagram | [`docs/srs/COMPONENT_DIAGRAM_TukangDekat_v1.0.md`](docs/srs/COMPONENT_DIAGRAM_TukangDekat_v1.0.md) | Komponen utama sistem dan keterkaitannya |
| Deployment Diagram | [`docs/srs/DEPLOYMENT_DIAGRAM_TukangDekat_v1.0.md`](docs/srs/DEPLOYMENT_DIAGRAM_TukangDekat_v1.0.md) | Topologi deployment Docker di server/VPS + layanan eksternal |
| Gambar Class Diagram | [`docs/srs/docs_diagrams_class-diagram-tukangdekat_Version2.drawio.png`](docs/srs/docs_diagrams_class-diagram-tukangdekat_Version2.drawio.png) | Visual class diagram versi 2 |
| Kontrak API | [`docs/api/API_DOCUMENTATION_TukangDekat_v1.0.md`](docs/api/API_DOCUMENTATION_TukangDekat_v1.0.md) | Kontrak REST API (endpoint, format, base URL) |
| Template Notulen | [`docs/notulen/TEMPLATE_NOTULEN.md`](docs/notulen/TEMPLATE_NOTULEN.md) | Template notulen rapat/diskusi |
| Template Survey Lapangan | [`docs/dokumentasi-lapangan/TEMPLATE_SURVEY.md`](docs/dokumentasi-lapangan/TEMPLATE_SURVEY.md) | Template dokumentasi observasi/wawancara |
| Changelog | [`docs/srs/CHANGELOG.md`](docs/srs/CHANGELOG.md) | Riwayat versi & perubahan dokumen |

---

## Cara Membaca

1. Mulai dari **SRS** untuk memahami cakupan dan kebutuhan sistem.
2. Ikuti alur dengan **Business Process** lalu desain UML (Class → Sequence).
3. Pahami arsitektur lewat **Component** dan **Deployment** diagram.
4. Gunakan **Kontrak API** sebagai acuan untuk implementasi UAS.
5. **Changelog** mencatat versi dan perubahan antar dokumen.

---

## Alur Kontribusi (Git)

Menurut ketentuan tugas, alur kerja Git dilakukan lewat perintah baris,
bukan upload file manual melalui situs GitHub:

```bash
git pull
git add -A
git commit -m "pesan"
git push
```

---

## Catatan Implementasi (UAS)

- Backend: **Laravel (API-only)**
- Mobile: **Flutter**
- Lingkungan backend: **Docker + Docker Compose**
- Pembayaran: **QRIS** (integrasi + webhook callback)
- Notifikasi: **n8n** (WhatsApp + Email)
- Hosting: VPS/Cloud

---

## 🚀 Live Demo — Aplikasi TukangDekat

Implementasi aplikasi (backend Laravel + frontend) tersedia di repositori
[Fajar1180/Project-Aplikasi-Tukang-Dekat.io](https://github.com/Fajar1180/Project-Aplikasi-Tukang-Dekat.io).
Panduan lengkap cara menjalankan (clone, `composer install`, `.env`, `php artisan migrate --seed`,
`php artisan serve`) ada di section **"🚀 Cara Menjalankan (Live Demo)"** pada README repo tersebut.

---

## 📸 Tampilan Aplikasi

Screenshot aplikasi TukangDekat (diambil dari repositori implementasi):

| Beranda | Halaman Login | Dashboard Admin |
|---------|---------------|-----------------|
| ![Beranda](https://raw.githubusercontent.com/Fajar1180/Project-Aplikasi-Tukang-Dekat.io/main/docs/img/01-home.png) | ![Login](https://raw.githubusercontent.com/Fajar1180/Project-Aplikasi-Tukang-Dekat.io/main/docs/img/02-login.png) | ![Dashboard Admin](https://raw.githubusercontent.com/Fajar1180/Project-Aplikasi-Tukang-Dekat.io/main/docs/img/03-admin-dashboard.png) |

| Kategori Layanan | Manajemen Order |
|------------------|-----------------|
| ![Kategori Layanan](https://raw.githubusercontent.com/Fajar1180/Project-Aplikasi-Tukang-Dekat.io/main/docs/img/04-admin-categories.png) | ![Manajemen Order](https://raw.githubusercontent.com/Fajar1180/Project-Aplikasi-Tukang-Dekat.io/main/docs/img/05-admin-orders.png) |

---

<div align="center">
  Repo: <a href="https://github.com/Fajar1180/Tugas-Rekayasa-Perangkat-Lunak">Fajar1180/Tugas-Rekayasa-Perangkat-Lunak</a>
</div>
