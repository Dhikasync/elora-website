# ELORA Digital Websites

Situs statis satu halaman (single-page) untuk ELORA Digital Websites.
Seluruh CSS, JS, dan gambar sudah tertanam di dalam `index.html` sebagai data URL,
jadi tidak ada proses build dan tidak ada dependensi npm untuk situsnya.

- Situs: https://elora-digital-business.netlify.app/
- Repository: https://github.com/Dhikasync/elora-website

## CI/CD — GitHub Actions → Netlify

Pipeline ada di `.github/workflows/deploy.yml`:

- `push` ke `main` → deploy produksi ke URL utama.
- `pull_request` ke `main` → deploy draft/preview (`pr-<nomor>`).
- `workflow_dispatch` → deploy produksi manual dari tab Actions.

### 1. Buat personal access token Netlify

1. Buka https://app.netlify.com/user/applications#personal-access-tokens
2. **New access token** → beri nama, tentukan expired date → **Generate token**.
3. Salin tokennya (tidak bisa dilihat lagi setelah keluar halaman).

### 2. Ambil Project ID situs (opsional)

**Project configuration → General → Project details → Project information → Project ID.**
Kalau tidak diisi, workflow memakai domain `elora-digital-business.netlify.app` sebagai pengganti.

### 3. Tambahkan Secrets di GitHub

Buka **repo → Settings → Secrets and variables → Actions → New repository secret**:

| Nama | Wajib | Nilai |
| --- | --- | --- |
| `NETLIFY_AUTH_TOKEN` | Ya | Token dari langkah 1 |
| `NETLIFY_SITE_ID` | Tidak | Project ID dari langkah 2 |

### 4. Uji

Lakukan `git push origin main`, lalu cek tab **Actions** di GitHub dan **Deploys** di Netlify.

### Catatan penting

- Pilih **salah satu** antara GitHub Actions ini atau *Git integration* bawaan Netlify
  (Site configuration → Build & deploy → Continuous Deployment). Kalau keduanya aktif,
  satu push akan memicu dua deploy.
- Workflow memakai `netlify-cli@27.22.0` dan Node.js 22 (versi CLI terbaru mensyaratkan Node ≥ 22.13).
- Folder `dist/` dibuat sementara oleh workflow agar hanya `index.html` yang di-upload;
  folder `.git/` dan file konfigurasi tidak ikut ter-deploy.
- `netlify.toml` mematikan *asset optimization* karena HTML sudah mandiri dan berisi
  gambar base64 besar.

## Deploy manual dari lokal (opsional)

```bash
npx netlify-cli@27.22.0 login
npx netlify-cli@27.22.0 link --name elora-digital-business
npx netlify-cli@27.22.0 deploy --dir=. --prod
```
