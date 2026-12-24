---
name: playbook
description: Membuat atau memperbarui playbook.md project lewat wawancara dengan user, lengkap dengan PRD, alur desain untuk aplikasi (wireframe, system design, pilihan arsitektur app, lalu rekomendasi tech stack), tabel rujukan area (frontend/backend/core/dll.) ke folder & file, proses step-by-step beserta definisi "beres"-nya, dan rules; lalu memasang aturan di CLAUDE.md agar Claude selalu membaca playbook.md sebelum bekerja dan mengecek ulang sebelum menjawab. Gunakan skill ini setiap kali user mengetik /playbook, minta "buat playbook", "setup playbook", "update playbook", "wawancarai saya soal project", "bikin PRD + aturan kerja project", atau ingin Claude punya panduan/rujukan tetap untuk project — walaupun kata "playbook" tidak disebut tapi maksudnya membuat pegangan kerja project.
---

# Playbook

Skill ini menghasilkan **satu sumber kebenaran** untuk project: `playbook.md`. Setelah ada, setiap
permintaan user ("benerin frontend", "perbaiki app secara keseluruhan", "tambah fitur X") selalu
dirutekan lewat playbook dulu: area mana yang terlibat, folder/file mana yang dibaca, rules apa yang
berlaku, dan seperti apa hasil yang dianggap beres.

Kenapa ini penting: tanpa playbook, Claude menebak lingkup kerja dari nol setiap sesi, sehingga
mudah menyentuh folder yang salah, melanggar konvensi, atau menyatakan "selesai" padahal belum
memenuhi kriteria. Playbook membuat semua itu eksplisit dan bisa dicek ulang.

## Output yang dihasilkan

| File | Isi |
|------|-----|
| `playbook.md` (root project) | Peta project: rujukan dokumen, tabel routing area → folder/file, proses step-by-step + definisi beres, rules, perintah, checklist sebelum menjawab |
| `docs/PRD.md` (atau lokasi PRD yang sudah ada) | Product Requirements Document. **Wajib ada.** |
| `docs/wireframes/` atau link Figma | Khusus aplikasi: wireframe yang disetujui |
| `docs/system-design.md` | Khusus aplikasi: rancangan sistem, keputusan arsitektur app, dan tech stack |
| `CLAUDE.md` (root project) | Blok aturan di antara penanda `<!-- playbook:start -->` dan `<!-- playbook:end -->` yang mewajibkan membaca playbook dulu & cek ulang sebelum menjawab |

Template ada di `references/`:
- `references/interview-guide.md`: daftar pertanyaan wawancara per ronde
- `references/playbook-template.md`: struktur wajib playbook.md
- `references/prd-template.md`: struktur wajib PRD
- `references/app-design-flow.md`: khusus aplikasi, tahap wireframe, system design, arsitektur, dan tech stack
- `references/claude-md-block.md`: blok yang dipasang ke CLAUDE.md

## Alur kerja

### 1. Cek kondisi awal
- Tentukan root project (direktori kerja saat ini, atau root repo git). Kalau ada beberapa kandidat
  (mis. folder project bersarang), tanyakan ke user mana root-nya.
- Cek apakah `playbook.md`, `CLAUDE.md`, dan PRD sudah ada.
  - **Sudah ada playbook** → mode *update*: baca dulu, lalu wawancara hanya untuk bagian yang
    berubah/kurang. Jangan menimpa isi yang masih valid tanpa konfirmasi.
  - **Belum ada** → mode *baru*.
- Tentukan **jenis project**: aplikasi (web, mobile, desktop, API, platform) atau bukan (dokumen, riset,
  skrip sekali pakai). Kalau tidak jelas, tanyakan. Untuk aplikasi, baca `references/app-design-flow.md`
  dan ikuti urutannya:

  **Goals → PRD → Wireframe → System design → Arsitektur app → Tech stack → Playbook final → Ngoding**

  Arsitektur dan tech stack sengaja dipilih belakangan, karena baru masuk akal setelah kebutuhan,
  layar, dan alur datanya jelas. Bukan aplikasi → lewati tahap 5 di bawah.
- Kalau playbook sudah ada dan tahap desainnya belum selesai, lanjutkan dari tahap pertama yang belum
  beres di playbook §5, jangan mulai dari awal.

### 2. Survei codebase (sebelum bertanya)
Datang ke wawancara dengan konteks supaya user tidak perlu menjelaskan hal yang bisa dibaca sendiri.
Gunakan subagent Explore (kalau tersedia) untuk memetakan: struktur folder tingkat atas, stack
(package.json, pyproject, go.mod, dll.), folder yang tampak seperti frontend/backend/core/infra/tes,
perintah run/test/build, dokumen yang sudah ada (README, docs/, PRD lama). Hasilnya dipakai sebagai
**jawaban usulan** dalam wawancara ("Saya lihat `web/` berisi Next.js, apakah ini area frontend?").

Kalau project masih kosong, lewati langkah ini dan katakan bahwa struktur akan dirancang dari wawancara.

### 3. Wawancara user
Ikuti `references/interview-guide.md`. Prinsipnya:
- Bertahap per ronde (tujuan → lingkup → arsitektur & folder → proses & definisi beres → rules →
  operasional). Jangan menumpahkan semua pertanyaan sekaligus.
- Pakai AskUserQuestion untuk pertanyaan pilihan (maks 4 pertanyaan per panggilan, opsi yang
  direkomendasikan di urutan pertama). Untuk jawaban bebas (tujuan project, deskripsi fitur),
  tanyakan langsung dalam teks.
- Isi jawaban usulan dari hasil survei; user cukup mengonfirmasi atau mengoreksi.
- Gali detail saat jawaban masih kabur: "beres" harus bisa diverifikasi (bisa diklik, tes lulus,
  endpoint mengembalikan X), bukan sekadar "sudah jadi".
- Setelah semua ronde, tampilkan **ringkasan hasil wawancara** dan minta konfirmasi sebelum menulis file.

### 4. Tulis PRD
Tulis `docs/PRD.md` mengikuti `references/prd-template.md` (atau perbarui PRD yang sudah ada di
lokasi aslinya). Bagian yang belum diketahui ditandai `TBD — <apa yang perlu diputuskan>`, jangan
dikarang.

Untuk aplikasi, minta persetujuan PRD sebelum lanjut.

### 5. Khusus aplikasi: wireframe, system design, arsitektur, tech stack
Ikuti `references/app-design-flow.md`. Ringkasnya:
1. **Tulis `playbook.md` awal dulu** (langkah 6 dan 7) dengan tahap desain di §5. Bagian yang bergantung
   pada arsitektur atau stack diisi `TBD — menunggu arsitektur` atau `TBD — menunggu tech stack`. Tahap desain bisa makan beberapa sesi, dan playbook
   awal ini yang membuat sesi berikutnya tahu harus lanjut dari mana.
2. **Wireframe**: pakai yang sudah ada, pilih dari 2–3 arah, atau buatkan. Tunggu persetujuan.
3. **System design**: pakai yang sudah ada atau buatkan `docs/system-design.md`. Tunggu persetujuan.
4. **Arsitektur app**: bandingkan 2–3 pilihan yang cocok (mis. UI, backend, dan core dalam 3 folder atau
   3 repo, monolith, microservices), beri satu rekomendasi, lalu user memilih.
5. **Tech stack**: riset lewat subagent (atau sendiri untuk project kecil), rekomendasikan satu paket utuh
   beserta alasan dan versinya, lalu user menyetujui atau mengganti bagian tertentu.
6. **Lengkapi playbook** dengan hasilnya: stack, Routing, peta folder, tahap ngoding, rules per area.

Jangan menulis kode aplikasi sebelum arsitektur dan tech stack disetujui. App yang sudah jalan cukup dicatat keadaannya
dan dilengkapi yang kurang, tidak diulang dari awal.

### 6. Tulis playbook.md
Ikuti `references/playbook-template.md` persis urutan bagiannya. Hal yang paling sering salah:
- **Tabel Routing** harus menunjuk path nyata (cek bahwa folder/file itu ada, atau tandai
  `(akan dibuat)`). Sertakan baris untuk permintaan lintas area ("seluruh app", "refactor besar",
  "bug tidak jelas lokasinya") yang mengarah ke semua area terkait.
- **Setiap langkah proses** punya: tujuan, langkah kerja, output, **Definisi Beres** yang konkret &
  bisa dicek, cara verifikasi, dan status checkbox.
- **Rules** dibagi: global, per area, dilarang, dan "wajib tanya dulu".
- **Checklist sebelum menjawab** diisi; ini yang dipakai Claude untuk cek ulang.

### 7. Pasang aturan di CLAUDE.md
Sisipkan blok dari `references/claude-md-block.md` ke `CLAUDE.md` di root project:
- Kalau CLAUDE.md belum ada → buat, blok di paling atas.
- Kalau sudah ada dan sudah memuat penanda `<!-- playbook:start -->` → ganti isi di antara penanda.
- Kalau sudah ada tanpa penanda → sisipkan blok di paling atas, isi lain jangan diubah.

Blok ini sengaja ditaruh paling atas agar dibaca pertama setiap sesi.

### 8. Laporan ke user
Sampaikan: file yang dibuat/diubah (path lengkap), ringkasan isi routing & proses, daftar `TBD`
yang masih perlu diputuskan, dan cara memperbarui (jalankan `/playbook` lagi, atau minta "update
playbook bagian X").

## Memperbarui playbook di kemudian hari
Saat user mengubah lingkup, menambah folder/area, atau sebuah langkah proses selesai:
- Perbarui bagian yang relevan saja, centang status langkah yang sudah beres.
- Tambahkan satu baris di bagian **Changelog** playbook (tanggal + apa yang berubah).
- Kalau ada folder baru yang belum ada di tabel Routing, tambahkan barisnya, karena routing yang
  usang membuat Claude membaca folder yang salah.
