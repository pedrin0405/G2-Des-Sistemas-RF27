# AGENTS.md · ImovIQ

Plataforma de gestão imobiliária.

## Stack

- `backend/`: NestJS + GraphQL + Prisma
- `frontend/`: React + Vite
- Login pelo Supabase Auth (`supabase/config.toml`)

## Comandos

- `supabase start` · `npm run start:dev` (backend) · `npm run dev` (frontend) · `npm test`

## Regras

- Papéis: comprador, investidor, corretor e administrador.
- Conta só é criada por convite do admin.
- Código e commits em português. Uma branch e um PR por funcionalidade.
