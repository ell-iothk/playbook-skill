# Template playbook.md

Salin struktur di bawah ini ke `playbook.md` di root project. Ganti semua `<...>`. Jangan hapus
bagian; kalau belum ada isinya tulis `TBD — <apa yang perlu diputuskan>`.

````markdown
# Playbook — <Nama Project>

> Sumber kebenaran untuk cara kerja di project ini. Baca file ini **sebelum** mengerjakan apa pun,
> dan cek ulang ke **§8 Checklist Sebelum Menjawab** sebelum memberi jawaban akhir.
> Terakhir diperbarui: <YYYY-MM-DD>

## Daftar Isi
1. Ringkasan Project
2. Dokumen Rujukan
3. Routing: Permintaan → Area → Folder/File
4. Peta Struktur Folder
5. Proses Step-by-Step
6. Rules
7. Perintah Penting
8. Checklist Sebelum Menjawab
9. Changelog

---

## 1. Ringkasan Project
- **Apa:** <1–2 kalimat>
- **Untuk siapa:** <role/persona>
- **Tujuan saat ini:** <bangun dari nol / lanjut / perbaiki / refactor>
- **Ukuran berhasil:** <metrik/kriteria>
- **Tenggat/milestone:** <tanggal atau TBD>
- **Stack:** <frontend / backend / DB / infra beserta versinya; atau `TBD — menunggu tech stack`>
- **Arsitektur app:** <mis. UI, backend, core dalam satu repo 3 folder; atau `TBD — menunggu arsitektur`>

## 2. Dokumen Rujukan
| Dokumen | Path | Kapan dibaca |
|---------|------|--------------|
| PRD | [`docs/PRD.md`](docs/PRD.md) | Setiap menambah/mengubah fitur atau ragu soal lingkup |
| Wireframe (khusus aplikasi) | `docs/wireframes/` atau link Figma | Setiap pekerjaan tampilan |
| System design (khusus aplikasi) | [`docs/system-design.md`](docs/system-design.md) | Setiap mengubah alur data, API, atau struktur app |
| <API spec / ERD / lainnya> | `<path atau URL>` | <kapan> |

## 3. Routing: Permintaan → Area → Folder/File
Cara pakai: cocokkan permintaan user dengan kolom "Kata kunci / jenis permintaan", lalu baca
folder & file di baris itu dan terapkan rules area tersebut (§6.2) sebelum mengubah apa pun.

| Area | Kata kunci / jenis permintaan | Folder | File kunci (wajib dibaca) | Rules area |
|------|-------------------------------|--------|---------------------------|------------|
| Frontend | UI, tampilan, halaman, komponen, styling, form | `<frontend/>` | `<entry, router, design tokens>` | §6.2 Frontend |
| Backend | API, endpoint, auth, service, validasi | `<backend/>` | `<entry, routes, config>` | §6.2 Backend |
| Core | logika bisnis, domain, engine, kalkulasi | `<core/>` | `<file inti>` | §6.2 Core |
| Database | skema, migrasi, query, seed | `<db/ atau migrations/>` | `<schema>` | §6.2 Database |
| Infra/DevOps | deploy, docker, CI, env | `<infra/>` | `<Dockerfile, CI config>` | §6.2 Infra |
| Tes | tes, coverage, QA | `<tests/>` | `<config tes>` | §6.2 Tes |
| **Seluruh app** | "perbaiki semua", "cek keseluruhan", bug yang lokasinya belum jelas, refactor besar | Semua area di atas | Semua file kunci di atas, urutan: <Core → Backend → Frontend → Tes> | Semua §6 |
| Dokumentasi | README, PRD, playbook | `docs/`, root | `playbook.md`, `docs/PRD.md` | §6.1 |

Kalau permintaan tidak cocok dengan baris mana pun → tanya user, lalu usulkan baris baru di tabel ini.

## 4. Peta Struktur Folder
```
<root>/
├── <frontend>/     # <penjelasan singkat>
├── <backend>/      # <...>
├── <core>/         # <...>
├── docs/
│   └── PRD.md
├── playbook.md
└── CLAUDE.md
```

## 5. Proses Step-by-Step
Status: `[ ]` belum · `[~]` sedang dikerjakan · `[x]` beres (sudah memenuhi Definisi Beres)

<Khusus aplikasi baru: pakai tahap desain D1–D5 ini sebelum Tahap 1. Bukan aplikasi: hapus.>

| Tahap desain | Output | Definisi Beres | Status | Disetujui |
|--------------|--------|----------------|--------|-----------|
| D1 Goals dan PRD | `docs/PRD.md` | Setiap fitur Must punya kriteria penerimaan yang bisa dicek | `[ ]` | <tanggal> |
| D2 Wireframe | `docs/wireframes/` atau link | Setiap fitur Must yang punya tampilan ada layarnya, alur utama bisa diikuti | `[ ]` | <tanggal> |
| D3 System design | `docs/system-design.md` | Setiap alur wireframe punya jalur data, setiap data punya pemilik | `[ ]` | <tanggal> |
| D4 Arsitektur app | `docs/system-design.md` §9 | Setiap komponen punya folder, repo, atau service; Routing §3 dan peta folder §4 sudah diisi | `[ ]` | <tanggal> |
| D5 Tech stack | `docs/system-design.md` §10 | Setiap bagian punya teknologi dan versi; stack §1 dan perintah §7 sudah diisi | `[ ]` | <tanggal> |

### Tahap 1 — <Nama tahap> `[ ]`
- **Tujuan:** <...>
- **Area/folder:** <link ke baris routing>
- **Langkah:**
  1. <...>
  2. <...>
- **Output:** <file/fitur yang dihasilkan>
- **Definisi Beres (seperti apa kalau sudah beres):**
  - [ ] <kriteria konkret yang bisa dicek, mis. "halaman /login tampil dan login demo berhasil">
  - [ ] <mis. "`npm test` lulus">
- **Cara verifikasi:** <perintah / langkah manual>
- **Disetujui oleh:** <user / reviewer>

### Tahap 2 — <...> `[ ]`
<format sama>

## 6. Rules
### 6.1 Global
- <bahasa jawaban, gaya laporan>
- <konvensi kode umum>
- Khusus aplikasi: kode aplikasi baru ditulis setelah tahap desain D1–D5 disetujui, berurutan.
- Jangan menyatakan sebuah tahap selesai sebelum semua poin Definisi Beres-nya terpenuhi dan terverifikasi.

### 6.2 Per Area
- **Frontend:** <...>
- **Backend:** <...>
- **Core:** <...>
- **Database:** <...>
- **Tes:** <...>

### 6.3 Dilarang
- <mis. hardcode secret, ubah skema tanpa migrasi, hapus file tanpa izin>

### 6.4 Wajib Tanya Dulu
- <mis. menambah dependency, commit/push, mengubah API publik, keluar dari lingkup PRD>

## 7. Perintah Penting
| Tujuan | Perintah | Dijalankan dari |
|--------|----------|-----------------|
| Install | `<...>` | `<folder>` |
| Run dev | `<...>` | `<folder>` |
| Test | `<...>` | `<folder>` |
| Build | `<...>` | `<folder>` |
| Lint | `<...>` | `<folder>` |

## 8. Checklist Sebelum Menjawab
Sebelum memberi jawaban akhir ke user, cek ulang:
- [ ] Area yang saya sentuh sesuai baris Routing (§3); tidak ada folder lain yang ikut terubah tanpa alasan.
- [ ] File kunci area tersebut sudah dibaca.
- [ ] Perubahan sesuai lingkup PRD; kalau di luar lingkup, sudah ditanyakan.
- [ ] Khusus aplikasi: sesuai wireframe dan system design yang disetujui; tahap desain tidak dilompati.
- [ ] Tidak melanggar §6.3 Dilarang; hal di §6.4 sudah ditanyakan dulu.
- [ ] Kalau mengklaim sebuah tahap/fitur beres: semua poin Definisi Beres (§5) terpenuhi dan sudah diverifikasi dengan cara verifikasinya.
- [ ] Status tahap di §5 dan Changelog (§9) sudah diperbarui bila ada progres.
- [ ] Jawaban menyebut file yang diubah dan apa yang belum selesai/TBD.

## 9. Changelog
| Tanggal | Perubahan |
|---------|-----------|
| <YYYY-MM-DD> | Playbook dibuat |
````
