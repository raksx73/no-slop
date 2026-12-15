# Pola: slop vs benar

Contoh konkret untuk hal-hal yang paling sering salah. Contoh kode di bawah memakai web/React/Tailwind; prinsipnya berlaku sama di React Native, Flutter, Electron, Tauri, dan toolkit native. Untuk detail per platform, baca [platforms.md](platforms.md).

## 1. Hero landing page

**Slop**

```html
<section class="min-h-screen flex flex-col items-center justify-center text-center bg-gradient-to-br from-purple-600 via-indigo-500 to-blue-500">
  <div class="absolute w-96 h-96 bg-purple-500 rounded-full blur-3xl opacity-50"></div>
  <span class="badge">🚀 New: AI-powered!</span>
  <h1 class="text-6xl font-extrabold bg-gradient-to-r from-white to-purple-200 bg-clip-text text-transparent">
    Supercharge Your Workflow ✨
  </h1>
  <p class="text-purple-100">Seamlessly unlock the power of AI to revolutionize everything.</p>
  <button class="px-8 py-4 rounded-full bg-white text-purple-600 font-bold shadow-2xl">Get Started →</button>
</section>
```

Masalah: gradien, glow, blob, emoji, copy hype tanpa isi, CTA generik, tidak ada produk yang ditunjukkan.

**Benar**

```html
<header class="nav">
  <a class="wordmark" href="/">Nama Produk</a>
  <nav>…link nyata…</nav>
  <a class="text-link" href="/login">Masuk</a>
  <a class="button button-primary" href="/signup">Coba gratis</a>
</header>

<section class="hero">
  <div class="hero-copy">
    <h1>Catatan operasional yang siap dipakai besok pagi</h1>
    <p>Ubah log shift malam jadi ringkasan terstruktur. Tetap di komputer Anda, tanpa perintah manual.</p>
    <a class="button button-primary">Mulai mencatat</a>
    <a class="button button-secondary">Lihat contoh laporan</a>
  </div>
  <figure class="hero-preview"><!-- preview produk nyata, data masuk akal --></figure>
</section>
```

- Satu scene atau split asimetris; ruang kosong untuk teks memang disengaja.
- Copy menyebut produk, untuk siapa, dan hasilnya. Tanpa kata yang bisa dipakai produk apa pun.
- Satu primary + maksimal satu secondary action; tidak ada pill header mengambang yang tidak perlu.
- Hero mengisi viewport tanpa pita kosong; preview produk boleh naik dari tepi bawah.

## 2. Copy

| Slop | Ganti dengan |
| --- | --- |
| `Welcome back, John! 👋` | `Oktober 2026` atau nama halaman |
| `Supercharge your workflow` | `Otomatiskan laporan shift mingguan` |
| `Get Started` / `Submit` | `Buat akun` / `Simpan perubahan` |
| `Seamlessly integrate with your tools` | `Impor dari CSV atau hubungkan ke Slack` |
| `Loved by 10,000+ teams` (tanpa bukti) | Hapus, atau ganti dengan fakta yang dikonfirmasi user |
| `No data found.` | `Belum ada laporan. Laporan pertama muncul setelah shift selesai.` + tombol aksi |
| `Error!` | `Email belum valid. Contoh: nama@domain.id` |
| `[Nama Klien]`, `$123,456` | `Maya Kusuma`, `Rp 248.500` |

Aturan cepat:

- Tanpa tanda seru; tanpa titik di akhir label pendek.
- Sentence case: `Pengeluaran bulan ini`, bukan `PENGELUARAN BULAN INI`.
- Perubahan angka selalu punya pembanding: `+12% vs bulan lalu`.
- Setiap halaman punya judul yang menyebut konteksnya, bukan basa-basi.

## 3. Stat card

**Slop**: ikon ungu dalam lingkaran, label uppercase kecil, angka `$123,456`, sparkline hiasan, badge `+24% 🚀`, shadow menyala.

**Benar**

```html
<article class="stat">
  <h2 class="stat-label">Pendapatan bulan ini</h2>
  <p class="stat-value">Rp 248.500</p>
  <p class="stat-change stat-change--positive">+12% vs September</p>
</article>
```

- Label, angka besar (`tabular-nums`), pembanding. Tidak ada sparkline, ikon dekoratif, atau mini bar.
- Angka dan label sejajar dengan card lain di barisnya.
- Kalau kartu perlu objek nyata (misalnya kartu kredit di samping total pengeluaran), bangun objeknya di kode dengan material dan bayangan netral.

## 4. Chart

- Pilih bentuk dari jenis data: tren → line, perbandingan → bar, proporsi → stacked bar atau daftar berbar, target → progress bar.
- Satu chart utama jelas paling besar. Chart kedua seukuran menandakan belum ada prioritas.
- Satu accent untuk hal yang diceritakan; seri lain memakai step neutral. Warna pelangi hanya jika seri memang harus dibedakan dan tetap ada satu yang memimpin.
- Label sumbu muted, mono, tidak uppercase; grid tipis; tanpa glow.
- Data harus bercerita (naik-turun wajar, total cocok dengan stat card), bukan noise acak.

## 5. Emoji → ikon

**Slop**: `⚡ Cepat`, `🔒 Aman`, `📈 Analitik` dengan warna berbeda-beda.

**Benar**: ikon lucide 16/18px stroke 1.5, warna secondary/muted, dalam kotak selebar sama, gap 8-10px ke label.

```tsx
import { Zap, Lock, ChartLine } from "lucide-react";

const items = [
  { icon: Zap, label: "Sinkronisasi langsung" },
  { icon: Lock, label: "Data tersimpan lokal" },
  { icon: ChartLine, label: "Riwayat 90 hari" },
];

<ul className="feature-list">
  {items.map(({ icon: Icon, label }) => (
    <li key={label}>
      <Icon aria-hidden="true" size={18} strokeWidth={1.5} />
      <span>{label}</span>
    </li>
  ))}
</ul>
```

## 6. Form dan aksi async

Setiap aksi butuh state yang jujur.

```tsx
async function handleSubmit(e: FormEvent) {
  e.preventDefault();
  const errors = validate(form);
  if (Object.keys(errors).length > 0) {
    setErrors(errors);
    return;
  }
  setStatus("saving");
  try {
    await saveReport(form);
    setStatus("saved");
  } catch {
    setStatus("error");
  }
}
```

- Validasi menampilkan pesan di dekat field, bukan hanya `alert()`.
- Tombol disabled saat menyimpan dan teksnya berubah (`Menyimpan…`), bukan spinner liar di seluruh halaman.
- Error menjelaskan apa yang bisa dilakukan user.
- Skeleton mengikuti bentuk konten (baris, card), bukan kotak abu-abu generik di mana-mana.
- Setelah sukses, state UI benar-benar mencerminkan data baru (list bertambah, angka berubah), dan tersimpan bila halaman dimuat ulang.

## 7. Motion

**Slop**

```html
<div class="transition-all duration-500 hover:scale-105 animate-pulse">
```

**Benar**

```html
<div class="transition-colors duration-150 hover:bg-[--raised]">
```

- Sebut properti yang bertransisi; jangan `transition-all`.
- Hapus `animate-pulse`/`animate-ping` dari benda yang tidak live; shimmer dan parallax dekoratif dihapus.
- Press feedback cukup perubahan warna atau skala sangat kecil (0.98-0.99) dalam 120ms.
- Satu easing dan sedikit durasi di seluruh aplikasi.
- Hormati `prefers-reduced-motion`.

## 8. Tombol dan link mati

**Slop**

```html
<button>Ekspor</button> <!-- tidak melakukan apa-apa -->
<a href="#">Pelajari lebih lanjut</a>
<input placeholder="Ketik di sini..." /> <!-- tanpa label -->
```

**Benar**: tombol menjalankan aksi nyata (unduh file, buka dialog, pindah halaman), link menuju tujuan nyata, setiap input punya `<label>` atau `aria-label` yang terlihat/terhubung, dan fitur yang belum ada tidak ditampilkan seolah jadi.

## 9. Kode: bau yang perlu dicek

- Abstraksi atau folder berlapis untuk satu fitur kecil; file raksasa berisi semuanya dalam satu komponen.
- `any`, type assertion paksa, `@ts-ignore` tanpa alasan.
- Dependensi terpasang tapi tidak dipakai, atau dua library untuk hal yang sama.
- `console.log`, `TODO`, kode ter-comment, import mati, file sisa template.
- Data yang di-hardcode di JSX lalu berpura-pura jadi backend; atau state yang hilang saat reload padahal UI menjanjikan penyimpanan.
- `localStorage.setItem` tanpa try/catch untuk data yang bisa gagal di-parse.
- Secret, token, atau URL internal di kode client.
- `dangerouslySetInnerHTML` / `v-html` untuk input user tanpa sanitasi.
- Gambar tanpa `width`/`height` atau `aspect-ratio` sehingga layout bergeser.
- Fetch tanpa penanganan error/loading; error mentah server ditampilkan ke user.

## 10. Perintah verifikasi cepat

Sesuaikan dengan pola file proyek. Cari sisa slop sebelum menyerahkan:

```bash
rg -n "transition-all|animate-pulse|animate-ping|hover:scale|bg-clip-text|gradient" src
rg -n "Lorem|John Doe|example\\.com|123,456|\\[.*\\]" src
rg -n "TODO|FIXME|console\\.log|@ts-ignore|\\bany\\b" src
rg -n "href=\"#\"|placeholder=\"Ketik" src
rg -n "Welcome back|Get Started|Supercharge|Unlock|Seamless" src
```

Temuan tidak selalu harus dihapus (misalnya `placeholder` yang sah, gradient netral tipis di dalam satu hue), tapi setiap temuan harus punya alasan yang bisa dijelaskan.

## 11. Uji tampilan dan alur (sesuai platform)

Web:

1. Jalankan dev server.
2. Ambil screenshot di lebar 1440, 768, dan 390px.
3. Periksa: pita kosong mati, teks terpotong, elemen tumpang tindih, kontras rendah, tombol tidak sejajar, preview yang terbaca di mobile.
4. Klik alur utama dan cek console bersih.

Mobile/desktop:

1. Jalankan di emulator/perangkat atau window desktop; kalau tidak tersedia, jalankan analyze/test/build dan catat yang belum terverifikasi.
2. Mobile: cek safe area, back gesture/tombol back, ukuran 360-430dp dan tablet, keyboard menutupi input atau tidak. Desktop: resize ke ukuran minimum dan lebar, cek menu/shortcut dan state window setelah restart.
3. Jalankan alur utama dan periksa log runtime.

Ulangi perbaikan sampai lolos checklist di `SKILL.md`.

## 12. Mobile dan desktop: slop yang sering lolos

- **Mobile sebagai web mini** — font kecil, tombol rapat, hover-only, tabel lebar, bottom tab yang tidak berpindah layar. Ganti dengan list/detail, komponen native, target sentuh 44-48dp, safe area, dan navigation stack.
- **Desktop sebagai web dalam kotak** — tanpa menu, shortcut, dialog file, atau state window. Perlakukan sebagai app desktop: window bisa di-resize, `Ctrl/Cmd+S`/`Z`/`F` bekerja, ukuran/posisi diingat.
- **Semua platform identik** — bottom tab bar dipaksa di desktop atau sidebar desktop di ponsel. Identitas visual sama, tetapi pola navigasi dan input mengikuti platform.
- **Data hilang saat app ditutup/di-refresh** — simpan draft dan data di penyimpanan platform yang tepat; token sensitif di penyimpanan aman, bukan teks biasa.
- **Izin dan perilaku native diabaikan** — minta izin saat dibutuhkan dengan alasan, tangani penolakan, dan hormati pengaturan kurangi gerakan.
