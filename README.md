# CINEPHILE

CINEPHILE adalah katalog film berbasis TMDB. Jelajahi film yang sedang tren, tayang, atau berperingkat tinggi. Gunakan pencarian dan filter genre untuk menemukan film, lalu simpan pilihan ke Favorit.

[Demo CINEPHILE](https://cinephile-red.vercel.app/)

## Menjalankan lokal

Butuh Node.js 20.9 atau lebih baru dan kunci API TMDB. Tambahkan `TMDB_API_KEY` ke `.env.local` di direktori root, lalu jalankan:

```bash
npm ci
npm run dev
```

Buka <http://localhost:3000>. Jalankan `npm run lint` untuk memeriksa kode atau `npm run build` untuk membuat build produksi.

Stack proyek ini mencakup Next.js App Router, React, TypeScript, dan Tailwind CSS.
