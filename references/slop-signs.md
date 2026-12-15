# Daftar tanda slop dan audit wajib

Target skill ini: **nol tanda slop yang diketahui pada hasil akhir.** Slop bukan soal selera; ia tanda yang bisa dideteksi lalu diperbaiki. Setiap temuan di daftar ini wajib diperbaiki sebelum laporan akhir. Kalau sesuatu tidak bisa diperbaiki karena batasan nyata (misalnya belum ada aset atau backend), tulis terus terang di laporan — jangan klaim selesai.

## Cara memakai daftar ini

1. Sebelum menyerahkan hasil, periksa semua kategori di bawah pada seluruh file yang dibuat/diubah.
2. Setiap temuan dicatat singkat (file + masalah), diperbaiki, lalu audit ulang.
3. Audit kedua harus bersih. Kalau masih ada temuan, ulangi lagi.
4. Jangan pernah menyerahkan hasil yang masih punya temuan "nanti saja", "belum sempat", atau "cukup di satu layar".

## 1. Visual dan UI

- [ ] Gradien hue-to-hue (terutama ungu-biru), gradient text, glow, colored shadow, radial wash, neon border
- [ ] Blob, orb, nebula, kubus melayang, grid bercahaya, otak holografik, robot, ilustrasi stok generik
- [ ] Glassmorphism, noise, bento grid, atau tren lain dipakai sebagai hiasan pengganti dekorasi lama
- [ ] Emoji dipakai sebagai ikon, badge, atau dekorasi judul
- [ ] Lebih dari satu set ikon, ukuran tidak seragam, stroke campur, ikon diberi warna acak
- [ ] Semua benda `rounded-full`; radius tidak bertingkat; radius dalam tidak konsisten
- [ ] Semua card sama lebar, sama isi, sama padding; tidak ada ritme
- [ ] Semua konten ditumpuk di tengah tanpa alasan
- [ ] Spacing tidak di grid 4px; nilai satu-off seperti `13px`/`11px`; hal setara beda ukuran
- [ ] Teks di bawah 11px; kontras di bawah 4.5:1; muted dipakai untuk body
- [ ] Label `UPPERCASE` dengan tracking lebar; italic untuk penekanan; weight 700-900 untuk heading
- [ ] Hierarki hanya dari ketebalan; ukuran dan warna tidak membedakan peran
- [ ] Efek hover berlebihan (`hover:scale` besar, bounce), looping dekoratif, shimmer, parallax
- [ ] `transition-all`; animasi width/height/top/left/margin/blur besar; tanpa `prefers-reduced-motion`
- [ ] Filler dekoratif yang tidak menjelaskan produk
- [ ] Tampilan terasa template: ganti nama produk, layar tetap cocok untuk produk lain

## 2. Copy dan konten

- [ ] Kata hype: supercharge, seamless, unlock, elevate, unleash, revolutionize, game-changing, next-gen, AI-powered, magic, effortless, cutting-edge, empower, streamline, world-class, one-stop, transform
- [ ] Tanda seru, `!!`, atau nada iklan di interface
- [ ] Greeting palsu seperti `Welcome back, Name! 👋` atau `Halo, John!`
- [ ] Headline/deskripsi yang bisa dipakai produk apa pun tanpa perubahan
- [ ] Label tombol generik: `Submit`, `Get Started`, `Learn More`, `Click Here`, `OK`
- [ ] `Lorem ipsum`, `John Doe`, `user@example.com`, `[Nama]`, `[X]`, `123,456`, `$123,456`
- [ ] Klaim tanpa bukti: `Loved by 10,000+ teams`, `10x faster`, `Trusted by everyone`, testimonial karangan
- [ ] Badge `PRO`, `New ✨`, `Beta 🚀`, `Hot 🔥` yang tidak perlu
- [ ] Mock data tidak konsisten (mata uang, tanggal, locale, total tidak cocok)
- [ ] Copy bahasa campur aduk tanpa alasan
- [ ] Toast sukses generik tanpa bukti perubahan nyata
- [ ] Empty state cuma `No data`; error cuma `Error!` atau `Invalid input`; loading cuma `Loading...`
- [ ] Teks yang menjanjikan fitur yang tidak ada

## 3. UX dan interaksi

- [ ] Tombol mati, `href="#"`, link ke halaman kosong, fitur `Coming soon`
- [ ] Menu/tab/filter/search yang tidak mengubah konten
- [ ] Hanya state normal: loading, empty, error, offline, sukses tidak ada
- [ ] Loading berupa spinner layar penuh untuk konten yang bentuknya sudah diketahui (seharusnya skeleton)
- [ ] Empty pertama kali dan "tidak ada hasil filter" tidak dibedakan
- [ ] Error tidak menjelaskan masalah, sebab, dan cara memperbaiki
- [ ] Form tanpa label terlihat; placeholder dijadikan label
- [ ] Validasi menghukum setiap ketikan; error tidak di dekat field; fokus tidak ke field bermasalah
- [ ] Isian hilang saat gagal; double submit membuat data ganda; tombol tidak berubah saat proses
- [ ] Aksi destruktif tanpa undo/konfirmasi proporsional; atau konfirmasi untuk aksi biasa
- [ ] Data hilang setelah refresh/restart/pindah layar padahal UI menjanjikan tersimpan
- [ ] Refresh, back/forward, deep link, atau buka ulang app merusak state
- [ ] Fungsi hanya bisa hover; modal tidak menjebak fokus; `Esc` tidak menutup; fokus tidak kembali
- [ ] Target sentuh < 44px/dp; teks terpotong; scroll horizontal tak sengaja
- [ ] `disabled` tanpa alasan yang terlihat; status hanya disampaikan lewat warna
- [ ] Alur utama butuh langkah atau data yang tidak perlu; tidak ada konfirmasi selesai yang nyata

## 4. Kode

- [ ] Abstraksi/folder berlapis untuk fitur kecil; satu file raksasa berisi semuanya
- [ ] `any`, `@ts-ignore`, type assertion paksa, `!` non-null tanpa alasan
- [ ] Dependensi terpasang tapi tidak dipakai; dua library untuk hal yang sama
- [ ] Import mati, variabel tak terpakai, file sisa template/boilerplate
- [ ] `console.log`, `print`, `TODO`, `FIXME`, kode ter-comment
- [ ] Data hardcoded di komponen yang berpura-pura jadi backend tanpa penanda mock yang jelas
- [ ] Fetch tanpa loading/error/timeout; error mentah server ditampilkan ke user
- [ ] Async tidak di-await/ditangani; race condition saat submit/ketik cepat
- [ ] `innerHTML` / `dangerouslySetInnerHTML` / `v-html` untuk input user tanpa sanitasi
- [ ] Secret, token, atau URL internal hardcoded; token sensitif disimpan di teks biasa
- [ ] `JSON.parse`/`localStorage` tanpa try/catch; data rusak membuat app crash
- [ ] Tidak ada penanganan error global; console penuh warning/error; hydration mismatch
- [ ] `typecheck`/`analyze`, `lint`, `build`, atau `test` gagal atau tidak dijalankan
- [ ] Fitur hanya jalan di satu path yang diuji; refresh/restart membuatnya rusak

## 5. Platform

- [ ] Mobile: web yang diperkecil, font kecil, tombol rapat, hover-only, tabel lebar
- [ ] Mobile: safe area diabaikan, back gesture/tombol back rusak, keyboard menutupi input
- [ ] Mobile: bottom tab dekoratif; izin diminta semua di awal tanpa konteks; penolakan izin tidak ditangani
- [ ] Desktop: halaman web dibungkus window tanpa menu, shortcut, dialog file, atau state window
- [ ] Desktop: tidak bisa di-resize, layout rusak di ukuran minimum, bottom tab mobile dipaksa
- [ ] Desktop: `Ctrl/Cmd+S`/`Z`/`F` tidak bekerja; fokus tidak terlihat; shortcut bentrok OS
- [ ] Electron/Tauri: izin berlebihan, `nodeIntegration` aktif, IPC tanpa validasi
- [ ] Semua platform dipaksa identik sampai melanggar konvensi navigasi/input setempat
- [ ] Build/size/startup boros; gambar raksasa tanpa dimensi; layout shift

## 6. Aksesibilitas

- [ ] Tidak semantik: `<div>`/`<span>` untuk tombol/link; heading melompat
- [ ] Input tanpa `<label>`/label aksesibel; `alt` hilang atau meaningless (`image1.png`)
- [ ] Urutan tab aneh/fokus hilang; tidak ada focus-visible; modal tidak mengembalikan fokus
- [ ] Kontras kurang; status hanya lewat warna; `prefers-reduced-motion` diabaikan
- [ ] Mobile: label/traits/semantics platform tidak diset; pembaca layar tidak bisa memakai alur utama
- [ ] Zoom 200%/ukuran teks sistem mematahkan layout atau menyembunyikan aksi

## 7. Audit teknis dan perilaku

Jalankan dari root proyek (sesuaikan pola file):

```bash
rg -n "transition-all|animate-pulse|animate-ping|hover:scale|bg-clip-text|gradient" src
rg -n "Lorem|John Doe|example\\.com|123,456|\\[.*\\]" src
rg -n "TODO|FIXME|console\\.log|@ts-ignore|\\bany\\b" src
rg -n "href=\"#\"|placeholder=\"Ketik" src
rg -n "Welcome back|Get Started|Supercharge|Unlock|Seamless|AI-powered" src
rg -n "dangerouslySetInnerHTML|v-html|innerHTML" src
```

Plus pemeriksaan yang tidak bisa di-grep:

1. **Klik semua kontrol yang terlihat.** Tidak ada yang mati atau cuma mengubah highlight.
2. **Jalankan alur utama dari state kosong sampai sukses.** Termasuk refresh/restart di tengah alur dan buka ulang app.
3. **Coba input salah dan jaringan gagal.** Pesan jelas, data tidak hilang, ada jalan pulih.
4. **Keyboard saja** (web/desktop): semua alur utama selesai; fokus selalu terlihat.
5. **Layar kecil dan besar:** ponsel 360-430dp/390px, tablet, desktop minimum dan lebar; tidak ada teks terpotong atau scroll horizontal.
6. **Baca setiap teks yang dilihat user.** Tidak ada kata hype, placeholder, atau copy yang bisa dipakai produk lain.
7. **Cek console/log runtime.** Bersih; tidak ada warning/error yang diabaikan.
8. **Jalankan build/test/lint/typecheck.** Semua lulus; kalau tidak bisa dijalankan, tulis apa yang belum terverifikasi.
9. **Bandingkan dengan checklist `SKILL.md`.** Semua tercentang atau dijelaskan batasannya.

## Aturan gerbang akhir

- Tidak boleh lapor selesai selama masih ada satu temuan di daftar ini yang belum diperbaiki atau dijelaskan.
- Klaim "selesai" hanya sah setelah **dua kali audit** berturut-turut bersih.
- Kalau ragu apakah sesuatu itu slop: tanya "keputusan ini punya alasan dari produk ini, atau cuma ikut kebiasaan template?" Kalau tidak ada alasan, hapus atau ganti.
- Lebih baik hasil sederhana yang benar, jujur, dan berfungsi daripada hasil heboh yang setengah jadi.
