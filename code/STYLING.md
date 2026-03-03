# Styling & Code Consistency

> Standarisasi format kode untuk tim dan kontributor pakai ESLint dan Prettier. Biar gak debat masalah tab, spasi, atau titik koma.

## 0. The Golden Rule: ALWAYS USE TYPESCRIPT

Ini adalah aturan absolut. **DILARANG KERAS** menggunakan Vanilla JavaScript (`.js` atau `.jsx`) untuk logika aplikasi utama.

1. Seluruh project baru **Wajib** menggunakan TypeScript.
2. Setiap kali memungkinkan, gunakan strict mode (`"strict": true` di `tsconfig.json`).
3. Hindari penggunaan tipe `any` kecuali benar-benar kepepet (gunakan `unknown` dan Type Guards).
4. Buat file ekstensinya `.ts` atau `.tsx`.

## 1. Prettier (Code Formatter)

Satu-satunya sumber kebenaran untuk urusan format teks (spaces, quotes, bracket).
Buat file `.prettierrc.json` di root folder:

```json
{
  "semi": true,
  "trailingComma": "all",
  "singleQuote": true,
  "printWidth": 100,
  "tabWidth": 2,
  "useTabs": false,
  "plugins": ["prettier-plugin-tailwindcss"]
}
```

**Aturan Emas:**

- **Selalu pakai Prettier!** Setup format-on-save di VSCode.
- _Plugin Tailwind:_ Harus pakai `prettier-plugin-tailwindcss` biar urutan class Tailwind konsisten otomatis di seluruh komponen.

## 2. ESLint (Code Quality)

ESLint fokus ke _logic_ dan _best practices_, bukan formatting.
Gunakan default dari Next.js / Vite, tapi tambahkan aturan konsistensi:

```json
{
  "extends": ["next/core-web-vitals", "prettier"],
  "rules": {
    "no-unused-vars": "off", // Matikan bawaan ESLint
    "@typescript-eslint/no-unused-vars": [
      "error",
      { "argsIgnorePattern": "^_" }
    ],
    "react/jsx-sort-props": [
      "warn",
      {
        "callbacksLast": true,
        "shorthandFirst": true,
        "ignoreCase": true,
        "reservedFirst": true
      }
    ]
  }
}
```

- **`"prettier"` di extends:** Wajib ada di paling belakang untuk mastiin ESLint ga konflik sama Prettier.
- **Unused Vars:** Di-error-in biar code bersih, tapi kalau butuh (misal parameter req di Express) kasih prefix underscore `_req`.

## 3. Naming Conventions

Supaya seluruh codebase gampang ditebak.

1. **Variables & Functions:** `camelCase`
   - ✅ `const isActive = true;`
   - ✅ `function fetchData() {}`

2. **React Components:** `PascalCase`
   - ✅ `function UserProfile() {}`
   - ✅ `<ButtonPrimary />`

3. **Files/Folders (React):** `kebab-case` atau `PascalCase`. (Pilih satu dan konsisten).
   - Saran: Folder features `kebab-case`, File Komponen `PascalCase`.
   - ✅ `components/ui/Button.tsx`
   - ✅ `features/user-auth/...`

4. **Constants / Environment Variables:** `UPPER_SNAKE_CASE`
   - ✅ `const MAX_RETRIES = 5;`
   - ✅ `process.env.NEXT_PUBLIC_API_URL`
