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

Posisi hook terkunci (keputusan Liam, 2026-12-25, opsi B): di tepi atas
panel gameplay pada stack 50/50, style Hook di
`templates/subtitle-style.ass` Alignment 8 dengan MarginV 990 pada kanvas
1080x1920 (batas panel 960 + offset 30). Hook tidak boleh jatuh di panel
facecam/menimpa wajah; MarginV 300 lama sudah diganti dan tidak dipakai lagi.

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
- [WAJIB OLF, koreksi Liam 2026-12-25] Dilarang band hitam/letterbox/
  pillarbox/strip blur di atas, tengah, atau bawah frame. Tiap panel
  wajib crop+scale memenuhi areanya persis (facecam 1080x960, gameplay
  1080x960 pada stack 50/50) tanpa gepeng; sumber 16:9 tidak ditempel
  utuh dengan sisa hitam. Bila crop mengancam wajah/HUD penting, geser
  titik crop/zoom panel itu, bukan menambah band. Ada band hitam =
  QA GAGAL, render ulang sebelum upload.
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

### Katalog SFX — padanan berlisensi (riset 2026-12-25, acc Liam)
Volume awal = gain terhadap dialog (0 dB setara dialog), sesuaikan
per render. File Mixkit/Pixabay jangan dibundel ke repo (lisensi
melarang redistribusi standalone); unduh dari halaman sumber per
render, simpan link + nama file sebagai bukti lisensi. Freesound
CC0 boleh dibundel dengan kredit provenance. Mixkit: pakai yang
berlabel Free, yang Restricted hanya personal jangan dipakai.

| Momen | SFX | Sumber | Lisensi | Vol awal |
|---|---|---|---|---|
| Whoosh zoom/cut fase | Fast small sweep transition (item 166) | Mixkit https://mixkit.co/free-sound-effects/transition/ | Mixkit SFX Free | -14 dB |
| Whoosh alternatif | Simple Whoosh — DRAGON-STUDIO | https://pixabay.com/sound-effects/film-special-effects-simple-whoosh-382724/ | Pixabay Content | -14 dB |
| Whoosh reaction besar | Air woosh (item 1489) | Mixkit https://mixkit.co/free-sound-effects/whoosh/ | Mixkit SFX Free | -12 dB |
| Pop teks/hook | Long pop (item 2358) | Mixkit https://mixkit.co/free-sound-effects/thud/ | Mixkit SFX Free | -16 dB |
| Pop kartun | Cartoon Pop — Qvantor | https://freesound.org/people/Qvantor/packs/46823/ | CC0 | -16 dB |
| Jatuh + mendarat | Cartoon Fall and Thud — Qvantor | https://freesound.org/people/Qvantor/sounds/882285/ | CC0 | -10 dB |
| Jatuh (whistle) | Slide Whistle Down — Qvantor | https://freesound.org/people/Qvantor/sounds/882281/ | CC0 | -12 dB |
| Thud mendarat realistis | Heavy fall into mud / Body impact falling into the sand | Mixkit https://mixkit.co/free-sound-effects/falling/ | Mixkit SFX Free | -10 dB |
| Boing kaget/lucu | Cartoon Boing — reelworldstudio | https://freesound.org/people/reelworldstudio/sounds/161122/ | CC0 | -12 dB |
| Punchline/fail (padanan Vine Boom) | Futuristic bass hit (item 2303, trim ±1 dtk) | Mixkit https://mixkit.co/free-sound-effects/cinematic/ | Mixkit SFX Free | -8 dB |
| Boom payoff | Big cinematic impact (item 788, trim) | Mixkit https://mixkit.co/free-sound-effects/cinematic/ | Mixkit SFX Free | -8 dB |
| Ding benar/dapat lokasi | Achievement bell (item 600) | Mixkit https://mixkit.co/free-sound-effects/bell/ | Mixkit SFX Free | -14 dB |
| Riser sebelum payoff | Cinematic trailer riser (item 790) | Mixkit https://mixkit.co/free-sound-effects/cinematic/ | Mixkit SFX Free | -16 dB ducking |
| Glitch closing | Glitch static (item 1457) | Mixkit https://mixkit.co/free-sound-effects/cinematic/ | Mixkit SFX Free | -12 dB |
| Glitch closing alternatif | Glitch sfx — Kave_msri | https://pixabay.com/sound-effects/film-special-effects-glitch-sfx-312910/ | Pixabay Content | -12 dB |
| Reaction lucu (padanan Anime Wow) | Funny Giggling / Happy child laughing | Mixkit https://mixkit.co/free-sound-effects/ | Mixkit SFX Free | -14 dB |
| Wow/cheer payoff | Small group cheer and applause (item 518, trim) | Mixkit https://mixkit.co/free-sound-effects/ | Mixkit SFX Free | -16 dB |
| Perut lapar/mau makan | Growling stomach — Breviceps | https://freesound.org/people/Breviceps/sounds/447911/ | CC0 | -12 dB |

Penerapan clip12 Efkahfajar: Cartoon Fall and Thud di frame jatuh;
Growling stomach sesudah "mana ibunya aku mau makan"; Achievement
bell di momen dapat lokasi; Fast small sweep di zoom reaction;
Glitch static di closing. Satu keluarga bunyi konsisten antarclip.

## Audit forensic VT @rayendum — temuan terbukti (2026-12-24)
Laporan lengkap: audit-vt-rayendum.md (frame 1fps, scene detection,
loudness per segmen, waveform/spektrogram).
- [TERLIHAT] Pembuka blur lalu menajam ±1,5 dtk, teks hook sudah
  terbaca frame pertama di tepi atas panel gameplay. OLF: opening
  simple/blur-menajam singkat boleh, hook tetap terbaca seketika.
- [TERLIHAT] Siklus retensi berulang: menu/taruhan -> animasi ->
  reveal -> reaction, eskalasi gestur tiap siklus. Cut per fase,
  jangan potong animasi di tengah ketegangan.
- [TERLIHAT] Jump/punch-in skala facecam sesaat saat reaction
  puncak (±25 dan ±42 dtk), lalu kembali stack 50/50.
- [TERLIHAT] Overlay komentar penonton sesaat di panel gameplay
  boleh sebagai penanda konteks, jangan menimpa HUD penting.
- [TERLIHAT] Audio padat tanpa jeda senyap berarti, loudness
  -7,58 LUFS TP +0,47 dBTP clipping: jangan ditiru, tetap -14 LUFS.
- [ESTIMASI] SFX/musik/ducking per bunyi TIDAK TERIDENTIFIKASI dari
  stem gabungan; pakai katalog SFX hak jelas, jangan klaim persis.
- [TERLIHAT] Ending berhenti sesudah reveal terakhir tanpa kartu
  penutup; OLF tetap closing glitch/pudar + SFX, ending tuntas.
- Thumbnail wajib diterapkan: frame terbaik muka + gameplay +
  judul jelas, jadikan frame pertama video. Thumbnail tidak boleh
  cover hitam doang.

## Caption, watermark, subtitle, HD (Liam)
- Caption harus nyambung dengan video: isi, timing, dan momennya
  sesuai yang terjadi/diucapkan, jangan asal tempel.
- Watermark hanya bila campaign menyuruh menempel watermark.
  Simpan paling bawah, sesuaikan ukuran/opasitas/posisi supaya
  tidak menghalangi gameplay ataupun orangnya, tidak menimpa
  sana-sini, dan tidak membuat video menjadi jelek.
- Subtitle juga jangan sampai menghalangi: posisi/ukuran
  disesuaikan dengan layout, jangan menutup muka, gameplay
  penting, HUD, atau payoff.
- Patokan video selalu HD dan jernih: sumber HD minimal 1080p
  bila tersedia, output 1080x1920 tajam, jangan buram/pecah.
- Patokan contoh gaming v2 Liam: konteks jelas, judul jelas,
  bahasan jelas dari awal. Penonton langsung paham ini bahas apa,
  judul/hook menyebut bahasannya, alur tidak lompat. Contoh
  campuran skill lain ditolak, jangan dipakai.

## Sistem QC dua divisi (Liam, 2026-12-25)
- ORPHEUS: edit/render clip gaming sampai jadi + paket posting.
- HEPHAESTUS: QC independen — buka file, cek frame visual + metadata,
  komentari kekurangan per butir (layout/band hitam, hook, caption,
  subtitle, watermark, HD, SFX, loudness, cover, brief).
- ORPHEUS memperbaiki semua komentar QC, kirim ulang hasil perbaikan.
- Upload HANYA sesudah HEPHAESTUS memberi saran/komentar QC dan
  menyatakan lolos. Dilarang upload sebelum QC HEPHAESTUS, termasuk
  mengejar target jumlah video; jadwal geser lebih baik daripada
  upload cacat. Pengecualian hanya perintah langsung Liam.

## Bahasa caption natural (Liam, 2026-12-25)
- Caption, judul, komentar tersemat, dan teks posting DILARANG memakai
  garis tengah panjang (em dash) atau tanda hubung ganda (--), karena
  kelihatan banget AI-nya. Ganti koma, titik, atau susun ulang kalimat.
- Bahasa manusia natural: kalimat pendek, kata sehari-hari penonton
  Indonesia, jangan kaku/formal, jangan pola template AI. Baca keras
  sebelum kirim QC; kalau terdengar seperti tulisan AI, tulis ulang.
