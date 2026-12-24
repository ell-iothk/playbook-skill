# Blok untuk CLAUDE.md

Sisipkan teks di antara garis `---` berikut ke CLAUDE.md root project (paling atas). Kalau penanda
`<!-- playbook:start -->` sudah ada, ganti isi di antara penanda saja.

---
<!-- playbook:start -->
## Playbook: WAJIB dibaca sebelum bekerja

Project ini punya `playbook.md` di root sebagai sumber kebenaran cara kerja. Setiap kali menerima
permintaan:

1. **Baca `playbook.md` dulu** sebelum membaca kode, merencanakan, atau mengubah apa pun.
2. **Rutekan permintaan** lewat tabel *Routing* (§3): tentukan area (frontend, backend, core, dll.),
   lalu baca folder & file kunci yang dirujuk di sana. Permintaan menyeluruh ("perbaiki app",
   "cek semua") berarti semua area di baris *Seluruh app*, sesuai urutannya.
3. **Patuhi Rules** (§6), termasuk *Dilarang* dan *Wajib Tanya Dulu*.
4. **Cek lingkup** ke PRD (dirujuk di §2) bila menambah/mengubah fitur, serta ke wireframe dan system
   design bila ada. Kalau tahap desain di §5 belum disetujui, selesaikan itu dulu sebelum menulis kode.
5. **Sebelum memberi jawaban akhir, cek ulang ke `playbook.md` §8 Checklist Sebelum Menjawab.**
   Jangan menyatakan sesuatu "beres" sebelum Definisi Beres di §5 terpenuhi dan terverifikasi.
6. **Perbarui playbook** saat ada progres (status tahap di §5 + Changelog §9) atau saat
   struktur/lingkup berubah (tabel Routing, rules).
7. Kalau permintaan tidak cocok dengan routing mana pun atau bertentangan dengan playbook,
   tanyakan ke user dan usulkan perubahan playbook-nya.
<!-- playbook:end -->
---
