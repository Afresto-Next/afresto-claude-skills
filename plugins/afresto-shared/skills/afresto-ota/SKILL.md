---
name: afresto-ota
description: >-
  WAJIB dibaca SEBELUM SETIAP OTA (eas update / scripts/ota.mjs) aplikasi Afresto Exam atau
  aplikasi mobile LMS Afresto Next, dari repo mana pun. Berisi: daftar armada/kanal AKTIF per
  aplikasi & platform, cara memutuskan sasaran dari label PR & diff, RENCANA kanal yang wajib
  disetujui pemilik sebelum terbit, dan jebakan (armada dorman, iPhone ikut kanal production,
  runtime LMS tetap tanpa pagar sidik jari, eas update mengirim working tree), APK preview Exam
  terpisah (co.afresto.exam.preview, build wajib APP_VARIANT=preview), dan jalur tanpa laptop
  Konsol Platform → Rilis Aplikasi. Picu saat: "kirim OTA", "OTA ke produksi", "preview Exam",
  build APK preview, menerbitkan update Expo, atau sesudah PR aplikasi di-merge.
---

# OTA tepat sasaran — Afresto Exam & LMS mobile

Kenapa skill ini ada: **5 Des 2026** OTA #2254 terkirim ke **5 armada** padahal yang perlu hanya
2 (Android 1.1.0 + iOS). Tak ada yang rusak, tapi tiap OTA yang tak perlu menambah risiko ke HP
siswa tanpa manfaat. Penyebabnya bukan kode — daftar armada tak membedakan yang aktif, dan agen
mengikuti saran "kirim ke armada lain juga". Keputusan pemilik: **kirim hanya ke yang perlu**.

## 🔴 Lima langkah — jangan dilewati, jangan dari ingatan

1. **Kenali aplikasinya.** Afresto Exam (`Afresto-Next/afresto-exam`) atau LMS mobile
   (`Afresto-Next/afresto-next-mobile`). Keduanya punya kanal `production`, tapi armadanya berbeda.
2. **Baca daftar armada TERKINI** — bukan dari memory, bukan dari skill ini saja:
   - Exam: `node scripts/ota.mjs --daftar` dari worktree `main` afresto-exam (sumber kebenaran:
     tabel `ARMADA` di skrip itu). Tabel di bawah hanya potret.
   - LMS: tabel § LMS di bawah + `eas.json` repo mobile.
3. **Tentukan platform yang terkena perubahan.**
   - Exam: label PR **`platform:android` · `platform:ios` · `platform:keduanya` · `platform:tanpa-app`**
     (tepat satu, wajib). Ragukan labelnya: baca diff — kode yang dijaga `Platform.OS === 'ios'`
     bukan "keduanya". `tanpa-app` (skrip/dokumen) = **tak perlu OTA sama sekali**.
   - LMS: bawaan **keduanya**; satu platform saja bila perubahan dijaga `Platform.OS` atau berkas
     `*.ios.tsx`/`*.android.tsx`.
   - Gerbang server yang hanya menyala di satu platform (mis. kunci runtime iPhone #2257) →
     OTA hanya ke platform itu, walau kodenya ikut terkirim di bundel platform lain kelak.
4. **Sajikan RENCANA ke pemilik dan TUNGGU "kirim OTA …"** (format di bawah). Merge PR **bukan**
   izin OTA. Izin satu OTA tak berlaku untuk OTA berikutnya.
5. **Terbitkan per armada** (satu armada = satu `--platform`), cocokkan runtime hasil terbit, catat
   log (Exam: `docs/feature/ujian/rilis-afresto-exam.md` di repo next).

### Format rencana (wajib, sebelum menerbitkan apa pun)

| Aplikasi | Armada | Kanal · platform | Runtime | Kenapa dikirimi |
|---|---|---|---|---|
| Exam | `ios` | production · ios | `90353774` | PR #188 `platform:ios`, gerbang hanya di iPhone |

**Sengaja TIDAK dikirimi:** `production` (Android) — gerbang tak menyala di Android; `preview` — bukan
HP siswa; armada dorman — tak bisa membuka soal.

Sebut juga: commit yang diterbitkan, `fingerprint:compare` (Exam), PR berpasangan di backend yang
harus tayang DULU, dan apakah ada ujian yang sedang berjalan.

## Afresto Exam — armada (potret 24 Des 2026; sumber kebenaran `ota.mjs --daftar`)

| Status | Armada | Kanal · platform | Runtime | Catatan |
|---|---|---|---|---|
| ✅ aktif | `production` | production · android | `85f1babf` | Play 1.1.0 — **satu-satunya Android yang bisa membuka soal** |
| ✅ aktif | `ios` | production · ios | `90353774` | App Store 1.1.0 build 3 = TestFlight build 3 (biner sama) |
| 🧪 uji | `preview` | preview · android | `8a0cc232` | APK **"Afresto Exam Preview"** `co.afresto.exam.preview` (build `5ed1c118`, exam#193) — berdampingan dengan Play Store, **bukan HP siswa** |
| 💤 dorman | `production-1.0` | production · android | `c1b93a12` | Play 1.0 — tertahan Integritas |
| 💤 dorman | `probe` | probe · android | `cffcb994` / `72fc9888` | APK sideload — tertahan Integritas |

- **Keputusan pemilik 5 Des 2026:** OTA Exam hanya ke **Android 1.1.0** dan **iOS App Store**.
- Android selain 1.1.0 tak bisa membuka soal sumatif selama tombol pusat **Integritas AKTIF** dan
  sakelar sekolah "Tolak" (bawaan). `ota.mjs` menolak armada dorman kecuali `--armada-dorman`.
- 🪤 **Dorman bisa hidup lagi**: Integritas dinonaktifkan (rem darurat) atau sekolah memilih
  "Izinkan" → HP lama kembali membuka soal dengan JS lama. Saat itu OTA ke dorman = **keputusan
  pemilik**; sampaikan, jangan putuskan sendiri.
- Build iOS TestFlight **baru** (modul native baru) = runtime baru → OTA dari `main` tak sampai ke
  sana kecuali build itu yang dipakai; uji TestFlight lewat build itu sendiri.
- Prosedur teknis (pin `.gitignore`/`app.json`, cabang `armada/*`) ada di `AGENTS.md` afresto-exam
  dan `rilis-afresto-exam.md` — hanya relevan untuk armada dorman.

### 🧪 APK preview Exam = aplikasi TERPISAH (exam#193, 24 Des 2026)

- Paket **`co.afresto.exam.preview`**, nama "Afresto Exam Preview" → terpasang berdampingan dengan
  Afresto Exam dari Play Store. APK preview lama (`co.afresto.exam`, runtime `85f1babf`, build
  `4dde1a72`) sudah DIGANTI: ia bentrok dengan versi Play; minta pemilik menghapusnya dari HP uji.
- Varian dibentuk `app.config.js` saat `APP_VARIANT=preview` atau `EAS_BUILD_PROFILE=preview`.
  `ota.mjs preview` membawa `APP_VARIANT=preview` sendiri → OTA preview **selalu lewat `ota.mjs`**.
- 🔴 **Build APK preview:** `APP_VARIANT=preview npx eas-cli build --profile preview --platform android`.
  Tanpa variabel itu di laptop → ERRORED di "Configure expo-updates" (build `fecf6ff2`).
- 🔴 **JANGAN menaruh `env` di `eas.json`** — `eas.json` ikut sidik jari: `env` di profil preview
  menggeser runtime production `85f1babf → d21389be` (tertangkap sebelum merge). Setiap perubahan
  `app.config.js`/`eas.json` → buktikan `ota.mjs production --periksa-saja` & `ios --periksa-saja` = matches.
- APK preview tak pernah lolos Integritas (bukan dari Play) → tak bisa membuka soal sumatif. Untuk uji
  alur/tampilan.
- Kalau pemilik menyebut "preview Exam", yang dimaksud APK baru ini; sebelum exam#193 merge, `ota.mjs`
  di `main` masih menunjuk APK lama.

## LMS mobile (afresto-next-mobile)

| Kanal | Siapa | Platform |
|---|---|---|
| `production` | Play Store + App Store (+ APK demo klien) | Android **dan** iOS |
| `preview` | APK uji internal **"Afresto Preview"** `co.afresto.next.preview` (tombol 🧪) — berdampingan dengan versi toko | Android |
| `development` | dev client | — |

- **Bawaan: kedua platform** (`--platform` tak diisi = keduanya). Satu platform saja bila
  perubahannya memang khusus platform itu — sebut alasannya di rencana.
- 🔴 **`runtimeVersion` LMS = string tetap `"1.0.0"`** → SEMUA build production menerima OTA, dan
  **tak ada pagar sidik jari** — penggantinya `node scripts/pagar-native.mjs --platform semua|android|ios`
  (mobile#202/#204: bandingkan dengan build production terakhir per platform, gagal-tertutup). JS yang memanggil modul native baru akan **crash** di build lama.
  Sebelum OTA, periksa diff sejak build produksi terakhir: `package.json` (dependensi native),
  `app.json`/`app.config.js` (plugins), `patches/`. Ada perubahan native → **build baru, bukan OTA**.
- `npx eas update --channel production --environment production --message "…" --non-interactive`
  — `--environment` WAJIB. OTA **preview** LMS: `APP_VARIANT=preview` + `--platform android`
  (tanpa itu bundel dibangun dengan config production).

## 🖱️ Jalur tanpa laptop — Konsol Platform → Rilis Aplikasi (24 Des 2026)

- `super_admin` menekan tombol di **Konsol Platform → Infrastruktur → Rilis Aplikasi** → server memicu
  `ota.yml` di repo aplikasi lewat GitHub (`GITHUB_OTA_TOKEN`) → runner memakai secret `EXPO_TOKEN`.
  LMS: `pagar-native.mjs` lalu `eas update`; Exam: `ota.mjs <armada>`. Exam ditolak saat ada siswa ujian.
  Rincian: next `docs/feature/rilis-aplikasi-konsol.md`; panduan pakai: `docs/catatan/2026-12-24-panduan-kirim-ota-konsol.html`.
- Agen yang diminta "kirim OTA" tetap menyajikan **rencana kanal** dulu. Bila pemilik ingin menekan
  sendiri, arahkan ke tombol Konsol yang sesuai rencana; kalau agen menerbitkan dari laptop, riwayat
  Konsol tak mencatatnya ("perubahan sejak OTA itu" jadi berlebih).
- Pantau hasil: `gh run list -R Afresto-Next/<repo> --workflow ota.yml`.

## 🪤 Jebakan lintas aplikasi

- **iPhone ikut kanal `production`.** `eas update` tanpa `--platform` menerbitkan ke Android **dan**
  iOS, padahal pemeriksaan sidik jari hanya membuktikan satu platform. Exam: selalu lewat `ota.mjs`.
- **`eas update` mengirim WORKING TREE, bukan commit** → terbitkan dari worktree bersih `main`
  (`git status --short` kosong). Pekerjaan setengah jadi sesi lain ikut terbit tanpa galat.
- **PR berpasangan backend ↔ aplikasi: backend tayang DULU** (cek workflow rollout + `auth/me` 401),
  baru OTA.
- **Jangan OTA saat ujian berjalan.** Ragu → tanya pemilik jam & hari.
- `preview` tak menjangkau siswa; mengirim ke sana "biar aman" bukan rilis.
- Saran "armada lain" di akhir keluaran skrip ≠ perintah. Ikuti rencana yang disetujui.

Terkait: `afresto-deploy` §5 (mekanik OTA LMS) · afresto-exam `AGENTS.md` · next
`docs/feature/ujian/rilis-afresto-exam.md` (log OTA Exam).
