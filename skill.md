# OLF Clip Gaming — SOP Skill

- **Nama skill:** `olf_clip_gaming`
- **Pilar:** GAMING
- **Fokus:** gameplay, stream/VOD, turnamen, dan reaction streamer
- **Durasi:** 15-45 detik (default 20-35)
- **Output:** 1080x1920 (9:16), H.264 + AAC, loudness sekitar -14 LUFS,
  true peak <= -1,5 dBTP, faststart.

## Gerbang hak (sebelum apa pun)

- Pastikan sumber boleh di-clip: campaign resmi, video sendiri, atau izin
  kreator yang jelas. Hak tidak jelas = berhenti dan tanya pemilik brief.
- Catat aturan campaign dari brief asli: platform, durasi min/maks, kredit,
  hashtag/tag, watermark, disclosure, larangan edit, deadline, payout.
- Aturan campaign mengalahkan semua default di file ini. Jangan mengarang
  aturan yang tidak tertulis.
- Setiap output membawa kredit sumber: kreator, judul asli, link asli,
  kecuali brief campaign mengatur format kredit lain.

## Memilih momen

- Cari clutch, comeback, fail lucu, rekor, momen langka, atau reaction yang
  menjelaskan sendiri kenapa momen itu besar.
- Mulai 1-2 detik sebelum aksi menentukan, bukan dari lobby/menu; penonton
  harus langsung melihat taruhan momen (HP rendah, skor, timer, musuh dekat).
- Penalti: HUD tidak terbaca, momen butuh penjelasan patch/meta panjang,
  audio game menenggelamkan suara, spoiler turnamen bila brief melarang.
- Bila heatmap absen di VOD panjang, andalkan lonjakan volume + kepadatan
  chat + killfeed/skor visual; catat sinyal mana yang benar-benar ada.

### Skor prioritas (total 100)

| Sinyal | Bobot |
|---|---:|
| lonjakan volume/teriakan | 20% |
| kepadatan chat | 20% |
| heatmap/komentar timestamp | 15% |
| kejelasan momen game | 20% |
| reaction wajah | 15% |
| hook 3 detik | 10% |

Sinyal yang tidak tersedia dicatat apa adanya dan bobotnya dinormalisasi
ulang ke sinyal yang ada. Skor adalah urutan review, bukan ramalan views.
Tampilkan kandidat teratas beserta alasan satu baris sebelum render bila
brief bersifat eksplorasi; render langsung bila brief sudah memerintahkan produksi.

## Hook 0-3 detik

Buat selalu 3 varian, rekomendasikan satu:

1. Taruhan: "HP sisa [angka], musuh [jumlah]" — frame aksi langsung.
2. Hasil mustahil: "[hasil] dalam [detik] detik" — buktikan di klip.
3. Reaction: kutipan teriakan/kalimat streamer yang paling jujur.

Banner hook maksimal 7 kata, terbaca dalam 2 detik pertama, dan wajib
dibayar oleh isi klip. Frame pertama sudah terlihat seperti klip jadi
(ia menjadi cover/autoplay frame).

## Edit dan reframe

- Layout default stack: facecam di atas, gameplay full-width di bawah agar
  HUD/minimap/killfeed tidak terpotong. Crop penuh hanya bila tidak ada HUD penting.
- Zoom cepat 120-150% ke facecam atau titik aksi pada detik reaction, lalu
  kembali; jangan zoom yang menyembunyikan hasil aksi.
- Freeze/slow-motion 0,3-0,8 detik hanya pada frame penentu dan bila brief
  mengizinkan; jangan mengubah hasil pertandingan secara menyesatkan.
- SFX: whoosh/pop pada zoom dan stinger pendek pada payoff, volume di bawah
  audio game; dilarang SFX yang menutupi callout penting.
- Caption hanya untuk ucapan streamer; teks game/HUD jangan ditimpa caption.
- Grading: saturasi/kontras naik tipis agar aksi terbaca di HP; warna tim,
  HP bar, dan indikator musuh tidak boleh berubah makna.

Parameter teknis lengkap: `references/parameters.json`.
Pipeline terbuka yang disarankan: Whisper/faster-whisper untuk timestamp
kata, FFmpeg + libass untuk cut/reframe/caption/loudnorm, Remotion/GSAP
(paused-seek deterministik) untuk grafik/teks programatik bila dibutuhkan.

## Subtitle kinetik

- 2-3 kata per grup untuk ucapan streamer, posisi tidak menimpa HUD/killfeed; istilah game (nama hero/item/map) dipertahankan dan dicek ejaannya.
- Zona aman: hindari 14% atas dan 20-25% bawah frame (UI platform),
  margin samping minimal 60px pada lebar 1080.
- Ukuran caption minimal sekitar 56px pada 1080x1920, kontras tinggi,
  outline/shadow cukup agar terbaca di atas frame terang.
- Gaya siap pakai: `templates/subtitle-style.ass`. Path file caption untuk
  FFmpeg jangan mengandung spasi/titik dua.

## Contoh prompt siap eksekusi

```text
Pakai skill olf_clip_gaming dari repo ini. Sumber: [link/file VOD gameplay].
Brief campaign: [tempel brief asli / tulis 'video sendiri' / 'izin kreator'].
Target: [TikTok/Reels/Shorts], [jumlah] klip, durasi 15-45 detik, caption Bahasa Indonesia.
Kerjakan: gerbang hak -> ranking dari volume/chat/heatmap/komentar -> layout stack
facecam+gameplay -> zoom reaction + SFX terkendali -> QC HUD -> paket siap posting.
Jangan mengarang aturan campaign; tanya saya bila brief tidak menyebutnya.
```

## Paket output per klip

- File MP4 1080x1920 + cover (frame terkuat + judul + label GAMING).
- Judul hook-first di bawah 60 karakter.
- Caption posting dengan kredit sumber persis aturan brief.
- 3-5 hashtag relevan (niche dulu, tanpa spam #fyp).
- Satu pertanyaan komentar tersemat yang mengundang balasan.
- Skor momen + alasan satu baris + sinyal apa saja yang tersedia.
- Laporan jujur: aproksimasi apa yang dibuat (mis. timing kata dari SRT).

## Upgrade audit referensi gacha/reaction (2026-12-24)
Dari audit file referensi TikTok gaming 72 detik (576x1024, 30fps):
- [TERLIHAT] Layout stack konsisten: facecam panel atas ±50% frame,
  gameplay panel bawah ±50%, seamless tanpa band; muka tengah panel,
  badan terlihat, latar ruangan terkendali. Panel tidak ditukar posisi.
- [TERLIHAT] Hook teks kecil di panel gameplay detik awal, bukan banner
  besar; taruhan momen dibaca dari HUD/mata uang game di panel bawah.
  Untuk OLF: hook tetap maksimal 7 kata dan terbaca 2 detik, jangan
  sekecil referensi bila menimpa HUD.
- [TERLIHAT] Tidak ada caption ucapan; emosi dibawa reaction wajah dan
  gestur. Caption OLF tetap wajib bila ucapan penting, jangan timpa HUD.
- [TERLIHAT] Pacing mengikuti animasi game (pull/reveal) diselingi
  reaction; cut keras antar fase, tanpa transisi dekoratif di tengah
  ketegangan. Transisi hanya saat fase/topik berubah.
- [TERLIHAT] Zoom reaction sesekali ke wajah saat puncak emosi, lalu
  kembali ke stack; gameplay payoff tidak ditutup wajah.
- [TERLIHAT] Warna gameplay apa adanya, facecam natural; jangan grading
  yang mengubah makna rarity/HP/indikator.
- [TERLIHAT] Loudness referensi -7,58 LUFS, true peak +0,47 dBTP:
  terlalu keras dan clipping. OLF tetap -14 LUFS, TP <= -1,5 dBTP.
- [ESTIMASI] SFX/musik tidak dipisah dari audio game/voice pada audit
  ini: TIDAK TERIDENTIFIKASI per bunyi. Jangan klaim SFX persis.
- Struktur retensi: hook taruhan -> pull pertama -> reaction ->
  eskalasi pull berikutnya -> payoff/reaction puncak -> akhir di
  reveal terakhir, jangan gantung sebelum hasil terlihat.
- Replikasi: cut per fase game, stack 50/50, reaction zoom 120-150%
  sesaat, hook teks zona aman, caption hanya ucapan, loudnorm -14.

## Katalog SFX gaming/gacha (cari yang sama di Google)
SFX di video referensi dicari padanannya, jangan asal sintesis:
- Anime Wow (MyInstants) untuk reaction kaget/payoff gacha.
- Vine Boom, Bruh, Ding untuk punchline/fail/benar.
- Whoosh, riser, pop, click, thud dari Pixabay/Mixkit (lisensi
  komersial, cek per file, simpan bukti, jangan bundel standalone).
- MyInstants banyak berhak cipta/meme: katalog nama + kata kunci
  saja di skill, file tidak dibundel ke repo publik; pakai hanya
  yang haknya jelas atau buat ulang.
- Volume di bawah suara/game, tidak bunyi tiap kata, loudness
  akhir -14 LUFS jangan ikut kerasnya referensi.
