# ImovIQ

Plataforma de gestão imobiliária: cadastro de imóveis, painel com previsão de acessos e contas para compradores,
investidores, corretores e administradores.

## Estrutura

- `backend/` · NestJS + GraphQL (code first) + Prisma
- `frontend/` · React + Vite + React Router
- `supabase/` · `config.toml` do ambiente local, templates de e-mail

## Comandos

- `supabase start` · sobe o Supabase local (Auth, Postgres e Mailpit)
- `cd backend && npm run start:dev`
- `cd frontend && npm run dev`
- `npm test` em cada pasta
- `npx prisma migrate dev` para criar migração

## Autenticação

- Login pelo Supabase Auth. O backend valida o JWT e o `RolesGuard` confere o papel.
- Papéis: `comprador`, `investidor`, `corretor`, `administrador`.
- Conta só é criada por convite do admin.

## Convenções

- Código, mensagens e commits em português.
- Uma branch e um PR por funcionalidade. Nunca commitar direto na `main`.
- Todo PR precisa de revisão de outra pessoa do grupo antes do merge.
