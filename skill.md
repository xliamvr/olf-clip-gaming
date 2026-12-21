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
