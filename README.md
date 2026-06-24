# StackLink

StackLink adalah aplikasi link-in-bio full-stack untuk membuat halaman profil publik, mengelola link, menampilkan analytics, mengatur SEO, dan custom domain.

## Tech Stack

- Frontend: React, Vite, Tailwind CSS
- Backend: Express, TypeScript, Prisma
- Database: PostgreSQL
- Deployment: Netlify + Railway

## Fitur

- Authentication
- Profile builder
- Link management
- Rich content blocks
- Analytics dashboard
- SEO & social preview
- Custom domain
- QR code
- Admin dashboard

## Struktur

```txt
client/  # Frontend
server/  # Backend
```

## Menjalankan Project

Frontend:

```bash
cd client
npm install
npm run dev
```

Backend:

```bash
cd server
npm install
npm run prisma:migrate:dev
npm run dev
```

## Environment

Copy file example:

```bash
client/.env.example -> client/.env
server/.env.example -> server/.env
```

## Status

Project masih dalam pengembangan.

## Author

Adhytia Tri Putra
