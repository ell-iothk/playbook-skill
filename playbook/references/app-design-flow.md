# Alur Desain untuk Project Aplikasi

Dipakai kalau project-nya aplikasi (web, mobile, desktop, API, platform). Urutannya tetap:

**Goals → PRD → Wireframe → System design → Arsitektur app → Playbook final → Ngoding**

Kenapa urutannya begini: wireframe memperlihatkan data dan alur yang benar-benar dibutuhkan, system
design menjawab bagaimana kebutuhan itu dipenuhi, dan dari situ baru kelihatan app-nya perlu dipecah
atau tidak. Kalau arsitektur dipilih duluan, pilihannya cuma tebakan dan mahal untuk diubah.

## Aturan main
- Satu tahap disetujui user dulu, baru lanjut ke tahap berikutnya. Catat tanggal persetujuannya di
  playbook §5.
- Belum ada kode aplikasi, folder app, atau pasang dependency sebelum arsitektur disetujui.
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

Tahap ini membahas **bagian logis**, belum folder atau repo:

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
## 10. Pertanyaan terbuka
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
3. Setelah itu baru tentukan stack per bagian: bahasa, framework, database, cara antarbagian bicara.
4. Tulis di `docs/system-design.md` §9: pilihan, alasan, pilihan yang ditolak dan kenapa, serta tanda
   kapan keputusan ini perlu ditinjau lagi.
- **Beres kalau:** setiap komponen di §2 punya tempat (folder, repo, atau service), stack-nya jelas,
  dan user menyetujuinya.

## 6. Playbook final
Perbarui `playbook.md` dari hasil tahap 5: stack di §1, tabel Routing §3, peta folder §4, tahap ngoding
di §5, rules per area §6.2, dan perintah §7. Folder yang belum ada ditandai `(akan dibuat)`.
- **Beres kalau:** tidak ada lagi baris "menunggu arsitektur" dan user menyetujui tahap ngodingnya.
