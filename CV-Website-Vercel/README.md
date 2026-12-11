# CV Website — Naufal Adinata

Website statis (HTML saja), tidak perlu build.

## Upload ke Vercel

**Cara 1 — lewat GitHub (disarankan)**
1. Buat repository baru di GitHub, lalu upload semua isi folder ini (index.html, vercel.json, folder assets).
2. Buka vercel.com → Add New → Project → pilih repository tadi.
3. Framework Preset: **Other**. Build Command & Output Directory dikosongkan.
4. Klik **Deploy**. Selesai — alamatnya seperti `namaproject.vercel.app`.

**Cara 2 — lewat terminal**
```
npm i -g vercel
cd folder-ini
vercel --prod
```

## Mengubah isi
Semua data ada di `index.html`, di blok `const CV = { ... }`.
- LinkedIn: ganti `linkedin:` dengan URL profil kamu (mis. `https://www.linkedin.com/in/username`).
- Ganti CV: timpa `assets/CV_Naufal_Adinata.pdf` (gambar pratinjau CV ada di `assets/` juga).
