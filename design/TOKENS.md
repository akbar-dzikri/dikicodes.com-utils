# Design Tokens

> Core tokens that power the dikicodes.com aesthetic. Colors, Spacings, Backgrounds, and Textures.

---

## 2. Color Tokens

Definisikan semua warna sebagai CSS custom properties. **Jangan hard-code warna di mana pun.**

### CSS Custom Properties

```css
/* globals.css atau base layer */
:root {
  --bg: #0a0a0a; /* Background utama */
  --surface: #111111; /* Surface di atas bg — card, hover state */
  --border: rgba(255, 255, 255, 0.08); /* Border subtle */
  --white: #ffffff; /* Putih murni — elemen paling prominent */
  --muted: rgba(
    255,
    255,
    255,
    0.45
  ); /* Teks secondary — minimum 0.45 untuk WCAG AA */
  --accent: #e8e8e8; /* Off-white untuk heading utama */
  --mono-bg: rgba(255, 255, 255, 0.06); /* Background inline code / tech tag */
  --mono-line: rgba(255, 255, 255, 0.25); /* Underline dekoratif monospace */
}
```

> **Catatan A11y:** `--muted` dinaikkan ke `0.45` (dari `0.35`) sebagai minimum aman untuk teks yang perlu dibaca. Nilai `0.35` boleh dipakai untuk elemen **dekoratif saja** (garis, ikon background, dsb).

### Tailwind Config

```js
// tailwind.config.js
module.exports = {
  theme: {
    extend: {
      colors: {
        bg: "var(--bg)",
        surface: "var(--surface)",
        border: "var(--border)", // override Tailwind default border color
        white: "var(--white)",
        muted: "var(--muted)",
        accent: "var(--accent)",
        "mono-bg": "var(--mono-bg)",
        "mono-line": "var(--mono-line)",
      },
    },
  },
};
```

Dengan setup ini, Tailwind class seperti `text-muted`, `bg-surface`, `border-border` otomatis merujuk ke token kita.

### Panduan Penggunaan

| Token         | Dipakai Untuk                                |
| ------------- | -------------------------------------------- |
| `--bg`        | Background `body`                            |
| `--surface`   | Card, hover state, dropdown                  |
| `--border`    | Divider, card border, input border           |
| `--white`     | Teks utama, primary button fill              |
| `--muted`     | Teks secondary, placeholder, label           |
| `--accent`    | Heading — off-white agar tidak terlalu harsh |
| `--mono-bg`   | Inline code, tech tag, badge teknikal        |
| `--mono-line` | Underline aksen pada elemen monospace        |

---

## 4. Background & Texture

Background terdiri dari **dua layer** yang di-stack:

### Layer 1 — Dot Grid

```css
body {
  background-color: var(--bg);
  background-image: radial-gradient(
    circle,
    rgba(255, 255, 255, 0.04) 1px,
    transparent 1px
  );
  background-size: 28px 28px;
}
```

Tailwind: tidak ada utility bawaan untuk ini — tetap pakai CSS langsung di `globals.css`. Ini adalah satu pengecualian yang valid.

> Opacity dot **maksimal `0.04`**. Lebih dari itu terasa noisy, bukan textured.

### Layer 2 — Vignette (Pseudo-element)

```css
body::before {
  content: "";
  position: fixed;
  inset: 0;
  pointer-events: none;
  background: radial-gradient(
    ellipse at center,
    transparent 25%,
    rgba(0, 0, 0, 0.6) 100%
  );
  z-index: 0;
}
```

Membuat konten di tengah terasa terfokus — mata langsung tertarik ke center.

> **Wajib:** pastikan wrapper konten utama punya `position: relative; z-index: 1` (Tailwind: `relative z-[1]`) agar tidak tertutup pseudo-element ini.
