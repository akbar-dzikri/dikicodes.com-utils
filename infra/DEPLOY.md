# Deployment Workflow

> Cara code pindah dari repo lokal -> GitHub -> VPS Production. Simpel, tanpa overkill Kubernetes kalau cuma 1-2 server.

## 1. Deployment Strategy: "The Git Pull + Docker Build"

Untuk VPS ukuran kecil-menengah (personal projects, startup awal), push to registy seringkali overkill dan nyita memori. Kita build Docker image langsung di VPS production.

**Flow:**

1. Code di-push dan merge ke `main` di GitHub.
2. Login ke VPS.
3. `git pull` dari `main`.
4. `docker compose up -d --build`.

## 2. Environment Variables (.env)

Rahasia (API Keys, DB password) **JANGAN** pernah di-push ke GitHub.
Di VPS, harus ada file `.env.production` yang statis.

Cara load saat deploy:

```bash
docker compose --env-file .env.production up -d --build
```

## 3. Basic CI via GitHub Actions

Walaupun kita deploy manual di VPS, CI di GitHub tujuannya **validasi kualitas code** sebelum gabung ke `main` (mencegah bug masuk production).

Buat file di `.github/workflows/ci.yml`:

```yaml
name: CI Pipeline

on:
  push:
    branches: ["main"]
  pull_request:
    branches: ["main"]

jobs:
  build_and_test:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout code
        uses: actions/checkout@v3

      - name: Setup Node.js
        uses: actions/setup-node@v3
        with:
          node-version: 18
          cache: "npm"

      - name: Install Dependencies
        run: npm ci

      - name: Run Linter
        run: npm run lint

      - name: Type Check (TypeScript)
        run: npx tsc --noEmit

      - name: Run Tests
        run: npm run test

      - name: Build Code
        run: npm run build
```

**Rule:** Setiap Pull Request ke `main` wajib nunggu job ini `PASS` (hijau). Kalau merah, PR nggak boleh di-merge.

## 4. (Advanced) Auto-Deploy ke VPS (GitHub Actions to VPS)

Bisa pakai `appleboy/ssh-action` jika males SSH manual secara berkala (Opsional tapi sering dipakai):

> **Security Note:** Selalu inject `fingerprint` server untuk memitigasi serangan Man-in-the-Middle (MITM). Cek ssh-keyscan servermu via lokal lalu taruh string responnya ke secrets github.

```yaml
deploy:
  needs: build_and_test
  if: github.ref == 'refs/heads/main' # Jalan cuma kalau push ke main
  runs-on: ubuntu-latest

  steps:
    - name: Deploy to VPS
      uses: appleboy/ssh-action@v1
      with:
        host: ${{ secrets.VPS_IP }}
        username: ${{ secrets.VPS_USER }}
        key: ${{ secrets.VPS_SSH_KEY }}
        fingerprint: ${{ secrets.VPS_FINGERPRINT }} # MITM Protection. Sangat Penting.
        script: |
          cd /var/www/my-app
          git pull origin main
          docker compose --env-file .env.production up -d --build --remove-orphans
          docker image prune -f
```

_(Ingat: Harus set secret `VPS_IP`, `VPS_USER`, host `VPS_FINGERPRINT` dan private `VPS_SSH_KEY` di repository settings GitHub)._
