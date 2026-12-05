# ImovIQ

Plataforma de gestão imobiliária: cadastro de imóveis, painel com previsão de acessos e contas para compradores,
investidores, corretores e administradores.

## Estrutura

- `backend/` · NestJS + GraphQL (code first) + Prisma
- `frontend/` · React + Vite + React Router
- `supabase/` · `config.toml` do ambiente local, templates de e-mail
- `evidencias/<RF>/` · E1 (prompts do detalhamento), E2 (especificação), E3 (prompts da implementação)

## Comandos

- `supabase start` · sobe o Supabase local (Auth, Postgres e Mailpit em http://localhost:54324)
- `cd backend && npm run start:dev`
- `cd frontend && npm run dev`
- `npm test` em cada pasta · `npm run test:int` no backend (precisa do Supabase local rodando)
- `npx playwright test` no frontend
- `npx prisma migrate dev` para criar migração

## Autenticação

- Login pelo Supabase Auth. O backend valida o JWT e o `RolesGuard` confere o papel.
- Papéis: `comprador`, `investidor`, `corretor`, `administrador`. Tela inicial: `/admin` para admin, `/` para os outros.
- Conta só é criada por convite do admin. **Convites costumam ser abertos horas depois** (corretor recebe fora do horário).
- **`otp_expiry` no `supabase/config.toml` vale para TODOS os links por e-mail: convite e recuperação.** Valor atual:
  86400 (24 h, por causa do convite). Prazos menores (recuperação: 15 min, 10 min para admin) são conferidos pelo
  backend, em `backend/src/recuperacao/validacao.service.ts`. Não mudar o `otp_expiry` sem perguntar.
- Para encerrar as outras sessões depois de trocar a senha use `auth.admin.signOut(jwt, 'others')`. O `'global'`
  derruba também a sessão atual.
- O IP do cliente vem de `req.ip` (`trust proxy` = 1). Não ler `X-Forwarded-For` direto.
- E-mail: Supabase local → Mailpit. Produção → Resend, que **ainda não funciona** porque o ImovIQ não tem domínio.

## Requisitos e decisões

- Não implementar nada sem `evidencias/<RF>/E2-especificacao.md` aprovado. Pedido de "analisar" é só análise: não criar
  nem alterar arquivo de código.
- Não tomar decisão que não está no E2. Se faltar informação, parar e perguntar. A resposta vira decisão no E2, com quem
  decidiu (aluno ou IA) e a origem.
- Toda suposição tem que aparecer escrita como suposição ("estou supondo que..."), nunca dentro do texto como fato.
- Não mudar configuração compartilhada (`supabase/config.toml`, `.env.example`, templates de e-mail de outro fluxo) sem
  citar a decisão do E2 que pede a mudança.

## Testes

- Teste do CA antes do código.
- Testes ponta a ponta (Playwright) são escritos por uma pessoa a partir do CA. **A IA não altera teste escrito por
  pessoa.** Se o teste parecer errado, avisa e espera.
- Nunca desligar regra em teste (`if (process.env.NODE_ENV === 'test')`) para o teste passar.

## Ferramentas da equipe

- `/implementar-requisito <RF>` · começa a implementação a partir do E2 (`.claude/skills/implementar-requisito/`).
- `registrar-evidencia` · grava prompt e resposta no E1/E3 sem alterar o texto (`.claude/skills/registrar-evidencia/`).
- Subagente `revisor-ca` · confere o diff contra os CAs antes do PR (`.claude/agents/revisor-ca.md`).
- MCP do Supabase só em modo `--read-only`. Mudança no projeto real é feita por pessoa.

## Convenções

- Código, mensagens e commits em português.
- Uma branch e um PR por funcionalidade. Nunca commitar direto na `main`.
- Todo PR precisa de revisão de outra pessoa do grupo antes do merge, além do CI verde.
- A descrição do PR traz a tabela CA → teste e o que precisa ser testado à mão.
