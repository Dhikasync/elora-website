# ELORA Digital Websites

Situs statis satu halaman (single-page) untuk ELORA Digital Websites.
Seluruh CSS, JS, dan gambar sudah tertanam di dalam `index.html` sebagai data URL,
jadi tidak ada proses build dan tidak ada dependensi npm.

## Deploy ke Netlify (CI/CD)

Situs Netlify: https://elora-digital-business.netlify.app/
Repository: https://github.com/Dhikasync/elora-website

### Hubungkan repository ke situs Netlify yang sudah ada

1. Buka https://app.netlify.com/ dan pilih situs **elora-digital-business**.
2. Masuk ke **Site configuration → Build & deploy → Continuous Deployment**.
3. Klik **Link to Git provider** / **Connect to Git provider**, lalu pilih **GitHub**.
4. Pilih repository **`Dhikasync/elora-website`** dan branch **`main`**.
5. Biarkan build settings terdeteksi otomatis dari `netlify.toml`, atau isi manual:
   - **Build command:** kosong
   - **Publish directory:** `.`
6. Klik **Save and deploy** / **Trigger deploy → Deploy site**.

Setelah itu, setiap `push` ke branch `main` akan otomatis membuat deploy baru (CI/CD).

### Deploy manual dari lokal (opsional)

```bash
npx netlify-cli login
npx netlify-cli link --name elora-digital-business
npx netlify-cli deploy --prod
```

### Catatan

- Halaman utama dilayani dari `index.html` di akar repository.
- `netlify.toml` mematikan *asset optimization* karena file HTML sudah mandiri
  dan berisi gambar base64 besar.
