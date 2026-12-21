# Riset metodologi clipping

Riset ini membedah cara kerja tools komersial dan open-source, lalu mengambil
konsepnya menjadi SOP orisinal Olympus Forge. Tidak ada kode, template, aset,
atau teks promosi vendor yang disalin.

## Temuan per tools

### Opus Clip — deteksi momen multimodal
- Menganalisis ucapan bersama sinyal visual, audio, sentimen/emosi, dan ekspresi,
  bukan transkrip saja; karena itu tetap berguna untuk gaming/olahraga yang
  minim dialog.
- Setiap kandidat diberi skor prioritas (Virality Score). Skor dipakai untuk
  mengurutkan kandidat yang layak ditinjau manusia, bukan ramalan views.
- Reframe vertikal mengikuti pembicara/subjek; editor berbasis transkrip untuk
  memotong filler dan silence; caption animasi dan B-roll sebagai lapisan akhir.
- Pelajaran OLF: gabungkan banyak sinyal, tampilkan alasan skor, dan jangan
  pernah menjanjikan viral dari skor.

### Vizard — semantik, pacing, emosi, brand
- Highlight detection menilai struktur semantik, pacing, dan puncak emosi;
  segmen diarahkan menjadi ide mandiri 30-90 detik.
- Edit lewat transkrip (hapus teks = hapus footage), smart vertical crop yang
  menjaga pembicara di tengah, caption dinamis, B-roll, silence removal.
- Brand kit (logo, warna, font, watermark) diterapkan konsisten ke batch.
- Pelajaran OLF: satu template brand per seri/pilar, tetapi aturan campaign
  selalu mengalahkan template.

### Submagic — finisher caption-first
- Kekuatan utamanya bukan memilih momen dari video panjang, melainkan memoles
  klip yang sudah dipilih: caption kata-per-kata tersinkron, highlight kata
  kunci, zoom/punch-in pada penekanan, potong silence/bad take, B-roll
  kontekstual, SFX pada cut/grafik, musik di bawah suara.
- Pelajaran OLF: pisahkan tahap *pilih momen* dari tahap *finishing*; jangan
  menutupi momen lemah dengan efek ramai.

### CapCut — timeline manual, template, beat, warna
- Editor timeline multi-track: auto caption yang bisa diedit kata-per-kata,
  template trending, transisi/filter/LUT, keyframe, speed curve, beat sync,
  library musik/SFX, noise reduction, dan color adjustment.
- Pelajaran OLF: template mempercepat, tetapi cek lisensi aset dan jangan
  memakai template yang mengubur wajah, HUD, produk, atau teks penting.
  Nama dan istilah asing selalu diverifikasi manual.

### Open-source — pipeline yang bisa diaudit
- **Whisper / faster-whisper / whisper.cpp**: transkrip dengan timestamp
  kata-per-kata; syarat caption kinetik dan cut presisi di batas kata.
- **FFmpeg + libass**: cut frame-accurate dengan re-encode, crop 9:16,
  blur-canvas, stack facecam/gameplay, burn caption ASS, overlay, loudnorm
  sekitar -14 LUFS, ekspor 1080x1920 H.264/AAC faststart.
- **Remotion**: video programatik berbasis React; waktu dikendalikan frame
  (`useCurrentFrame`/`interpolate`) sehingga caption, counter, diagram, dan
  varian brand bisa dibuat dari data dan dirender deterministik.
- **GSAP di dalam Remotion**: timeline dibuat *paused* lalu di-seek ke
  `frame/fps`; cocok untuk reveal teks/diagram kompleks. Animasi sederhana
  cukup memakai interpolate Remotion. Hindari efek acak yang tidak seeded.
- Pelajaran OLF: pipeline terbuka membuat setiap keputusan (skor, cut, crop,
  caption) bisa diperiksa dan diulang, bukan kotak hitam.

## Sintesis OLF (berlaku semua pilar)

1. **Gerbang hak dulu**: campaign resmi, video sendiri, atau izin kreator.
   Aturan campaign (durasi, kredit, hashtag, watermark, disclosure, deadline)
   diambil dari brief asli dan mengalahkan semua default skill ini.
2. **Sinyal berlapis**: heatmap Most Replayed, komentar bertimestamp,
   transkrip, lonjakan volume, kepadatan chat, perubahan visual/scene.
   Sinyal yang tidak ada dicatat jujur, bobot dinormalisasi ulang.
3. **Hook 0-3 detik**: mulai dari kalimat/momen terkuat yang utuh; banner hook
   maksimal 7 kata dan harus dibayar oleh isi klip.
4. **Satu klip satu ide**: penonton paham tanpa konteks lima menit sebelumnya;
   akhir pada payoff atau kalimat yang bisa loop.
5. **Reframe sadar isi**: crop mengikuti subjek, blur-canvas bila konteks
   lebar penting, stack bila facecam + gameplay/HUD harus sama-sama terbaca.
6. **Caption kinetik terbaca**: kata-per-kata, 2-4 kata per grup, aman dari
   UI platform (hindari 14% atas dan 20-25% bawah), nama/angka dicek manual.
7. **Finishing seperlunya**: zoom, SFX, B-roll, dan grading memperkuat
   penekanan; efek yang tidak menambah makna dibuang.
8. **QC sebelum kirim**: frame awal/mid/akhir dilihat, batas kata utuh,
   loudness, resolusi, kredit, dan checklist campaign diverifikasi.

## Sumber riset (diakses 2026-12-21)

- Opus Clip, ulasan fitur ClipAnything/Virality Score/reframe:
  https://clippingnet.com/ai-clipping-tools/opusclip/
- Vizard, highlight detection dan brand integration:
  https://vizard.ai/tools/highlight-video-maker
- Vizard, repurposing multimodal dan smart vertical cropping:
  https://vizard.ai/tools/video-repurposing-tool
- Submagic, AI edit caption/zoom/B-roll/SFX:
  https://www.submagic.co/ai-video-editor
- Submagic, panduan langkah auto caption/hook/B-roll/zoom:
  https://care.submagic.co/en/article/how-to-use-submagic-step-by-step-guide-pafx7o/
- CapCut, auto caption/template/audio/warna:
  https://bestaivideo.tools/tools/capcut/
- Pipeline Whisper + FFmpeg untuk shorts:
  https://ffstudios.io/blog/video-content-automation
- Remotion + GSAP, timeline paused-seek deterministik:
  https://skilld.dev/gh/notedit/happy-skills/gsap-animation/-/rules/remotion-integration.md


## Penerapan khusus pilar GAMING

Fokus repo ini: gameplay, stream/VOD, turnamen, dan reaction streamer. Durasi kerja 15-45 detik (default 20-35).
Detail momen, edit, caption, dan QC khusus pilar ada di `skill.md`;
parameter mesinnya ada di `references/parameters.json`.
