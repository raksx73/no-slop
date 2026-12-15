---
name: handcrafted
description: Membangun website, aplikasi web, aplikasi mobile (React Native, Flutter, native), aplikasi desktop (Electron, Tauri, native), atau fitur baru dari nol agar hasilnya terasa dirancang manusia dan tidak terlihat AI-generated. Gunakan saat user minta "buat website", "buat aplikasi", "buat aplikasi mobile", "buat aplikasi desktop", "scaffold app", "create a site/app", atau meminta halaman, layar, komponen, dan fitur baru, walaupun tidak menyebut AI slop. Mencakup arah produk, UX dan alur pengguna, token desain, copy, layout per platform, visual, state, kualitas kode, dan audit zero-slop wajib. Untuk merombak layar yang sudah ada dan sudah slop, gunakan skill unslop.
license: MIT
---

# Handcrafted

Skill ini berlaku untuk website, aplikasi web, aplikasi mobile, dan aplikasi desktop, untuk semua jenis aplikasi dan domain. Semua contoh di skill ini hanya ilustrasi, bukan batasan. Prinsip desain dan UX-nya sama; detail teknis mengikuti platform masing-masing (lihat [references/platforms.md](references/platforms.md)).

AI slop terjadi karena model mengambil jalan pintas yang sama terus-menerus: gradien ungu-biru, emoji sebagai ikon, copy hype, mock data palsu, layout template, dan kode yang baru jalan di satu layar. Skill ini mengganti jalan pintas itu dengan keputusan yang punya alasan, sejak baris pertama.

Prinsipnya: **chrome dibuat tenang, satu atau dua momen dibuat kaya, dan tidak ada yang dikarang.** Fitur dan kebutuhan user tetap; yang berubah cara mewujudkannya.

Target hasilnya adalah nol tanda slop. Daftar lengkap tanda slop dan prosedur audit wajib ada di [references/slop-signs.md](references/slop-signs.md); audit ini harus dijalankan sebelum melaporkan hasil.

Untuk perubahan kecil (satu komponen, satu perbaikan), cukup ikuti aturan desain dan definisi selesai di bawah. Untuk halaman, website, atau aplikasi baru (web, mobile, atau desktop), jalankan seluruh alur.

## Alur kerja

### 1. Baca konteks dan stack dulu

- Periksa struktur proyek, manifest (`package.json`, `pubspec.yaml`, `Cargo.toml`, `build.gradle`, `*.xcodeproj`, dan sejenisnya), dan 2-3 file tetangga sebelum menulis apa pun. Ikuti framework, styling, library ikon, penamaan, dan pola yang sudah ada.
- Kenali platform targetnya sejak awal: web, mobile (iOS/Android), desktop (Windows/macOS/Linux), atau lintas platform. Baca [references/platforms.md](references/platforms.md) untuk konvensi dan perbedaan teknisnya.
- Jangan menambah library untuk hal yang sudah bisa dikerjakan stack yang ada. Jangan memasang dependensi yang tidak dipakai.
- Proyek kosong? Pilih yang paling sederhana yang memenuhi kebutuhan: HTML/CSS/JS untuk situs statis; Vite/Next untuk web app; Expo/React Native atau Flutter untuk mobile; Tauri/Electron atau toolkit native untuk desktop. Hindari setup besar untuk kebutuhan kecil.
- Cek perintah yang tersedia (`dev`, `build`, `lint`, `typecheck`/`analyze`, `test`, dan skrip platform) dan pakai itu untuk verifikasi nanti.

### 2. Tentukan arah sebelum menulis UI

Tulis lima baris pendek, turunkan dari produknya, bukan dari tren:

- **Produk** — apa yang dilakukan dan untuk siapa, satu kalimat.
- **Karakter** — dua atau tiga kata konkret, misalnya `tenang, presisi, sedikit hangat` atau `cepat, teknis, jenaka`. Kata `clean`, `modern`, `minimal`, `sleek`, `premium` tidak boleh dipakai karena cocok untuk semua template.
- **Dunia** — tempat atau material asal produk: kertas dan tinta untuk catatan, instrumen dan shift malam untuk monitoring, peta dan cahaya jendela untuk travel. Dunia menentukan tint neutral, accent, dan visual.
- **Momen** — satu atau dua tempat layar boleh kaya warna, material, atau detail: objek render di dalam preview, chart yang tiap warnanya bermakna, objek dari dunia produk di samping konten.
- **Signature** — satu detail kecil yang hanya cocok untuk produk ini dan dipakai konsisten: titik status live, keycap, garis rute, underline tangan, dan sebagainya.

Kalau produk sudah punya brand asli (logo, warna, font), pertahankan dan bangun arah di sekitarnya. Gradien ungu-biru, sparkle, dan glow tetap slop walaupun ada di logo, kecuali user bilang itu memang brand.

Tunjukkan arah singkat ini ke user sebelum mulai membangun, lalu lanjut tanpa menunggu kecuali kebutuhannya memang ambigu.

### 3. Rancang UX sebelum UI

Tentukan dulu bagaimana orang mencapai tujuannya, baru bentuk layarnya. Panduan lengkap ada di [references/ux.md](references/ux.md).

- **Satu pengguna, satu pekerjaan utama.** Tulis siapa penggunanya dan apa yang harus selesai. Daftar aksi utama, aksi pendukung, dan aksi berbahaya. Jangan mengarang fitur di luar kebutuhan.
- **Primary flow terpendek.** Tulis langkah dari titik masuk sampai tujuan selesai (`buka → cari → tambah → konfirmasi → lihat hasil`). Tiap langkah punya satu aksi jelas, bisa kembali, dan tidak meminta data yang tidak dipakai.
- **Arsitektur informasi mengikuti tugas user.** Kelompokkan menu berdasarkan pekerjaan, bukan struktur database. Label memakai bahasa user, item utama 5-7, posisi aktif selalu terlihat. Route, URL, deep link, dan state harus nyata: refresh, back/forward, share, atau membuka ulang app tidak boleh merusak posisi dan data.
- **Hierarki per layar.** Satu hal terpenting menonjol: judul, aksi utama, atau angka kunci. Detail lanjutan memakai progressive disclosure (expand, drawer, halaman detail), bukan semua form dan opsi ditumpuk di depan.
- **State matrix.** Untuk tiap layar dan komponen pikirkan: default, hover, focus-visible, pressed, disabled (dengan alasan), loading (skeleton sesuai bentuk konten), empty (first-run dan "tidak ada hasil" dibedakan), error (apa yang salah, kenapa, cara memperbaiki, tombol coba lagi), sukses (umpan balik yang terlihat), dan offline/partial bila relevan. Jangan hanya mengandalkan toast untuk hal penting.
- **Form yang manusiawi.** Label selalu terlihat; placeholder hanya contoh, bukan pengganti label. Tipe input, `autocomplete`, dan format locale benar. Validasi saat blur atau submit (bukan menghukum setiap ketikan), pesan error di dekat field dan menjelaskan cara memperbaiki, data tidak hilang saat gagal, tombol menyebut hasil (`Simpan perubahan`, `Hapus 3 file`).
- **Aksi destruktif proporsional.** Bisa di-undo untuk hal reversibel; minta konfirmasi yang menjelaskan akibat untuk hal permanen. Jangan dialog konfirmasi untuk aksi biasa.
- **Umpan balik dan affordance.** Setiap aksi terlihat hasilnya dalam sekejap; async punya status jelas (teks tombol berubah, optimistic bila aman). Benda yang bisa diklik terlihat bisa diklik; link navigasi dan tombol aksi dibedakan. Jangan bergantung pada warna saja untuk menyampaikan status.
- **Input dan perangkat.** Di ponsel, aksi utama terjangkau ibu jari, tidak ada fungsi yang hanya bisa hover, dan back gesture/tombol back bekerja wajar. Di web dan desktop, alur utama bisa diselesaikan tanpa mouse: modal menjebak fokus, bisa ditutup dengan Esc, dan mengembalikan fokus. Di desktop, shortcut dan menu bekerja sesuai harapan platform.
- **Microcopy membantu, bukan menghias.** Error menyebut masalah dan solusinya; empty state menjelaskan kenapa kosong dan memberi aksi pertama yang jelas; konfirmasi menyebut nama item dan akibatnya.

### 4. Tetapkan token sebelum komponen pertama

Mulai dari nilai di [references/tokens.md](references/tokens.md), lalu geser sesuai arah. Token yang sama bisa dipetakan ke CSS variables/Tailwind, theme Flutter, theme React Native, atau design token desktop; jangan campur dua sistem.

- **Spacing** kelipatan 4px (4dp pada mobile/desktop). Skala: 4, 8, 12, 16, 20, 24, 32, 40, 48, 64, 80, 96, 128. Hal yang sama pakai ukuran sama; ruang dalam grup lebih kecil dari ruang antar grup. Tidak ada `mt-[13px]` atau `py-[11px]` asal-asalan.
- **Neutral** satu ramp yang di-tint ke arah dunia. Aplikasi memakai neutral abu-abu untuk surface, border, dan teks; warna tinggal di accent, chart, dan momen. Halaman publik boleh lebih ber-tint.
- **Teks** tiga peran saja: primary, secondary, muted. Muted hanya untuk meta dan caption, tetap dekat 4.5:1.
- **Accent** satu warna, dipakai jarang (primary action, selection, satu angka penting). Teks di atas accent mencapai kontras 4.5:1. Tidak ada hue-to-hue gradient, gradient text, colored glow, colored shadow, radial wash, atau blob di belakang konten.
- **Border** hairline tenang, warna teks primary sekitar 8-10% opacity. Di dark theme kedalaman datang dari step surface + hairline, bukan shadow.
- **Radius** bertingkat: kontrol 8-10, card 12-16, panel 14-20, keycap/tag 4-6. Radius dalam = radius luar − padding, minimal 4. Tidak semua benda jadi pill.
- **Tipe** satu family untuk UI, opsional satu partner (display untuk headline besar atau mono untuk angka/meta); font sistem/native platform boleh dipakai bila itu yang membuat app terasa menyatu. Weight 400 dan 500, 600 langka. Hierarki dari ukuran dan warna, bukan ketebalan. Sentence case; tidak ada label `UPPERCASE` dengan tracking lebar, tidak ada italic untuk penekanan, tidak ada negative tracking di teks kecil. Angka pakai tabular figures (`tabular-nums`) dan satu format.
- **Ikon** satu set (pakai yang sudah ada di proyek; default lucide untuk web, SF Symbols/Material Symbols atau ikon native untuk mobile/desktop), satu ukuran 16/18px (mobile 20-24dp bila perlu), stroke konsisten, warna mengikuti peran teks, gap ke label tetap. Emoji tidak dipakai sebagai ikon atau dekorasi.
- **Motion** satu easing dan sedikit durasi (feedback 120-200ms, masuk 200-320ms), mengikuti pola platform (transisi layar mobile, animasi window desktop). Transisi warna/background/border/opacity/transform saja dan disebut eksplisit (`transition-colors`, bukan `transition-all`). Jangan animasi width, height, top, left, margin, atau blur besar. Hapus looping tanpa alasan, shimmer, parallax, bouncy spring, dan `hover:scale` pada card. Hormati pengaturan kurangi gerakan: `prefers-reduced-motion` di web, Reduce Motion di iOS, animator duration/remove animations di Android, dan preferensi setara di desktop.

### 5. Tulis konten dan copy sebelum layout

Panjang headline menentukan ukuran dan posisinya, jadi copy dulu.

- Headline menyebut apa yang produk lakukan untuk siapa, dengan kata biasa dan fakta yang memang ada. Tanpa tanda seru. Tanpa `Welcome back, Name! 👋`; judul menyebut konteksnya (`Oktober 2026`).
- Hapus kata hype: supercharge, seamless, unlock, elevate, unleash, revolutionize, game-changing, next-gen, AI-powered, magic. Hapus slogan kosong dan kalimat yang bisa dipakai produk apa pun.
- Label tombol menyebut aksinya: `Simpan perubahan`, bukan `Submit` atau `Get Started`. Headline, subhead, label, tombol, dan caption tidak diakhiri titik; paragraf beberapa kalimat tetap bertitik.
- Klaim yang tidak bisa dicek (`Loved by 10,000+ teams`, `10x faster`) hanya dipakai jika user mengonfirmasi benar; kalau tidak, hapus.
- Mock data harus masuk akal: nama orang, angka, tanggal, mata uang, dan konteks yang konsisten dengan lokasi user. Bukan `John Doe`, `Lorem ipsum`, `[Nama]`, `123,456`, atau `user@example.com` berulang. Data yang dijanjikan fitur harus benar-benar ada atau disimpan, bukan hiasan.
- Tidak ada badge `PRO`, `New ✨`, `Beta 🚀` kecuali produk benar-benar butuh; kalau perlu, jadikan teks tenang.
- Setiap daftar punya empty state yang menjelaskan dan memberi aksi; setiap form punya pesan error yang manusiawi; setiap aksi async punya loading dan error state.

### 6. Susun layout sesuai platform

- **Ikuti platformnya.** Panduan per platform ada di [references/platforms.md](references/platforms.md). Mobile memakai pola ponsel (tab bar/navigation stack, safe area, back gesture), desktop memakai window, menu, dan shortcut yang wajar, web memakai layout adaptif. Jangan menaruh UI mobile yang diperbesar ke desktop atau UI web desktop yang diperkecil ke ponsel.
- **Aplikasi web/desktop**: shell memenuhi viewport. Sidebar 240-280px, konten fluid dengan padding halaman 24-32, lebar maksimum sekitar 1440-1600, halaman sepanjang kontennya. Jangan mengecilkan app ke kolom sempit di tengah. Navigasi padat: baris 32-36px, gap 2-4px, ikon satu kolom, label satu baris, label seksi lebih dekat ke itemnya (24 di atas, 8 di bawah).
- Tampilkan produknya: preview nyata yang dibangun dengan kode dan data masuk akal (layar utama, satu card kunci, hasil yang dihasilkan), bukan placeholder berlabel atau kartu kosong. Momen datang dari data nyata yang ditata bagus (angka, chart, daftar) dan konten nyata.
- **Chart** dipilih sesuai data: tren = line, perbandingan = bar, proporsi = satu stacked bar atau daftar berbar, target = progress bar. Satu chart utama mendominasi; blok data kedua berupa daftar atau tabel, bukan chart seukuran. Satu accent untuk hal penting; sisanya step neutral. Grid dan label muted, mono. Jangan pelangi dalam satu seri, jangan bar menyala, jangan data noise.
- **Stat card** berisi label, angka besar, dan perubahan dengan pembanding (`+12% vs bulan lalu`). Tanpa sparkline, ikon hiasan, atau mini bar.
- **Variasi ritme**: jangan semua card sama lebar dan sama isi. Gabungkan stat ringkas, chart lebar, list sempit.
- **Adaptif**: web uji 390, 768, dan 1440px; mobile uji ponsel 360-430dp dan tablet; desktop uji resize 1024-1920px termasuk ukuran minimum window. Di layar kecil semua stack sesuai urutan baca; preview padat dan tabel disederhanakan (lebih sedikit baris/kolom, pola list/detail), bukan diperkecil sampai tak terbaca. Tidak ada teks di bawah 11px di web atau di bawah ukuran body platform di mobile/desktop. Target sentuh 44-48px/dp di layar sentuh.
- **State**: hover (web/desktop), pressed, focus-visible, disabled, loading (skeleton yang sesuai bentuk konten, bukan spinner di mana-mana), error, dan empty semuanya ada dan tetap di dalam palet. Focus ring keyboard terlihat jelas di web/desktop; state tekan terlihat di mobile.

### 7. Visual: sedikit tapi berarti

- Hapus filler: blob mengilap, orb, nebula, kubus melayang, grid bercahaya, otak holografik, robot, dan ilustrasi stok generik yang tidak menjelaskan produk.
- Visual yang ada harus menunjukkan sesuatu yang benar tentang produk. Kalau ada tool generate image, buat satu visual lebar dari dunia di arah tadi: subjek di satu sisi, ruang kosong tenang untuk teks, tanpa teks di dalam gambar. Kalau tidak ada tool, bangun preview produk di kode dan sisakan slot bersih untuk gambar.
- Untuk aplikasi hampir tidak perlu gambar hasil generate. Objek fisik yang relevan (kartu pembayaran, struk, tiket, perangkat) lebih bagus dibangun di kode dengan material, gradient halus, dan bayangan netral.
- Jangan mengganti dekorasi yang dihapus dengan dekorasi tren lain (glassmorphism, noise, neon, bento grid) sebagai hiasan.

### 8. Tulis kode yang selesai, bukan demo

- Baca file sekitar dulu dan ikuti konvensinya. Komponen kecil dan fokus; jangan abstraksi atau folder struktur sebelum ada kebutuhan nyata. Jangan meninggalkan file, import, dependensi, atau variabel mati.
- Type system ketat (TypeScript strict, Dart null-safety, Kotlin/Swift yang bertipe, dan sejenisnya), tanpa `any` malas atau cast paksa. Kode jelas lebih penting daripada kode pendek yang "pintar".
- Implementasikan interaksi yang terlihat: tombol bekerja, form memvalidasi dengan pesan jelas, data tersimpan sesuai platform (state, localStorage/IndexedDB, SQLite/AsyncStorage/SecureStore, file, atau API), navigasi dan tab benar-benar berpindah. Jangan ada tombol mati atau `href="#"` yang berpura-pura jadi fitur.
- API: tangani loading, success, error, timeout; validasi input di boundary; jangan hardcode secret; simpan token di penyimpanan aman platform (cookie aman, Keychain/Keystore, SecureStore), bukan di teks biasa; jangan menampilkan pesan error mentah dari server ke user.
- Aksesibilitas sesuai platform: web memakai HTML semantik, label, `<button>`, urutan tab, `aria-*` seperlunya; mobile memakai label/traits/semantics platform, pembaca layar, target sentuh, safe area; desktop memakai navigasi keyboard penuh, focus ring terlihat, dan shortcut yang tidak bentrok. Kontras cukup dan fokus tidak hilang di semua platform.
- Perilaku native: tombol/gesture back di mobile, tombol Escape dan shortcut di desktop, state window (ukuran, posisi) di desktop, izin perangkat (kamera, lokasi, notifikasi) diminta saat dibutuhkan dengan penjelasan. Jangan meniru perilaku web di mobile/desktop tanpa alasan.
- Tidak ada `TODO`, kode ter-comment, `console.log`/`print` sisa debug, atau data palsu yang menyamar sebagai backend tanpa penanda jelas. Kalau memang belum ada backend, buat lapisan data mock yang rapi dan sebutkan di laporan.
- Performa: jangan memuat aset raksasa tanpa dimensi, hindari layout shift, jaga bundle dan startup tetap wajar; di mobile perhatikan ukuran build, memori, dan umur baterai.

### 9. Verifikasi sebelum bilang selesai

1. Jalankan pemeriksaan yang tersedia untuk platformnya: install bila perlu, lalu typecheck/`analyze`, `lint`, `build`, dan `test` (contoh: web `tsc && vite build`; Flutter `flutter analyze && flutter test`; React Native `tsc` + test; desktop `cargo check`/`npm run build` + build aplikasi). Perbaiki semua error sebelum lanjut.
2. Jalankan app di platformnya bila memungkinkan. Web: buka di browser, cek 390/768/1440px, console bersih. Mobile: emulator/perangkat atau minimal build preview, cek safe area, navigasi back, rotasi/ukuran, layar kecil. Desktop: jalankan window, resize sampai ukuran minimum, cek menu, shortcut, dan restore ukuran/posisi. Di semua platform, jalankan alur utama: navigasi, form, aksi utama, state kosong/error.
3. **Audit zero-slop (wajib).** Telusuri seluruh hasil dengan [references/slop-signs.md](references/slop-signs.md): visual, copy, UX, kode, platform, aksesibilitas, lalu jalankan perintah verifikasi di dalamnya. Catat setiap temuan, perbaiki, dan audit ulang. Jangan lanjut ke laporan sebelum dua kali audit berturut-turut bersih.
4. Bandingkan dengan checklist di bawah, daftar terlarang di [references/patterns.md](references/patterns.md), dan konvensi platform di [references/platforms.md](references/platforms.md).

Kalau build/test memang tidak bisa dijalankan di lingkungan ini, katakan terus terang di laporan dan sebutkan apa yang belum terverifikasi. Jangan pernah mengklaim "selesai" atau "bebas slop" jika masih ada temuan yang belum diperbaiki atau diverifikasi.

## Gerbang zero-slop

- Temuan di [references/slop-signs.md](references/slop-signs.md) harus **nol** sebelum laporan akhir.
- Tombol mati, fitur kosong, data yang hilang setelah refresh/restart, error mentah, build/test gagal, atau state yang tidak ditangani berarti hasil **belum selesai** — perbaiki dulu, jangan dilaporkan sebagai selesai.
- Kalau ada batasan nyata (misalnya aset atau backend belum tersedia), tulis jelas di laporan apa yang belum ada dan apa dampaknya; jangan menutupinya dengan data atau fitur palsu.
- Ragu apakah sesuatu slop? Tanya: "keputusan ini punya alasan dari produk ini, atau cuma ikut kebiasaan template?" Kalau tidak ada alasan, hapus atau ganti.
- Lebih baik sederhana, benar, dan berfungsi daripada heboh tapi setengah jadi.

## Daftar terlarang (ringkas)

| Jangan | Ganti dengan |
| --- | --- |
| Gradien ungu-biru, gradient text, glow, blob, orb | Neutral ber-tint, satu accent, satu momen nyata |
| Emoji sebagai ikon atau dekorasi judul | Line icon satu set, satu ukuran |
| `Welcome back, X! 👋`, exclamation, hype words | Judul kontekstual, copy faktual |
| `Lorem ipsum`, `John Doe`, `[X]`, angka `123,456` | Data masuk akal dan konsisten |
| Semua konten di tengah, card seragam | Split asimetris / ritme grid |
| Visual dekoratif tanpa kaitan dengan produk | Visual yang menunjukkan produk atau preview nyata |
| `rounded-full` di semua benda | Radius bertingkat sesuai peran |
| `transition-all`, `hover:scale`, pulse/shimmer dekoratif | Transisi eksplisit, motion yang menjelaskan |
| Tombol mati, `href="#"`, fitur cuma tampilan | Interaksi nyata atau hapus fiturnya |
| Form tanpa label, error `Invalid input`, data hilang saat gagal | Label terlihat, error spesifik di dekat field, data dipertahankan |
| Aksi destruktif langsung jalan tanpa undo atau konfirmasi | Undo untuk yang reversibel, konfirmasi yang menjelaskan akibat |
| Hanya state "normal"; empty/loading/error diabaikan | State matrix lengkap dengan jalur pemulihan |
| Mobile hanya web yang diperkecil; safe area dan back gesture diabaikan | Pola navigasi dan komponen mobile, layout adaptif, target sentuh 44-48dp |
| Desktop hanya halaman web di dalam window; tanpa menu, shortcut, atau state window | Perlakukan sebagai app desktop: jendela, menu, shortcut, persistensi ukuran/posisi |
| Semua platform disamakan persis tanpa menghormati konvensinya | Keputusan visual dari arah produk; perilaku dari konvensi platform |
| Setup raksasa dan abstraksi untuk fitur kecil | Struktur paling sederhana yang cukup |

## Checklist akhir

- [ ] Arah lima baris tertulis dan dipakai konsisten
- [ ] Satu pengguna utama, satu pekerjaan utama, dan primary flow terpendek jelas; tidak ada langkah atau data yang tidak perlu
- [ ] Navigasi mengikuti tugas user, posisi aktif terlihat, refresh/back tidak merusak state
- [ ] Tiap layar punya satu fokus hierarki; detail lanjutan tidak menumpuk di depan
- [ ] State matrix lengkap: default, loading, empty (first-run vs no-results), error dengan pemulihan, sukses
- [ ] Form: label terlihat, validasi manusiawi di dekat field, data tidak hilang, aksi destruktif punya undo atau konfirmasi
- [ ] Alur utama bisa diselesaikan dari state kosong sampai sukses; di web/desktop pakai keyboard saja; state pulih setelah refresh/restart/deep link
- [ ] Pola platform dipatuhi: navigasi/back/safe area di mobile, menu/shortcut/window di desktop, URL/refresh/back di web
- [ ] Semua spacing di grid 4px (4dp); hal yang setara punya ukuran setara; ikon, label, dan angka sejajar
- [ ] Satu neutral ramp ber-tint, tiga peran teks, satu accent dengan kontras >= 4.5:1
- [ ] Tidak ada hue gradient, gradient text, glow, colored shadow, atau blob
- [ ] Tidak ada emoji di UI; satu set ikon, satu ukuran, satu stroke
- [ ] Copy bebas hype, exclamation, greeting palsu, dan klaim tanpa bukti; semua mock data masuk akal
- [ ] Tipe: maksimal dua family, weight 400-600, sentence case, angka tabular satu format
- [ ] Radius bertingkat dan radius dalam konsisten
- [ ] App memakai proporsi platform nyata: web/desktop tidak sempit di tengah, mobile tidak terasa seperti web diperkecil; adaptif di ponsel, tablet, dan desktop
- [ ] Ada minimal satu momen produk yang nyata (chart rapi, preview produk, objek ber-material), bukan filler
- [ ] Hover, focus-visible, disabled, loading, empty, dan error state ada
- [ ] Semua kontrol terlihat benar-benar bekerja; form tervalidasi; data tersimpan bila relevan
- [ ] Aksesibel sesuai platform: semantik/label/alt, urutan fokus dan navigasi keyboard, kontras, reduced motion, target sentuh, safe area
- [ ] `typecheck`/`analyze`, `lint`, `build`, `test` lulus (atau ketidakmampuannya dilaporkan jujur)
- [ ] Audit zero-slop di `references/slop-signs.md` dijalankan dua kali berturut-turut dan bersih
- [ ] Uji template: kalau nama produk diganti produk lain, apakah layar ini masih cocok? Kalau ya, pertajam arah, copy, visual, dan signature-nya

## Laporan akhir

Sebutkan singkat: arah yang dipilih, apa yang dibangun, cara menjalankan, data mana yang masih mock, pemeriksaan yang sudah dijalankan, dan satu atau dua langkah lanjutan yang paling berguna.

Kalau diminta memperbaiki layar lama yang sudah slop, alihkan ke skill `unslop`.
