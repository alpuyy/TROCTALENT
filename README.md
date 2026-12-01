<div align="center">

  # 🎓 TrocTalent

  ### *Platform Pertukaran Skill & Jasa Khusus Anak Kos dan Mahasiswa*

  [![Next.js](https://img.shields.io/badge/Next.js-16-000000?style=for-the-badge&logo=next.js&logoColor=white)](https://nextjs.org/)
  [![React](https://img.shields.io/badge/React-19-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)](https://react.dev/)
  [![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?style=for-the-badge&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
  [![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-v4-06B6D4?style=for-the-badge&logo=tailwind-css&logoColor=white)](https://tailwindcss.com/)
  [![Supabase](https://img.shields.io/badge/Supabase-Auth_%26_DB-3ECF8E?style=for-the-badge&logo=supabase&logoColor=white)](https://supabase.com/)

  <p align="center">
    Solusi kolaboratif bagi mahasiswa dan anak kos untuk saling bertukar keahlian, bakat, dan bantuan sehari-hari tanpa uang tunai.
  </p>

  <p align="center">
    <a href="#-tech-stack">Tech Stack</a> •
    <a href="#-fitur-utama">Fitur Utama</a> •
    <a href="#-struktur-project">Struktur Project</a> •
    <a href="#-cara-menjalankan">Cara Menjalankan</a> •
    <a href="#-setup-database-supabase">Database</a> •
    <a href="#-scripts">Scripts</a>
  </p>

</div>

---

## 💡 Tentang Project

**TrocTalent** adalah aplikasi web berbasis komunitas yang mempertemukan mahasiswa dan anak kos untuk melakukan **barter keahlian (*skill barter*)**. Mulai dari bantuan *coding*, desain poster, servis laptop, masakan rumahan kos, hingga les bahasa asing atau mata kuliah—semuanya bisa ditukar secara adil dan hemat biaya.

---

## 🚀 Tech Stack

<div align="center">

<a href="https://skillicons.dev">
  <img src="https://skillicons.dev/icons?i=nextjs,react,ts,tailwind,supabase,postgres,nodejs,git,github,vscode" alt="Tech Stack Icons" />
</a>

</div>

<br/>

| Layer | Teknologi | Keterangan |
| :--- | :--- | :--- |
| **Framework** | ![Next.js](https://img.shields.io/badge/-Next.js_16-000000?style=flat-square&logo=next.js&logoColor=white) | App Router, Server & Client Components |
| **UI Library** | ![React](https://img.shields.io/badge/-React_19-20232A?style=flat-square&logo=react&logoColor=61DAFB) | Komponen UI interaktif |
| **Language** | ![TypeScript](https://img.shields.io/badge/-TypeScript_5-3178C6?style=flat-square&logo=typescript&logoColor=white) | Type-safe development (`strict: true`) |
| **Styling** | ![Tailwind CSS](https://img.shields.io/badge/-Tailwind_CSS_v4-06B6D4?style=flat-square&logo=tailwind-css&logoColor=white) | Desain *cozy* bernuansa biru pastel & responsif |
| **Backend & Auth** | ![Supabase](https://img.shields.io/badge/-Supabase-3ECF8E?style=flat-square&logo=supabase&logoColor=white) | Supabase Auth & PostgreSQL dengan Row Level Security |
| **Code Quality** | ![ESLint](https://img.shields.io/badge/-ESLint_9-4B32C3?style=flat-square&logo=eslint&logoColor=white) | Aturan linting `eslint-config-next` |

---

## ✨ Fitur Utama

- 🏠 **Landing Page & Kategori Skill**: Menampilkan alur kerja barter serta kategori populer (*Coding*, *Desain*, *Servis*, *Makanan*, *Belajar*, *Musik*).
- 🔍 **Explore & Filter Skill (`/explore`)**: Pencarian real-time berdasarkan judul, deskripsi, kebutuhan barter, kampus, atau area kos, lengkap dengan filter kategori dan modal penawaran skill baru.
- 🔐 **Autentikasi Lengkap (`/login` & `/register`)**: Registrasi akun mahasiswa (username, kampus, area kos) dan login berbasis Supabase Auth dengan penanganan error yang informatif.
- 🎓 **Dashboard Mahasiswa (`/dashboard`)**: Menampilkan ringkasan profil kos, kampus asal, serta akses cepat ke penawaran dan pencarian barter.
- 🎨 **Desain Pastel Blue & Responsif**: Tampilan bersih, ramah pengguna, dan nyaman di desktop maupun mobile.

---

## 📁 Struktur Project

```text
troctalent/
├── app/
│   ├── dashboard/
│   │   └── page.tsx          # Dashboard profil & aktivitas mahasiswa
│   ├── explore/
│   │   └── page.tsx          # Feed jelajah skill, filter, & posting barter
│   ├── lib/
│   │   └── supabase.ts       # Konfigurasi Supabase client
│   ├── login/
│   │   └── page.tsx          # Halaman masuk pengguna
│   ├── register/
│   │   └── page.tsx          # Halaman pendaftaran akun & profil kos
│   ├── globals.css           # Konfigurasi styling global Tailwind CSS
│   ├── layout.tsx            # Root layout (Navbar & Footer)
│   └── page.tsx              # Halaman beranda (Landing Page)
├── components/
│   ├── Footer.tsx            # Komponen footer aplikasi
│   └── Navbar.tsx            # Navigasi responsif & status autentikasi
├── public/                   # Aset statis (SVG & ikon)
├── supabase/
│   └── schema.sql            # Script SQL tabel profiles, skills, & RLS
├── .env.example              # Template environment variables
├── .gitignore                # Daftar file/folder yang diabaikan Git
├── eslint.config.mjs         # Konfigurasi ESLint
├── next.config.ts            # Konfigurasi Next.js
├── package.json              # Dependensi & npm scripts
├── postcss.config.mjs        # Konfigurasi PostCSS
├── tsconfig.json             # Konfigurasi TypeScript
└── README.md                 # Dokumentasi project
```

---

## 💻 Cara Menjalankan

### 1. Prasyarat
Pastikan perangkat Anda sudah terpasang:
- [Node.js](https://nodejs.org/) v18 atau lebih baru
- [Git](https://git-scm.com/)
- Akun & Project [Supabase](https://supabase.com/) yang aktif

### 2. Clone Repositori
```bash
git clone https://github.com/alpuyy/TROCTALENT.git
cd TROCTALENT
```

### 3. Install Dependensi
```bash
npm install
```

### 4. Konfigurasi Environment Variables
Salin file `.env.example` menjadi `.env.local`, lalu isi dengan kredensial project Supabase Anda:
```bash
cp .env.example .env.local
```

Isi `.env.local`:
```env
NEXT_PUBLIC_SUPABASE_URL=https://your-project-id.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=your-supabase-anon-key
```

> **Catatan:** Pastikan project Supabase dalam status **Active** (tidak *paused*) agar koneksi autentikasi dan database berjalan normal.

### 5. Jalankan Development Server
```bash
npm run dev
```

Buka [http://localhost:3000](http://localhost:3000) di browser Anda.

---

## 🗄️ Setup Database Supabase

Buka **Supabase Dashboard → SQL Editor**, lalu jalankan isi file [`supabase/schema.sql`](./supabase/schema.sql) untuk membuat:
1. Tabel `public.profiles` (menyimpan `username`, `kampus`, `area_kos`) beserta kebijakan *Row Level Security (RLS)*.
2. Tabel `public.skills` (menyimpan daftar penawaran & kebutuhan barter) beserta kebijakan *Row Level Security (RLS)*.

---

## 🛠️ Scripts

| Perintah | Fungsi |
| :--- | :--- |
| `npm run dev` | Menjalankan server development Next.js |
| `npm run build` | Membuat production build aplikasi |
| `npm run start` | Menjalankan hasil production build |
| `npm run lint` | Memeriksa kualitas kode dengan ESLint |

---

## 🔐 Environment Variables

| Variabel | Wajib | Deskripsi |
| :--- | :---: | :--- |
| `NEXT_PUBLIC_SUPABASE_URL` | ✅ | URL endpoint project Supabase Anda |
| `NEXT_PUBLIC_SUPABASE_ANON_KEY` | ✅ | Public *anon / publishable key* client Supabase |

---

## 👤 Author

- **Alpuyy** — [@alpuyy](https://github.com/alpuyy)
- Email: [fianabidin31@gmail.com](mailto:fianabidin31@gmail.com)

---

<div align="center">
  Dibuat dengan ❤️ untuk komunitas anak kos & mahasiswa Indonesia.
</div>
