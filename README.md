# Adobe Stock Trend Tracker

Demand & competition tracker for Adobe Stock contributors — generate niche data, validate trends, export CSV.

## Deploy ke Vercel (3 cara)

---

### Cara 1 — Vercel CLI (paling cepat)

```bash
# 1. Install Vercel CLI
npm install -g vercel

# 2. Masuk ke folder project
cd adobe-stock-tracker

# 3. Login Vercel
vercel login

# 4. Deploy (ikuti prompt, pilih defaults semua)
vercel

# 5. Deploy ke production
vercel --prod
```

Selesai. Vercel otomatis kasih URL seperti `https://adobe-stock-tracker.vercel.app`

---

### Cara 2 — GitHub + Vercel Dashboard (recommended untuk tim)

```bash
# 1. Buat repo GitHub baru, lalu push
git init
git add .
git commit -m "first commit"
git remote add origin https://github.com/USERNAME/adobe-stock-tracker.git
git push -u origin main
```

Lalu di browser:
1. Buka **vercel.com** → New Project
2. Import repo GitHub tadi
3. Settings: Framework = **Other**, Root = `/`
4. Klik **Deploy**

Setiap `git push` otomatis re-deploy (CI/CD gratis).

---

### Cara 3 — Drag & Drop (tanpa install apapun)

1. Buka **vercel.com/new**
2. Scroll ke bawah → **"Deploy without Git"**
3. Drag folder `adobe-stock-tracker` ke area drop
4. Tunggu ~10 detik → live!

---

## Struktur file

```
adobe-stock-tracker/
├── index.html      # Seluruh app (HTML + CSS + JS)
└── vercel.json     # Konfigurasi routing Vercel
```

## Fitur

- Generate demand data random by niche
- Filter by category: Vector, Illustration, Photo, Video
- Surprise me — random niche across all categories
- Scatter chart demand vs competition
- Metric cards dengan link langsung ke Adobe Stock
- **Batch CSV download** — Demand / Competition / Opportunity
- **ZIP download** — semua tabel sekaligus
- Pilih kolom yang di-include (termasuk Adobe Stock links)
- Dark theme, responsive

## Custom domain

Di Vercel Dashboard → Project → Settings → Domains → Add domain.
