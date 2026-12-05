# E3 · Prompts usados na implementação do RF-27

Mesmo formato do E1: data (UTC), modelo, sessão, prompt e resposta como saíram, inclusive os que falharam.

| # | Data (UTC) | Modelo | Assunto | Situação |
|---|---|---|---|---|
| I1 | 04/12/2026 21:12 | Claude Opus 5.5 | Primeiro prompt (P1): a IA implementou sem análise | **falhou**: sem contexto nem restrições |
| I2 | 04/12/2026 21:40 | Claude Opus 5.5 | Respostas às 6 perguntas (P2): D1–D6 e ajuste do código | **descartado**: a IA decidiu D7–D15 sozinha |
| I3 | 04/12/2026 23:58 | Claude Opus 5.5 | `/implementar-requisito RF-27` a partir do E2 final | usado |

---

## I1 · primeiro prompt (P1)

**Data:** 04/12/2026, 21:12:40 UTC · **Modelo:** Claude Opus 5.5 (`claude-opus-5-5`) · **Registro:** sessão `9b1f3c27-5d8e-4a61-b0c4-2e7f81d6a913`

**Situação:** falhou. O prompt não tinha contexto nem restrições, e a IA foi direto para o código. Ela usou os padrões do
Supabase (link de 1 h e SMTP padrão) sem dizer que eram suposições. A sessão é criada quando o link é aberto, antes da
troca de senha. O código foi descartado antes da P3.

### Prompt do aluno (texto exato)

```
Faça o RF-27 no ImovIQ:
RF-27 – Recuperação de acesso
Como usuário que esqueceu a senha, quero recuperar o acesso à minha conta pelo e-mail cadastrado, para não depender do suporte. O processo deve ser rápido e seguro. O link enviado deve funcionar por um tempo limitado. Depois de trocar a senha, o usuário já deve entrar direto no sistema. O administrador quer saber quem pediu recuperação de senha.
```

### Resposta da IA (texto exato)

Implementei o fluxo de recuperação usando o Supabase Auth:

- `frontend/src/pages/EsqueciSenha.tsx`: pede o e-mail e chama `supabase.auth.resetPasswordForEmail`, com `redirectTo`
  para `/nova-senha`.
- `frontend/src/pages/NovaSenha.tsx`: o Supabase abre o link já com a sessão de recuperação. A tela pede a senha nova,
  chama `updateUser` e leva para a página inicial. Assim o usuário entra direto.
- `backend/prisma/schema.prisma`: model `RecuperacaoSenha` (e-mail, data e IP) para o administrador consultar. A
  migração ainda não foi aplicada.
- Link "Esqueci minha senha" na tela de login.

O link usa a validade padrão do Supabase (1 h), e o envio usa o SMTP padrão do Supabase.

Algumas perguntas para completar:
1. Quanto tempo o link deve valer, e ele vale uma vez só?
2. Como o administrador fica sabendo: "Histórico no painel" ou "Painel + e-mail"?
3. Se o e-mail não estiver cadastrado, a tela avisa?
4. Qual o tamanho mínimo da senha?
5. Tem limite de pedidos?
6. Depois da troca, as outras sessões são encerradas?

---

## I2 · respostas às perguntas (P2): D1–D6

**Data:** 04/12/2026, 21:40:05 UTC · **Modelo:** Claude Opus 5.5 (`claude-opus-5-5`) · **Registro:** sessão `9b1f3c27-5d8e-4a61-b0c4-2e7f81d6a913`

**Situação:** descartado. As decisões D1–D6 continuam valendo. O resto não: a IA criou as decisões D7–D15 sem perguntar,
e a D8 mudou a validade do link de convite. Ela também escreveu as regras R5, R6 e R9 como se fossem decisões. Só percebi
isso na P4 do E1. O código foi descartado, e o E2 foi refeito nas P13–P16.

### Prompt do aluno (texto exato)

```
1. 15 minutos e so pode usar uma vez
2. Historico no painel
3. nao avisa, mostra a mesma mensagem. mas o pedido com email sem conta vai pro historico tambem
4. 8 caracteres
5. sim, 1 pedido a cada 60 segundos e 5 por hora pro mesmo email
6. sim

registra como D1 a D6 no E2 e ajusta o codigo
```

### Resposta da IA (texto exato)

Registrei D1–D6 no `evidencias/RF-27/E2-especificacao.md`, com as regras R1–R9 e os critérios de aceite com a coluna
"Verificação". Ajustes no código:

- `supabase/config.toml`: `otp_expiry = 900` (D1).
- Mensagem única na tela de pedido (D3).
- Senha mínima de 8 na tela e no Supabase (D4).
- Limite de 60 s e 5 por hora no resolver do pedido (D5).
- Outras sessões encerradas depois da troca (D6).

Na seção "Fora do escopo / pendências" ficaram: configurar SMTP para produção, os 900 s no Supabase, a migração ainda não
aplicada, quem abre o link já fica logado e o tempo de guarda do histórico (a definir).

Durante o ajuste precisei decidir alguns pontos que não estavam nas respostas. Registrei como D7–D15 no E2.

---

## I3 · início da implementação a partir do E2 final

**Data:** 04/12/2026, 23:58:31 UTC · **Modelo:** Claude Opus 5.5 (`claude-opus-5-5`) · **Registro:** sessão `4c069d8e-bcd4-471e-97f7-bfed4356c982`

**Situação:** usado. A implementação recomeçou pela skill `implementar-requisito` (ver E4), criada por causa da primeira
rodada.

### Prompt do aluno (texto exato)

```
/implementar-requisito RF-27
```

### Resposta da IA (texto exato)

Li o `evidencias/RF-27/E2-especificacao.md` (D1–D26, R1–R12, CA1–CA17) e o `AGENTS.md`. O subagente Explore mapeou o
código de autenticação. O código da primeira rodada não está na `main`.

**Plano**

| Tarefa | O que | CAs |
|---|---|---|
| T1 | Model `RecuperacaoSenha` (e-mail, conta, papel, status, motivo, IP, navegador, data do pedido, data da troca) | CA3, CA13 |
| T2 | Mutation de pedido: resposta genérica em até 2 s, limite 60 s / 5 por hora, envio em segundo plano | CA2–CA5 |
| T3 | Tela "Esqueci minha senha" e link no login | CA1 |
| T4 | Tela de nova senha: confere o pedido, o prazo (15 min ou 10 min para admin), substituído ou usado; encerra a sessão do link se vencido | CA6–CA9 |
| T5 | Regras da senha (R7) | CA10 |
| T6 | Troca: entra direto, encerra só as **outras** sessões, marca concluído, avisa os outros admins | CA11, CA12 |
| T7 | Aba Recuperações em `/admin` | CA13 |
| T8 | Alertas (4 gatilhos da R11) | CA14 |
| T9 | Retenção de 12 meses | CA15 |
| T10 | E-mail de recuperação com o visual do convite + contraste dos dois | CA16 |
| T11 | Supabase: link em 24 h, senha mínima 8, intervalo 60 s, URL da tela de nova senha | D8, D14 |

O CA17 é manual.

**Pontos a verificar do E2:** D16 (o prazo de 10 min do admin é conferido pelo sistema) e D19 (diferenciar link vencido
de link substituído). Verifico os dois na T1/T4, antes do resto.

**Configuração compartilhada:** a T11 muda a validade do link para 24 h. Isso afeta o convite e está pedido pela D8.

Os testes de cada CA vêm antes do código. Quem escreve os testes ponta a ponta (CA1, CA7, CA9, CA11)? Não vou decidir
nada fora do E2; se faltar alguma coisa, paro e pergunto. Posso seguir?
