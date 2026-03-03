# Git Flow & Workflows

> Tujuan: workflow yang konsisten, clean history, dan scalable buat semua project.

## 1. Commits Standard (Conventional Commits)

Format:

```text
<type>(<scope>): <description>
```

### Types:

#### 1. `feat:` (Feature)

Pake ini kalau lu nambahin fitur baru buat user (bukan fitur dev).

- _Contoh:_ `feat: add login endpoint`
- _Contoh:_ `feat: implement event creation logic`

#### 2. `fix:` (Bug Fix)

Pake ini kalau lu benerin bug yang ngefek ke user/sistem.

- _Contoh:_ `fix: resolve race condition in booking`
- _Contoh:_ `fix: correct typo in error message`

#### 3. `chore:` (Chores)

**Ini yang paling sering lu pake buat setup.** Urusan "dapur" yang gak ngerubah source code aplikasi (update library, setup config, ganti `.gitignore`).

- _Contoh:_ `chore: setup fastify and typescript` (Pengganti `setup:`)
- _Contoh:_ `chore: install rabbitmq client`

#### 4. `docs:` (Documentation)

Cuma ngerubah dokumentasi (README, komentar kodingan).

- _Contoh:_ `docs: update api endpoint list`
- _Contoh:_ `docs: fix typo in readme`

#### 5. `style:` (Styles)

Perubahan kosmetik yang **GAK NGARUH** ke logic code (spasi, titik koma, formatting). Bukan CSS ya! (CSS masuknya `feat` atau `fix` kalau itu fitur UI).

- _Contoh:_ `style: format code with prettier`
- _Contoh:_ `style: remove unused imports`

#### 6. `refactor:` (Refactoring)

Ngerombak kodingan biar lebih rapi/bersih, tapi output-nya tetep sama (gak nambah fitur, gak benerin bug).

- _Contoh:_ `refactor: simplify auth middleware logic`
- _Contoh:_ `refactor: move db connection to separate file`

#### 7. `perf:` (Performance)

Kode khusus buat ningkatin performa.

- _Contoh:_ `perf: optimize database query index`

#### 8. `test:` (Tests)

Nambahin atau benerin testing (Jest/Vitest).

- _Contoh:_ `test: add unit test for user service`

## 2. GitHub Workflow Template (Project Start → MVP)

### A. Branching Strategy (Simple + Industry Standard)

- `main`: production-ready only, protected branch.
- `feat/*`: feature development.
- `fix/*`: bug fixes.
- `chore/*`: non-feature work (deps, tooling, docs infra).
- `hotfix/*`: urgent production fixes.

Contoh:

- `feat/project-scaffold`
- `feat/assets-upload-init`
- `fix/api-key-validation`

### B. One-Time Repo Setup (Per Project)

**GitHub Settings**

- Enable branch protection for `main`:
  - Require pull request before merging.
  - Require status checks to pass.
  - Require up-to-date branches before merge.
  - Dismiss stale approvals on new commits.
- Enable **Auto-delete head branches** after merge.
- Set merge strategy to **Squash and merge**.

**Local Git Config (Recommended)**

```bash
git config --global pull.rebase true
git config --global rebase.autoStash true
git config --global fetch.prune true
```

### C. Day-to-Day Feature Workflow

1. **Start a Task**

```bash
git checkout main
git pull origin main
git checkout -b feat/<short-feature-name>
```

2. **Work in Small Commits**

- Commit per logical change (not per file).
- Keep commits reviewable (ideally 50–300 LOC net change each).

3. **Sync with Main Before PR**

```bash
git fetch origin
git rebase origin/main
```

4. **Push + Create PR**

```bash
git push -u origin feat/<short-feature-name>
```

_PR checklist: Scope jelas, linked issue, test evidence, risk note._

5. **Merge**

- Use **Squash and merge**.
- Edit squash title to final conventional commit message.

### D. Release & Hotfix Workflow

**Lightweight Release (MVP)**

```bash
git checkout main
git pull origin main
git tag -a v0.1.0 -m "MVP slice 1 complete"
git push origin v0.1.0
```

**Hotfix Workflow**

```bash
git checkout main
git pull origin main
git checkout -b hotfix/<issue>
# implement fix
git push -u origin hotfix/<issue>
```

_Open PR -> Squash merge -> Tag patch release (e.g. `v0.1.1`)._

### E. Anti-Patterns (Avoid)

- Long-lived feature branch (hard to rebase/review).
- Big-bang PR (too risky, too hard to review).
- Direct push to `main`.
- Force push to shared branch without coordination.
- Mixing refactor + feature + infra in one PR.

### F. Copy-Paste Quick Command Pack

```bash
# start
git checkout main && git pull origin main && git checkout -b feat/<name>

# before PR
git fetch origin && git rebase origin/main

# push
git push -u origin feat/<name>

# cleanup after merge
git checkout main && git pull origin main && git branch -d feat/<name>
```
