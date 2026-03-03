# Docker Base & Compose Templates

> Blueprint setup aplikasi production-grade menggunakan Docker dengan UFW-Docker enabled environment.

## 1. Universal `.dockerignore`

Selalu paste ini setiap kali bikin project Node.js. Supaya build image-nya cepet dan ringan.

```text
node_modules
npm-debug.log
.next
.git
.env
dist
build
README.md
```

## 2. Multi-stage Dockerfile (Node.js / Next.js)

Gunakan ini buat Next.js. Ukuran image turun dari `~1GB` jadi `~150MB`, dan rebuild dependencies sangat cepat lewat flag cache `--mount=type=cache`.

```dockerfile
# /Dockerfile
FROM node:18-alpine AS base

# 1. Base requirements
FROM base AS deps
RUN apk add --no-cache libc6-compat
WORKDIR /app

COPY package.json package-lock.json* ./
# Build caching - Extreme Speedup on subsequent builds
RUN --mount=type=cache,target=/root/.npm,sharing=locked \
    npm ci --omit=dev && \
    npm cache clean --force

# 2. Builder step
FROM base AS builder
WORKDIR /app
COPY --from=deps /app/node_modules ./node_modules
COPY . .

# Build step
RUN npm run build

# 3. Production runner (Non-root for security)
FROM base AS runner
WORKDIR /app

ENV NODE_ENV production

# Using pre-existing node user
RUN addgroup --system --gid 1001 nodejs
RUN adduser --system --uid 1001 nextjs

COPY --from=builder /app/public ./public

# Setup folder permission
RUN mkdir .next
RUN chown nextjs:nodejs .next

# Automatically leverage output traces to reduce image size
# Ensure "output: 'standalone'" is in next.config.js
COPY --from=builder --chown=nextjs:nodejs /app/.next/standalone ./
COPY --from=builder --chown=nextjs:nodejs /app/.next/static ./.next/static

USER nextjs

EXPOSE 3000
ENV PORT 3000

CMD ["node", "server.js"]
```

## 3. Secured Docker Compose Starter (App + Database)

Setup standar VPS 1 server (App Frontend/Backend + PostgreSQL database) yang beroperasi aman di mesin dengan UFW-Docker patching.

```yaml
# docker-compose.yml
version: "3.8"

services:
  web:
    build: .
    ports:
      # PENTING: Map ke 127.0.0.1 untuk mencegah ekspos di luar UFW secara tak sadar.
      # Idealnya, Reverse Proxy Traefik/Nginx memanggil port ini lewat docker-network.
      - "127.0.0.1:3000:3000"
    environment:
      - NODE_ENV=production
      - DATABASE_URL=postgresql://${POSTGRES_USER}:${POSTGRES_PASSWORD}@db:5432/${POSTGRES_DB}
    depends_on:
      db:
        condition: service_healthy
    restart: always

  db:
    image: postgres:15-alpine
    environment:
      POSTGRES_USER: ${POSTGRES_USER}
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}
      POSTGRES_DB: ${POSTGRES_DB}
    ports:
      # STRICT LOCALHOST BIND. Dilarang map ke - "5432:5432" doang
      - "127.0.0.1:5432:5432"
    volumes:
      - pgdata:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U ${POSTGRES_USER} -d ${POSTGRES_DB}"]
      interval: 10s
      timeout: 5s
      retries: 5
    restart: always

volumes:
  pgdata:
```

_Note: Jangan lupa buat file `.env` di server untuk nyimpen variabel `$POSTGRES_PASSWORD` dkk._
