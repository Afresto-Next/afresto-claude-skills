---
name: afresto-deploy
description: >-
  Prosedur commit & deploy Afresto Next (repo projectTwo: backend Go + web React/Cloudflare
  Worker; repo terpisah afresto-next-mobile RN/Expo). WAJIB dibaca sebelum commit/push/deploy/
  OTA di project ini. Berisi urutan aman + JEBAKAN yang sudah menggigit: banyak tab agent aktif
  (jangan git add -a), migrasi ber-STEMPEL WAKTU & dideteksi per rentang rilis (bukan commit TIP),
  deploy backend & web OTOMATIS pada merge ke main (JANGAN wrangler deploy manual - balapan bisa
  memundurkan produksi tanpa galat; titik izin user = MERGE), OTA mobile masih manual dengan
  eas --environment wajib.
---

# Deploy Afresto Next

Tumpukan: **backend Go** (merge→GHCR→rollout `api`+`api2` satu per satu oleh runner self-hosted, ±beberapa menit) · **web React**
(Vite→Cloudflare Worker, **otomatis tiap merge ke `main`** lewat Actions) · **mobile** RN/Expo
di **repo terpisah** `<repo-mobile>` (EAS OTA, **masih manual**).

🔑 **Backend & web menayang sendiri begitu PR merge** — jadi titik izin bergeser: yang
meminta persetujuan user adalah **MERGE**, bukan langkah deploy sesudahnya. Merge ke `main` =
menayangkan. OTA mobile tetap tindakan terpisah dan **selalu minta izin user dulu** (mereka
menyetujui tiap kali).

## 🔴 Aturan #1 — repo ini sering dipakai BANYAK TAB AGENT sekaligus
`git status` kerap menampilkan berkas termodifikasi **milik sesi lain**. Karena itu:
- **JANGAN `git add -a` / `git commit -a` / `git add .`** — akan menyapu pekerjaan setengah jadi sesi lain masuk commit-mu.
- **Stage SELEKTIF** tiap berkas milikmu, lalu **verifikasi**: `git diff --cached --name-only` — pastikan tak ada berkas asing (yang sering nyasar: `web/src/pages/ChatPage.tsx`, `backend/internal/db/dbgen/models.go` bila bukan hasil regen-mu).
- Berkas **dipakai bersama** dua sesi (mis. ExamPage) & kamu hanya mau hunk-mu: jangan `stash`/`reset` (menarik berkas dari bawah kaki agent lain). Sunting **index Git** lewat blob:
  `git show :path > tmp` → buang hunk mereka dari `tmp` → `SHA=$(git hash-object -w tmp)` → `git update-index --cacheinfo 100644,$SHA,path`. Berkas di disk tak tersentuh.
- 🚨 **cwd tool Bash bisa MENETAP** dari `cd .../web` (atau worktree) di panggilan sebelumnya. Lalu `git add backend/...` GAGAL `pathspec did not match` (atau MEN-stage tree yang salah). Sebelum stage selektif, **`cd <repo-root> &&`** dulu (atau pakai path absolut). Verifikasi `git diff --cached --name-only` menampilkan path relatif-root yang benar (bukan `../backend`, `src/...`).
- **Setelah deploy**: cek `git status` — pastikan berkas kerja sesi lain masih utuh.

## Gerbang mutu Go (sebelum commit backend)
Padanan **Pint + PHPStan** ala Laravel untuk Go. Jalankan lokal sebelum stage berkas backend:
- **Format:** `cd backend && gofmt -l .` → **harus KOSONG**. Ada isi → `gofmt -w .` (auto-fix), stage hasilnya. (Padanan `pint --test`.)
- **Build + vet:** `go build ./... && go vet ./...` hijau.
- **Analisis statis (target):** `golangci-lint run ./...` (bungkus gofmt/govet/staticcheck/errcheck/ineffassign/unused/misspell). Padanan `phpstan analyse`.
- ✅ **Gerbang CI SUDAH aktif** (sejak 22 Jul 2026): `.github/workflows/ci.yml` menjalankan **Backend quality gate** (gofmt-check + build + vet + test), **Web quality gate** (tsc + vitest), **Static analysis (golangci-lint)** — hanya kode yang diubah — dan **Migrasi — pagar tabrakan nomor**. Config: `backend/.golangci.yml`; kode generated `internal/db/dbgen` **dikecualikan**. Menjalankan gofmt/build/vet lokal tetap lebih cepat daripada menunggu CI merah.
- Test menyertai perubahan → skill **afresto-testing** (`go test ./...`; integration ter-skip tanpa `TEST_DATABASE_URL`).

## 🔴 Aturan #00 — pekerjaan BERMAKNA masuk GitHub issue DULU (sejak 5 Sep 2026)

Berlaku **sebelum** Aturan #0 (cabang + PR): sebelum menyentuh kode sama sekali.

Tujuannya bukan formalitas. Permintaan yang datang lewat obrolan hanya diketahui dua pihak —
tim tak bisa membacanya, pemilik tak punya tempat menugaskan, dan modulnya tak meninggalkan
jejak siapa mengerjakan apa.

### Kapan WAJIB issue
Fitur baru · perubahan yang **dilihat sekolah** · perubahan **skema DB** · apa pun yang butuh
**keputusan produk** · pekerjaan yang lebih dari satu PR.

### Kapan TIDAK perlu
Bug yang jelas & sempit · koreksi teks/label · dokumentasi · tindak lanjut langsung dari
komentar review PR.

Ragu → buat issue. Murah, dan bisa ditutup. **Ambang ini yang menjaga aturannya hidup:** kalau
setiap permintaan sepele jadi issue, orang akan mulai melewatinya diam-diam, dan sekali dilewati
tanpa akibat, aturannya mati.

### Yang dilakukan agen
1. **Telusuri kode secukupnya** untuk mengisi "temuan awal" & menemukan blocker — jangan menebak.
2. **Buat issue** pakai template `.github/ISSUE_TEMPLATE/pekerjaan.md`, beri **label `modul:*`**
   (itu yang membentuk catatan per modul), plus `butuh-keputusan` bila ada yang menggantung.
3. **BERHENTI.** Jangan koding, jangan buat cabang, **jangan menugaskan diri sendiri**.
   Penugasan adalah tindakan pemilik; tim juga perlu ruang memberi masukan/merevisi ide.
4. Laporkan nomor issue-nya ke pemilik, beserta keputusan yang masih menggantung (bila ada).

🔑 **Pemilik boleh melewatinya** dengan bilang "kerjakan sekarang" — issue tetap dibuat sebagai
catatan, pekerjaan jalan terus. Aturan ini mengatur bawaan, bukan memenjarakan.

### Blocker yang baru ketahuan DI TENGAH pengerjaan
Beri tahu **sebelum** melanjutkan: **komentar di issue** (supaya tim ikut melihat) *dan* sampaikan
ke pemilik. Bila keputusannya menghentikan pekerjaan → tambah label `butuh-keputusan`.
Jangan diam-diam memilih tafsir sendiri lalu jalan terus — itu yang menghasilkan pekerjaan yang
"selesai" tapi salah.

### Menutup lingkarannya
PR wajib memuat **`Closes #<nomor>`** di badannya. Itu yang menyambungkan issue → PR → orang,
sehingga `gh issue list --label modul:ujian --state all` menjadi catatan siapa mengerjakan apa
di modul itu. Tanpa baris itu, jejaknya putus.

## 🔴 Aturan #0 — JANGAN commit/push langsung ke `main` (tim 4 orang, sejak 25 Jul 2026)
Semua kerja lewat **cabang + Pull Request**; hanya reviewer yang merge ke `main` (merge = pemicu deploy).
1. **Sebelum mulai**: `git checkout main && git pull` — bila ada migrasi baru, **jalankan migrasi** dulu.
2. **Buat/checkout cabang bertema** SEBELUM menyentuh kode:
   - fitur → `feat/<nama>` · bug → `bugfix/<nama>` · bug ber-issue → cabang baru + pelajari issue-nya.
3. Commit selektif → **`git push -u origin <cabang>`** (BUKAN ke main).
4. **Buka PR ke `main`**: `gh pr create` bila `gh` login; kalau belum, beri user URL
   `https://github.com/Afresto-Next/next/compare/main...<cabang>?expand=1`.
5. Reviewer approve & **merge** → deploy. **JANGAN merge PR sendiri.**
- Bagian "Push backend / Deploy WEB" di bawah = mekanik yang jalan **SETELAH PR merge ke main**,
  dan keduanya **berjalan sendiri** — yang masih dikerjakan orang hanyalah OTA mobile & verifikasi.
  Bukan izin push langsung ke main.
- Perubahan **skill** pun lewat PR (CODEOWNERS).

## Urutan langkah

### 1. Commit (Bash tool = Git Bash / sh, BUKAN PowerShell)
- Pesan multi-baris: **heredoc** `git commit -q -F - <<'EOF' … EOF`. JANGAN `@'…'@` (itu here-string PowerShell → subjek tercemar jadi `@ ...`).
- Akhiri pesan: `Co-Authored-By: Claude Opus 4.8 <noreply@anthropic.com>`.
- Warning "CRLF will be replaced by LF" = normal, abaikan.
- Commit ke **cabang tugasmu** (`feat/*` · `bugfix/*`), **bukan** `main` (lihat Aturan #0). User commit saat diminta.

#### 🔴 JANGAN `git add -A` / `git add <dir>/` — sudah 3x menyapu berkas user
Repo ini menyimpan **banyak berkas kerja user yang belum terlacak**: `docs/bskap/` (gambar+PDF),
`docs/analisis butir soal/`, `elibrary/`, `cloudflare/**/.wrangler/` (cache akun). Sekali `-A`,
semuanya ikut.

Kejadian nyata: `git add docs/` menyeret PDF/xls/gambar BSKAP (25 Jul & 2 Agu); `git add -A`
menyeret **446 berkas** termasuk `wrangler-account.json` (9 Agu).

```sh
git add path/ke/berkas1 path/ke/berkas2        # SATU PER SATU, selalu
git commit -q -F - <<'EOF'
...
EOF
git show --name-only --format="" HEAD | wc -l   # cocok dgn yang kamu niatkan?
```
Kalau jumlahnya melenceng: `git reset --soft HEAD~1 && git reset`, stage ulang yang benar.
Bila sudah ter-push ke **cabang sendiri**, `git push --force-with-lease` aman.

### 2. Migrasi DB — dideteksi per RENTANG rilis (bukan commit TIP)
`.github/workflows/migrate.yml` dipanggil **`docker.yml`** (job `migrasi`, lewat `workflow_dispatch`) setelah semua image sukses, lalu menerapkan migrasi bila `backend/migrations/` berubah pada rentang `dari`..`sampai` — rentang yang **sama** dengan yang dipakai membangun image, dihitung `.github/scripts/rentang-rilis.sh` dari tag penanda **`deploy/docker`** (digeser job `tandai` ke commit yang baru sukses).
- **Migrasi TIDAK harus ada di commit TIP.** Taruh di commit mana pun; rentangnya mencakup seluruh push / rebase-merge. (Aturan "wajib di TIP" berlaku sampai pertengahan Sep 2026, ketika deteksinya masih `git diff HEAD~1 HEAD` — Insiden #3 `docs/kejadian-error.md`: migrasi di commit tengah terlewat, prod menjalankan kode baru di atas skema lama. Jangan menyusun ulang commit atau membuat commit boneka demi aturan yang sudah tak ada.)
- Gagal membaca rentang = **semua dianggap berubah** → migrasi tetap diterapkan (aman: `goose` hanya menjalankan yang belum tercatat). Jadi mode gagalnya condong ke "terlalu rajin", bukan "terlewat".
- 🪤 Jangan mengusulkan `workflow_run` ("setelah Build & Push selesai") — itu **tidak menyala** bila run docker-nya dipicu `GITHUB_TOKEN` (aktor `github-actions[bot]`). Terjadi pada v1.0.1, 17 Sep 2026: image dibangun, migrasi tak pernah dipanggil, tanpa galat.
- Migrasi jalan **otomatis** di self-hosted runner VM setelah build. `run --rm migrate` sinkron → job GAGAL keras bila error (bukan senyap).
- Perlu memaksa (mis. migrasi tertunda dari deploy yang gagal): tab **Actions → "Migrate DB (self-hosted)" → Run workflow**, biarkan `paksa` tercentang — rentang diabaikan.
- **Verifikasi migrasi**: cek tab **Actions → "Migrate DB" hijau** untuk commit itu (`gh` CLI **tersedia**: `gh run list --workflow="Migrate DB (self-hosted)" --limit 1` — agen bisa cek sendiri, tak perlu menyuruh user). Langkah **rollout** di workflow yang SAMA ("Migrate DB + rollout container (self-hosted)") menukar container **sesudah** migrasi — urutannya terjamin, bukan kebetulan waktu poll.
- **SEBELUM** push migrasi, verifikasi SQL-nya via psql `BEGIN; … ROLLBACK;` di DB lokal. 🪤 Samakan dulu DB lokal ke migrasi terbaru (`goose … up`) — DB dev yang tertinggal membuat hasil uji menyesatkan, dan gejalanya menipu: kolom yang kurang pada tabel ber-`SELECT *` muncul sebagai **404 "sekolah tidak ditemukan"**, bukan galat kolom. Lihat skill `afresto-db-change` / jebakan-rekayasa §4.
- 🔴 **Nama berkas migrasi = STEMPEL WAKTU** (`YYYYMMDDHHMMSS_nama.sql`, sejak 15 Sep 2026) — buat HANYA lewat `bash backend/scripts/migrasi-baru.sh nama_snake`; JANGAN mengetik nomor urut (`00357_…`): `cek-migrasi.sh`/CI menolaknya. Nomor urut adalah satu pencacah yang dibagi 9 orang → tabrakan lahir SETELAH PR hijau (5× dalam 6 minggu; 15 Sep `00345×2` menghentikan migrasi prod). Prod `goose up -allow-missing` → urutan merge tak penting; berkas 5-digit lama dibiarkan. Rincian: `docs/technique/11-migrasi-stempel-waktu.md`.
- **Tepat sebelum merge** PR yang menyentuh `backend/internal/db/` (sqlc): `git fetch origin && git merge origin/main` → bila `querier.go`/`models.go` konflik, selesaikan dengan `sqlc generate`, bukan tangan. Tabrakan kode hasil generate adalah sisa risiko yang tak diselesaikan stempel waktu.

#### 🔴 Kenapa nomor urut ditinggalkan — jangan hidupkan lagi
Nomor kembar membuat **goose PANIK di `sortAndConnectMigrations`** — bukan galat SQL, jadi mudah
salah dibaca; seluruh migrasi prod berhenti sampai dibereskan.
✅ Tak ada kerusakan data: panik terjadi saat *mengumpulkan* daftar, sebelum satu pun dijalankan.

Nomor urut adalah **satu pencacah yang dibagi sembilan orang**, jadi tiap pagar per-PR hanyalah
balapan: 9 Agu 2026 nomor dipilih saat membuat cabang lalu bentrok saat merge, dan perbaikan
pertamanya **masih bentrok** karena menebak lagi; 15 Sep 2026 tabrakan bahkan lahir **sesudah** PR
hijau. Itu sebabnya sejak 15 Sep namanya stempel waktu (lihat butir di atas) — **jangan** kembali
menghitung `MAX+1`, dan jangan menulis skrip pembantu untuknya: `cek-migrasi.sh` menolak berkas
baru bernomor urut.

Kalau MASIH ketemu berkas 5-digit kembar (peninggalan sebelum 15 Sep): `git mv` yang merge
belakangan ke **nama stempel waktu** (`bash backend/scripts/migrasi-baru.sh` untuk formatnya), PR
kecil, merge, lalu **Actions → "Migrate DB (self-hosted)" → Run workflow** dengan `paksa`.
🪤 Nomor lama sering dirujuk di luar berkas migrasi (`docs/plan/*`, `TODO.md`, komentar kode) —
jangan `sed` global; nomor yang sama bisa milik migrasi lain yang harus tetap.

### 3. Push backend (SETELAH PR merge ke `main` — lihat Aturan #0)
Merge PR → `main` diperbarui → GHCR → workflow **"Migrate DB + rollout container (self-hosted)"** menukar
`api` lalu `api2` **satu per satu**, dengan probe sehat langsung ke IP tiap instance di antaranya.
Tak ada perubahan backend = tak ada yang ditukar. (Saat mengembangkan: `git push -u origin <cabang>`
lalu PR — jangan push `main`.)

#### ✅ Deploy backend TANPA KEDIP sejak Sep 2026 — "502 tiap deploy" sudah USANG
Dulu (Jul–Agu 2026, kambuh 6×) membuat-ulang container memacetkan resolver DNS Docker → semua rute
502. **Sudah diatasi** (`docs/ops-deploy-tanpa-kedip.md`):
- **#565** — dua instance kembar `api` + `api2`; Caddy melayani `/api` ke **IP statis** → resolver
  DNS macet tak menjatuhkan apa pun.
- **#997/#1002** — rollout satu per satu bergerbang sehat (probe langsung ke IP instance, digest
  wajib cocok, `image prune` + `df -h`). **Watchtower DIPENSIUNKAN** — jangan disebut/dihidupkan lagi.

➡️ **Jangan menunda merge dengan alasan "502 / restart container"** — itu catatan basi. Yang MASIH
patut ditimbang saat jam ujian/presensi:
- **migrasi yang mengunci tabel panas** (mis. `latihan`, presensi) → jadwalkan di luar jam sibuk;
- selama rollout kode **lama & baru melayani bersamaan** beberapa detik → migrasi wajib additive-dulu
  (skill `afresto-db-change` § Rolling deploy);
- jam merge yang ditetapkan pemilik (mis. "merge ≥ 13.00" saat lomba/ujian) — tanyakan bila ragu.

Pemeriksaan pasca-merge tetap murah: `curl -s -o /dev/null -w "%{http_code}
" https://next.afresto.co/api/v1/auth/me`
→ **401 = sehat**. Bila 502 (seharusnya tak terjadi lagi): **Actions → "Ops — pulihkan API"**
(`status` dulu untuk melihat, `restart-docker` sebagai jalan terakhir) — `docs/ops-auto-pulih.md`.

### 4. Deploy WEB — OTOMATIS tiap merge ke `main` (sejak 17 Sep 2026, #824)

**Tak ada langkah manual.** Workflow **`Deploy Web (Cloudflare)`** (`.github/workflows/deploy-web.yml`)
menyala pada tiap push ke `main`: build dari checkout bersih → `wrangler deploy` → job `tandai`
menggeser tag penanda **`deploy/web`** ke commit itu.

Kenapa ini ada: dulu web di-deploy manual dari laptop → sering terlewat → frontend tertinggal
backend berhari-hari (19–20 Jul 2026: 12 commit web menumpuk, fitur ditandai "LIVE" padahal belum).

- **Dilewati** bila commit hanya menyentuh `docs/**` · `**.md` · `.claude/**` (`paths-ignore`),
  atau bila `web/**` & `cloudflare/web-worker/**` tak berubah sejak penanda `deploy/web`.
  `deploy: skipped` + `changes: success` = produksi memang **sudah sejajar**, bukan kegagalan.
- **Verifikasi — jangan mengaku "sudah tayang" tanpa ini:**
  ```bash
  RID=$(gh run list --workflow="Deploy Web (Cloudflare)" --limit 1 --json databaseId -q '.[0].databaseId')
  gh run view $RID --json jobs -q '.jobs[] | "\(.name): \(.conclusion)"'   # changes · deploy · tandai
  git fetch origin 'refs/tags/deploy/web:refs/tags/deploy/web' -f -q
  git rev-parse --short deploy/web      # HARUS = commit merge-mu
  ```
  Penanda `deploy/web` adalah bukti terkuat: job `tandai` hanya menggesernya bila deploy sukses
  atau dilewati — deploy yang gagal/dibatalkan **tak** menggesernya.
- Cloudflare cache aset ~20 dtk → uji dengan **Ctrl+F5**. (200 tapi ukuran ~397 byte = fallback,
  bukan aset asli.)

#### 🔴 JANGAN `wrangler deploy` dari laptop sebagai langkah rutin
Deploy otomatis berangkat dari `main`; deploy manual berangkat dari commit yang **kamu** pilih.
Bila keduanya berjalan berdekatan, **yang selesai terakhir menang** — produksi bisa MUNDUR ke
commit lebih lama **tanpa satu pun galat**. Deploy manual juga tak menggeser penanda `deploy/web`,
jadi keadaan yang tercatat berbeda dari yang tayang, dan verifikasi di atas justru menyesatkan.

Perlu memaksa deploy (job gagal, secret hilang, atau ingin menayangkan ref tertentu)?
➡️ **Actions → "Deploy Web (Cloudflare)" → Run workflow** pada ref pilihanmu.
`workflow_dispatch` men-deploy **tanpa syarat**, tetap dari checkout bersih, dan tetap
menggeser penanda.

<details><summary>Build lokal — hanya bila Actions sendiri tak bisa dipakai</summary>

`npm run build` membaca **SELURUH working tree** → pekerjaan setengah jadi sesi lain ikut terbit.
Jadi build & deploy dari worktree di commit-mu:
```bash
git worktree remove --force /c/wtd 2>/dev/null; git worktree prune
git worktree add --detach /c/wtd <SHA-commit-mu>
cd /c/wtd && git status --short   # harus KOSONG (bersih)
cd /c/wtd/web && npm ci && npm run build
cd /c/wtd/cloudflare/web-worker && npx wrangler deploy
cd <repo-projectTwo> && git worktree remove --force /c/wtd && git worktree prune
```
- 🔥 **Path worktree WAJIB PENDEK** (`/c/wtd`) — scratchpad dalam + nama PDF kaldik DKI
  yang panjang → error Windows *"Filename too long"* saat checkout.
- 🪄 **Jangan `rm -rf /c/wtd`** — pemeriksaan keselamatan Claude Code menolaknya (terbaca
  seperti direktori tingkat atas) dan perintahnya TAK dijalankan; pakai `git worktree remove --force`.
- Node **24** + `NODE_OPTIONS=--max-old-space-size=6144` — samakan dengan workflow &
  `web/Dockerfile`. Node 20 gagal (`registerHooks` belum ada); heap 4096 sudah OOM (#1241).
- Verifikasi bundel benar bila perlu: `grep -rl "<penanda fiturmu>" /c/wtd/web/dist/assets/*.js`
  — tapi hati-hati **positif palsu** (penanda umum bisa dari fitur lain).
</details>

### 5. Mobile OTA — repo terpisah, `--environment` WAJIB
> 🔴 **Sebelum OTA apa pun (Exam maupun LMS): baca skill `afresto-ota`** — armada/kanal aktif & rencana
> kanal yang wajib disetujui pemilik. Bagian ini hanya mekaniknya.

```bash
cd "<repo-mobile>"
npx eas update --branch preview --environment preview --message "…" --non-interactive
```
- 🔥 `--environment` **WAJIB** (preview/production) — tanpa itu update salah environment/gagal.
- Repo mobile **punya remote GitHub** (`Afresto-Next/afresto-next-mobile`) → berlaku **Aturan #0**:
  cabang → PR → merge, jangan push langsung ke `main`.
- OTA hanya JS/aset. Perubahan **modul native** → CRASH bila via OTA → wajib **build ulang**.

#### 🔥 `eas update` mengirim WORKING TREE, bukan commit
Sama persis dengan `npm run build` di langkah 4 — **seluruh direktori kerja** ikut terbundel,
termasuk pekerjaan setengah jadi sesi lain. Tanda `*` pada baris `Commit <hash>*` di hasil
publikasi = **tree kotor**.

**WAJIB tepat sebelum publish** — cetak, lalu **cocokkan** dengan baris `Commit` di hasil:
```bash
echo "publish dari: $(git branch --show-current) @ $(git log --oneline -1 --format=%h)"
git log --oneline HEAD..origin/main   # KOSONG = tak ada pekerjaan orang lain yang tertinggal
```
- **Publikasikan dari `main`**, bukan cabang fitur. Dari cabang, pekerjaan orang lain yang sudah
  merge **HILANG** dari channel — OTA mengganti **seluruh** bundel, tidak menambal.
- **Produksi**: pinggirkan dulu perubahan tak-commit milik sesi lain
  (`git stash push -- <berkas>` … `git stash pop`). Produksi tak boleh membawa kode yang belum ditinjau.

#### 🚨 Cabang bisa BERPINDAH di tengah pekerjaan (banyak tab agent, satu klon)
Kejadian **20 Agu 2026**: publikasi preview jelas dari `main @ d0938fa`; perintah **berikutnya**
mendapati `HEAD` sudah di cabang lain `@ 8126a50` — sesi lain berpindah cabang di klon yang sama.
**Produksi sempat menjalankan kode 3 PR lebih lama**, tanpa satu pun error.

➡️ **Jangan berasumsi cabang masih sama antar-perintah.** Cetak ulang tiap kali (perintah di atas).
➡️ **Pencegahan sesungguhnya: OTA dari WORKTREE**, sama seperti deploy web di langkah 4 —
sesi lain tak bisa menggeser cabangnya:
```bash
rm -rf /c/wtm 2>/dev/null; git worktree add --detach /c/wtm <SHA-commit-mu>
cd /c/wtm && git status --short          # harus KOSONG
npm ci && npx eas update --branch <ch> --environment <env> --message "…" --non-interactive
cd <repo-mobile> && git worktree remove --force /c/wtm && git worktree prune
```
🪤 Path worktree **pendek** (`/c/wtm`) — alasan sama dengan langkah 4.
🪤 `npm ci` di worktree perlu waktu; untuk OTA kecil boleh tetap di klon utama **asal** verifikasi
cabang+commit di atas dijalankan dan hasilnya cocok.

## 🏢 GHCR & organisasi GitHub — repo kini di org `Afresto-Next`
Repo (`next`, `afresto-next-mobile`, `afresto-claude-skills`) pindah dari `ristology/*` → **org `Afresto-Next`** (20 Jul 2026). Runbook transfer lengkap: **`docs/runbook-transfer-next-org.md`**.
- 🚨 **Transfer repo ke org = path GHCR ikut owner → produksi BEKU DIAM-DIAM** (riwayat 20 Jul 2026, era Watchtower). CI tag image `ghcr.io/${GITHUB_REPOSITORY_OWNER}/afresto-next-{api,web,migrate}` — owner mengikuti pemilik repo. Setelah transfer, image baru masuk `ghcr.io/afresto-next/*` TAPI VM `docker-compose.prod.yml` masih pull `ghcr.io/${GHCR_OWNER:-ristology}/*` → **produksi tak update** (image lama tetap jalan, TANPA error). **Package GHCR TIDAK ikut pindah** (tetap milik akun lama; org bikin package BARU yang **private**).
  **FIX di VM** (`~/afresto-next`): set `GHCR_OWNER=afresto-next` di `.env` → `docker login ghcr.io` (PAT `read:packages`) → `pull api web migrate` → `up -d` → (riwayat 20 Jul 2026: saat itu Watchtower juga harus di-restart agar memakai kredensial baru — Watchtower kini sudah dipensiunkan, rollout lewat runner memakai kredensial segar tiap job).
  **Runner self-hosted + variabel Actions `DEPLOY_DIR` IKUT pindah otomatis** (tak perlu daftar ulang; tetap verifikasi Settings→Actions→Runners online). **Rollback**: balik `GHCR_OWNER` lama + pull/up. 🚫 **JANGAN hapus package `ghcr.io/ristology/*` lama** sampai path baru stabil beberapa siklus.
- 🪤 **`docker compose pull` (tanpa argumen) GAGAL untuk image `:local`** (caddy/backup dibangun DI VM, bukan GHCR) → *"pull access denied … afresto-next-caddy"* — **WAJAR, abaikan**. Pull selektif `pull api web migrate`. `up -d` tak menariknya (image lokal sudah ada).

## Verifikasi tanpa akses langsung (probe dari luar)
- **Rute baru ada?** `curl -o /dev/null -w '%{http_code}' https://afresto.co/api/v1/<rute>` → **401 = terdaftar** (backend baru naik), **404 = belum**. Host benar: `afresto.co` / `origin.afresto.co` + prefix `/api/v1`. `api.afresto.co` TIDAK ADA (selalu 404).
- **Migrasi `schools` sehat?** `GET https://afresto.co/api/v1/public/branding?subdomain=demo` → 200 = `SELECT * schools` sehat.
- **Perubahan PERILAKU** (bukan rute baru) tak bisa di-probe → jangan klaim "terverifikasi", sebut tunggu rollout selesai (Actions hijau) / uji di `next.afresto.co` (demo, bebas dicoba).

## 🔥 Checklist ringkas sebelum bilang "selesai"
0. Backend? `gofmt -l backend` kosong + `go build`/`vet` hijau + test menyertai (afresto-testing).
1. `git status` → hanya berkasku ter-stage; sesi lain utuh.
2. Migrasi (bila ada) ber-stempel waktu dari `migrasi-baru.sh`; Actions
   **"Migrate DB + rollout container (self-hosted)"** hijau untuk deploy itu (boleh di commit mana
   pun — deteksinya per rentang). 🪄 Nama workflow itu PANJANG:
   `gh run list --workflow="Migrate DB (self-hosted)"` gagal *"could not find any workflows
   named"* — pakai nama utuhnya, atau `gh workflow list` dulu.
3. Web: Actions **"Deploy Web (Cloudflare)"** hijau untuk commit merge-mu **dan** penanda
   `deploy/web` sudah bergeser ke sana. JANGAN `wrangler deploy` manual — balapan dengan deploy
   otomatis bisa memundurkan produksi tanpa galat.
4. OTA pakai `--environment`, **dari `main`**, dan cabang+commit dicetak lalu **dicocokkan**
   dengan baris `Commit` di hasil publikasi (`*` = tree kotor, kerja sesi lain ikut terkirim).
5. Backend siap diuji setelah workflow **"Migrate DB + rollout container (self-hosted)"** hijau; web tunggu workflow selesai (±3–5 mnt) lalu Ctrl+F5.
6. Sentuh auth/nilai? Pertimbangkan `/code-review` pada diff dulu.

Terkait: `afresto-db-change` · `afresto-code-style` (arsitektur berlapis) · `afresto-testing` · `docs/plan/00` (gerbang mutu) · memori `afresto-next-jebakan-rekayasa` (§11b migrate.yml, §11 heredoc), `afresto-next-progress-2026-07-17-sore` (pola worktree), `afresto-next-gcp-vm-deploy`, `afresto-next-frontend-cloudflare-worker`.
