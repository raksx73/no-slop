# Token awal

Nilai di sini titik mulai, bukan gaya wajib. Geser sesuai arah produk. Kalau proyek sudah punya sistem desain yang layak, pertahankan nilainya dan perbaiki pemakaiannya.

Token di bawah ditulis dalam px untuk web; di mobile/desktop pakai nilai setara dalam dp/pt. Starter CSS di akhir file adalah contoh implementasi web — petakan token yang sama ke theme Flutter (`ThemeData`), React Native, atau design token desktop. Panduan perilaku per platform ada di [platforms.md](platforms.md).

## Spacing

Skala: `4 8 12 16 20 24 32 40 48 64 80 96 128`

- Di dalam kontrol: 4-12
- Antar item terkait (baris list): 2-8
- Antar grup (label ke daftar, antar card): 12-24
- Antar seksi: 32-64; seksi landing page: 80-128
- Tinggi baris: 32 kompak, 36 default, 40-44 sentuh
- Hero desktop: 96-128 dari navigasi ke headline; mobile: 48-64

## Layout app

- Sidebar 240-280px; konten fluid, padding halaman 24-32, maksimum 1440-1600px
- Top bar / page header 56-64px
- Baris navigasi 32-36px, gap 2-4px, label seksi 24 di atas dan 8 di bawah
- Chart utama minimal 2/3 lebar konten, tinggi 280-360px; blok data pendamping berupa list atau tabel
- Touch target mobile minimal 40-44px

## Neutral ramp

Pilih satu keluarga lalu pakai konsisten. Untuk app/dashboard, pakai graphite atau ramp abu-abu netral; tint dunia muncul di accent, chart, dan momen. Landing page boleh lebih ber-tint.

### Dark

| Peran | Graphite | Warm | Ink |
| --- | --- | --- | --- |
| Sidebar / surface terdalam | `#0d0d0f` | `#12100d` | `#070a10` |
| Background halaman | `#111113` | `#17140f` | `#0b0f17` |
| Card / surface | `#18181b` | `#1e1a15` | `#111722` |
| Raised / active / input | `#232327` | `#29241d` | `#1a2230` |
| Teks primary | `#f0f0f2` | `#f1ebe0` | `#eef2f7` |
| Teks secondary | `#a6a6ae` | `#b3aa9c` | `#a5afbe` |
| Teks muted / ikon | `#8b8b94` | `#978e80` | `#8792a3` |
| Hairline | primary 8% | primary 8% | primary 8% |

### Light

| Peran | Graphite | Warm | Ink |
| --- | --- | --- | --- |
| Background halaman | `#f7f7f8` | `#f6f2ea` | `#f2f5f9` |
| Card / surface | `#ffffff` | `#fdfbf6` | `#ffffff` |
| Raised / active / input | `#eeeef0` | `#ede6d9` | `#e6ecf3` |
| Teks primary | `#161618` | `#211c15` | `#101826` |
| Teks secondary | `#52525b` | `#5d5447` | `#48566a` |
| Teks muted / ikon | `#6b6b74` | `#786e5f` | `#647186` |
| Hairline | primary 8% | primary 8% | primary 8% |

Muted hanya untuk meta dan caption, tetap jaga kontras sekitar 4.5:1 terhadap surface-nya. Body memakai primary atau secondary.

Warna semantik yang menyatu dengan palet:

| Semantik | Dark | Light |
| --- | --- | --- |
| Positif | `#3fbf8a` | `#15803d` |
| Negatif | `#f2555a` | `#dc2626` |
| Warning | `#e0a43a` | `#b45309` |

## Accent

- Pertahankan warna brand asli bila ada. Gradien ungu-biru bukan warna brand kecuali user menyatakannya.
- Tanpa brand, ambil dari dunia: hangat → amber/ember/coral (`#c2410c`, `#b45309`, `#be4b3a`); dingin/teknis → cobalt/teal/sky (`#2563eb`, `#0f766e`, `#0369a1`); alami → moss/sage (`#4d7c0f`, `#3f6f5b`).
- Hindari keluarga ungu-biru kecuali brand memang ungu.
- Teks di atas accent harus >= 4.5:1. Kalau tidak, gelapkan accent atau pakai teks gelap.
- Accent mengisi hanya sebagian kecil layar: primary action, selection, satu angka penting. Di dark theme, tombol primary boleh off-white dari ramp dengan teks gelap dan accent hidup di tempat kecil.

## Tipe

| Peran | Ukuran | Line height | Weight |
| --- | --- | --- | --- |
| Meta, label kecil, count | 12 | 16 | 400 (mono boleh) |
| Caption, teks sekunder | 13-14 | 20 | 400 |
| Body, item nav | 14-15 | 20-22 | 400-500 |
| Wordmark logo | 16-18 | 1 | 500-600 |
| Subhead hero | 18-20 | 28-30 | 400, secondary, maks ~36rem |
| Angka card | 28-32 | 1 | 500, tabular |
| Judul halaman | 28-36 | 1.15 | 400-500 |
| Headline hero | 56-72 desktop, 36-44 mobile | 1.02-1.08 | 400-500 |

Letter spacing 0 di bawah 16px; teks kecil muted boleh +0.01em. Display 40px+ boleh -0.02em, 56px+ boleh -0.03em. Jangan negative tracking di teks kecil.

Pasangan family yang aman (semua gratis):

| Karakter | UI | Partner opsional |
| --- | --- | --- |
| Presisi, teknis, tenang | Geist, Inter, IBM Plex Sans | Geist Mono, IBM Plex Mono, JetBrains Mono |
| Hangat, ramah, manusiawi | Instrument Sans, DM Sans, Figtree | Instrument Serif / Newsreader untuk headline besar |
| Editorial, sastrawi, crafted | Inter / Instrument Sans | Newsreader, Instrument Serif, Fraunces untuk headline |
| Playful, berani | Space Grotesk, Bricolage Grotesque | mono untuk label kecil |

Display serif hanya untuk headline besar, tidak untuk label atau tombol. Untuk RTL/CJK, pakai family yang memang digambar untuk skrip tersebut dan set `dir`/`lang`.

## Radius

| Elemen | Radius |
| --- | --- |
| Keycap, tag, tombol kecil | 4-6 |
| Baris, input, tombol | 8-10 |
| Card | 12-16 |
| Panel / window | 14-20 |

Radius dalam = radius luar − padding, minimal 4. Contoh: card radius 16 dengan padding 8 berisi item radius 8.

## Ikon, border, bayangan

- Lucide (atau set proyek): 16/18px, stroke 1.5, warna muted/secondary, gap 8-10px ke label.
- Border: hairline 1px, primary text 8-10% opacity.
- Shadow light theme: netral, lembut, kecil, misalnya `0 1px 2px rgba(0,0,0,0.06), 0 4px 12px rgba(0,0,0,0.04)`.
- Shadow dark theme: utamakan step surface + hairline. `inset 0 1px 0 rgba(255,255,255,0.10)` untuk highlight atas pada tombol/active row.

## Motion

- Easing: `cubic-bezier(0.2, 0, 0, 1)`
- Durasi: 120ms feedback, 160ms hover, 220ms masuk, 320ms elemen besar masuk
- Hanya transisi properti yang murah dan disebut eksplisit
- `prefers-reduced-motion: reduce` mematikan transform/animasi non-esensial

## Starter CSS (graphite, dark default)

```css
:root {
  color-scheme: light dark;

  --bg: #f7f7f8;
  --surface: #ffffff;
  --raised: #eeeef0;
  --text: #161618;
  --text-secondary: #52525b;
  --text-muted: #6b6b74;
  --hairline: rgb(22 22 24 / 0.09);
  --accent: #2563eb;
  --on-accent: #ffffff;
  --positive: #15803d;
  --negative: #dc2626;

  --space-1: 4px;
  --space-2: 8px;
  --space-3: 12px;
  --space-4: 16px;
  --space-5: 20px;
  --space-6: 24px;
  --space-8: 32px;
  --space-10: 40px;
  --space-12: 48px;
  --space-16: 64px;
  --space-20: 80px;
  --space-24: 96px;

  --radius-sm: 6px;
  --radius-control: 10px;
  --radius-card: 14px;
  --radius-panel: 18px;

  --font-sans: "Geist", "Inter", system-ui, sans-serif;
  --font-mono: "Geist Mono", ui-monospace, monospace;

  --ease-out: cubic-bezier(0.2, 0, 0, 1);
  --dur-fast: 120ms;
  --dur-enter: 220ms;
}

@media (prefers-color-scheme: dark) {
  :root {
    --bg: #111113;
    --surface: #18181b;
    --raised: #232327;
    --text: #f0f0f2;
    --text-secondary: #a6a6ae;
    --text-muted: #8b8b94;
    --hairline: rgb(240 240 242 / 0.09);
    --accent: #6b9bff;
    --on-accent: #0b1220;
    --positive: #3fbf8a;
    --negative: #f2555a;
  }
}

@media (prefers-reduced-motion: reduce) {
  *, *::before, *::after {
    animation-duration: 0.01ms !important;
    animation-iteration-count: 1 !important;
    transition-duration: 0.01ms !important;
    scroll-behavior: auto !important;
  }
}
```
