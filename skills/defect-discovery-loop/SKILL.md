---
name: defect-discovery-loop
description: "Systematic latent-defect discovery and fix verification for existing code: behavior tracing, mechanical population enumeration, premise extraction with fixed-grammar questions, evidence-linked findings, awaiting-identification register, and a structure-derived final check. Use for code audits, full-codebase defect hunts, diff reviews hunting latent bugs, and verifying a fix program. Bug-bounty scope, policy, and live-proof gates always win."
---

# Defect Discovery Loop

Condensed adaptation, in our own words, of *Defect Discovery* and *Defect Fixing and Verification Loop* from muse-agent-operations-kit (https://github.com/Chisiki1/muse-agent-operations-kit, commit 80bc8accef96553eaf64670c755530a39a13c44e), Copyright (c) 2026 Chisiki1, MIT license. The full kit was not adopted.

## Hard boundaries (override this procedure)

- Bug bounty: cek scope, fee, dan larangan AI agent di policy resmi DULU.
  Gratis mutlak. Temuan hanya dihitung bila lolos tujuh gate skill bug-bounty
  dan teruji live; mock saja tidak cukup, jangan kirim yang belum live-proven.
- Jangan buat akun in the user's name, jangan login as the user, jangan sentuh
  wallet/seed/private key/password, jangan bypass CAPTCHA, jangan DoS,
  phishing, brute force, atau akses data orang lain.
- Skill ini tidak memberi izin mengubah AGENTS.md, SOUL.md, MEMORY.md, cron,
  atau aturan berdiri apa pun. Pelajaran baru dicatat di laporan/run-log proyek;
  perubahan aturan tetap the user's decision.
- Jangan kirim kode/the user's private data ke model eksternal demi cross-check.
- Skala usaha mengikuti nilai target (lihat Tingkat usaha). Prosedur penuh
  untuk target kecil adalah pemborosan token, bukan ketelitian.

## Tingkat usaha

- **Cepat** (target kecil/satu file): Langkah 0 + 2 + 5 + gerbang definisi.
- **Standar** (modul/fitur): Langkah 0–7, satu pass, premise extraction
  hanya kelas yang relevan.
- **Penuh** (rilis/codebase besar, reward besar): semua langkah, dua pass
  independen, premise extraction lengkap, final check berstruktur.

## Empat fase (jangan bocor antar-fase)

1. **Derivasi** menemukan. Tidak mendesain fix, tidak memberi vonis lolos.
2. **Persiapan** membekukan populasi, bahan uji, dan definisi lolos sebelum
   fix ditulis. Item keputusan untuk the user dikumpulkan sekali di sini.
3. **Fixing** hanya memproduksi perubahan. Temuan baru saat fixing bukan
   tambahan diam-diam: itu bukti enumerasi gagal, kembali ke fase 1–2.
   (Untuk target eksternal bug bounty fase ini tidak berlaku; jangan
   memperbaiki kode orang lain.)
4. **Final check** memverifikasi kandidat beku secara utuh. Cacat yang
   ditemukan di sini tidak diperbaiki di dalam check yang sama.

## Derivasi: inti audit (Langkah 0–7)

0. **Telusuri perilaku (sumbu utama).** Baca tiap baris berubah/inti untuk
   memahami, lalu jawab: perilaku sistem utuh berubah bagaimana, apa yang
   berhenti/macet permanen bila input/respons tertentu tidak pernah datang,
   fungsi inti kini bergantung pada apa. Tulis model ekspektasi dulu dari
   spesifikasi/kontrak/perilaku lama, bukan dari rapinya permukaan kode.
   Catat cakupan pemahaman per rentang (Penuh/Fokus/Sebagian/Dangkal);
   Dangkal masuk rentang belum terverifikasi.
   Disiplin afirmasi: klaim "sudah benar" hanya sesudah menyusun satu
   eksekusi minimal yang akan membuatnya salah dan membaca jaminan kode
   yang meniadakannya. Periksa nilai yang menyeberang batas (modul/proses/
   jam/versi), arah kegagalan tiap baris tambahan (evaluasi gagal, efek
   sebagian, return vs state nyata, tafsir observasi berikutnya), sisipan
   kejadian di antara observasi dan aksi, irreversibilitas hapus/rilis,
   siklus simpan-pulih utuh, dan mekanisme yang bergantung eksekusi masa
   depan (retry/recovery benar-benar bisa dicapai, bukan cuma state tersimpan).
   Sebarkan pertanyaan, bukan kesimpulan: temuan di satu lokasi, pertanyaan
   yang menemukannya diterapkan ulang ke semua lokasi se-struktur.
1. **Enumerasi mekanis populasi.** Bangun populasi dengan grep/AST, bukan
   perhatian: file/modul target dan lokasi kandidat per kelas cacat.
   Simpan output aslinya di ledger audit. Enumerasi adalah batas bawah;
   tidak muncul bukan bukti tidak ada. Tulis rentang yang mungkin terlewat.
2. **Matriks kelas cacat** sebagai pertanyaan skenario, bukan checklist:
   wait/retry tanpa jalan keluar, exception ditelan, validasi rentang
   konfigurasi hilang, pertumbuhan tak terbatas, instabilitas numerik,
   idempotensi hilang/jendela aplikasi ganda, konsistensi persistensi,
   sel transisi state tak terdefinisi, kesegaran/waktu, tampilan vs state
   nyata, tabrakan semantik kontrak lama. Matriks mengurutkan kerja,
   tidak mendefinisikan kelengkapan.
3. **Pass independen.** Tingkat Penuh: populasi sama dibaca minimal dua
   pass beda sudut pandang (pengguna/operator/penyerang/pengubah masa
   depan), temuan digabung union. Disposisi "tidak masalah" ditinjau ulang
   skeptis: afirmasi hanya bertahan lewat percobaan refutasi (fault
   injection, state sintetis, input batas), bukan lewat alasan niat.
4. **Rekonsiliasi kode dan data nyata** untuk temuan besar; anomali
   produksi ditelusuri sebab strukturnya di jalur terpisah.
5. **Verifikasi dinamis.** Jalankan input abnormal dan urutan kejadian
   terbalik di lingkungan terisolasi. Disposisi yang bisa diputuskan
   dinamis tidak ditutup statis saja: evaluabilitas di batas tipe,
   fault injection untuk premis lingkungan, artefak versi lama lewat
   reader baru, reachability recovery multi-siklus. Pisahkan temuan
   estimasi bacaan vs temuan terbukti jalan. Yang tidak bisa diuji
   dinyatakan belum terverifikasi beserta alasannya.
6. **Enumerasi invarian**: relasi yang tidak boleh pecah (konservasi
   total, idempotensi, monotonisitas, batas atas) sebagai sudut audit.
7. **Daftarkan anomali saat itu juga** sebagai fakta teramati, sebelum
   klasifikasi/dedup. "Sudah tercakup item lain" hanya sesudah ditunjukkan
   item itu memuat tempat dan bentuk kegagalan ini.

### Ekstraksi premis (kelengkapan dihitung di sini)

Enumerasi mekanis premis kode atas lingkungan/lawan bicara: nilai tetap,
retensi terbatas, kondisi tunggu/rilis, exit exception dan disposisinya,
klasifikasi return panggilan eksternal, batas emisi diagnostik. Tiap
premis dijawab dengan tata bahasa tetap: (i) apa persisnya yang diasumsikan,
sebagai proposisi; (ii) di mana dijamin (konstruksi/kontrak/operasional/
tidak di mana-mana); (iii) satu eksekusi konkret saat asumsi tidak berlaku
dan jejak sistem utuhnya; (iv) divergensi dari kontrak didaftarkan sebagai
temuan. Kelengkapan derivasi dinyatakan sebagai: total premis terekstrak,
jumlah terdisposisi, daftar belum terdisposisi. Hitungan sel matriks
bukan pernyataan kelengkapan.

### Gerbang definisi cacat

Temuan dihitung cacat hanya bila (1) sebab akar terbukti sebagai mekanisme
di kode nyata dan direproduksi offline, dan (2) arah fix diputuskan di
level mekanisme. Selain itu masuk register **menunggu identifikasi**,
terpisah dari populasi dan dari pool belum terkonfirmasi. Kecilnya dampak
tidak pernah menutup entri; penutupan hanya lewat refutasi mekanisme,
koreksi tafsir kontrak, atau izin spesifikasi. Material yang hilang
dicatat dua kelas: menghalangi identifikasi vs hanya membatasi
rekonstruksi kejadian. Sebelum promosi, baca fix terkait yang sudah
mendarat dan nyatakan kemungkinan duplikat. Saat temuan lahir, jalankan
cek promosi/kombinasi: bisakah digabung saudara-temuannya naik kelas
dampak; catat terbukti/tertutup pengukuran/belum terkonfirmasi.

## Persiapan dan fixing (kode sendiri saja)

- Populasi beku, tiap item terhubung bukti (tes reproduksi gagal, lokasi
  kode dikutip, log, pengukuran). Tanpa bukti masuk pool belum
  terkonfirmasi, di luar hitungan badan. Kelas perilaku dari kuantitas
  teramati (lag, stall, progres) dienumerasi terpisah.
- Spesifikasi bahan uji dibekukan bersama proposal fix, bukan sesudahnya.
- Cek dependensi kontrak: enumerasi aliran bukti antar-komponen, tidak
  boleh ada siklus tunggu. Atribusi asal bukti bukan bukti komposisi aman.
- Checklist counterexample beku: desain baru menjawab tiap counterexample
  lama tertulis sebelum verifikasi; cacat terkonfirmasi masuk regression
  set permanen (merah di versi cacat, hijau di versi fix).
- Definisi lolos diturunkan dari tujuan utama; gerbang karangan sendiri
  tanpa derivasi tidak masuk. Angka baru diturunkan dari struktur atau
  pengukuran, bukan nilai tetap karangan.
- Fixing: perubahan terkecil yang menutup sifat terlindungi ujung-ke-ujung;
  cakupan dari bentuk saudara sebab akar, bukan bentuk yang kebetulan
  terbukti; mekanisme baru hanya bila tidak bisa ditutup tanpanya, dengan
  catatan alasan dan disposisi penutupannya; kegagalan tidak dilipat jadi
  nilai yang tak bisa dibedakan konsumen dari keadaan kosong normal;
  pengetatan validasi disertai uji input normal termasuk bentuk legacy;
  acceptance dibangun dan dijalankan merah sebelum fix ditulis.

## Final check

- Populasi diturunkan dari struktur target, bukan daftar perubahan:
  state × exit, graf tunggu-dependensi (tiap siklus dinamai pemutusnya
  dan dibuktikan menyala), permukaan deploy × sumber kanonis, titik
  emisi diagnostik × kehilangan informasi, identifier lintas komponen ×
  penanganan defensif. Sensus frame dulu; frame belum tergenerasi berarti
  vonis ditahan.
- **Ekuivalensi diferensial** sebagai kaki inti: input sama lewat versi
  referensi dan kandidat, bandingkan lintasan teramati utuh; tiap beda
  diklasifikasi disengaja (tertelusur ke item fix) atau temuan.
- Pass adversarial menyerang populasi, bukan item: frame apa yang hilang
  dari generasi populasi ini. Sebelum tutup, satu langkah serangan
  pra-penutupan mencoba membangun satu item di luar populasi; berhasil
  berarti generasi populasi yang cacat, kembali regenerasi.
- Kegagalan belum teradjudikasi diklasifikasi provisional dengan tiga
  bukti (kolasi identitas artefak, perbandingan sisi referensi,
  pengukuran ulang kondisi identik), kerja lanjut, adjudikasi batch di
  milestone. Tidak dihitung lolos, tidak dihitung gagal kandidat.

## Format laporan

Selalu sertakan: metode dipakai dan rentang cakupannya; metode tidak
dipakai beserta alasan; temuan statis vs terbukti dinamis; rentang belum
terverifikasi dan kebutuhan menutupnya; cakupan pemahaman per rentang;
klasifikasi temuan per tipe dengan tally; register menunggu identifikasi
sebagai hitungan terpisah; kelengkapan premis (total/terdisposisi/belum).
Dokumen penutup dibaca ulang sampai baris terakhir sebelum diklaim
lengkap; ekor hilang berarti belum selesai. Spekulasi tidak dinyatakan
fakta; rentang belum terverifikasi tidak dibulatkan jadi "tidak masalah".

## Self-test

Jalankan pada potongan kode mainan dengan cacat tertanam (mis. retry tanpa
batas, cache tanpa eviction, validasi yang menolak nilai sah produsen):
prosedur harus mendaftarkan ketiganya sebagai temuan terhubung bukti,
memisahkan yang mekanismenya belum terbukti ke menunggu identifikasi, dan
menyatakan kelengkapan premis dengan angka. Gagal salah satu berarti
skill ini belum layak dipakai untuk audit sungguhan.
