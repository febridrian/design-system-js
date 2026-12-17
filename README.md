# Jobseeker Design

Situs dokumentasi Jobseeker Design System: foundations (warna, tipografi, spacing, motion, ikon, ilustrasi), semua komponen dengan demo, panduan EN/ID, props, info Figma, pola produk, dan unduhan.

## Isi folder

| File | Fungsi |
|---|---|
| `index.html` | Seluruh situs: halaman, kode komponen (bundle.js/css), token, panduan, data Figma |
| `icons-jobseeker.js` | 1.299 ikon (4 gaya) untuk halaman Ikon dan unduhan |
| `illustrations-jobseeker.js` | 110 ilustrasi untuk halaman Ilustrasi |
| `downloads/mobile/` | Token iOS, Android, dan Flutter yang dirakit jadi ZIP di halaman Unduhan |
| `.nojekyll` | Supaya GitHub Pages menyajikan file apa adanya |

Semua file wajib ikut diunggah, dengan struktur folder seperti ini.

## Publish ke GitHub Pages

1. Buat repository baru di GitHub (mis. `jobseeker-design`).
2. Unggah seluruh isi folder ini ke root repository (Add file → Upload files), lalu Commit.
3. Buka **Settings → Pages**, pilih **Deploy from a branch**, branch `main`, folder `/ (root)`, lalu Save.
4. Tunggu 1–2 menit. Situs tampil di `https://<username>.github.io/<nama-repo>/`.

Lewat terminal:

```bash
git init && git add . && git commit -m "Jobseeker Design site"
git branch -M main
git remote add origin https://github.com/<username>/<nama-repo>.git
git push -u origin main
```

## Catatan

- Situs memuat React 18 dan font Plus Jakarta Sans dari CDN (cdnjs, Google Fonts), jadi perlu internet.
- Navigasi memakai hash (`#components`, `#c-Button`), jadi tidak perlu pengaturan server atau halaman 404 khusus.
- Membuka `index.html` langsung dari disk (file://) bisa jalan, tetapi halaman Ikon/Ilustrasi dan unduhan token mobile butuh server. Untuk mencoba di komputer: `python3 -m http.server` lalu buka http://localhost:8000.
- Tombol "Beri masukan" di luar Claude mengarah ke halaman Kontribusi.
