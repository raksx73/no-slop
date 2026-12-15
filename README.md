# no-ai-slop

Agent Skill untuk membangun website, landing page, dashboard, dan aplikasi web dari nol yang terasa dirancang manusia, bukan AI slop.

Skill ini mengganti kebiasaan template AI (gradien ungu-biru, emoji sebagai ikon, copy hype, mock data palsu, layout seragam, tombol mati) dengan alur kerja yang punya alasan: arah produk, token desain, copy, layout, visual, state, dan kode yang benar-benar selesai.

## Isi

| File | Fungsi |
| --- | --- |
| `SKILL.md` | Alur kerja utama, daftar terlarang, checklist akhir, dan format laporan |
| `references/tokens.md` | Nilai awal spacing, neutral ramp, accent, tipografi, radius, motion, dan starter CSS |
| `references/patterns.md` | Contoh konkret slop vs benar: hero, copy, stat card, chart, form, motion, kode, dan perintah verifikasi |

## Instalasi

Formatnya standar Agent Skills (`SKILL.md` + frontmatter), jadi bisa dipakai di opencode maupun tool lain yang mendukungnya. Clone repo ini ke folder skill dengan nama `no-ai-slop`.

**opencode — global (semua proyek):**

```powershell
git clone https://github.com/Rakha335/no-ai-slop.git "$HOME\.config\opencode\skills\no-ai-slop"
```

**opencode — per proyek:**

```powershell
git clone https://github.com/Rakha335/no-ai-slop.git ".opencode\skills\no-ai-slop"
```

**Claude Code / agent lain:** taruh di `~/.claude/skills/no-ai-slop` atau `~/.agents/skills/no-ai-slop`.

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

Skill juga bisa dipanggil eksplisit lewat nama `no-ai-slop`.

### Yang dikerjakan

1. **Baca konteks dan stack** — ikuti framework, library, dan pola proyek yang sudah ada; jangan tambah dependensi yang tidak perlu.
2. **Tentukan arah** — lima baris: produk, karakter, dunia, momen, signature.
3. **Tetapkan token** — spacing 4px, satu neutral ramp, tiga peran teks, satu accent, tipe dan motion terbatas.
4. **Tulis copy dan konten** — spesifik, tanpa hype, tanpa greeting palsu, mock data masuk akal.
5. **Susun layout** — proporsi app nyata, hero Landing yang utuh, chart sesuai data, state lengkap, responsif 390/768/1440px.
6. **Visual dan kode** — visual yang menjelaskan produk, interaksi nyata, aksesibel, tanpa kode mati atau fitur palsu.
7. **Verifikasi** — typecheck, lint, build, test, cek browser, lalu checklist akhir.

Untuk merombak layar lama yang sudah terlanjur slop, gunakan skill pendamping `unslop` (kalau tersedia di environment-mu). Kalau tidak ada, abaikan baris rujukan tersebut.

## Lisensi

MIT
