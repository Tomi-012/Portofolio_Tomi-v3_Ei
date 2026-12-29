<div align="center">

# Portfolio Mas-Tomi — v3 Raiden Ei Edition

**Website portofolio interaktif bertema Electro Violet (Raiden Shogun) dengan animasi Framer Motion 15, karakter chibi interaktif, filter 29 proyek, modal dukungan QRIS, dan dukungan 3 bahasa.**

*"Inazuma Shines Eternal!"*

[![React](https://img.shields.io/badge/React-19.3-61DAFB?style=for-the-badge&logo=react&logoColor=black)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-6.0-3178C6?style=for-the-badge&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Vite](https://img.shields.io/badge/Vite-8.4-646CFF?style=for-the-badge&logo=vite&logoColor=white)](https://vite.dev/)
[![Framer Motion](https://img.shields.io/badge/Framer_Motion-15.0-0055FF?style=for-the-badge&logo=framer&logoColor=white)](https://motion.dev/)
[![React Router](https://img.shields.io/badge/React_Router-8.5-CA4245?style=for-the-badge&logo=reactrouter&logoColor=white)](https://reactrouter.com/)
[![Lucide](https://img.shields.io/badge/Lucide_React-1.96-F56565?style=for-the-badge&logo=lucide&logoColor=white)](https://lucide.dev/)

[Live Demo](https://portofolio-tomi-v3-ei.vercel.app/) · [Tampilan](#tampilan-aplikasi) · [Fitur](#fitur-utama) · [Tech Stack](#tech-stack) · [Instalasi](#instalasi--menjalankan-lokal)

<br />

<img src="docs/images/preview-home.png" alt="Portfolio Mas-Tomi v3 Raiden Ei — Hero Section" width="100%" />

</div>

---

## Ringkasan

**Portfolio Mas-Tomi v3 (Raiden Ei Edition)** adalah portofolio interaktif milik **Ilham Bustomi (Mas Tomi)** yang memadukan estetika *Electro Violet* terinspirasi dari **Raiden Shogun** dengan performa aplikasi modern berbasis **React 19.3**, **TypeScript 6**, **Vite 8 (Rolldown)**, **React Router 8**, dan **Framer Motion 15**.

Situs ini menampilkan terminal boot loader, karakter chibi Raiden Shogun interaktif di navbar, arsip lengkap **29 proyek** dengan pencarian & filter multi-kriteria, halaman artikel **Dev.to**, modal dukungan **QRIS DANA**, serta switcher bahasa **Indonesia / English / 日本語**.

---

## Tampilan Aplikasi

<table>
  <tr>
    <td align="center" width="50%" valign="top">
      <img src="docs/images/preview-skills.png" alt="Bagian Keahlian & Profil — Raiden Ei Theme" width="100%" /><br />
      <strong>Keahlian & Teknologi (<code>/#skills</code>)</strong><br />
      <sub>Kartu keahlian terkelompok (Frontend, Backend, Tools) dengan animasi masuk halus.</sub>
    </td>
    <td align="center" width="50%" valign="top">
      <img src="docs/images/preview-projects.png" alt="Halaman Arsip 29 Proyek — Raiden Ei Theme" width="100%" /><br />
      <strong>Arsip Proyek (<code>/projects</code>)</strong><br />
      <sub>Katalog 29 proyek dengan pencarian instan, filter Solo/Team, filter Tech Stack, dan modal detail transisi <code>layoutId</code>.</sub>
    </td>
  </tr>
</table>

---

## Fitur Utama

| Fitur | Deskripsi |
| :--- | :--- |
| **Raiden Shogun Chibi Navbar** | Chibi SVG animatif dengan cincin *Electro Chakra* yang merespons interaksi klik navigasi dan efek suara ikonik (`raiden-shogun-ulti.mp3`). |
| **Terminal Boot Loading Screen** | Layar pemuatan bergaya terminal sistem dengan stream log real-time dan progress bar sebelum transisi masuk ke halaman utama. |
| **Hero Typewriter & QRIS Donate** | Efek ketik dinamis, blok kode bertema *Archon*, tautan sosial media, serta modal dukungan **QRIS DANA** langsung di hero section. |
| **Arsip 29 Proyek Interaktif** | 6 proyek pilihan di beranda + halaman khusus `/projects` dilengkapi pencarian judul/deskripsi, filter **All / Solo / Team**, filter **Tech Stack**, dan modal detail beranimasi (`AnimatePresence` + `layoutId`). |
| **Blog Artikel Dev.to** | Halaman `/blog` yang mengambil artikel teknologi terbaru dari Dev.to API lengkap dengan pencarian dan filter tag. |
| **Multi-Bahasa (ID / EN / JA)** | Pergantian bahasa instan via `LanguageContext` yang mengubah seluruh salinan antarmuka serta deskripsi ke-29 proyek. |
| **Kualitas Kode & Ikon Modern** | Menggunakan `lucide-react` v1 + komponen SVG brand kustom (`BrandIcons.tsx`), ESLint 10 (`eslint-plugin-react-x` & `react-dom` v5), dan TypeScript 6. |

---

## Palet Tema

| Nama | Hex | Penggunaan |
| :--- | :--- | :--- |
| **Deep Void Purple** | `#090014` | Latar belakang utama (`dark-900`) |
| **Deep Inazuma Purple** | `#18022e` | Permukaan kartu & modal (`dark-800`) |
| **Electro Violet** | `#c084fc` | Aksen primer, badge tech, dan border aktif (`accent-cyan`) |
| **Archon Violet** | `#7c3aed` | Aksen sekunder, scrollbar, & sorotan teks (`accent-purple`) |
| **Electro Gold** | `#fbbf24` | Aksen khusus & efek kilat (`accent-gold`) |

---

## Tech Stack

| Kategori | Teknologi | Versi |
| :--- | :--- | :--- |
| **UI Library** | React + React DOM | `^19.3.1` |
| **Bahasa** | TypeScript | `~6.0.3` |
| **Animasi** | Framer Motion | `^15.0.3` |
| **Routing** | React Router | `^8.5.5` |
| **Ikon** | Lucide React + `BrandIcons.tsx` | `^1.96.0` |
| **Build Tool** | Vite (Rolldown) + `@vitejs/plugin-react` | `^8.4.6` |
| **Linting** | ESLint 10 + `typescript-eslint` + `eslint-plugin-react-x` / `react-dom` | `^10.17.0` / `^5.30.10` |

---

## Struktur Proyek

```text
Portofolio_Tomi-v3_Ei/
├── components/
│   ├── About.tsx                # Seksi profil & latar belakang
│   ├── BrandIcons.tsx           # Ikon SVG brand (GitHub, LinkedIn, Instagram, Facebook, Twitter)
│   ├── Contact.tsx              # Formulir & tautan kontak
│   ├── FlickeringBackground.tsx # Latar grid Electro dinamis
│   ├── Footer.tsx               # Footer & tautan media sosial
│   ├── Hero.tsx                 # Hero section, Typewriter, Archon code block, & modal QRIS
│   ├── LoadingScreen.tsx        # Animasi boot terminal awal
│   ├── Navbar.tsx               # Navigasi + chibi Raiden Shogun & pemilih bahasa
│   ├── Projects.tsx             # 6 proyek unggulan di beranda + modal detail
│   └── Skills.tsx               # Kategori keahlian & level penguasaan
├── contexts/
│   └── LanguageContext.tsx      # Manajemen bahasa ID / EN / JA
├── docs/
│   └── images/                  # Tangkapan layar dokumentasi README
├── pages/
│   ├── Home.tsx                 # Halaman utama (Hero, About, Skills, Projects, Contact)
│   ├── ProjectsPage.tsx         # Arsip lengkap 29 proyek dengan filter & pencarian
│   └── BlogPage.tsx             # Halaman artikel Dev.to
├── public/
│   ├── img/                     # Thumbnail aset proyek lokal
│   ├── favicon_raiden.webp
│   ├── profil.JPG
│   └── raiden-shogun-ulti.mp3
├── App.tsx
├── eslint.config.js             # ESLint 10 flat config (`defineConfig`)
├── index.html
├── index.tsx
├── package.json
├── tsconfig.json
├── types.ts
└── vite.config.ts
```

---

## Instalasi & Menjalankan Lokal

### Prasyarat

- **Node.js** `20.19+` atau `22+`
- **npm** `10+`

### Langkah Cepat

```bash
# 1. Clone repositori
git clone https://github.com/Tomi-012/Portofolio_Tomi-v3_Ei.git
cd Portofolio_Tomi-v3_Ei

# 2. Instal dependensi
npm install

# 3. Jalankan server pengembangan (port 3000)
npm run dev
```

### Daftar Perintah

| Perintah | Fungsi |
| :--- | :--- |
| `npm run dev` | Menjalankan server pengembangan Vite di `http://localhost:3000` |
| `npm run build` | Mem-build bundle produksi ke folder `dist/` |
| `npm run preview` | Menjalankan pratinjau lokal dari hasil build produksi |
| `npm run typecheck` | Menjalankan pemeriksaan tipe TypeScript (`tsc --noEmit`) |
| `npm run lint` | Menjalankan ESLint 10 (`typescript-eslint` + `react-x` + `react-dom`) |
| `npm run lint:fix` | Memperbaiki masalah lint otomatis bila memungkinkan |

---

## Seri Website Portofolio

| Versi | Tema & Stack | Live Demo | Repositori |
| :--- | :--- | :--- | :--- |
| **V1** | Dark Minimalist · Vue 3 + Tailwind v4 | [portfolio-tomi.vercel.app](https://portfolio-tomi.vercel.app/) | [Portfolio_Tomi](https://github.com/Tomi-012/Portfolio_Tomi) |
| **V2** | Light Editorial Bento · React 19 + TypeScript + Tailwind v4 | [portofolio-tomi-v2.vercel.app](https://portofolio-tomi-v2.vercel.app/) | [Portofolio_Tomi-v2](https://github.com/Tomi-012/Portofolio_Tomi-v2) |
| **V3 Raiden Ei (Repo ini)** | Electro Violet · React 19 + Framer Motion 15 | [portofolio-tomi-v3-ei.vercel.app](https://portofolio-tomi-v3-ei.vercel.app/) | [Portofolio_Tomi-v3_Ei](https://github.com/Tomi-012/Portofolio_Tomi-v3_Ei) |
| **V3 Yae Miko** | Sakura Pink · React 19 + Framer Motion 15 | [portofolio-tomi-v3-yae.vercel.app](https://portofolio-tomi-v3-yae.vercel.app/) | [Portofolio_Tomi-v3_Yae](https://github.com/Tomi-012/Portofolio_Tomi-v3_Yae) |

---

## Kredit & Lisensi

- Inspirasi desain karakter: **Raiden Shogun** (*Genshin Impact* © HoYoverse / miHoYo).
- Dibuat dan dikelola oleh **[Ilham Bustomi (Mas Tomi)](https://github.com/Tomi-012)**.
