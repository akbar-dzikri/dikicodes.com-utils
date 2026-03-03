# Components

> Reusable UI patterns (Button, Badge, etc) consistent with dikicodes.com Tokens.

## 5. Komponen

Setiap komponen ditampilkan dalam tiga blok: **HTML struktur**, **Vanilla CSS**, dan **Tailwind classes**.

---

### Badge

Label kecil di bagian atas section — biasanya nama domain, kategori, atau section title. Terdiri dari garis dekoratif pendek + teks uppercase.

**HTML:**

```html
<div class="badge">
  <div class="badge-line"></div>
  <span class="badge-text">Nama Section</span>
</div>
```

**Vanilla CSS:**

```css
.badge {
  display: inline-flex;
  align-items: center;
  gap: 10px;
  margin-bottom: 3rem;
}
.badge-line {
  width: 24px;
  height: 1px;
  background: var(--muted);
}
.badge-text {
  font-size: 9px;
  font-weight: 600;
  letter-spacing: 0.4em;
  text-transform: uppercase;
  color: var(--muted);
}
```

**Tailwind:**

```html
<div class="inline-flex items-center gap-[10px] mb-12">
  <div class="w-6 h-px bg-muted"></div>
  <span class="text-[9px] font-semibold tracking-[0.4em] uppercase text-muted">
    Nama Section
  </span>
</div>
```

---

### Tech Tag (Inline)

Dipakai untuk kata dengan konotasi teknikal dalam teks prosa — nama profesi, nama teknologi, dll.

**HTML:**

```html
<span class="tech-tag">react</span>
```

**Vanilla CSS:**

```css
.tech-tag {
  font-family: ui-monospace, "SF Mono", "Cascadia Code", "Consolas", monospace;
  font-size: 0.87em;
  font-weight: 400;
  letter-spacing: -0.01em;
  color: rgba(255, 255, 255, 0.58);
  background: var(--mono-bg);
  padding: 2px 7px 3px;
  border-radius: 4px;
  text-decoration: underline;
  text-decoration-color: var(--mono-line);
  text-decoration-thickness: 1px;
  text-underline-offset: 3px;
}
```

**Tailwind:**

```html
<span
  class="font-mono text-[0.87em] font-normal tracking-[-0.01em]
             text-white/[0.58] bg-[var(--mono-bg)] px-[7px] py-[2px]
             rounded-[4px] underline decoration-[var(--mono-line)]
             decoration-[1px] underline-offset-[3px]"
>
  react
</span>
```

---

### Divider

Pemisah horizontal tipis untuk memisahkan blok konten yang berbeda secara hierarki.

**HTML:**

```html
<div class="divider"></div>
```

**Vanilla CSS:**

```css
.divider {
  width: 100%;
  height: 1px;
  background: var(--border);
  margin-bottom: 1.75rem;
}
```

**Tailwind:**

```html
<div class="w-full h-px bg-border mb-7"></div>
```

---

### Button — Primary

Satu per halaman/section. Untuk aksi utama terpenting.

**HTML:**

```html
<a href="#" class="btn btn-primary" id="btn-[nama-unik]">
  <span class="btn-label">Label Aksi</span>
  <img class="btn-icon" src="icon.svg" alt="Deskripsi" width="17" height="17" />
</a>
```

**Vanilla CSS:**

```css
.btn {
  display: flex;
  align-items: center;
  justify-content: space-between;
  width: 100%;
  padding: 1rem 1.25rem;
  text-decoration: none;
  border: 1px solid transparent;
  transition:
    background 0.2s ease,
    border-color 0.2s ease,
    transform 0.18s ease,
    box-shadow 0.18s ease;
}
.btn-label {
  font-size: 0.68rem;
  font-weight: 600;
  letter-spacing: 0.13em;
  text-transform: uppercase;
}
.btn-icon {
  width: 17px;
  height: 17px;
  flex-shrink: 0;
  transition:
    transform 0.2s ease,
    opacity 0.2s ease;
}
.btn-primary {
  background: var(--white);
  color: #0a0a0a;
  border-color: var(--white);
}
.btn-primary:hover {
  background: var(--accent);
  transform: translateY(-2px);
  box-shadow: 0 6px 24px rgba(255, 255, 255, 0.09);
}
.btn-primary:hover .btn-icon {
  transform: rotate(8deg);
}
.btn-primary:active {
  transform: translateY(0);
  box-shadow: none;
}
```

**Tailwind:**

```html
<a
  href="#"
  id="btn-[nama-unik]"
  class="flex items-center justify-between w-full px-5 py-4
          bg-white text-[#0a0a0a] border border-white no-underline
          transition-[background,transform,box-shadow] duration-200 ease-out
          hover:bg-accent hover:-translate-y-0.5 hover:shadow-[0_6px_24px_rgba(255,255,255,0.09)]
          active:translate-y-0 active:shadow-none
          group"
>
  <span class="text-[0.68rem] font-semibold tracking-[0.13em] uppercase">
    Label Aksi
  </span>
  <img
    src="icon.svg"
    alt="Deskripsi"
    width="17"
    height="17"
    class="shrink-0 transition-transform duration-200 group-hover:rotate-[8deg]"
  />
</a>
```

---

### Button — Secondary

Untuk aksi pendukung. Bisa lebih dari satu per halaman.

**HTML:** (sama, ganti class ke `btn-secondary`)

**Vanilla CSS:**

```css
.btn-secondary {
  background: transparent;
  color: var(--white);
  border-color: var(--border);
}
.btn-secondary:hover {
  background: var(--surface);
  border-color: rgba(255, 255, 255, 0.18);
  transform: translateY(-2px);
}
.btn-secondary:hover .btn-icon {
  transform: scale(1.1);
  opacity: 1;
}
.btn-secondary:active {
  transform: translateY(0);
}
```

**Tailwind:**

```html
<a
  href="#"
  id="btn-[nama-unik]"
  class="flex items-center justify-between w-full px-5 py-4
          bg-transparent text-white border border-border no-underline
          transition-[background,border-color,transform] duration-200 ease-out
          hover:bg-surface hover:border-white/[0.18] hover:-translate-y-0.5
          active:translate-y-0
          group"
>
  <span class="text-[0.68rem] font-semibold tracking-[0.13em] uppercase">
    Label Aksi
  </span>
  <img
    src="icon.svg"
    alt="Deskripsi"
    width="17"
    height="17"
    class="shrink-0 opacity-70 transition-[transform,opacity] duration-200
              group-hover:scale-110 group-hover:opacity-100"
  />
</a>
```

**Aturan CTA:**

- **Maksimal 1 Primary per viewport.** Jangan dua primary di satu halaman.
- **Label harus action-oriented.** Bukan "LinkedIn" — tapi "Get to know me".
- **Ikon di kanan, label di kiri.** `justify-content: space-between` memastikan ini.
- **Selalu kasih `id` unik dan deskriptif** (`id="btn-submit-contact"`) untuk aksesibilitas dan testing.

---

### Footer

Metadata di paling bawah. Teks sangat muted, uppercase kecil.

**HTML:**

```html
<footer>
  <span>Lokasi &mdash; Negara</span>
  <span>&copy; 2026 Nama</span>
</footer>
```

**Vanilla CSS:**

```css
footer {
  margin-top: 2.75rem;
  display: flex;
  justify-content: space-between;
  align-items: center;
  font-size: 8px;
  font-weight: 500;
  letter-spacing: 0.3em;
  text-transform: uppercase;
  color: rgba(255, 255, 255, 0.16);
  border-top: 1px solid var(--border);
  padding-top: 1.1rem;
}
```

**Tailwind:**

```html
<footer
  class="mt-11 flex justify-between items-center
               text-[8px] font-medium tracking-[0.3em] uppercase text-white/[0.16]
               border-t border-border pt-[1.1rem]"
>
  <span>Lokasi &mdash; Negara</span>
  <span>&copy; 2026 Nama</span>
</footer>
```

### Hover Interactions

| Komponen         | Transform                                  | Easing           |
| ---------------- | ------------------------------------------ | ---------------- |
| Primary Button   | `translateY(-2px)` + `box-shadow`          | `0.18–0.2s ease` |
| Secondary Button | `translateY(-2px)`                         | `0.18–0.2s ease` |
| Primary Icon     | `rotate(8deg)`                             | `0.2s ease`      |
| Secondary Icon   | `scale(1.1)`                               | `0.2s ease`      |
| Active / Press   | `translateY(0)` — kembali ke posisi semula | —                |
