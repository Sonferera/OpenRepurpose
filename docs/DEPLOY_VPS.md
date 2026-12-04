# Deploy backend ke VPS (selalu online)

Host: `prized-server-trial` (2 vCPU, 1,9 GB RAM, Ubuntu 24.04, IP `18.196.2.28`).
Port masuk dari internet diblokir security group, jadi satu-satunya jalur publik adalah tunnel Cloudflare dari dalam VPS.

## URL publik (permanen, domain sendiri)

- Studio: `https://openpurpose.web.id/studio/`
- API: `https://api.openpurpose.web.id/api/health`

Keduanya lewat **named tunnel** `openrepurpose` (ID `85fbec00-4b82-41cf-8527-42042b6829fb`): nama tidak berubah saat restart atau reboot. Kredensial tunnel di `/etc/cloudflared/85fbec00-4b82-41cf-8527-42042b6829fb.json` (chmod 600), config ingress di `/etc/cloudflared/config.yml` (dua hostname ke `http://localhost:80`). DNS CNAME untuk kedua hostname dibuat dari laptop via `cloudflared tunnel route dns`, sertifikat akun di `C:\Users\irfan\.cloudflared\cert.pem`.

UI dan API satu origin (nginx menyajikan `web/out` dan proxy `/api`, `/mcp`), jadi tidak ada CORS dan `NEXT_PUBLIC_API_URL` dibiarkan kosong saat build.

## Proses yang jalan

| systemd unit | Fungsi |
| --- | --- |
| `openrepurpose-api` | uvicorn `api.server:app` di `127.0.0.1:8100`, `OPENREPURPOSE_DEVICE=cpu`, `MemoryMax=1300M` |
| `openrepurpose-tunnel` | `cloudflared tunnel --url http://127.0.0.1:80` |
| `nginx` | static `/var/www/openrepurpose` + proxy `/api/`, `/mcp` |

Semua `enabled`, jadi hidup lagi setelah VPS reboot.

## Perintah operasional

```bash
systemctl status openrepurpose-api openrepurpose-tunnel | head -20
journalctl -u openrepurpose-api -n 50
curl -s localhost/api/health
grep -oE 'https://[a-z0-9-]+\.trycloudflare\.com' /var/log/openrepurpose-tunnel.log | tail -1
```

## Update kode / UI

```bash
# di laptop, build dengan API same-origin
cd web && NEXT_PUBLIC_API_URL="" npm run build
# kirim web/out ke /var/www/openrepurpose di VPS, lalu:
systemctl reload nginx
```

Data dan artefak di VPS: `/openrepurpose/data` (50 MB), `/openrepurpose/artifacts/models` (23 MB). Disimpan di luar git karena `.gitignore`.

## Batasan

- Tunnel bernama: alamat tetap. Kalau tunnel bermasalah, cek `systemctl status openrepurpose-tunnel` dan `/var/log/openrepurpose-tunnel.log`. Tunnel dihapus/di-revoke hanya dari akun Cloudflare.
- FE sekarang disajikan nginx di VPS. Kalau mau pindah ke Vercel: build `NEXT_PUBLIC_API_URL=https://api.openpurpose.web.id`, attach domain `openpurpose.web.id` di Vercel, lalu di Cloudflare DNS ganti CNAME apex ke Vercel (CORS untuk `https://openpurpose.web.id` sudah diizinkan API).
- CPU saja: `/api/mix` ~1,0 s. Tidak ada GPU di VPS ini.
- Port 22 dari luar tertutup, jadi akses VPS hanya lewat panel SysCore (`http://localhost:9090/api/tasks/run`).
