# Platform: web, mobile, desktop

Prinsip desain dan UX di `SKILL.md` berlaku sama di semua platform. Yang berubah adalah perilaku yang diharapkan user, ukuran layar, input, cara data disimpan, dan cara memverifikasi. **Identitas visual datang dari arah produk; perilaku datang dari konvensi platform.** Jangan menyalin satu layout persis ke semua platform, dan jangan mengorbankan konvensi platform demi "biar seragam".

## Ringkasan cepat

| Aspek | Web | Mobile (iOS/Android) | Desktop (Windows/macOS/Linux) |
| --- | --- | --- | --- |
| Ukuran uji | 390, 768, 1440px | ponsel 360-430dp, tablet | 1024-1920px + ukuran minimum window |
| Navigasi utama | URL/route, sidebar/top bar, back/forward browser | tab bar 3-5 tujuan, navigation stack, back gesture/tombol back | sidebar/menu bar, shortcut keyboard, window |
| Input utama | mouse + keyboard + sentuh | sentuh, gestur, keyboard eksternal opsional | mouse + keyboard |
| Target sentuh | 44px | 44pt (iOS) / 48dp (Android) | 28-36px baris, tetap ramah mouse |
| Motion | CSS transition, `prefers-reduced-motion` | transisi native, Reduce Motion / animator duration | transisi singkat, hormati setting OS |
| Data lokal | localStorage/IndexedDB, cookie aman | SQLite/AsyncStorage/SecureStore/SharedPreferences | file, SQLite, Keychain/Credential Manager |
| Verifikasi | browser + console + build | emulator/perangkat + analyze/test/build | jalankan window + resize + shortcut + build |

## Web

**Layout dan komposisi**

- Landing page: hero satu komposisi utuh, scene/split asimetris, preview produk nyata, satu primary + maksimal satu secondary action.
- App/dashboard: shell memenuhi viewport, sidebar 240-280px, konten fluid maks 1440-1600px, header 56-64px, halaman sepanjang kontennya.
- Breakpoint uji: 390px (ponsel), 768px (tablet), 1440px (desktop). Di layar kecil stack sesuai urutan baca; tabel padat berubah menjadi list/detail, bukan diperkecil.
- Jangan mengecilkan app desktop ke kolom sempit di tengah, dan jangan membuat landing page yang hanya bisa dipahami di desktop.

**Perilaku web yang wajib benar**

- URL mencerminkan halaman, filter, tab, dan detail yang penting. Refresh, back/forward, dan share link menghasilkan state yang benar.
- Hover, focus-visible, active, disabled, loading, empty, error, sukses semuanya ada. Focus ring keyboard jelas.
- Keyboard: urutan tab wajar, modal menjebak fokus, `Esc` menutup, fokus kembali ke pemicu, form bisa dikirim dengan Enter.
- Semantik: heading berurutan, `<button>` untuk aksi, `<a>` untuk navigasi, `<label>` untuk input, `alt` bermakna, `aria-*` hanya saat perlu.
- Responsif nyata: tidak ada scroll horizontal tak sengaja, teks tidak terpotong, target sentuh 44px di layar sentuh.
- Data: localStorage/IndexedDB untuk data klien; jangan simpan token sensitif di localStorage bila ada opsi cookie aman; validasi input di server juga, bukan hanya di klien.

**Slop khas web**

- Gradien ungu-biru, blob, glow, emoji di judul, copy hype, hero tanpa produk.
- Tombol mati, `href="#"`, filter yang tidak memfilter, tab yang hanya mengganti warna.
- Semua card sama besar, `rounded-full` di mana-mana, `transition-all` dan `hover:scale`.
- Form tanpa label, error `Invalid input`, sukses palsu tanpa perubahan data.

**Verifikasi**

```bash
npm run typecheck && npm run lint && npm run build && npm test
```

Jalankan dev server, cek 390/768/1440px, console bersih, jalankan alur utama dan skenario UX di `references/ux.md`.

## Mobile (iOS/Android; React Native, Flutter, native)

**Navigasi dan struktur**

- Tujuan utama (3-5) memakai tab bar bawah; alur bertingkat memakai navigation stack (push/pop) dengan tombol back yang benar. Hamburger sebagai satu-satunya navigasi utama biasanya salah untuk app dengan 3-5 tujuan utama.
- Back gesture iOS dan tombol/gesture back Android harus bekerja; jangan menutup app atau kehilangan isian tanpa peringatan.
- Modal/bottom sheet untuk tugas singkat dan konteks; halaman penuh untuk tugas panjang. Aksi destruktif memakai konfirmasi yang jelas atau undo.
- Header mengikuti platform (large title iOS atau top app bar Android/Material), disesuaikan dengan arah produk tanpa melanggar perilaku yang dikenali user.
- Deep link/route membuka layar dan state yang benar, bukan selalu ke home.

**Layout dan ukuran**

- Uji ponsel 360-430dp dan tablet. Di tablet, gunakan layout adaptif (navigation rail, dua pane/list-detail), bukan ponsel yang diregangkan.
- Hormati safe area: notch, status bar, gesture bar, keyboard. Konten penting tidak tertutup keyboard atau tombol sistem.
- Target sentuh 44pt iOS / 48dp Android dengan jarak cukup; baris list nyaman disentuh.
- Teks mengikuti skala platform/dynamic type; jangan mematikan pembesaran teks. Tidak ada teks fungsional di bawah 11-12pt.
- Jangan menaruh tabel lebar atau sidebar desktop di ponsel. Gunakan list, card, segmented control, bottom sheet.

**State dan data**

- App lifecycle: saat kembali dari background, data/posisi tetap benar; form yang belum selesai tidak hilang tanpa alasan.
- Offline/lambat adalah kondisi normal: tampilkan data lokal bila ada, tandai perubahan yang belum tersinkron, sediakan retry, jangan blank screen.
- Loading memakai skeleton/spinner yang sesuai pola platform, bukan menunggu tanpa umpan balik.
- Simpan data di SQLite/AsyncStorage/SharedPreferences/penyimpanan file sesuai kebutuhan; token sensitif di Keychain/Keystore/SecureStore, bukan teks biasa.
- Izin perangkat (kamera, lokasi, notifikasi, kontak) diminta saat benar-benar dibutuhkan, dengan penjelasan singkat sebelum dialog sistem. Tangani penolakan dengan baik.

**Input, gerak, dan aksesibilitas**

- Tidak ada fungsi yang hanya bisa hover. State tekan terlihat.
- Gestur kustom boleh, tapi harus ada alternatif yang terlihat; jangan bentrok dengan gestur sistem.
- Hormati Reduce Motion (iOS) dan animator duration/remove animations (Android). Transisi halaman mengikuti pola platform.
- Label aksesibilitas/semantics untuk ikon dan kontrol, urutan fokus/pembaca layar benar (TalkBack/VoiceOver), kontras cukup.
- Keyboard eksternal dan tombol back tidak boleh membuat app tidak bisa dipakai.

**Slop khas mobile**

- Web yang diperkecil menjadi app: font kecil, hover-only, tombol rapat, scroll horizontal.
- Bottom tab dekoratif yang tidak berpindah layar; menu berisi fitur kosong.
- Mengabaikan notch/safe area, tombol back Android, atau gesture kembali.
- Campur aduk komponen iOS dan Android tanpa alasan; ikon emoji; gradien dan glow di mana-mana.
- Meminta semua izin di awal pembukaan tanpa konteks.

**Verifikasi**

```bash
# Flutter
flutter analyze && flutter test && flutter build apk --debug

# React Native / Expo
npx tsc --noEmit && npx expo start   # atau npx react-native run-android / run-ios

# Native Android / iOS
./gradlew assembleDebug               # Android
xcodebuild -scheme App -destination 'generic/platform=iOS Simulator' build
```

Jika emulator/perangkat tidak tersedia, minimal jalankan analyze/test/build dan katakan bagian runtime yang belum terverifikasi.

## Desktop (Electron, Tauri, native Windows/macOS/Linux)

**Window dan navigasi**

- App berjalan di window yang bisa di-resize dengan ukuran minimum yang masuk akal; layout tetap berguna dari ukuran minimum sampai layar besar (sidebar bisa collapse, pane bisa menyesuaikan).
- Ingat ukuran dan posisi window bila platform mengizinkan; buka di posisi yang wajar.
- Navigasi memakai sidebar, top bar, atau split view yang sesuai kepadatan desktop. Jangan memakai bottom tab bar mobile di window desktop.
- Jika memakai custom title bar, tombol minimize/maximize/close, drag area, dan perilaku double-click tetap benar di tiap OS.

**Menu, shortcut, dan keyboard**

- Sediakan menu aplikasi yang wajar (File/Edit/View/Window/Help, disesuaikan OS) berisi aksi nyata; jangan menu hiasan.
- Shortcut mengikuti konvensi: `Ctrl/Cmd+S` simpan, `Ctrl/Cmd+Z` undo, `Ctrl/Cmd+F` cari, `Ctrl/Cmd+,` pengaturan, `Esc` tutup/batal. Tampilkan shortcut di tooltip/menu.
- Semua alur utama bisa diselesaikan dengan keyboard: fokus terlihat, urutan tab wajar, tidak ada focus trap liar.
- Hover state dan cursor yang tepat untuk elemen interaktif; area klik sesuai kepadatan desktop (baris 28-36px, kontrol 32-36px).

**Perilaku desktop**

- Dialog file native untuk buka/simpan/ekspor; drag & drop file bila relevan dan aman.
- Auto-save atau draft untuk pekerjaan panjang; konfirmasi hanya untuk perubahan yang benar-benar berisiko.
- Sistem notifikasi/tray hanya bila berguna dan tidak memaksa.
- Update aplikasi tidak boleh mengganggu pekerjaan; beri tahu dengan tenang.

**Data dan keamanan**

- Simpan data lokal di file/DB aplikasi atau penyimpanan aman platform (Keychain, Credential Manager, libsecret). Jangan menaruh secret di kode atau file konfigurasi biasa.
- Electron: `contextIsolation: true`, `nodeIntegration: false`, preload API minimal, validasi IPC, CSP ketat. Tauri: aktifkan hanya capability/permission yang dibutuhkan, validasi command.
- Validasi input di proses yang berwenang; jangan mengeksekusi shell/command dari input user tanpa sanitasi.
- Tangani jaringan putus dan mode offline dengan jelas.

**Slop khas desktop**

- Hanya halaman web dibungkus window: tanpa menu, shortcut, state window, atau dialog file.
- Layout mobile (bottom nav, tombol raksasa, satu kolom sempit) dipaksa di layar lebar.
- Window tidak bisa di-resize atau layout rusak di ukuran minimum.
- Mengabaikan keyboard, fokus tidak terlihat, shortcut bentrok dengan OS.
- Izin Electron/Tauri berlebihan (akses penuh tanpa alasan).

**Verifikasi**

```bash
# Tauri
cargo check && npm run tauri build     # atau npm run tauri dev

# Electron
npm run lint && npm run build && npm start   # sesuaikan dengan script proyek

# Native
# gunakan build tool platform (cmake/msbuild/xcodebuild/gradle) sesuai toolkit
```

Jalankan window, resize ke ukuran minimum dan lebar, uji alur utama pakai keyboard saja, restart untuk memastikan data dan window state benar.

## Strategi lintas platform

- **Token dan identitas visual** boleh dibagi lewat satu sumber (CSS variables, Tailwind config, theme Dart, theme React Native, token JSON). **Komponen navigasi** mengikuti platform: tab bar di ponsel, sidebar/menu bar di desktop, header/URL di web.
- Jangan memaksakan komponen yang sama persis di semua platform bila perilakunya melawan kebiasaan user. Arah produk tampil di warna, tipe, ikon, bentuk, dan detail; perilaku mengikuti platform.
- Tulis logika bisnis dan lapisan data sekali, pisahkan dari layer presentasi platform.
- Uji setiap target yang kamu klaim didukung. Kalau hanya sempat menguji web, jangan mengklaim build mobile/desktop sudah terverifikasi.
- Untuk semua platform, prinsip UX di `references/ux.md` tetap berlaku: primary flow, state matrix, form manusiawi, undo/konfirmasi, microcopy jelas.
