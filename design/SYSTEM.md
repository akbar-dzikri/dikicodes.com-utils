# Design System: Core Principles & Rules

> The philosophy, scaling rules, and library standards for dikicodes.com projects.

---

## 1. Filosofi Desain

**Minimalis — Teknikal — Elegan**

Terinspirasi dari estetika developer tools: monokromatik, tipografi presisi, dan keheningan visual. Tidak ada warna mencolok. Tidak ada dekorasi berlebihan. Setiap elemen ada dengan tujuan.

**Prinsip Utama:**

- **Keheningan adalah desain.** Background gelap dengan texture subtle menciptakan ruang bernapas.
- **Kontras dengan maksud.** White hanya untuk elemen paling penting. Selebihnya muted.
- **Motion yang jujur.** Animasi memperjelas hierarki, bukan show-off.
- **Tipografi adalah UI.** Ukuran, weight, spacing, dan casing membawa makna.
- **Libraries consume token, bukan mendefinisikan token.** Setiap third-party library harus mengikuti design system ini, bukan sebaliknya.

---

## 3. Tipografi

### Font Stacks

**UI / Body — System Font (tidak perlu Google Fonts):**

```css
font-family:
  system-ui,
  -apple-system,
  BlinkMacSystemFont,
  "Segoe UI",
  sans-serif;
```

**Kode / Teknikal — System Mono:**

```css
font-family: ui-monospace, "SF Mono", "Cascadia Code", "Consolas", monospace;
```

### Tailwind Config

```js
// tailwind.config.js
module.exports = {
  theme: {
    extend: {
      fontFamily: {
        sans: [
          "system-ui",
          "-apple-system",
          "BlinkMacSystemFont",
          '"Segoe UI"',
          "sans-serif",
        ],
        mono: [
          "ui-monospace",
          '"SF Mono"',
          '"Cascadia Code"',
          '"Consolas"',
          "monospace",
        ],
      },
    },
  },
};
```

### Skala Tipografi

| Elemen                         | Size                         | Weight | Letter Spacing | Transform |
| ------------------------------ | ---------------------------- | ------ | -------------- | --------- |
| Heading utama (`h1`)           | `clamp(1.8rem, 5vw, 2.6rem)` | 700    | `-0.03em`      | —         |
| Teks de-emphasis dalam heading | (sama)                       | 700    | `-0.03em`      | —         |
| Tech tag (inline)              | `0.87em` rel. parent         | 400    | `-0.01em`      | —         |
| Badge / Label kecil            | `9px`                        | 600    | `0.4em`        | uppercase |
| Button label                   | `0.68rem`                    | 600    | `0.13em`       | uppercase |
| Footer / Meta                  | `8px`                        | 500    | `0.3em`        | uppercase |

### Aturan Tipografi

1. **Tight tracking untuk heading besar.** `letter-spacing: -0.03em` membuat heading besar terasa solid dan confident.
2. **Wide tracking + uppercase untuk teks kecil.** Elemen ≤9px selalu pakai `letter-spacing` positif + uppercase agar tetap legible.
3. **Monospace hanya untuk elemen teknikal.** Jangan pakai font mono untuk teks prosa biasa.
4. **`em` italic = de-emphasis, bukan emphasis.** Pakai `font-style: normal` + opacity rendah untuk teks yang perlu "mundur" dalam hierarki.

---

## 6. Animasi

### Fade-Up — Entry Animation

Elemen masuk ke layar dengan bergerak ke atas 8px sembari fade-in.

**CSS:**

```css
@keyframes fade-up {
  from {
    opacity: 0;
    transform: translateY(8px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

.fade-up {
  animation: fade-up 0.7s cubic-bezier(0.16, 1, 0.3, 1) both;
}
```

**Tailwind Config — daftarkan easing dan animasi:**

```js
// tailwind.config.js
module.exports = {
  theme: {
    extend: {
      transitionTimingFunction: {
        "expo-out": "cubic-bezier(0.16, 1, 0.3, 1)",
      },
      keyframes: {
        "fade-up": {
          from: { opacity: "0", transform: "translateY(8px)" },
          to: { opacity: "1", transform: "translateY(0)" },
        },
      },
      animation: {
        "fade-up": "fade-up 0.7s cubic-bezier(0.16, 1, 0.3, 1) both",
      },
    },
  },
};
```

**Tailwind usage:**

```html
<div class="animate-fade-up" style="animation-delay: 0.18s">...</div>
```

> **Easing `cubic-bezier(0.16, 1, 0.3, 1)`** adalah "ease out expo" — mulai cepat, landing smooth. Ini yang membuat animasi terasa premium. Jangan ganti ke `ease-out` biasa.

---

### Staggered Reveal

Setiap elemen punya delay berbeda untuk menciptakan efek "baca dari atas ke bawah".

#### Pola A — Inline Delay (≤5 elemen, simple pages)

```html
<div class="fade-up" style="animation-delay: 0.05s">...</div>
<h1 class="fade-up" style="animation-delay: 0.18s">...</h1>
<div class="fade-up" style="animation-delay: 0.34s">...</div>
<a class="fade-up" style="animation-delay: 0.44s">...</a>
<a class="fade-up" style="animation-delay: 0.54s">...</a>
```

Delay ditulis inline di HTML — mudah dibaca, tapi harus dihitung ulang jika urutan berubah.

#### Pola B — JS `data-index` (≥6 elemen, pages yang bisa grow)

```html
<!-- HTML: cukup tambah atribut data-stagger -->
<div class="fade-up" data-stagger>...</div>
<h1 class="fade-up" data-stagger>...</h1>
<div class="fade-up" data-stagger>...</div>
<!-- dst. -->
```

```js
// Taruh di DOMContentLoaded atau di script setup (Astro, Next, dsb.)
document.querySelectorAll("[data-stagger]").forEach((el, i) => {
  el.style.animationDelay = `${i * 0.1}s`;
});
```

HTML tetap bersih. Urutan elemen = otomatis jadi urutan delay. Kalau reorder section, tidak perlu hitung ulang.

---

### `prefers-reduced-motion` — WAJIB

Ini bukan optional. Ini yang membedakan website keren dengan aplikasi profesional dan aksesibel.

**Selalu sertakan ini di CSS base/global:**

```css
@media (prefers-reduced-motion: reduce) {
  *,
  *::before,
  *::after {
    animation-duration: 0.01ms !important;
    animation-iteration-count: 1 !important;
    transition-duration: 0.01ms !important;
  }
}
```

**Tailwind — per-elemen:**

```html
<div class="animate-fade-up motion-reduce:animate-none">...</div>
```

Untuk Motion/Framer Motion — gunakan hook `useReducedMotion()` dan kondisikan semua animasi:

```jsx
const shouldReduceMotion = useReducedMotion();
<motion.div animate={shouldReduceMotion ? {} : { y: 0, opacity: 1 }}>
  ...
</motion.div>;
```

---

## 7. Layout Patterns

Tidak semua halaman adalah centered single-page. Pilih pattern sesuai tipe halaman.

### Pattern A — Landing / Hero (Centered Focused)

```css
body {
  display: flex;
  align-items: center;
  justify-content: center;
  min-height: 100dvh;
  padding: 2rem 1.5rem;
}
main {
  width: 100%;
  max-width: 480px;
  position: relative;
  z-index: 1;
}
```

**Tailwind:** `body` → `flex items-center justify-center min-h-dvh p-6`  
**`main`** → `w-full max-w-[480px] relative z-[1]`

Gunakan untuk: landing page, coming soon, auth pages, link-in-bio.

---

### Pattern B — Content Page

```css
.page-wrapper {
  width: 100%;
  max-width: 768px;
  margin: 0 auto;
  padding: 4rem 1.5rem;
}
```

**Tailwind:** `w-full max-w-3xl mx-auto px-6 py-16`

Gunakan untuk: blog post, about page, detail produk, dokumentasi.

---

### Pattern C — App / Dashboard

```css
.app-shell {
  display: flex;
  min-height: 100dvh;
}
.sidebar {
  width: 240px;
  flex-shrink: 0;
  border-right: 1px solid var(--border);
}
.main-area {
  flex: 1;
  overflow-y: auto;
}
.content-inner {
  max-width: 1024px;
  margin: 0 auto;
  padding: 2rem;
}
```

**Tailwind:**

```html
<div class="flex min-h-dvh">
  <aside class="w-60 shrink-0 border-r border-border">...</aside>
  <main class="flex-1 overflow-y-auto">
    <div class="max-w-4xl mx-auto p-8">...</div>
  </main>
</div>
```

Gunakan untuk: admin panel, dashboard, SaaS app.

---

### Aturan Layout Universal

- **Selalu beri `max-width` pada wrapper konten.** Jangan biarkan teks stretch ke edge layar di ultra-wide.
- **Kalau layout terasa cramped, adjust `padding` body-nya** — bukan `max-width`-nya.
- **Gunakan `min-h-dvh`, bukan `min-h-screen`** untuk menghindari masalah di mobile browser (address bar).
- **Overflow:** untuk halaman yang tidak perlu scroll (Pattern A), set `overflow: hidden` di `html` dan `body`. Untuk halaman scrollable, jangan lakukan ini.

---

## 8. Library Recommendations

**Filosofi utama: libraries hanya boleh consume token dari design system, bukan mendefinisikan token sendiri.**

---

### Animasi

#### Motion (Framer Motion) — React projects

Untuk animasi kompleks: page transitions, gesture-driven, layout animations.

**Setup agar konsisten dengan design system:**

```js
// tailwind.config.js — registrasi easing kita
transitionTimingFunction: {
  'expo-out': 'cubic-bezier(0.16, 1, 0.3, 1)',
},
```

```jsx
// Pakai konstanta, jangan magic numbers di komponen
const TRANSITION = { duration: 0.7, ease: [0.16, 1, 0.3, 1] };
const FADE_UP = {
  initial: { opacity: 0, y: 8 },
  animate: { opacity: 1, y: 0 },
};

// Komponen
<motion.div {...FADE_UP} transition={TRANSITION}>
  ...
</motion.div>;
```

**Selalu gunakan `useReducedMotion()`:**

```jsx
import { useReducedMotion } from "framer-motion";

function AnimatedSection({ children }) {
  const reduce = useReducedMotion();
  return (
    <motion.div
      initial={reduce ? false : { opacity: 0, y: 8 }}
      animate={{ opacity: 1, y: 0 }}
      transition={reduce ? {} : TRANSITION}
    >
      {children}
    </motion.div>
  );
}
```

Install: `npm install framer-motion`

---

#### AutoAnimate — Drop-in untuk lists & conditional rendering

Zero config. Otomatis animasi saat elemen ditambah, diubah, atau dihapus dari DOM. Respects `prefers-reduced-motion` secara otomatis.

```jsx
import { useAutoAnimate } from "@formkit/auto-animate/react";

function List({ items }) {
  const [parent] = useAutoAnimate();
  return (
    <ul ref={parent}>
      {items.map((item) => (
        <li key={item.id}>{item.name}</li>
      ))}
    </ul>
  );
}
```

Gunakan untuk: list yang berubah, conditional rendering, filter/sort results.

Install: `npm install @formkit/auto-animate`

---

#### Vanilla CSS Keyframes — Non-React / Micro-animations

Untuk project non-React atau animasi entry yang sederhana. Lihat Section 6.

---

### UI Component Libraries

#### shadcn/ui — Recommended (Tailwind + Radix)

Komponen headless yang styleable sepenuhnya. Setup agar color token dari design system kita, bukan default shadcn:

```css
/* globals.css — mapping shadcn variables ke token kita */
:root {
  --background: 0 0% 4%; /* == #0a0a0a */
  --foreground: 0 0% 100%; /* == #ffffff */
  --card: 0 0% 7%; /* == #111111 = --surface */
  --card-foreground: 0 0% 100%;
  --border: 0 0% 100% / 0.08;
  --input: 0 0% 100% / 0.08;
  --muted: 0 0% 100% / 0.06;
  --muted-foreground: 0 0% 100% / 0.45;
  --accent: 0 0% 91%; /* == #e8e8e8 */
  --accent-foreground: 0 0% 4%;
  --primary: 0 0% 100%;
  --primary-foreground: 0 0% 4%;
  --secondary: 0 0% 7%;
  --secondary-foreground: 0 0% 100%;
  --radius: 4px;
}
```

> **Jangan** ubah color di `components.json` atau di komponen shadcn langsung. Selalu dari CSS variables.

Install: [shadcn.com/docs/installation](https://ui.shadcn.com/docs/installation)

---

#### Radix UI — Headless saja

Kalau butuh behaviour (dialog, dropdown, tooltip, dsb) tanpa Tailwind assumptions. Style 100% dari kita.

Install: `npm install @radix-ui/react-[component]`

---

### Utility Libraries

#### clsx + tailwind-merge — MANDATORY

Wajib untuk conditional class logic. Mencegah Tailwind class conflict.

```bash
npm install clsx tailwind-merge
```

```ts
// lib/utils.ts — pola standar
import { clsx, type ClassValue } from "clsx";
import { twMerge } from "tailwind-merge";

export function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs));
}
```

```tsx
// Penggunaan
<div className={cn("base-class", isActive && "active-class", className)} />
```

---

#### cva (class-variance-authority) — Komponen dengan variants

Untuk membuat komponen button/badge/input yang punya variants, tapi tetap terikat ke design system token.

```bash
npm install class-variance-authority
```

```ts
// components/button.tsx
import { cva } from 'class-variance-authority';
import { cn } from '@/lib/utils';

const buttonVariants = cva(
  // base — selalu ada
  'flex items-center justify-between w-full px-5 py-4 text-[0.68rem] font-semibold tracking-[0.13em] uppercase transition-[background,transform,box-shadow] duration-200 ease-out',
  {
    variants: {
      variant: {
        primary: 'bg-white text-[#0a0a0a] border border-white hover:bg-accent hover:-translate-y-0.5',
        secondary: 'bg-transparent text-white border border-border hover:bg-surface hover:-translate-y-0.5',
      },
    },
    defaultVariants: { variant: 'primary' },
  }
);

export function Button({ variant, className, children, ...props }) {
  return (
    <button className={cn(buttonVariants({ variant }), className)} {...props}>
      {children}
    </button>
  );
}
```

> **Aturan:** variants hanya boleh merujuk ke token yang sudah ada di Tailwind config. Jangan hard-code warna di dalam `cva()`.

---

## 9. Accessibility (A11y)

### Contrast Ratios

| Foreground Token        | Background       | Opacity Foreground | Estimated Ratio | WCAG AA (4.5:1)    |
| ----------------------- | ---------------- | ------------------ | --------------- | ------------------ |
| `--white` (#fff)        | `--bg` (#0a0a0a) | 100%               | ~19.5:1         | ✅ Pass            |
| `--accent` (#e8e8e8)    | `--bg` (#0a0a0a) | 100%               | ~17.2:1         | ✅ Pass            |
| `--muted` (#fff @ 0.45) | `--bg` (#0a0a0a) | 45%                | ~7.3:1          | ✅ Pass            |
| `--muted` (#fff @ 0.35) | `--bg` (#0a0a0a) | 35%                | ~5.4:1          | ⚠️ Borderline      |
| Decorative (0.16–0.25)  | `--bg` (#0a0a0a) | ≤25%               | <4.5:1          | ❌ Decorative only |

**Aturan:**

- `--muted` minimum `0.45` untuk teks yang harus dibaca.
- `0.35` boleh hanya untuk elemen **dekoratif** (garis, background badge, icon secondary).
- Opacity `0.16` ke bawah → footer metadata, watermark — acceptable karena tidak menyampaikan informasi kritis.
- **Test di mobile di bawah cahaya matahari langsung.** Jika tidak terbaca, naikkan opacity.

### Semantic HTML

- Gunakan `<button>` untuk aksi, `<a>` untuk navigasi.
- Setiap `<img>` dekoratif → `alt=""`. Setiap `<img>` informatif → alt yang deskriptif.
- Gunakan heading hierarchy yang benar: satu `<h1>` per halaman, lanjut `<h2>`, `<h3>`.
- Setiap form input harus punya `<label>` yang terhubung.

### Focus States

Jangan hapus outline focus. Custom jika perlu:

```css
:focus-visible {
  outline: 2px solid var(--white);
  outline-offset: 3px;
}
```

**Tailwind:**

```html
<button
  class="focus-visible:outline focus-visible:outline-2 focus-visible:outline-white focus-visible:outline-offset-2"
></button>
```

---

## 10. Consistency Checklist

Pakai ini setiap kali mulai project baru:

**Tokens & Setup:**

- [ ] CSS custom properties terdefinisi di `:root` atau Tailwind config
- [ ] Token warna di-mapping ke shadcn variables (jika pakai shadcn/ui)
- [ ] `clsx` + `tailwind-merge` sudah diinstall dan `cn()` utility tersedia
- [ ] `cva` diinstall untuk komponen yang butuh variants

**Background:**

- [ ] Dot grid + vignette pseudo-element di-apply

**Tipografi:**

- [ ] System font stack terdaftar di Tailwind config
- [ ] Heading besar pakai `letter-spacing: -0.03em`
- [ ] Teks kecil uppercase pakai letter-spacing positif

**Animasi:**

- [ ] `fade-up` keyframe + easing `cubic-bezier(0.16, 1, 0.3, 1)` terdefinisi
- [ ] `prefers-reduced-motion` media query ada di global CSS
- [ ] Motion/Framer Motion: `useReducedMotion()` dipakai di setiap animasi
- [ ] Stagger menggunakan JS `data-stagger` pattern jika ≥6 elemen

**Komponen:**

- [ ] Maksimal 1 Primary Button per viewport
- [ ] Button label action-oriented, bukan nama platform
- [ ] Semua interactive element punya `id` unik
- [ ] Focus state tidak dihapus — `focus-visible` di-custom

**Layout:**

- [ ] Wrapper konten selalu punya `max-width`
- [ ] Gunakan `min-h-dvh` bukan `min-h-screen`
- [ ] Teks tidak stretch ke edge di ultra-wide

**A11y:**

- [ ] Semua teks yang dibaca punya contrast ratio ≥ 4.5:1
- [ ] Heading hierarchy benar (satu `h1` per halaman)
- [ ] Semua `img` punya `alt` attribute yang sesuai
- [ ] `::selection` di-custom agar konsisten dengan tema gelap

```css
::selection {
  background: rgba(255, 255, 255, 0.15);
  color: var(--white);
}
```
