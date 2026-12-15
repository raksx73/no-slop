# crafted-app

Skill untuk bikin website dan aplikasi (web, mobile, desktop) yang hasilnya kerasa dirancang manusia, bukan template AI.

Sebelum ngoding, agent diajak mikir dulu: produknya apa, siapa yang pakai, alur paling gampangnya gimana, sampai token desain dan isi tiap layar. Jadi nggak ada lagi gradien ungu-biru, emoji di judul, copy hype, atau tombol yang nggak ngapa-ngapain. Hasilnya: tampilan rapi, UX jalan, copy masuk akal, dan kode yang benar-benar selesai.

## Isi

| File | Fungsi |
| --- | --- |
| `SKILL.md` | Alur kerja utama, daftar terlarang, checklist akhir, dan format laporan |
| `references/ux.md` | Kanvas UX, primary flow, arsitektur informasi, state matrix, form, undo/konfirmasi, microcopy, dan skenario verifikasi |
| `references/platforms.md` | Panduan per platform: web, mobile (iOS/Android, React Native, Flutter, native), desktop (Electron, Tauri, native) |
| `references/tokens.md` | Nilai awal spacing, neutral ramp, accent, tipografi, radius, motion, dan starter CSS |
| `references/patterns.md` | Contoh konkret slop vs benar: hero, copy, stat card, chart, form, motion, kode, dan perintah verifikasi |

## Instalasi

Formatnya standar Agent Skills (`SKILL.md` + frontmatter), jadi bisa dipakai di opencode maupun tool lain yang mendukungnya. Clone repo ini ke folder skill dengan nama `crafted-app`.

**opencode — global (semua proyek):**

```powershell
git clone https://github.com/Rakha335/crafted-app.git "$HOME\.config\opencode\skills\crafted-app"
```

**opencode — per proyek:**

```powershell
git clone https://github.com/Rakha335/crafted-app.git ".opencode\skills\crafted-app"
```

**Claude Code / agent lain:** taruh di `~/.claude/skills/crafted-app` atau `~/.agents/skills/crafted-app`.

**Folder custom:** daftarkan lokasinya di `opencode.json`:

```json
{
  "skills": {
    "paths": ["D:/skills"]
  }
}
```

Setelah menambah atau mengubah skill, restart opencode/tool terkait agar ter-load. Untuk menyalin isi repo yang sudah ada, cukup copy `SKILL.md` dan folder `references/`.

## Lisensi

MIT
