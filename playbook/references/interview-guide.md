# Panduan Wawancara Playbook

Lakukan per ronde. Di setiap ronde: tampilkan dulu apa yang sudah diketahui dari survei codebase,
lalu tanyakan yang belum jelas. Lewati pertanyaan yang jawabannya sudah pasti dari codebase/jawaban
sebelumnya. Satu panggilan AskUserQuestion maks 4 pertanyaan; pertanyaan terbuka ditanyakan lewat teks.

## Ronde 1 — Tujuan & konteks
1. Project ini apa, dalam 1–2 kalimat? Masalah apa yang diselesaikan?
2. Siapa penggunanya (role/persona)? Ada lebih dari satu role?
3. Apa yang ingin dicapai sekarang: membangun dari nol, melanjutkan, memperbaiki, atau refactor?
4. Ukuran keberhasilan: kapan project ini dianggap berhasil? (metrik, demo, go-live, dll.)
5. Ada tenggat atau milestone?

## Ronde 2 — Lingkup
1. Fitur/modul apa saja yang **masuk** lingkup? Urutkan prioritasnya (Must / Should / Could).
2. Apa yang secara tegas **di luar** lingkup?
3. Ada integrasi eksternal (API, database, SSO, layanan pihak ketiga)?
4. Kebutuhan non-fungsional: performa, keamanan, kepatuhan/regulasi, aksesibilitas, bahasa.

## Ronde 3 — Arsitektur & peta folder
**Aplikasi baru:** jangan tanyakan pertanyaan di bawah sekarang. Arsitektur, folder, dan tech stack
dipilih setelah wireframe dan system design disetujui (`app-design-flow.md`). Di ronde ini cukup tanyakan:
- Wireframe: sudah punya, mau pilih dari beberapa arah, atau dibuatkan? Ada referensi yang disukai?
- System design: sudah punya atau dibuatkan?
- Batasan yang sudah pasti: ukuran tim, tempat menjalankan app, anggaran, teknologi yang wajib, yang
  sudah dikuasai tim, dan yang tidak disukai. Kalau user tidak tahu, tidak apa-apa: nanti direkomendasikan.

**Aplikasi yang sudah ada, atau bukan aplikasi:**
1. Stack yang dipakai (frontend, backend, database, infra). Konfirmasi hasil survei.
2. Konfirmasi pemetaan area → folder. Contoh: "frontend = `web/`, backend = `api/`, core = `packages/core/`?"
3. Ada area lain? (shared/lib, infra/devops, scripts, migrasi DB, tes, dokumentasi)
4. File kunci per area yang **selalu** perlu dibaca saat menyentuh area itu (entry point, config,
   routing, skema DB, design tokens).
5. Untuk permintaan "perbaiki app secara keseluruhan", area mana saja yang harus dicek dan
   urutannya?

## Ronde 4 — Proses step-by-step & definisi beres
1. Tahapan kerja yang diinginkan dari awal sampai selesai (mis. Setup → Core → Backend API →
   Frontend → Integrasi → Testing → Deploy). Sesuaikan dengan project. Untuk aplikasi baru, tahap desain
   (wireframe, system design, arsitektur, tech stack) selalu mendahului tahap ngoding, dan rincian tahap ngoding
   dilengkapi setelah tech stack dipilih.
2. Untuk **setiap** tahap: seperti apa kondisi "beres"? Minta yang bisa dicek, contoh:
   - "halaman login bisa dibuka di localhost:3000 dan login berhasil dengan akun demo"
   - "`npm test` lulus semua, coverage modul core ≥ 80%"
   - "endpoint `GET /api/orders` mengembalikan daftar order dengan paginasi"
3. Tahap mana yang sudah selesai / sedang berjalan sekarang?
4. Siapa yang menyetujui sebuah tahap selesai (user sendiri, reviewer, QA)?

## Ronde 5 — Rules
1. Konvensi kode (bahasa, style/lint, penamaan, struktur komponen).
2. Aturan testing (wajib tes untuk apa, tes jalan sebelum dinyatakan selesai?).
3. Aturan git (branch, format commit, boleh commit/push tanpa izin?).
4. Hal yang **dilarang** (mis. ubah skema DB tanpa migrasi, sentuh folder X, hapus file, pasang
   dependency baru tanpa izin, hardcode secret).
5. Hal yang **wajib tanya dulu** sebelum dikerjakan.
6. Gaya komunikasi: bahasa jawaban, seberapa detail laporan.

## Ronde 6 — Operasional
1. Perintah install, run dev, test, build, lint, migrasi.
2. Environment (dev/staging/prod), file env yang dipakai (tanpa menyalin isinya).
3. Dokumen lain yang harus dirujuk (desain Figma, API spec, ERD, tiket).

## Penutup
Tampilkan ringkasan terstruktur semua jawaban (tujuan, lingkup, peta area, tahapan + definisi
beres, rules, perintah). Minta user mengonfirmasi atau mengoreksi sebelum menulis file.
