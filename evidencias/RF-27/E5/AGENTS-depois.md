# AGENTS.md · ImovIQ

Plataforma de gestão imobiliária.

## Stack

- `backend/`: NestJS + GraphQL + Prisma
- `frontend/`: React + Vite
- Login pelo Supabase Auth (`supabase/config.toml`)
- `evidencias/<RF>/`: E1 (prompts do detalhamento), E2 (especificação), E3 (prompts da implementação)

## Comandos

- `supabase start` · `npm run start:dev` (backend) · `npm run dev` (frontend) · `npm test`
- E-mails dos testes: Mailpit do Supabase local (http://localhost:54324)

## Regras

- Papéis: comprador, investidor, corretor e administrador. Tela inicial: `/admin` para admin, `/` para os demais.
- Conta só é criada por convite do admin. **O convite costuma ser aberto horas depois de enviado.**
- **A validade do link por e-mail no Supabase é uma só para o projeto: vale para o convite e para a recuperação.** Fica
  em 24 h por causa do convite. Prazos menores são conferidos pelo sistema. Não mudar sem perguntar.
- **O ImovIQ ainda não tem domínio.** O e-mail de produção (Resend) só funciona depois disso.
- Código e commits em português. Uma branch e um PR por funcionalidade.

## Como trabalhar com requisitos

- Pedido de análise é só análise: não criar nem alterar código.
- Só implementar a partir do `E2-especificacao.md` aprovado, com `/implementar-requisito <RF>`.
- Não tomar decisão que não está no E2. Se faltar algo, parar e perguntar. Toda suposição aparece escrita como suposição.
- Não mudar configuração compartilhada (`supabase/config.toml`, templates de e-mail de outro fluxo) sem citar a decisão do E2.
- Teste de cada critério de aceite antes do código. Não alterar teste escrito por pessoa para ele passar.
- Registrar os prompts no E1/E3 com a skill `registrar-evidencia`.
