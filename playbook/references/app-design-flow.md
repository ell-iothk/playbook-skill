# Alur Desain untuk Project Aplikasi

Dipakai kalau project-nya aplikasi (web, mobile, desktop, API, platform). Urutannya tetap:

**Goals → PRD → Wireframe → System design → Arsitektur app → Tech stack → Playbook final → Ngoding**

Kenapa urutannya begini: wireframe memperlihatkan data dan alur yang benar-benar dibutuhkan, system
design menjawab bagaimana kebutuhan itu dipenuhi, dan dari situ baru kelihatan app-nya perlu dipecah
atau tidak. Tech stack paling akhir, karena teknologi dipilih untuk mengisi bagian yang sudah jelas
tugasnya. Kalau arsitektur atau stack dipilih duluan, pilihannya cuma tebakan dan mahal untuk diubah.

## Aturan main
- Satu tahap disetujui user dulu, baru lanjut ke tahap berikutnya. Catat tanggal persetujuannya di
  playbook §5.
- Belum ada kode aplikasi, folder app, atau pasang dependency sebelum arsitektur dan tech stack disetujui.
- Di tahap wireframe dan system design, tanyakan dulu: **sudah punya, mau pilih dari beberapa opsi,
  atau dibuatkan?** Yang sudah punya cukup diperiksa terhadap PRD dan dilengkapi, jangan diulang.
- Kalau sebuah tahap mengubah kebutuhan, perbarui PRD dulu, dengan persetujuan user.
- **App yang sudah jalan:** jangan memaksa mengulang dari awal. Catat wireframe, system design, dan
  arsitektur yang dipakai sekarang, sebutkan yang belum ada, lalu tanya mana yang mau dilengkapi.
- App tanpa tampilan (API, worker, CLI): tahap wireframe diganti contoh pemakaian, misalnya contoh
  request dan response atau contoh perintah.

## 1. Goals
Hasil Ronde 1 dan 2 wawancara: masalah, pengguna, ukuran berhasil, lingkup.
- **Beres kalau:** user mengonfirmasi ringkasannya.

## 2. PRD
Tulis `docs/PRD.md` dari `prd-template.md`.
- **Beres kalau:** setiap fitur Must punya kriteria penerimaan yang bisa dicek, dan user menyetujuinya.

## 3. Wireframe
1. Tanyakan sumbernya:
   - **Sudah punya:** minta link Figma, gambar, atau file-nya.
   - **Pilih:** buat 2–3 arah yang jelas berbeda untuk satu layar utama, lalu user memilih satu.
   - **Buatkan:** tanyakan referensi yang disukai dan yang tidak disukai, lalu buat satu arah.
2. Kembangkan arah terpilih ke semua layar untuk fitur Must, termasuk keadaan kosong, memuat, gagal,
   tanpa izin, dan layar kecil.
3. Simpan di `docs/wireframes/`, atau catat link-nya kalau di Figma. Pakai data contoh yang ditandai
   sebagai contoh.
- **Beres kalau:** setiap fitur Must yang punya tampilan bisa ditelusuri ke layarnya, alur utamanya
  bisa diikuti dari awal sampai akhir, dan user menyetujuinya setelah melihat sendiri.

## 4. System design
Tulis `docs/system-design.md`. Tanyakan dulu hal yang menentukan rancangan dan belum ada di PRD:
perkiraan jumlah pengguna dan request, besar data, tempat menjalankan (laptop, VPS, cloud,
on-premise), anggaran, dan data sensitif. Yang tidak diketahui user ditulis sebagai asumsi.

Tahap ini membahas **bagian logis**, belum folder, repo, atau merek teknologi (tulis "database
relasional", bukan nama produknya):

```markdown
# System Design — <Nama Project>

## 1. Kebutuhan yang menentukan rancangan
<beban, besar data, keamanan, tempat jalan; tandai mana fakta dan mana asumsi>
## 2. Komponen
| Komponen | Tanggung jawab | Berhubungan dengan |
## 3. Diagram
<diagram konteks dan komponen, mis. Mermaid>
## 4. Alur utama
<langkah tiap alur penting dari wireframe, termasuk kalau gagal>
## 5. Data
<entitas utama, relasi, siapa pemiliknya, berapa lama disimpan>
## 6. Kontrak API
<endpoint atau event utama, izin yang dibutuhkan, bentuk error>
## 7. Keamanan
<login, hak akses, secret, audit>
## 8. Kalau ada yang gagal
<timeout, coba ulang, data ganda, backup>
## 9. Arsitektur app
<diisi di tahap 5>
## 10. Tech stack
<diisi di tahap 6>
## 11. Pertanyaan terbuka
```
- **Beres kalau:** setiap alur di wireframe punya jalur data dari awal sampai akhir, setiap data punya
  pemilik, dan user menyetujuinya.

## 5. Arsitektur app
Baru di sini dipilih bagaimana komponennya dipecah. Ada dua keputusan terpisah: **cara app berjalan**
dan **cara kodenya disimpan**.

**Cara berjalan**

| Pilihan | Cocok kalau | Harga yang dibayar |
|---------|-------------|--------------------|
| Monolith | Tim kecil, produk masih dicari bentuknya | Semua dirilis bersama |
| Modular monolith | Satu tim, domain mulai banyak, ingin mudah dipecah nanti | Butuh disiplin menjaga batas modul |
| UI + backend + core terpisah | Bagian beratnya beda bahasa atau beda kebutuhan mesin, mis. ML atau GPU | Ada kontrak API antarbagian yang harus dijaga |
| Microservices | Beberapa tim, bagian yang skalanya atau jadwal rilisnya memang berbeda | Paling mahal: jaringan, pemantauan, data tersebar |
| Serverless | Beban naik turun atau jarang, tugas pendek | Terikat penyedia, start awal lambat |
| Lainnya | Event-driven, plugin, desktop lokal, dan sebagainya | Jelaskan sesuai kasusnya |

**Cara menyimpan kode**

| Pilihan | Cocok kalau | Harga yang dibayar |
|---------|-------------|--------------------|
| Satu repo, satu app | Monolith | Tidak ada pemisahan |
| Satu repo, beberapa folder (mis. `ui/`, `backend/`, `core/`) | Satu tim, perubahan sering lintas bagian | CI perlu diatur per folder |
| Repo terpisah | Tim, hak akses, atau jadwal rilis berbeda | Perubahan lintas repo lebih repot |

Caranya:
1. Ambil 2–3 pilihan yang masuk akal untuk project ini, bukan semuanya. Bandingkan terhadap system
   design: ukuran tim, beban, bahasa, tempat jalan, dan biaya.
2. Beri **satu rekomendasi** beserta alasannya, lalu tanyakan dengan AskUserQuestion. Pilih yang paling
   sederhana yang memenuhi kebutuhan. Microservices hanya kalau ada alasan nyata dari system design.
3. Tulis di `docs/system-design.md` §9: pilihan, alasan, pilihan yang ditolak dan kenapa, serta tanda
   kapan keputusan ini perlu ditinjau lagi.
- **Beres kalau:** setiap komponen di §2 punya tempat (folder, repo, atau service) dan user
  menyetujuinya.

## 6. Tech stack
Dipilih setelah arsitektur, karena sekarang sudah jelas ada bagian apa saja dan tugasnya masing-masing.
User tidak harus tahu teknologinya: Claude yang merekomendasikan, user yang memutuskan.

1. **Kumpulkan batasannya** dari jawaban wawancara dan system design: bahasa atau framework yang wajib
   atau tidak disukai, kemampuan tim, tempat menjalankan, anggaran, lisensi, data sensitif. Pilihan yang
   sudah ditetapkan user langsung dipakai. Kalau ada masalahnya, sampaikan sekali beserta alasannya.
2. **Riset dulu, jangan dari ingatan.** Kalau tersedia, jalankan satu subagent riset (Agent, dengan akses
   web) untuk mencari kandidatnya. Untuk project kecil, atau kalau subagent tidak ada, Claude riset
   sendiri. Beri subagent PRD, `docs/system-design.md`, dan batasannya, lalu minta untuk setiap bagian:
   - versi stabil terbaru, dan apakah masih aktif dirawat;
   - celah keamanan yang belum diperbaiki;
   - lisensi dan biaya;
   - kecocokan dengan kebutuhan di system design dan dengan bagian lain;
   - sumber dan tanggalnya.

   Pencarian web hanya memuat nama teknologi dan kebutuhan umum, tanpa nama project, isi PRD, atau data
   user. Claude memeriksa hasilnya sebelum disampaikan. Kalau tidak ada akses internet, katakan bahwa
   rekomendasinya dari pengetahuan sendiri dan versinya perlu dicek ulang.
3. **Rekomendasikan satu paket utuh**, bukan daftar pilihan per bagian:

   | Bagian | Rekomendasi (versi) | Alasan | Alternatif | Kapan memilih alternatif |
   |--------|---------------------|--------|------------|--------------------------|
   | UI | | | | |
   | Backend | | | | |
   | Core / worker | | | | |
   | Database | | | | |
   | Login dan hak akses | | | | |
   | Antrean, cache, file (kalau perlu) | | | | |
   | Sambungan antarbagian (REST, gRPC, event) | | | | |
   | Tes, CI, deploy | | | | |

   Hapus baris yang tidak dibutuhkan. Pilih teknologi yang paling sedikit jumlahnya dan sudah matang,
   kecuali system design punya alasan nyata untuk yang lain.
4. **Tanyakan ke user** dengan AskUserQuestion: pakai paket itu, atau ada bagian yang mau diganti. Kalau
   ada yang diganti, cek lagi kecocokannya dengan bagian lain sebelum difinalkan.
5. **Catat** di `docs/system-design.md` §10: pilihan dan versinya, alasan, yang ditolak dan kenapa.
   Memasang dependency tetap menunggu tahap ngoding.
- **Beres kalau:** setiap bagian di arsitektur punya teknologi dan versi, tidak ada yang saling
  bertentangan, dan user menyetujui paketnya.

## 7. Playbook final
Perbarui `playbook.md` dari hasil tahap 5 dan 6: stack di §1, tabel Routing §3, peta folder §4, tahap ngoding
di §5, rules per area §6.2, dan perintah §7. Folder yang belum ada ditandai `(akan dibuat)`.
- **Beres kalau:** tidak ada lagi baris "menunggu arsitektur" atau "menunggu tech stack", dan user
  menyetujui tahap ngodingnya.
