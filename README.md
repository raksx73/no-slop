# handcrafted

Agent Skill untuk membangun website, aplikasi web, aplikasi mobile, dan aplikasi desktop dari nol yang terasa dirancang manusia, bukan AI slop.

Skill ini mengganti kebiasaan template AI (gradien ungu-biru, emoji sebagai ikon, copy hype, mock data palsu, layout seragam, tombol mati) dengan alur kerja yang punya alasan: arah produk, UX dan alur pengguna, token desain, copy, layout sesuai platform, visual, state, dan kode yang benar-benar selesai.

## Isi

| File | Fungsi |
| --- | --- |
| `SKILL.md` | Alur kerja utama, daftar terlarang, checklist akhir, dan format laporan |
| `references/slop-signs.md` | Daftar lengkap tanda slop (visual, copy, UX, kode, platform, aksesibilitas) dan prosedur audit wajib |
| `references/ux.md` | Kanvas UX, primary flow, arsitektur informasi, state matrix, form, undo/konfirmasi, microcopy, dan skenario verifikasi |
| `references/platforms.md` | Panduan per platform: web, mobile (iOS/Android, React Native, Flutter, native), desktop (Electron, Tauri, native) |
| `references/tokens.md` | Nilai awal spacing, neutral ramp, accent, tipografi, radius, motion, dan starter CSS |
| `references/patterns.md` | Contoh konkret slop vs benar: copy, kartu statistik, chart, form, motion, kode, dan perintah verifikasi |

## Instalasi

Formatnya standar Agent Skills (`SKILL.md` + frontmatter), jadi bisa dipakai di opencode maupun tool lain yang mendukungnya. Clone repo ini ke folder skill dengan nama `handcrafted`.

**opencode — global (semua proyek):**

```powershell
git clone https://github.com/raksx73/handcrafted.git "$HOME\.config\opencode\skills\handcrafted"
```

**opencode — per proyek:**

```powershell
git clone https://github.com/raksx73/handcrafted.git ".opencode\skills\handcrafted"
```

**Claude Code / agent lain:** taruh di `~/.claude/skills/handcrafted` atau `~/.agents/skills/handcrafted`.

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
