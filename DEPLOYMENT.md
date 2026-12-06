# Deploy Production — fscomp.id

## Ringkasan

- **Server**: VPS 1 Hostinger (`187.77.127.250`, hostname panel `vps.fsdev.id`), akses SSH pakai key `~/.ssh/barbarluxe_vps`, user `root`.
- **Lokasi app di server**: `/opt/fscomp-family/fscomp-landing/`
  - `docker-compose.yaml` — definisi container yang jalan (network `coolify`, Traefik label untuk `fscomp.id`)
  - `.env` — env var production (tidak di git)
  - `src/` — clone git repo ini, dipakai buat build image
- **Container**: nama `s2wmuy4o6nu8dov7ox1cowti-002756567765` (nama ini peninggalan Coolify lama, jangan bingung — bukan nama acak buatan sendiri, **jangan diubah** supaya Traefik label & network alias tetap konsisten)

## ⚠️ Riwayat penting: kenapa deploy-nya manual (bukan via Coolify)

Dulu app ini (dan beberapa app lain: katalog.fscomp.id, qc.fscomp.id, arisa.fscomp.id, evolution-api, dll — semua dalam "project" Coolify bernama **"my-first-project"**) dikelola oleh instalasi **Coolify yang jalan di VPS lama (langganan Rumahweb)**. Sebelum VPS itu mati/berhenti, semua container dipindah manual ke VPS Hostinger ini — **tapi Coolify control plane-nya sendiri TIDAK ikut dipindah**, cuma mati bareng VPS lama.

Akibatnya:
- Container tetap hidup & jalan normal di VPS Hostinger (dengan label Coolify lama yang masih menempel, tapi cuma metadata, tidak fungsional lagi).
- **Tidak ada Coolify manapun yang bisa dipakai buat redeploy app ini** — dicek 19 Sep 2026: server toko (`coolify-core.fscomp.id`) punya Coolify sendiri yang masih hidup, TAPI project "my-first-project" tidak terdaftar di situ sama sekali (dicek via API, cuma ada project FScomp.id/fsstore.id/Nexabyte, server cuma "localhost"). VPS Hostinger ini sendiri juga tidak punya instalasi Coolify (cuma ada container `coolify-proxy`+`coolify-sentinel`, peninggalan/komponen pendamping doang, bukan Coolify penuh).
- **Kesimpulan: redeploy HARUS manual pakai Docker langsung** (prosedur di bawah), sampai kapan pun kecuali nanti diputuskan pasang Coolify baru atau pindah app ini ke server toko.

## Prosedur redeploy (kalau ada perubahan kode baru)

1. **Push perubahan ke GitHub** (`git push origin main`) — repo publik: `https://github.com/fazaabdani/fscomp-landing`. Catatan: **tidak ada webhook**, jadi push saja tidak otomatis deploy.
2. **Tarik kode terbaru di server & build image baru**:
   ```bash
   ssh -i ~/.ssh/barbarluxe_vps root@187.77.127.250 "cd /opt/fscomp-family/fscomp-landing/src && git pull origin main"
   ```
   Ambil commit SHA pendek buat nama tag image:
   ```bash
   ssh -i ~/.ssh/barbarluxe_vps root@187.77.127.250 "cd /opt/fscomp-family/fscomp-landing/src && git rev-parse --short HEAD"
   ```
   Build image (ganti `<SHA>` dengan hasil di atas):
   ```bash
   ssh -i ~/.ssh/barbarluxe_vps root@187.77.127.250 "cd /opt/fscomp-family/fscomp-landing/src && docker build -t fscomp-landing:<SHA> ."
   ```
3. **(Opsional tapi disarankan) Test dulu sebelum swap live** — jalankan image baru di port lokal, cek tidak error:
   ```bash
   ssh -i ~/.ssh/barbarluxe_vps root@187.77.127.250 "docker run -d --rm --name fscomp-landing-test -p 127.0.0.1:3099:3000 fscomp-landing:<SHA> && sleep 3 && curl -s -o /dev/null -w 'HTTP:%{http_code}\n' http://127.0.0.1:3099 && docker stop fscomp-landing-test"
   ```
4. **Backup `docker-compose.yaml` lama**, lalu update tag image ke yang baru:
   ```bash
   ssh -i ~/.ssh/barbarluxe_vps root@187.77.127.250 "cp /opt/fscomp-family/fscomp-landing/docker-compose.yaml /opt/fscomp-family/fscomp-landing/docker-compose.yaml.bak-\$(date +%Y%m%d-%H%M%S)"
   ssh -i ~/.ssh/barbarluxe_vps root@187.77.127.250 "sed -i 's|image: .*|image: '\"'\"'fscomp-landing:<SHA>'\"'\"'|' /opt/fscomp-family/fscomp-landing/docker-compose.yaml"
   ```
   (Atau edit manual filenya kalau sed-nya ribet dikutip — cukup ganti baris `image:` jadi `image: 'fscomp-landing:<SHA>'`.)
5. **Swap container** (ini yang bikin fscomp.id restart sebentar, downtime cuma beberapa detik):
   ```bash
   ssh -i ~/.ssh/barbarluxe_vps root@187.77.127.250 "cd /opt/fscomp-family/fscomp-landing && docker compose up -d && docker compose ps"
   ```
6. **Verifikasi dari luar**:
   ```bash
   curl -sI https://fscomp.id
   ```
   Pastikan `HTTP/1.1 200 OK`, dan cek konten yang baru berubah beneran muncul.
7. **(Opsional) Bersihkan image lama** setelah yakin versi baru stabil beberapa hari:
   ```bash
   ssh -i ~/.ssh/barbarluxe_vps root@187.77.127.250 "docker image prune -a --filter 'label!=keep'"
   ```
   (Hati-hati, ini bisa hapus image app LAIN juga yang tidak dipakai container manapun — cek dulu `docker images` sebelum prune kalau ragu.)

## Rollback cepat kalau ada masalah

```bash
ssh -i ~/.ssh/barbarluxe_vps root@187.77.127.250 "cp /opt/fscomp-family/fscomp-landing/docker-compose.yaml.bak-<timestamp> /opt/fscomp-family/fscomp-landing/docker-compose.yaml && cd /opt/fscomp-family/fscomp-landing && docker compose up -d"
```

## Riwayat deploy

| Tanggal | Commit | Catatan |
|---|---|---|
| 2026-12-06 | `832ef7b` | Stat "Rating Google" di landing 4.8 → 4.9 (rating Google Maps naik, keterangan owner; jumlah ulasan baru tidak ditampilkan karena belum diketahui). Image `fscomp-landing:832ef7b`; compose lama dibackup `docker-compose.yaml.bak-20261206-120103` (tag sebelumnya `7885bea` — target rollback). Diverifikasi di production: `/` 200, 4.9 ada dan 4.8 tidak ada di HTML live, 9 `faq-answer-*` tetap ada, `/katalog` dan `/pc` 307 untuk browser biasa, `/katalog` 200 untuk UA WhatsApp. |
| 2026-11-18 | `7885bea` | Jalur `/pc` (katalog PC, `core.fscomp.id/katalog/pc`): `middleware.ts` kini menangani `/katalog` dan `/pc` (pengunjung biasa 307 + query UTM terbawa; user-agent pembuat pratinjau tautan dilayani `app/pc-preview` + `public/og-pc.jpg` 1200x630; Googlebot tidak termasuk). Image `fscomp-landing:7885bea`; compose lama dibackup `docker-compose.yaml.bak-20261118-040401` (tag sebelumnya `0801e13` — target rollback). Diverifikasi di production: `/` 200, `/pc` dan `/katalog` 307 untuk browser biasa, `/pc` 200 + og:image untuk UA WhatsApp, `/og-pc.jpg` 200 image/jpeg. |
| 2026-11-17 | `0801e13` | Pratinjau tautan `/katalog` (WhatsApp/Facebook/Telegram dll.): redirect statis di `next.config.js` diganti `middleware.ts`. Pengunjung biasa tetap 307 ke `core.fscomp.id/katalog` (query UTM ikut terbawa); user-agent pembuat pratinjau (WhatsApp, facebookexternalhit, TelegramBot, Twitterbot, dst., **bukan** Googlebot) dilayani 200 oleh `app/katalog-preview` berisi tag Open Graph + `public/og-katalog.jpg` (1200x630, 120 KB). Image `fscomp-landing:0801e13`; compose lama dibackup `docker-compose.yaml.bak-20261117-035803` (tag sebelumnya `0913dfb` — target rollback). Diverifikasi di production: `/` 200, `/katalog` 307 untuk browser biasa, 200 + og:image untuk UA WhatsApp, `/og-katalog.jpg` 200 image/jpeg. Catatan: WhatsApp menyimpan pratinjau per tautan; bila masih kosong, kirim sekali dengan `?v=2`. |
| 2026-10-27 | `0913dfb` | Konten SEO landing: FAQ 4 → 9 pertanyaan (semua jawaban ada di HTML, atribut `hidden`), H2/hero memuat kata kunci "laptop second/laptop bekas Pekalongan". Image `fscomp-landing:0913dfb`; compose lama dibackup `docker-compose.yaml.bak-20261027-015228` (tag sebelumnya `9cf09dc` — target rollback). Diverifikasi di production: HTTP 200, title sama, 9 `faq-answer-*` di HTML live, `/katalog` tetap 307 ke `core.fscomp.id/katalog`. |
| 2026-10-26 | `9cf09dc` | Semua tombol katalog (hero, kartu Laptop Second, stat LIVE, kartu Aksesoris) diarahkan ke `/katalog` (redirect `next.config.js` → `core.fscomp.id/katalog`, UTM & anchor `#produk-ready` terbawa), bukan lagi `katalog.fscomp.id`/`core.fscomp.id` langsung. Image `fscomp-landing:9cf09dc`; compose lama dibackup `docker-compose.yaml.bak-20261025-224634` (tag sebelumnya `df7eb15` — target rollback). Diverifikasi di production: HTTP 200, link `/katalog` di HTML live, redirect 307 membawa `?utm_source`. |
| 2026-10-23 | `df7eb15` | SEO lokal "laptop second Pekalongan" (H1/title/description) + sinkronisasi perubahan UI yang sudah live. Image `fscomp-landing:df7eb15`; compose lama dibackup `docker-compose.yaml.bak-20261023-135455`. Catatan: image sebelumnya (`ui-20261016-3d56d0e1`, 16 Okt) dibangun dari working copy yang tidak pernah di-commit — sejak ini source di git dan server sama lagi. |
| 2026-09-19 | `8ff0a68` | Deploy manual pertama setelah ketauan Coolify lama sudah mati. Menambahkan `Dockerfile` + `output: 'standalone'` di `next.config.js` supaya build tidak lagi bergantung nixpacks/Coolify sama sekali. |
