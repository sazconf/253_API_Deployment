# 253_API_Deployment — Komik, Penulis & Genre REST API

REST API built with **Node.js**, **Express**, **Sequelize (PostgreSQL)**, **JWT**, and **Bcrypt**, configured for serverless deployment on **Vercel** with **Supabase PostgreSQL**.

## Features & Endpoints

All routes are prefixed with `/api`. Protected routes require `Authorization: Bearer <token>`.

| Method | Endpoint | Auth | Description |
| --- | --- | --- | --- |
| `POST` | `/api/register` | Public | Register a new `Penulis` (`nama`, `email`, `password`) |
| `POST` | `/api/login` | Public | Login and receive a JWT token |
| `GET` | `/api/genre` | Bearer | Get all genres |
| `POST` | `/api/genre` | Bearer | Create a genre (`nama`, `deskripsi`) |
| `PUT` | `/api/genre/:id` | Bearer | Update a genre by ID |
| `DELETE` | `/api/genre/:id` | Bearer | Delete a genre by ID |
| `GET` | `/api/komik` | Bearer | Get all comics with `penulis` and `genre` |
| `POST` | `/api/komik` | Bearer | Create a comic (`judul`, `sinopsis`, `tahun_terbit`, `penulis_id`, `genre_ids`, optional `gambar`) |
| `PUT` | `/api/komik/:id` | Bearer | Update a comic by ID |
| `DELETE` | `/api/komik/:id` | Bearer | Delete a comic by ID |

## Environment Variables

See `.env.example` for the full list:

### Local Development
- `DB_USER`, `DB_PASS`, `DB_DATABASE`, `DB_HOST`, `DB_PORT`, `DB_DIALECT`
- `JWT_SECRET`, `JWT_EXPIRES`

### Production (Vercel)
- `POSTGRES_URL` — PostgreSQL connection string from Vercel Storage (Supabase)
- `JWT_SECRET` — Secret key for signing JWT tokens
- `JWT_EXPIRES` — Token expiration duration (e.g. `1d`)

## Deployment (Vercel + Supabase)

1. Create a **Supabase** database in Vercel **Storage** (region: Singapore) and copy `POSTGRES_URL`.
2. Import this GitHub repository into a new Vercel project.
3. Add `POSTGRES_URL`, `JWT_SECRET`, and `JWT_EXPIRES` in **Environment Variables**.
4. Deploy and test endpoints in Postman via `https://<your-project>.vercel.app/api/...`.
