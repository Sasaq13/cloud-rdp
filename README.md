# Cloud RDP — GitHub Actions

RDP sementara di runner GitHub (Windows Server 2022/2025 atau Linux via Docker + xRDP), ditembus lewat FRP atau Pinggy, dengan estafet otomatis: setiap sesi memicu sesi berikutnya sendiri dan memulihkan file Desktop/Documents/Downloads/Workspace dari checkpoint sebelumnya.

## Isi repo

Salin persis dengan struktur ini:

```
.github/workflows/cloud-rdp.yml
.github/workflows/cloud-rdp-watchdog.yml
```

## 1. Secrets (Settings → Secrets and variables → Actions)

| Nama | Wajib | Nilai |
| --- | --- | --- |
| `RDP_USER` | untuk watchdog | username RDP, mis. `admin` |
| `RDP_PASS` | untuk watchdog | password RDP |
| `FRP_TOKEN` | opsional | token FRPS; kalau kosong dipakai `public.freefrp.com` |

## 2. Variables (opsional, tab Variables)

Dipakai watchdog saat memicu sesi baru. Default kalau tidak diisi:

| Nama | Default |
| --- | --- |
| `RDP_OS` | `win2022` |
| `RDP_PRESET` | `standard` |
| `RDP_TUNNEL` | `frp` |
| `RDP_MINUTES` | `330` |
| `RDP_FRP_SERVER` | `140.238.31.98:8000` |
| `RDP_FRP_RANGE` | `10000-60000` |
| `RDP_SESSION` | `rdp-main` |
| `RDP_EXTRA_B64` | kosong |

## 3. Jalankan pertama kali (manual)

Actions → **Cloud RDP** → **Run workflow**, isi:

| Input | Nilai |
| --- | --- |
| `session_id` | `rdp-main` |
| `os_type` | `win2022` (atau `ubuntu24`, `win2025`, dll.) |
| `preset` | `standard` (atau `coding`, `gaming`, `office`, `design`, `render3d`, gabung pakai koma) |
| `tunnel` | `frp` |
| `username` | sama dengan `RDP_USER` |
| `password` | sama dengan `RDP_PASS` |
| `minutes` | `330` |
| `frp_server` | `140.238.31.98:8000` |
| `frp_range` | `10000-60000` |
| `extra_b64` | kosong, atau contoh di bawah |

Tanpa `extra_b64`, rantai tetap jalan: `chainId` dibuat otomatis (`rdp-YYYYMMDD-HHMMSS`), `chainMax = 0` (tanpa batas), `autoChain = true`.

`extra_b64` = base64 dari JSON:

```json
{"chainId":"rdp-pertama","chainMax":0}
```

Base64 siap pakai untuk JSON di atas:

```
eyJjaGFpbklkIjoicmRwLXBlcnRhbWEiLCJjaGFpbk1heCI6MH0=
```

Field JSON yang dikenali: `gdrive` (bool), `wallpaper` (URL), `devPkgs` (array nama paket), `startupScript` (string), `chainId`, `chainStep`, `chainMax` (0 = tanpa batas), `autoChain` (false = matikan estafet).

Generate sendiri dari PowerShell:

```powershell
[Convert]::ToBase64String([Text.Encoding]::UTF8.GetBytes('{"chainId":"rdp-pertama","chainMax":0}'))
```

Endpoint FRP muncul di log step **Hubungkan Jaringan & Jalankan Sesi** (`FRP aktif: host:port`) dan di file `sessions/<session_id>.json` yang di-commit ke repo (untuk sesi Windows), atau di log Pinggy kalau FRP gagal.

## 4. Cara estafet bekerja

1. Step `cfg` membaca `extra_b64`: `has_chain=true` selama `autoChain` tidak `false` dan `chainMax` masih di atas `chainStep`.
2. Step `run_tunnel` menunggu `minutes - 15` menit (dipangkas kalau setup lama, supaya tidak menabrak job timeout 360 menit), lalu menutup frpc.
3. Step `pack_chain` mengemas Desktop/Documents/Downloads/Workspace, `upload_chain` mengunggah artifact `rdp-chain-<chainId>-s<step>` (retensi 2 hari).
4. Step `trigger_next` membangun `extra_b64` baru dengan `chainStep + 1` lalu memanggil `POST /repos/{owner}/{repo}/actions/workflows/cloud-rdp.yml/dispatches` memakai `GITHUB_TOKEN`. Dispatch lewat `workflow_dispatch` tetap membuat run baru walau memakai token Actions sendiri; workflow perlu `actions: write` (sudah ada di file).
5. Run berikutnya berjalan ±15 menit sebelum sesi sekarang berakhir, memulihkan artifact `rdp-chain-<chainId>-s<step sebelumnya>` ke `C:\RDP_Restore` (Windows) atau `/home/<user>` di container `rdp-desktop` (Linux).

`chainMax = 0` berarti estafet berjalan terus sampai dihentikan manual. Untuk menghentikan: Actions → Cloud RDP → menu `...` → Disable workflow, atau kirim `extra_b64` berisi `"autoChain": false`.

## 5. Watchdog

`cloud-rdp-watchdog.yml` jalan tiap 15 menit (cron `*/15 * * * *`) dan bisa dijalankan manual. Ia mengecek apakah ada run `cloud-rdp.yml` berstatus `in_progress` atau `queued`; kalau tidak ada, ia memicu sesi baru dari secrets/variables di atas. Fungsinya menutup celah kalau rantai putus (mis. run di-kill runner, dispatch gagal, atau estafet sengaja dimatikan sementara).

- Di repo privat, jadwal cron otomatis nonaktif setelah 60 hari tanpa aktivitas repo. Di repo publik tetap jalan.
- Kalau `RDP_USER`/`RDP_PASS` belum diisi, watchdog keluar tanpa melakukan apa-apa.
- Workflow privat butuh `actions: write` (ada di file) untuk dispatch dan cek run.

## 6. Catatan operasional

- Batas satu job GitHub-hosted runner: 6 jam. `minutes` dibatasi 10–330 (di atas 330 direset ke 330).
- `extra_b64` saat dispatch dibatasi 65.535 karakter dan maksimal 10 input `workflow_dispatch`; workflow ini punya tepat 10 input.
- Artifact checkpoint hilang setelah 2 hari; `should_restore` hanya membaca artifact step sebelumnya selama artifact itu belum kedaluwarsa.
- Node `freefrp.com` gratis tanpa SLA: IP/port bisa berubah, port 8000 TCP dan rentang 10000–60000 harus dijangkau dari sisi runner. Kalau gagal, `run_tunnel` otomatis pindah ke Pinggy (URL baru, timeout 60 menit, tidak cocok untuk sesi 330 menit).
- Di repo privat, menit Actions dihitung: Linux ×1, Windows ×2. Satu siklus 330 menit `win2022` memakan 660 menit kuota. Di repo publik pemakaian runner standar gratis.
- Runner Windows bisa memblokir `frpc.exe` sebagai `PUA:Win32/FRProxy`; step `run_tunnel` sudah menambahkan `Add-MpPreference -ExclusionPath` untuk folder frp sebelum menjalankan biner.
- File `sessions/<session_id>.json` di-commit ke branch yang sedang berjalan oleh `run_tunnel`; butuh izin `contents: write` (ada di file).
