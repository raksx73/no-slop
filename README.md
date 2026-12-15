# crafted-ui

Agent Skill untuk membangun website, landing page, dashboard, dan aplikasi web dari nol yang terasa dirancang manusia, bukan AI slop.

Skill ini mengganti kebiasaan template AI (gradien ungu-biru, emoji sebagai ikon, copy hype, mock data palsu, layout seragam, tombol mati) dengan alur kerja yang punya alasan: arah produk, UX dan alur pengguna, token desain, copy, layout, visual, state, dan kode yang benar-benar selesai.

## Isi

| File | Fungsi |
| --- | --- |
| `SKILL.md` | Alur kerja utama, daftar terlarang, checklist akhir, dan format laporan |
| `references/ux.md` | Kanvas UX, primary flow, arsitektur informasi, state matrix, form, undo/konfirmasi, microcopy, dan skenario verifikasi |
| `references/tokens.md` | Nilai awal spacing, neutral ramp, accent, tipografi, radius, motion, dan starter CSS |
| `references/patterns.md` | Contoh konkret slop vs benar: hero, copy, stat card, chart, form, motion, kode, dan perintah verifikasi |

## Instalasi

Formatnya standar Agent Skills (`SKILL.md` + frontmatter), jadi bisa dipakai di opencode maupun tool lain yang mendukungnya. Clone repo ini ke folder skill dengan nama `crafted-ui`.

**opencode — global (semua proyek):**

```powershell
git clone https://github.com/Rakha335/crafted-ui.git "$HOME\.config\opencode\skills\crafted-ui"
```

**opencode — per proyek:**

```powershell
git clone https://github.com/Rakha335/crafted-ui.git ".opencode\skills\crafted-ui"
```

**Claude Code / agent lain:** taruh di `~/.claude/skills/crafted-ui` atau `~/.agents/skills/crafted-ui`.

**Folder custom:** daftarkan lokasinya di `opencode.json`:

```json
{
  "skills": {
    "paths": ["D:/skills"]
  }
}
```

Setelah menambah atau mengubah skill, restart opencode/tool terkait agar ter-load. Untuk menyalin isi repo yang sudah ada, cukup copy `SKILL.md` dan folder `references/`.

## Pemakaian

Skill aktif otomatis saat kamu meminta pembuatan UI dari nol, misalnya:

- "Buat landing page untuk aplikasi kasir UMKM"
- "Bikin dashboard monitoring server pakai Next.js"
- "Scaffold aplikasi todo dengan React dan simpan datanya di localStorage"
- "Buat halaman pengaturan akun untuk web app ini"

Skill juga bisa dipanggil eksplisit lewat nama `crafted-ui`.

### Yang dikerjakan

1. **Baca konteks dan stack** — ikuti framework, library, dan pola proyek yang sudah ada; jangan tambah dependensi yang tidak perlu.
2. **Tentukan arah** — lima baris: produk, karakter, dunia, momen, signature.
3. **Rancang UX** — satu pengguna, satu pekerjaan utama, primary flow terpendek, arsitektur informasi, state matrix, dan form yang manusiawi.
4. **Tetapkan token** — spacing 4px, satu neutral ramp, tiga peran teks, satu accent, tipe dan motion terbatas.
5. **Tulis copy dan konten** — spesifik, tanpa hype, tanpa greeting palsu, mock data masuk akal.
6. **Susun layout** — proporsi app nyata, hero landing yang utuh, chart sesuai data, state lengkap, responsif 390/768/1440px.
7. **Visual dan kode** — visual yang menjelaskan produk, interaksi nyata, aksesibel, tanpa kode mati atau fitur palsu.
8. **Verifikasi** — typecheck, lint, build, test, jalankan skenario UX di browser, lalu checklist akhir.

Untuk merombak layar lama yang sudah terlanjur slop, gunakan skill pendamping `unslop` (kalau tersedia di environment-mu). Kalau tidak ada, abaikan baris rujukan tersebut.

## Lisensi

MIT
