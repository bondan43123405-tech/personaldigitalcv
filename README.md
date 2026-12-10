# Personal Digital CV — Bondan Hasanain

Website CV digital statis menggunakan HTML5, CSS3, dan JavaScript vanilla. Tidak membutuhkan backend, API key, atau proses build.

## Menjalankan secara lokal

Buka `index.html` di browser, atau jalankan server lokal sederhana:

```bash
python -m http.server 8000
```

Lalu buka `http://localhost:8000`.

## Deploy ke GitHub Pages

1. Buat repository GitHub baru.
2. Upload seluruh isi folder project.
3. Buka **Settings → Pages**.
4. Pilih **Deploy from a branch**, branch `main`, folder `/ (root)`.
5. Simpan dan tunggu proses deployment.

## Deploy ke Vercel

1. Push project ke repository GitHub.
2. Import repository di Vercel.
3. Pilih framework preset **Other**.
4. Biarkan Build Command dan Output Directory kosong/default karena ini website statis.
5. Klik **Deploy**.

## Data yang masih perlu dilengkapi

- Foto profil pada area portrait.
- Periode, divisi, tugas, dan pencapaian magang di PT PLN (Persero) UP2B Jateng & DIY.
- Detail tiga proyek: nama, deskripsi, teknologi, peran, hasil, dan gambar.
- Detail dokumen/sertifikat dari MG Suites Hotel Semarang dan PT PLN (Persero) UP2B Jateng & DIY.
- URL profil GitHub dan LinkedIn.
- Riwayat sekolah sebelumnya (opsional).
- Ganti `https://your-domain.example` pada structured data dengan URL website setelah dipublikasikan.

## Struktur file

- `index.html` — konten, metadata SEO, dan struktur semantik.
- `styles.css` — tampilan, responsivitas, dan animasi.
- `script.js` — navigasi mobile, animasi reveal, dan tahun footer.
- `assets/` — tempat menyimpan gambar dan dokumen CV.
