# Personal Digital CV — Putriatna Tiasmara

Website Personal Digital CV mahasiswi Teknik Telekomunikasi, Politeknik Negeri Semarang. Dibuat untuk tugas mata kuliah **Manajemen Jaringan Telekomunikasi** dengan metode **Vibe Coding** (AI-Assisted Development). Tema visual: *Soft Crystal Editorial*.

## Fitur
- Single-page scrolling dengan navigasi, penanda bagian aktif, dan progress bar
- Animasi scroll ringan (reveal, wipe judul, parallax, timeline yang tergambar, hitung naik)
- Bagian: Home, About, Education, Skills, Experience, Projects, Certificates, Contact
- Responsif (desktop dan smartphone), mendukung `prefers-reduced-motion`
- Aksesibel: HTML semantik, skip link, indikator fokus, navigasi keyboard

## Teknologi
HTML5, CSS3, dan JavaScript murni (tanpa framework, tanpa backend). Font: Bodoni Moda dan Manrope (Google Fonts).

## Struktur Folder
```
personal-digital-cv/
├── index.html      # struktur dan teks halaman
├── style.css       # tampilan, layout, animasi
├── script.js       # data (skills, proyek, sertifikat) dan interaksi
├── assets/
│   ├── photo.jpg   # foto profil (persegi)
│   └── logos/      # logo sertifikat (opsional)
└── README.md
```

## Menjalankan Secara Lokal
Cara paling mudah: klik dua kali `index.html`. Alternatif (disarankan):
- VS Code + ekstensi **Live Server** → klik kanan `index.html` → *Open with Live Server*, atau
- Terminal: `python -m http.server 8000` lalu buka http://localhost:8000

## Mengubah Foto
Timpa `assets/photo.jpg` dengan foto baru **dengan nama yang sama**. Disarankan persegi (mis. 800 × 800 px) dan di bawah 200 KB. Kompres di squoosh.app bila perlu.

## Mengubah Isi
- Teks About, Education, Experience, dan Contact: edit langsung di `index.html` (cari id `about`, `education`, `experience`, `contact`).
- Skills: array `T1` (technical) dan `T2` (professional) di bagian atas `script.js`.
- Projects: array `P`, format `[kategori, judul, deskripsi, kunci-visual, [tag...]]`.
- Certificates: array `C`, format `[nama, tahun, institusi, kunci-logo, teks-cadangan]`.

## Logo Sertifikat
Logo Google dan Cisco sudah tertanam. Untuk logo lain, simpan file PNG di `assets/logos/` dengan nama: `bnsp.png`, `dicoding.png`, `bca.png`, `manunggal.png`. Jika file belum ada, kartu otomatis menampilkan nama singkat. Gunakan logo resmi dari penyelenggara masing-masing.

## Upload ke GitHub
1. Buka github.com → **New repository** → nama `personal-digital-cv` → pilih **Public** → *Create repository*.
2. Di terminal, masuk ke folder proyek lalu jalankan:
```
git init
git add .
git commit -m "Initial Personal Digital CV"
git branch -M main
git remote add origin https://github.com/USERNAME/personal-digital-cv.git
git push -u origin main
```
Ganti `USERNAME` dengan username GitHub kamu. *Alternatif tanpa terminal:* di halaman repository pilih **Add file → Upload files**, seret seluruh isi folder (termasuk folder `assets`), lalu **Commit changes**.

## Deploy ke Vercel
1. Buka vercel.com dan masuk dengan akun GitHub.
2. **Add New → Project** → pilih repository `personal-digital-cv` → **Import**.
3. *Framework Preset*: **Other**. Kosongkan Build Command dan Output Directory. Klik **Deploy**.
4. Setelah selesai, buka alamat `.vercel.app` yang diberikan dan uji di laptop dan smartphone.

## Memperbarui Website
Setelah mengubah file: `git add .` → `git commit -m "Update CV"` → `git push`. Vercel akan otomatis men-deploy ulang dengan alamat yang sama.

## Catatan Privasi
Tidak ada password, token, atau data sensitif di repository. Hanya kontak profesional (email, LinkedIn, Instagram) dan domisili tingkat kota yang ditampilkan.
