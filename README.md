# Capil

**Capil** (Catatan Penduduk) adalah aplikasi manajemen data kependudukan untuk tingkat RT/RW. Dibangun untuk membantu administrasi warga di lingkungan Rukun Tetangga dan Rukun Warga secara digital.

## Fitur

- **Dashboard** — Statistik warga, jumlah keluarga, dan jumlah RT secara real-time
- **Manajemen Warga** — CRUD data warga dengan dukungan filter berdasarkan peran (KK, RT, RW)
- **Manajemen RT** — Kelola data Rukun Tetangga dan RW
- **Kontrol Akses** — Role-based access: warga, KK, RT, RW dengan visibility data yang sesuai
- **Autentikasi** — Login dan registrasi pengguna
- **Real-time** — Data otomatis ter-update menggunakan PocketBase subscription
- **Responsive** — Tampilan yang responsif di desktop dan mobile

## Tech Stack

| Bagian | Teknologi |
|--------|-----------|
| **Frontend** | React 18, Vite, Tailwind CSS, MUI, PrimeReact, Flowbite, Chart.js |
| **Backend** | PocketBase (embedded di production) |
| **Bahasa** | JavaScript (JSX) |
| **Package Manager** | npm / bun |

## Memulai

### Prasyarat

- Node.js 18+
- npm atau bun
- PocketBase CLI (untuk development lokal)

### Instalasi

```bash
# Clone repositori
git clone <repo-url>
cd capil

# Install dependencies
npm install

# Salin file environment
cp .env.example .env
# Isi VITE_PB_URL dengan URL PocketBase (contoh: http://127.0.0.1:8090)
```

### Development

Jalankan PocketBase di terminal terpisah:

```bash
cd pb
./pocketbase serve
```

Lalu jalankan frontend:

```bash
npm run dev
```

Akses aplikasi di `http://localhost:5173`.

### Production (Docker)

```bash
docker build -t capil .
docker run -p 8090:8090 -v pb_data:/pb/pb_data capil
```

Aplikasi akan berjalan di `http://localhost:8090` — PocketBase sekaligus melayani frontend build.

## Struktur Proyek

```
capil/
├── pb/                    # PocketBase backend
│   ├── pb_data/           # Database & storage lokal
│   ├── pb_migrations/     # Migrasi koleksi PocketBase
│   └── pocketbase         # Binary PocketBase
├── public/                # Aset statis
├── src/                   # Frontend (React + Vite)
│   ├── components/        # Komponen UI (form, tabel, layout)
│   ├── lib/               # Konfigurasi PocketBase client
│   ├── pages/             # Halaman aplikasi
│   ├── utils/             # Auth context & route guards
│   ├── App.jsx            # Routing utama
│   └── main.jsx           # Entry point
├── Dockerfile             # Multi-stage build (frontend + PocketBase)
├── vite.config.js
├── tailwind.config.js
└── package.json
```
