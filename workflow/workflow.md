# Workflow — OLF Clip Gaming

## 1. Riset brief
Isi `templates/brief-intake.md`. Gerbang hak dulu; aturan campaign dari
brief asli, bukan karangan. Catat platform, durasi, kredit, deadline.

## 2. Siapkan sumber dan transkrip
Unduh/terima file sumber tanpa mengubah aslinya. Ambil subtitle resmi bila
ada; bila tidak, transkrip Whisper/faster-whisper dengan timestamp
kata-per-kata. Nama dan istilah asing ditandai untuk dicek manual.

## 3. Pilih momen
Kumpulkan kandidat dari sinyal yang benar-benar tersedia, skor dengan bobot
di `skill.md`, buang tumpang tindih yang nyaris sama. Tulis alasan satu
baris per kandidat. Cek arsip anti-dobel agar momen yang sama tidak
di-clip dua kali untuk akun yang sama.

## 4. Hook dan rencana edit
Buat 3 varian hook (`templates/hook.md`), pilih satu, tentukan layout
(crop/follow/blur/stack), titik zoom/SFX/B-roll, dan gaya caption.

## 5. Edit dan render
Cut frame-accurate dengan re-encode (FFmpeg), reframe 9:16, burn caption
ASS kata-per-kata, loudnorm sekitar -14 LUFS, ekspor 1080x1920 H.264/AAC
faststart. Grafik programatik memakai Remotion/GSAP paused-seek bila perlu.

## 6. QC
Jalankan `templates/qc-checklist.md`; lihat frame awal/tengah/akhir,
dengarkan batas kata, probe resolusi/durasi/audio, cocokkan kredit dan
aturan campaign karakter per karakter.

## 7. Output
Serahkan MP4 + cover + paket posting (`templates/caption.md`) + skor/alasan
momen + laporan jujur sinyal dan aproksimasi. Arsipkan momen yang sudah
dipakai agar tidak dobel pada batch berikutnya.
