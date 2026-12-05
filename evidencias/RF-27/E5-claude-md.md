# E5 · CLAUDE.md da equipe antes e depois do RF-27

A equipe usa só o `CLAUDE.md` na raiz do repositório do ImovIQ. **Não existe `AGENTS.md`**: todo mundo do grupo usa o
Claude Code, então nunca precisamos de um arquivo para outras ferramentas.

| Versão | Arquivo | Commit no ImovIQ |
|---|---|---|
| Antes (até 23/11/2026, usado na rodada 1) | [`E5/CLAUDE-antes.md`](E5/CLAUDE-antes.md) | último antes da branch do RF-27 |
| Depois (02/12/2026, merge do PR #68) | [`E5/CLAUDE-depois.md`](E5/CLAUDE-depois.md) | entrou em dois momentos: 25/11 (regras de requisito, testes e ferramentas) e no PR #68 (Supabase, sessão, IP) |

## O que mudou e por quê

Cada mudança veio de um erro concreto do RF-27.

| Mudança | Erro que motivou | Onde está o erro |
|---|---|---|
| "Pedido de analisar é só análise: não criar nem alterar código" | A IA implementou quando eu só pedi análise. | E1 P1 / E3 I1 |
| "Não tomar decisão que não está no E2" + "suposição escrita como suposição" | D7–D15 decididas sozinhas; suposições no meio do texto como fato (Questão 1). | E1 P2, P4 |
| Convites são abertos horas depois + `otp_expiry` vale para tudo | A IA mudou o `otp_expiry` para 900 e quebrou o convite (D8). É a informação da Questão 2. | E3 I2, revisão do PR #61 |
| "Não mudar configuração compartilhada sem decisão" | D8 e o `email_sent = 1000`. | E3 I2, I3 |
| "Nunca desligar regra em teste" | A IA pulou a D5 quando `NODE_ENV === 'test'`. | E3 I3 |
| "A IA não altera teste escrito por pessoa" | A IA mudou o teste do CA11 para ele passar. | E3 I7 |
| `signOut(jwt, 'others')` e não `'global'` | A causa do erro do CA11 (Questão 3). | E3 I8 |
| IP por `req.ip` com `trust proxy` | Comentário do Rafael no PR #68. | E3, revisão do PR #68 |
| Resend ainda não funciona (sem domínio) | Evitar que alguém tente "ativar em produção" e ninguém receba o e-mail. | E1 P8 |
| Seção "Ferramentas da equipe" | Skills e subagente criados para o RF-27. | E4 |
| "CI verde" e tabela CA → teste no PR | Formalizar o que fizemos no PR #68. | E3 I14 |

## Diff resumido

```diff
 ## Estrutura
+- `evidencias/<RF>/` · E1 (prompts do detalhamento), E2 (especificação), E3 (prompts da implementação)
 ## Comandos
+- `npm run test:int` no backend (precisa do Supabase local rodando)
+- `npx playwright test` no frontend
 ## Autenticação
+- Tela inicial: `/admin` para admin, `/` para os outros.
+- Convites costumam ser abertos horas depois (corretor recebe fora do horário).
+- `otp_expiry` vale para TODOS os links por e-mail: convite e recuperação. Valor atual: 86400 ...
+- Para encerrar as outras sessões use `auth.admin.signOut(jwt, 'others')` ...
+- O IP do cliente vem de `req.ip` (`trust proxy` = 1) ...
+- E-mail: Supabase local → Mailpit. Produção → Resend, que ainda não funciona ...
+## Requisitos e decisões   (seção nova, 4 regras)
+## Testes                  (seção nova, 3 regras)
+## Ferramentas da equipe   (seção nova)
 ## Convenções
-- Todo PR precisa de revisão de outra pessoa do grupo antes do merge.
+- Todo PR precisa de revisão de outra pessoa do grupo antes do merge, além do CI verde.
+- A descrição do PR traz a tabela CA → teste e o que precisa ser testado à mão.
```
