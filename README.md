# Gerakan Infaq & Sedekah

Website publik statis untuk program infaq dan sedekah.

## Isi
- `index.html`: halaman publik
- `style.css`: tampilan responsif
- `app.js`: membaca data dari Supabase public views
- `.github/workflows/pages.yml`: deploy otomatis ke GitHub Pages setiap push ke `main`

## Aktifkan GitHub Pages
Di repository GitHub buka **Settings → Pages**, lalu pada **Build and deployment** pilih **Source: GitHub Actions**.

Catatan keamanan: aplikasi ini hanya menggunakan Supabase publishable key dan membaca view publik `zis_public_campaigns`, `zis_public_donors`, dan `zis_public_reports`. Jangan pernah menaruh service_role key atau password admin di file publik.
