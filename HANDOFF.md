# HANDOFF · Web Portofolio (GitHub Pages)

Repo: github.com/agungyohana05-cmyk/web-portofolio · live: https://agungyohana05-cmyk.github.io/web-portofolio/
File ini lokal saja (di-exclude lewat `.git/info/exclude`), tidak ikut di-push.

## Struktur
- `konten.json` = semua isi web (profil, pengalaman, pendidikan, organisasi, achievements, skills, karya). `index.html` hanya tampilan, membaca konten.json lewat fetch.
- `PANDUAN-EDIT.md` = panduan edit tanpa coding untuk user (bahasa Inggris).
- Preview lokal: `.claude/launch.json` di folder PROJECT AGUNG (server "porto", port 8765).

## Riwayat (26 Des 2026)
- Fix: deskripsi/tahun Fixinema vs WKWK di karya Video Production sempat ketuker (judul benar, desc/year salah). Gambar dicek: artboard-9 = Talksinema (Production Head), artboard-8 = WKWK (Production Assistant).
- Tambah pengalaman **AI Video Editor · ROTAMAYA · Remote · Dec 2026 - Present** (user: ganti Nov jadi Dec). Data dari HANDOFF proyek ROTAMAYA (14+ video final, Higgsfield, Flow, ElevenLabs, pipeline Python+FFmpeg). Nama brand klien sengaja tidak disebut.
- Skills production + AI Video Production, Higgsfield, Google Flow (Veo), ElevenLabs.
- Video hasil kerja: **belum dimasukkan** (user: "gausah input video dulu"). Kalau nanti: embed YouTube/Vimeo unlisted (disarankan) atau cuplikan 20–30 dtk 720p di repo; galeri perlu fitur video; minta izin Rotamaya dulu.
- Redesign dengan skill antislop (mode during): palet tetap navy/kuning, serif Georgia; nav 5 link; hero nama + foto dengan motif sudut viewfinder; Work (tab, proyek pertama full width, title card isCategory disembunyikan); Experience di latar paper (timeline, label "Current" otomatis untuk periode "Present"); About + Education/Organizations + Achievements; Skills per baris; Contact blok kuning. Hapus marquee, deco kotak, em dash, fallback DEFAULT (diganti state loading/error). Aksesibilitas: skip link, focus-visible, aria tabs/dialog, Esc tutup menu/lightbox, reduced motion.
- Dicek: desktop 1280 + mobile 375 (tanpa overflow), klik tab/lightbox/next/Esc/menu mobile, console bersih, kontras semua pasangan warna ≥ 6,29:1.

## Catatan
- Buka index.html via file:// = muncul "Content could not be loaded" (fetch diblokir). Wajar; pakai server lokal.
- Role di hero masih "Filmmaker & Designer" (dari konten.json `role`). Bisa diganti kalau user mau menonjolkan AI video editing.
