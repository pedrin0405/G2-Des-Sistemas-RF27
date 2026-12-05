# E1 · Prompts usados para detalhar o RF-27

Aqui estão **todos** os prompts que usei para detalhar o RF-27, inclusive os que descartei. Cada entrada tem a data
(UTC), o modelo e a sessão de onde o texto foi copiado. O prompt e a resposta estão como saíram, sem correção de português.
Os registros foram feitos com a skill `registrar-evidencia` (ver E4). A P1 e a P2 são de antes da skill existir:
foram registradas em 25/11, a partir do histórico da sessão. A P2.1 eu copiei à mão da conversa do claude.ai.

Legenda das decisões: **D1–D6** são minhas, respostas às perguntas da IA na P1 · **D7–D15** foram decididas pela IA
durante a implementação da rodada 1, sem me perguntar · **D16–D26** são minhas, da rodada 2 · **D27** surgiu na
implementação da rodada 2 (E3, I6).

## Índice

| # | Data (UTC) | Modelo | Ferramenta | Assunto | Situação |
|---|---|---|---|---|---|
| P1 | 23/11/2026 19:42 | Claude Opus 5.5 | Claude Code (repositório do ImovIQ) | Primeira análise do RF-27 | **Descartado**: a IA foi direto para o código |
| P2 | 23/11/2026 20:31 | Claude Opus 5.5 | Claude Code | Respostas às 6 perguntas (D1–D6) e E2 v1 | Usado em parte: D1–D6 ficaram, o resto do E2 v1 foi refeito |
| P2.1 | 24/11/2026 21:15 | Claude Sonnet 5.5 | claude.ai (sem acesso ao projeto) | User stories e Gherkin | **Descartado**: sem contexto, inventou SMS, CAPTCHA etc. |
| P3 | 25/11/2026 23:06 | Claude Opus 5.5 | Claude Code | Rodada 2: requisito reescrito, atores e trechos vagos | Usado |
| P4 | 25/11/2026 23:08 | Claude Opus 5.5 | Claude Code | Lacunas × decisões D1–D15 | Usado |
| P5 | 25/11/2026 23:17 | Claude Opus 5.5 | Claude Code | Minhas decisões para as 11 lacunas (D16–D26) | Usado |
| P6 | 25/11/2026 23:40 | Claude Opus 5.5 | Claude Code | Complementos das decisões | Usado |
| P7 | 25/11/2026 23:43 | Claude Opus 5.5 | Claude Code | Conflitos entre decisões | Usado |
| P8 | 25/11/2026 23:45 | Claude Opus 5.5 | Claude Code | D16, D19 e domínio | Usado |
| P9 | 25/11/2026 23:46 | Claude Opus 5.5 | Claude Code | Decisões da IA para validar | Usado |
| P10 | 25/11/2026 23:47 | Claude Opus 5.5 | Claude Code | Aceite/rejeição das D7–D15 | Usado |
| P11 | 25/11/2026 23:49 | Claude Opus 5.5 | Claude Code | Prazo do convite e contraste | Usado |
| P12 | 25/11/2026 23:50 | Claude Opus 5.5 | Claude Code | Critério para link vencido | Usado |
| P13 | 25/11/2026 23:50 | Claude Opus 5.5 | Claude Code | Reescrita das regras e CAs | Usado |
| P14 | 25/11/2026 23:52 | Claude Opus 5.5 | Claude Code | Aprovação | Usado |
| P15 | 25/11/2026 23:53 | Claude Opus 5.5 | Claude Code | Fora do escopo e pendências | Usado |
| P16 | 25/11/2026 23:54 | Claude Opus 5.5 | Claude Code | Aprovação | Usado |

---

## P1 · primeira análise do RF-27

**Data:** 23/11/2026, 19:42:10 UTC · **Modelo:** Claude Opus 5.5 (`claude-opus-5-5`) · **Registro:** sessão `9b1f3c27-5d8e-4a61-b0c4-2e7f81d6a913`
(Claude Code aberto na raiz do repositório do ImovIQ, sem nenhuma skill da equipe ainda.)

**Situação:** descartado. Eu queria só uma análise, mas o prompt não dizia isso. A IA criou arquivos e tomou várias
decisões sem avisar. O código gerado aqui e na P2 virou o PR #61, que foi fechado sem merge (ver E3).

### Prompt do aluno (texto exato)

```
Analisa esse requisito e vê o que precisa pra implementar no ImovIQ

RF-27 – Recuperação de acesso
Como usuário que esqueceu a senha, quero recuperar o acesso à minha conta pelo e-mail cadastrado, para não depender do suporte. O processo deve ser rápido e seguro. O link enviado deve funcionar por um tempo limitado. Depois de trocar a senha, o usuário já deve entrar direto no sistema. O administrador quer saber quem pediu recuperação de senha.
```

### Resposta da IA (texto exato)

Olhei o projeto: backend em NestJS com GraphQL e Prisma (`backend/`), frontend em React com Vite (`frontend/`) e
autenticação pelo Supabase Auth (`supabase/config.toml`). Hoje o login usa `signInWithPassword` em
`frontend/src/pages/Login.tsx` e não existe nenhum fluxo de recuperação de senha.

O Supabase já resolve a maior parte do RF-27, então já deixei o fluxo básico pronto:

1. **Link "Esqueci minha senha"** na tela de login, levando para `/esqueci-senha`.
2. **`frontend/src/pages/EsqueciSenha.tsx`:** campo de e-mail que chama
   `supabase.auth.resetPasswordForEmail(email, { redirectTo: `${origin}/nova-senha` })`. Se o Supabase devolver erro,
   a tela mostra "E-mail não encontrado".
3. **`frontend/src/pages/NovaSenha.tsx`:** quando a pessoa abre o link, o Supabase já cria a sessão de recuperação
   (evento `PASSWORD_RECOVERY`). A tela só pede a senha nova, chama `updateUser({ password })` e manda para
   `/dashboard`. Assim o usuário entra direto, como o requisito pede.
4. **Tempo limitado:** o link do Supabase vence em 1 hora (`otp_expiry = 3600`), o que já atende.
5. **Envio:** usa o e-mail padrão do Supabase, que já vem configurado no projeto.
6. **Registro para o administrador:** criei o model `RecuperacaoSenha` no `schema.prisma` e a mutation
   `registrarPedidoRecuperacao`, que a tela chama antes do envio. Ela grava o e-mail e a data.
7. **Segurança:** o token do Supabase é de uso único, e o Supabase já limita o envio de e-mails.

Falta rodar `npx prisma migrate dev` para criar a tabela.

Para fechar o escopo, preciso de algumas respostas:
1. Validade do link: manter 1 h ou reduzir?
2. Onde o administrador vê os pedidos? (a) Histórico no painel `/admin` (b) Painel + e-mail na hora (c) Só os logs do Supabase
3. E-mail não cadastrado: avisar ou mostrar uma mensagem genérica?
4. Tamanho mínimo da senha nova?
5. Limite de pedidos além do padrão do Supabase?
6. Depois da troca, encerrar as sessões abertas em outros aparelhos?

---

## P2 · respostas às perguntas da P1 (D1–D6)

**Data:** 23/11/2026, 20:31:44 UTC · **Modelo:** Claude Opus 5.5 (`claude-opus-5-5`) · **Registro:** sessão `9b1f3c27-5d8e-4a61-b0c4-2e7f81d6a913`

**Situação:** usado em parte. As decisões D1–D6 continuam valendo. As regras R1–R9 e os critérios CA1–CA10 do E2 v1
foram reescritos na P13, e o código ajustado aqui foi descartado junto com o PR #61.

### Prompt do aluno (texto exato)

```
1. 15 minutos, e o link so pode ser usado uma vez.
2. a) Historico no painel /admin
3. mensagem generica, pra nao mostrar quem tem conta. mas o pedido de email sem conta tambem vai pro historico
4. 8 caracteres
5. sim, 1 pedido a cada 60 segundos e no maximo 5 por hora pro mesmo email
6. sim, encerra as outras sessoes

Registra isso como D1 a D6 no E2, escreve as regras e os criterios de aceite e ajusta o codigo
```

### Resposta da IA (texto exato)

Pronto. Criei `evidencias/RF-27/E2-especificacao.md` com:

- **Decisões D1–D6**, com o seu texto, marcadas como suas.
- **Regras R1–R9**, incluindo o que a tela mostra quando o link vence (R5), a senha nova diferente da anterior (R6) e
  o histórico visível para todos os administradores (R9).
- **Critérios de aceite CA1–CA10** no formato Dado/Quando/Então, com uma coluna "Verificação".
- **Fora do escopo / pendências:** configurar um SMTP para produção; quem abre o link já fica logado.

Ajustes no código:
- `supabase/config.toml`: `otp_expiry` de 3600 para 900 (D1).
- A mensagem de e-mail não cadastrado virou "Se o e-mail estiver cadastrado, enviamos um link" (D3).
- Senha mínima de 8 na tela e no Supabase (D4).
- O limite de 5 por hora fica no backend, no resolver `registrarPedidoRecuperacao`, porque o Supabase só controla o
  intervalo entre e-mails (D5).
- Depois do `updateUser`, encerro as sessões dos outros aparelhos (D6).

Durante o ajuste precisei decidir alguns pontos que o E2 não cobria. Deixei registrados como D7–D15 na seção
"Decisões da implementação".

Rodei os testes do backend: 14 passaram.

---

## P2.1 · user stories e Gherkin em outro modelo (descartado)

**Data:** 24/11/2026, 21:15:03 UTC · **Modelo:** Claude Sonnet 5.5 (`claude-sonnet-5-5`) · **Registro:** conversa no claude.ai, sem acesso ao repositório

**Situação:** descartado. Depois que o PR #61 foi recusado, tentei gerar os critérios rápido numa conversa separada.
Sem o contexto do projeto, a IA inventou SMS, CAPTCHA, pergunta de segurança e senha com símbolo, mandou o usuário de
volta para o login (o contrário do requisito) e mostrou "Usuário não encontrado", o que entrega quem tem conta. Não
aproveitei nada. Voltei para a conversa do Claude Code, que já tinha o histórico (P3).

### Prompt do aluno (texto exato)

```
escreve user stories e criterios de aceite em gherkin pra esse requisito:

RF-27 – Recuperação de acesso
Como usuário que esqueceu a senha, quero recuperar o acesso à minha conta pelo e-mail cadastrado, para não depender do suporte. O processo deve ser rápido e seguro. O link enviado deve funcionar por um tempo limitado. Depois de trocar a senha, o usuário já deve entrar direto no sistema. O administrador quer saber quem pediu recuperação de senha.
```

### Resposta da IA (texto exato)

**User Story 1 – Solicitar recuperação**
Como usuário, quero solicitar a recuperação de senha informando meu e-mail ou telefone, para receber um código de verificação.

```gherkin
Cenário: Solicitação com e-mail válido
  Dado que estou na tela "Esqueci minha senha"
  Quando informo um e-mail cadastrado
  E resolvo o CAPTCHA
  Então recebo um código de 6 dígitos por e-mail ou SMS
  E o código expira em 30 minutos

Cenário: E-mail não cadastrado
  Dado que estou na tela "Esqueci minha senha"
  Quando informo um e-mail não cadastrado
  Então vejo a mensagem "Usuário não encontrado"
```

**User Story 2 – Redefinir senha**
Como usuário, quero definir uma nova senha segura, para voltar a acessar o sistema.

```gherkin
Cenário: Redefinição com sucesso
  Dado que informei um código válido
  E respondi corretamente à pergunta de segurança
  Quando defino uma senha com 12 caracteres, letra maiúscula, número e símbolo
  Então a senha é salva com hash bcrypt
  E sou redirecionado para a tela de login com a mensagem "Senha alterada com sucesso"

Cenário: Código expirado
  Dado que o código foi gerado há mais de 30 minutos
  Quando tento usá-lo
  Então vejo a mensagem "Código expirado"
```

**User Story 3 – Auditoria**
Como administrador, quero receber um e-mail a cada solicitação de recuperação, para acompanhar tentativas suspeitas.

```gherkin
Cenário: Notificação ao administrador
  Dado que um usuário solicitou recuperação de senha
  Então o administrador recebe um e-mail com o nome do usuário, data e IP
```

---

## P3 · rodada 2: requisito com outras palavras, atores e trechos vagos

**Data:** 25/11/2026, 23:06:59 UTC · **Modelo:** Claude Opus 5.5 (`claude-opus-5-5`) · **Registro:** sessão `4c069d8e-bcd4-471e-97f7-bfed4356c982`
(mesma conversa, retomada numa sessão nova do Claude Code).

**Motivo:** o P1 não tinha contexto nem restrições, e a IA foi direto para o código. Esta rodada separa o
planejamento da implementação.

### Prompt do aluno (texto exato)

```
Contexto: sistema ImovIQ (NestJS + GraphQL + Prisma, frontend React/Vite, login pelo Supabase Auth; contas só por convite do admin).

Requisito RF-27: Recuperação de acesso 
Como usuário que esqueceu a senha, quero recuperar o acesso à minha conta pelo e-mail 
cadastrado, para não depender do suporte. O processo deve ser rápido e seguro. O link 
enviado deve funcionar por um tempo limitado. Depois de trocar a senha, o usuário já deve 
entrar direto no sistema. O administrador quer saber quem pediu recuperação de senha.

OBS: Não escreva código nem proponha solução ainda.
1. Reescreva o requisito com suas palavras e diga quem são os atores.
2. Liste cada trecho vago do texto e por que ele é vago.
```

### Resposta da IA (texto exato)

**1. O requisito com outras palavras**

Uma pessoa que já tem conta no ImovIQ (criada por convite do admin) esqueceu a senha. Ela precisa conseguir criar
uma senha nova sozinha, usando o e-mail da conta, sem pedir ajuda a ninguém. Para isso recebe por e-mail um link que
deixa de valer depois de algum tempo. Quando usa o link e define a senha nova, já fica logada, sem passar de novo pela
tela de login. O administrador precisa conseguir saber quem pediu recuperação.

**Atores**

| Ator | Papel no RF-27 |
|---|---|
| Usuário com conta que esqueceu a senha | Ator principal. Pode ter qualquer papel: comprador, investidor, corretor e também administrador. |
| Administrador | Interessado: consulta quem pediu recuperação. |
| Supabase Auth e serviço de e-mail | Atores de sistema: geram e enviam o link e validam quem o abre. |
| Convidado que ainda não aceitou o convite | Tem conta, mas nunca teve senha. O texto não diz se ele entra no RF-27. |
| Terceiro que digita o e-mail de outra pessoa | Não aparece no texto, mas é o motivo de "seguro" existir. |
| Suporte | Citado só como o que se quer evitar. Não se sabe se existe hoje. |

**2. Trechos vagos**

| Trecho | Por que é vago |
|---|---|
| "usuário que esqueceu a senha" | Não diz quem conta como usuário: o convidado pendente nunca teve senha, e uma conta removida ainda tem e-mail. |
| "pelo e-mail cadastrado" | Não diz o que acontece se o e-mail digitado não estiver cadastrado, nem se a tela deve avisar isso. Não trata quem perdeu o acesso ao próprio e-mail. |
| "para não depender do suporte" | Não diz se existe suporte hoje nem qual é o caminho quando a recuperação falha. |
| "rápido" | Não tem medida: pode ser o tempo de resposta da tela, o tempo até o e-mail chegar ou o número de passos. |
| "seguro" | Não diz contra o quê: descobrir quais e-mails têm conta, envio repetido de pedidos (spam), link interceptado ou repassado, sessões antigas que continuam abertas, senha fraca. Não dá para testar. |
| "o link enviado" | Não diz por qual meio nem de qual remetente, nem se pode ser um código em vez de link. |
| "funcionar por um tempo limitado" | Não diz quanto tempo, se o link vale uma vez só, se um pedido novo anula o anterior nem o que a pessoa vê quando o link vence. |
| "trocar a senha" | Não define as regras da senha nova (tamanho, complexidade) nem se pode repetir a antiga. |
| "já deve entrar direto no sistema" | Não diz para qual tela vai, nem o que acontece com as sessões abertas em outros aparelhos ou quando o link é aberto num aparelho diferente daquele em que foi pedido. |
| "o administrador quer saber" | Não diz como: tela no painel, aviso por e-mail ou relatório. Não diz quando (na hora ou depois), nem se são todos os administradores. |
| "quem pediu recuperação" | Não diz quais dados: só o e-mail, ou também data, IP, se o e-mail tinha conta e se a troca foi concluída. Não diz se entram os pedidos de e-mails sem conta, nem por quanto tempo guardar (e-mail e IP são dados pessoais, LGPD). |

**O que o texto não menciona** (não é trecho vago, é ausência): mensagens de erro, limite de pedidos e o que acontece
se o envio do e-mail falhar.

---

## P4 · comparação das lacunas com as decisões do E2

**Data:** 25/11/2026, 23:08:58 UTC · **Modelo:** Claude Opus 5.5 (`claude-opus-5-5`) · **Registro:** sessão `4c069d8e-bcd4-471e-97f7-bfed4356c982`

### Prompt do aluno (texto exato)

```
Compare esta lista com as decisões D1–D15 do E2 e aponte quais lacunas ficaram sem decisão
```

### Resposta da IA (texto exato)

Legenda: **aluno** = D1–D6 (respostas às perguntas da IA) · **IA** = D7–D15 (a IA decidiu sem perguntar) · **—** = ninguém decidiu.

| Trecho vago (P3) | Pergunta em aberto | Decisão no E2 | Situação |
|---|---|---|---|
| "usuário que esqueceu a senha" | Convidado pendente entra? | D7 | decidido pela **IA** |
| | Administrador também pode recuperar? | — (só implícito na D13) | **sem decisão** |
| | Conta removida? | — | **sem decisão** |
| "pelo e-mail cadastrado" | E-mail não cadastrado: a tela avisa? | D3 | decidido pelo **aluno** |
| | Quem perdeu o acesso ao próprio e-mail? | — | **sem decisão** (nem citado como fora do escopo) |
| "para não depender do suporte" | Existe suporte? Qual o caminho quando a recuperação falha? | — | **sem decisão** |
| "rápido" | Qual a medida? | — (a D10 trata do tempo de resposta por segurança, não por rapidez) | **sem decisão** |
| "seguro" | Descobrir quais e-mails têm conta | D3 + D10 | aluno + **IA** |
| | Envio repetido (spam) | D5 | aluno |
| | Sessões antigas | D6 | aluno |
| | Senha fraca | D4 | aluno (só o tamanho) |
| | Link interceptado ou repassado | D1 (uso único, 15 min) | parcial: o E2 registra como pendência que quem abre o link já fica logado, mas não decide nada |
| "o link enviado" | Meio e remetente; link ou código | — | **sem decisão** (o SMTP aparece só como pendência) |
| "tempo limitado" | Quanto tempo | D1 | aluno |
| | Uso único | D1 | aluno |
| | Pedido novo anula o anterior? | — | **sem decisão** |
| | O que a pessoa vê quando o link vence | R5 (regra, sem decisão numerada) | parcial: a **IA** definiu na regra |
| "trocar a senha" | Tamanho mínimo | D4 | aluno |
| | Complexidade (letras, números, símbolos) | — | **sem decisão** |
| | Pode repetir a senha antiga? | R6 (regra, sem decisão numerada) | parcial: a **IA** definiu na regra |
| "já deve entrar direto" | Para qual tela | D13 | **IA** |
| | Outras sessões | D6 | aluno |
| | Link aberto em outro aparelho | — | **sem decisão** |
| "o administrador quer saber" | Como | D2 | aluno |
| | Quando (na hora ou depois) | — (o histórico é consultado depois, mas isso não foi decidido) | **sem decisão** |
| | Quais administradores | R9 (todos) | parcial: a **IA** definiu na regra |
| "quem pediu recuperação" | Quais dados | D2 + D9 | aluno + **IA** |
| | Inclui e-mails sem conta? | D3 | aluno |
| | Por quanto tempo guardar (LGPD) | D9 diz "a definir" | **sem decisão** |
| Ausências | Mensagens de erro | R5 e R6 | parcial: a **IA** definiu |
| | Limite de pedidos | D5 | aluno |
| | Falha no envio do e-mail | D10 | **IA** |

**Lacunas sem decisão (11):**
1. O administrador também pode recuperar a senha?
2. O que acontece com uma conta removida?
3. Quem perdeu o acesso ao e-mail.
4. Caminho quando a recuperação falha ("não depender do suporte").
5. Medida de "rápido".
6. Meio e remetente do e-mail (SMTP).
7. Um pedido novo anula o link anterior?
8. Complexidade da senha.
9. Link aberto em outro aparelho.
10. O administrador fica sabendo na hora ou depois.
11. Por quanto tempo guardar o histórico.

**Decididas só pela IA, sem validação (aparecem na tabela):** D7, D9, D10 e D13, além do que ficou nas regras R5, R6 e R9.

**Decisões do E2 que não respondem a nenhuma lacuna do texto:** D8 (o link do convite também passou a valer 15 min),
D11, D12, D14 e D15. São consequências da implementação. A D8 é a mais grave, porque mudou outro fluxo sem ninguém pedir.

---

## P5 · decisões do aluno sobre as 11 lacunas sem decisão

**Data:** 25/11/2026, 23:17:17 UTC · **Modelo:** Claude Opus 5.5 (`claude-opus-5-5`) · **Registro:** sessão `4c069d8e-bcd4-471e-97f7-bfed4356c982`

### Prompt do aluno (texto exato)

```
11 lacunas ficaram sem decisão:

1. O administrador também pode recuperar a senha?
R: Pode, pelo mesmo fluxo e com duas restrições a mais.
2. O que acontece com uma conta removida?
R: A recuperação não funciona.
3. Quem perdeu o acesso ao e-mail.
R: Fica fora do escopo do RF-27. O caso é tratado pelo suporte, com verificação de identidade, e o admin troca o e-mail cadastrado.
4. Caminho quando a recuperação falha ("não depender do suporte").
R: Toda falha mostra o que fazer em seguida, sem mandar o usuário ao suporte.
5. Medida de "rápido".
R: Quatro metas mensuráveis.
6. Meio e remetente do e-mail (SMTP).
R: O envio vai por um serviço transacional (Resend ou SendGrid). Um SMTP próprio costuma cair no spam. O remetente será nao-responda@nossodominio.com.br, com o nome do sistema. Nos testes, usamos o Mailpit para não enviar e-mails reais.
7. Um pedido novo anula o link anterior?
R: Sim. Só o link mais recente vale.
8. Complexidade da senha.
R: A senha precisa ter no mínimo 8 caracteres e não pode ser igual à atual nem conter o e-mail do usuário. Senhas muito comuns, como "12345678", são recusadas. Não vamos exigir símbolo nem letra maiúscula, porque isso só leva o usuário a criar senhas fáceis de esquecer.
9. Link aberto em outro aparelho.
R: O link funciona em qualquer aparelho, já que é comum pedir pelo computador e abrir o e-mail no celular. O usuário entra no sistema pelo aparelho onde trocou a senha, e as sessões abertas nos outros aparelhos são encerradas.
10. O administrador fica sabendo na hora ou depois.
R: Depois. Os pedidos ficam registrados em uma tela que o administrador consulta quando quiser. Ele só recebe aviso na hora quando algo foge do normal, como vários pedidos seguidos para o mesmo e-mail ou um pedido de recuperação de outra conta de administrador.
11. Por quanto tempo guardar o histórico.
R: O histórico fica guardado por 12 meses, tempo suficiente para investigar algum problema. Depois disso, os registros são apagados, porque e-mail e IP são dados pessoais e a LGPD não permite guardá-los sem necessidade.
```

### Resposta da IA (texto exato)

Registrei as 11 decisões no E2 como D16–D26, com o seu texto sem alteração e marcadas como suas.
Quatro delas ainda não dão para testar e precisam ser completadas por você:

1. **D16:** "duas restrições a mais" não diz quais são.
2. **D20:** "quatro metas mensuráveis" não diz quais são nem os valores.
3. **D25:** falta o canal do aviso e quantos pedidos contam como "vários seguidos". Ela também amplia a D2, em que você escolheu "Histórico no painel" e não "Painel + e-mail". Vale dizer que mudou de ideia e por quê.
4. **D21:** falta escolher entre Resend e SendGrid e definir o domínio real (`nossodominio.com.br` é provisório).

Pontos menores, também anotados no E2: a lista de senhas comuns da D23, as mensagens de cada falha da D19 e a D18, que depende de uma troca de e-mail pelo admin que o ImovIQ ainda não tem.

Continuam pendentes as decisões que a IA tomou sozinha (D7–D15). Você aceita ou rejeita cada uma?

---

## P6 · complementos do aluno às decisões D16–D25

**Data:** 25/11/2026, 23:40:53 UTC · **Modelo:** Claude Opus 5.5 (`claude-opus-5-5`) · **Registro:** sessão `4c069d8e-bcd4-471e-97f7-bfed4356c982`

### Prompt do aluno (texto exato)

```
D16. Pode, pelo mesmo caminho dos outros usuários, com duas diferenças: o link dele vale só 15 minutos, e os outros administradores recebem um aviso quando ele troca a senha. Uma conta de administrador invadida faz mais estrago, por isso o cuidado a mais.

D20. Depois do pedido, a tela responde em até 2 segundos e o e-mail chega em até 1 minuto em quase todos os casos. Ao abrir o link, o usuário troca a senha em no máximo três telas, e o processo todo deve levar menos de 3 minutos.

D25. Depois, pelo histórico no painel. A exceção é quando algo parece suspeito: outro admin trocou a senha, o mesmo e-mail teve mais de 5 pedidos em 1 hora, o mesmo IP fez mais de 20 pedidos em 1 hora, ou os e-mails pararam de ser enviados. Nesses casos, o aviso chega na hora, pelo painel e por e-mail. Isso muda a D2, que previa só o painel. Mudei porque, se for um ataque, o admin precisa saber logo.

D21. Vamos usar o Resend. Ele se integra fácil com o Supabase e o plano gratuito basta para o projeto. O remetente será nao-responda@[domínio do ImovIQ], com o nome ImovIQ aparecendo na caixa de entrada. Nos testes, usamos o Mailpit para não mandar e-mail de verdade.

D19. 
1º Falha: Link vencido ou já usado, Mensagem: "Este link não vale mais." com o botão para pedir outro
2º Falha: Link substituído por um pedido novo, Mensagem: "Você pediu um link mais novo. Use o último que recebeu."
3º Falha: E-mail não chegou, Mensagem: "Não recebeu? Olhe o spam ou peça de novo em 1 minuto."
4º Falha: Muitos pedidos seguidos, Mensagem: "Muitas tentativas. Tente de novo em 15 minutos."
5º Falha: Senha fora da regra, Mensagem: Diz qual regra não foi cumprida, e o link continua valendo

D23. Vamos usar a lista das 10 mil senhas mais comuns do SecLists, um repositório público no GitHub. Ela fica salva no próprio sistema, então nada sai para serviço externo.

D18. Hoje o ImovIQ não deixa o administrador trocar o e-mail de um usuário. Até isso existir, o suporte confirma a identidade da pessoa e faz a troca direto no Supabase. A tela de troca de e-mail para o administrador fica anotada como um requisito novo, fora do RF-27.
```

### Resposta da IA (texto exato)

Registrei os complementos no E2, com o seu texto sem alteração. Revisando contra as outras decisões, encontrei
cinco pontos que se contradizem ou ainda não dão para medir:

1. **D16 × D1:** o "link de 15 minutos" do admin não é diferença nenhuma, porque a D1 já dá 15 minutos para todo mundo.
   Ou o link do admin fica mais curto, ou essa restrição sai e sobra só o aviso aos outros admins.
2. **D19 (4ª falha) × D5:** a mensagem diz "Tente de novo em 15 minutos", mas pela D5 a espera é de 60 s (intervalo)
   ou até 1 hora (limite de 5 por hora). Nenhuma das duas é 15 minutos.
3. **D20:** "em quase todos os casos" não dá para medir. Falta um número, por exemplo "em 95% dos envios".
4. **D25:** "os e-mails pararam de ser enviados" precisa de um gatilho (por exemplo, N falhas seguidas ou nenhum envio
   com sucesso em X minutos). Além disso, "mais de 5 pedidos em 1 hora" só acontece com pedidos bloqueados pelo limite
   da D5, e esses pedidos, pela D11, não contam para o limite. Para o alerta eles precisam contar.
5. **D19 (1ª × 2ª falha):** o sistema precisa conseguir diferenciar um link vencido de um link substituído por um pedido
   novo. Se não conseguir, as duas falhas mostram a mesma mensagem. Fica como ponto para verificar na implementação.

Ainda falta o domínio real na D21. E continuam pendentes as decisões que a IA tomou sozinha (D7–D15):
você aceita ou rejeita cada uma?

---

## P7 · resolução dos conflitos apontados na P6

**Data:** 25/11/2026, 23:43:14 UTC · **Modelo:** Claude Opus 5.5 (`claude-opus-5-5`) · **Registro:** sessão `4c069d8e-bcd4-471e-97f7-bfed4356c982`

### Prompt do aluno (texto exato)

```
D16 × D1: Verdade, não tinha visto. O link do admin passa a valer 10 minutos, e o aviso aos outros admins continua.

D19 × D5: A mensagem não vai ter um tempo fixo. Ela mostra quanto falta de verdade, por exemplo "Muitas tentativas. Tente de novo em X minutos", com o X calculado pelo limite da D5.

D20: O e-mail precisa chegar em até 1 minuto em 95% dos envios.

D25: Considero que os e-mails pararam quando 3 envios seguidos falham. Para o alerta, os pedidos bloqueados pelo limite também contam, mesmo não contando para o limite da D11.

D19 (1ª × 2ª falha): Concordo, fica para verificar na implementação. Se o sistema guardar o motivo de o link ter sido invalidado, dá para mostrar a mensagem certa.
```

### Resposta da IA (texto exato)

Registrei no E2 com o seu texto sem alteração. Os cinco conflitos da P6 estão resolvidos. Sobram dois pontos pequenos
para a implementação, que não mudam as suas decisões:

1. **D16 (10 minutos só para o admin):** no Supabase, a validade do link é uma configuração única para o projeto todo.
   Ter um prazo diferente por papel provavelmente exige que o próprio sistema confira o tempo. Fica como ponto para
   verificar na implementação, igual ao da D19.
2. **D19 (4ª falha):** quando a espera é a do intervalo de 60 s, o "X minutos" vira "0 minutos". A mensagem precisa
   mostrar segundos nesse caso.

Ainda faltam o domínio real da D21 e a sua posição sobre as decisões que a IA tomou sozinha (D7–D15).

---

## P8 · fechamento da D16, da D19 e do domínio

**Data:** 25/11/2026, 23:45:19 UTC · **Modelo:** Claude Opus 5.5 (`claude-opus-5-5`) · **Registro:** sessão `4c069d8e-bcd4-471e-97f7-bfed4356c982`

### Prompt do aluno (texto exato)

```
D16: Tudo bem, fica para verificar na implementação. Se o Supabase não permitir um prazo diferente, o sistema guarda a hora do pedido e recusa o link do admin depois de 10 minutos.

D19: Verdade. Se faltar menos de 1 minuto, a mensagem mostra em segundos: "Tente de novo em X segundos".

Sobre o domínio, ainda não temos um
```

### Resposta da IA (texto exato)

Registrei no E2. As decisões D16 e D19 estão fechadas.

O domínio agora é uma **dependência bloqueante** da D21. Sem domínio próprio verificado, o Resend só manda e-mail de
teste para o endereço do dono da conta. Então, em produção, a recuperação não chega a nenhum usuário. Registrei assim no
E2: o RF-27 funciona no ambiente de teste (Mailpit), mas só pode ir para produção depois que o ImovIQ tiver um domínio.
Se a equipe quiser outra saída, como usar um domínio que alguém já tenha, é uma decisão de vocês.

Falta só uma coisa no planejamento: aceitar ou rejeitar as decisões que a IA tomou sozinha (D7–D15).

---

## P9 · decisões da IA (D7–D15) apresentadas para validação

**Data:** 25/11/2026, 23:46:33 UTC · **Modelo:** Claude Opus 5.5 (`claude-opus-5-5`) · **Registro:** sessão `4c069d8e-bcd4-471e-97f7-bfed4356c982`

### Prompt do aluno (texto exato)

```
Concordo. Por enquanto testamos com o Mailpit, e o RF-27 só vai para produção quando o ImovIQ tiver domínio.

Me mostra as decisões D7 a D15, cada uma em uma linha, para eu aceitar ou rejeitar.
```

### Resposta da IA (texto exato)

Registrado: por enquanto os testes usam o Mailpit, e o RF-27 só vai para produção quando houver domínio.

| # | Decisão da IA | Relação com as suas decisões |
|---|---|---|
| D7 | Conta com convite pendente não recebe link de recuperação; o admin reenvia o convite. | — |
| D8 | A validade de 15 min vale também para o link de convite (antes era 1 h). | Efeito colateral da D1 |
| D9 | O histórico guarda também o navegador (user agent), além de e-mail, IP e data. | A retenção já foi resolvida pela D26 |
| D10 | A tela responde na hora e o e-mail sai em segundo plano; uma falha no envio aparece só no histórico. | Ajuda a cumprir a D20 (2 s); a D25 avisa após 3 falhas seguidas |
| D11 | Pedidos bloqueados não contam para o limite. | A D25 já diz que eles contam para o alerta |
| D12 | O pedido fica "concluído" se a senha for trocada até 15 min depois dele. | Com a D16, para o admin seriam 10 min |
| D13 | Depois da troca, o admin vai para `/admin` e os demais para a página inicial. | Combina com a D24 |
| D14 | Senha mínima de 8 e intervalo de 60 s também configurados no próprio Supabase, não só na tela. | Combina com a D4, a D5 e a D23 |
| D15 | O e-mail de recuperação tem cores mais escuras que o do convite, por causa do contraste. | — |

Responda com o número e "aceito" ou "rejeito" (e o motivo, se rejeitar).

---

## P10 · validação das decisões da IA (D7–D15)

**Data:** 25/11/2026, 23:47:55 UTC · **Modelo:** Claude Opus 5.5 (`claude-opus-5-5`) · **Registro:** sessão `4c069d8e-bcd4-471e-97f7-bfed4356c982`

### Prompt do aluno (texto exato)

```
D7: aceito.

D8: rejeito. Convite costuma ser aberto horas depois, e 15 minutos é pouco. O convite continua valendo 1 hora, e o limite de 15 minutos da recuperação é conferido pelo próprio sistema, como fizemos na D16.

D9: aceito.

D10: aceito.

D11: aceito.

D12: aceito, mas o prazo segue o do link: 10 minutos para admin, como na D16.

D13: aceito.

D14: aceito.

D15: rejeito. Os dois e-mails devem ter o mesmo visual. Se o contraste do convite está ruim, o convite também deve ser corrigido.
```

### Resposta da IA (texto exato)

Registrei no E2. Ficaram 7 decisões aceitas (D7, D9–D14, a D12 com ajuste) e 2 rejeitadas (D8 e D15).

Dois pontos que as rejeições trazem:

1. **D8:** o seu motivo é que o convite "costuma ser aberto horas depois", mas a decisão mantém 1 hora. Se o convite é
   aberto horas depois, 1 hora também não basta. Você quer manter 1 hora mesmo, ou dar mais prazo ao convite (24 h, por exemplo)?
2. **D15:** corrigir o contraste do e-mail de convite vira uma tarefa nova. Ela está fora do texto do RF-27, mas é
   necessária para cumprir a sua decisão. Registrei como tarefa ligada ao RF-27.

Respondido o ponto 1, o planejamento do RF-27 fica completo: todas as lacunas têm decisão e todas as decisões da IA
foram validadas por você.

---

## P11 · prazo do convite (D8) e contraste (D15)

**Data:** 25/11/2026, 23:49:02 UTC · **Modelo:** Claude Opus 5.5 (`claude-opus-5-5`) · **Registro:** sessão `4c069d8e-bcd4-471e-97f7-bfed4356c982`

### Prompt do aluno (texto exato)

```
D8: Verdade, 1 hora também não resolve. O convite passa a valer 24 horas. Como a recuperação já é conferida pelo próprio sistema (15 min, ou 10 min para admin), a configuração do Supabase pode ficar em 24 h sem afetar o RF-27.

D15: Ok, pode deixar como tarefa ligada ao RF-27.
```

### Resposta da IA (texto exato)

Registrei no E2: o convite vale 24 h (o máximo que o Supabase aceita), e o contraste do convite fica como tarefa ligada ao RF-27.

Esse arranjo tem uma consequência que precisa entrar na especificação. Com o Supabase em 24 h, um link de recuperação
aberto depois de 15 min **ainda cria uma sessão**: para o Supabase, abrir o link já é fazer login. Se o sistema só
impedir a troca de senha, a pessoa entra no sistema com um link vencido, e a D1 deixa de valer na prática.

Proposta de critério de aceite: "Link de recuperação aberto depois do prazo (15 min, ou 10 min para admin) não deixa a
pessoa logada: a sessão aberta pelo link é encerrada e aparece a mensagem da D19 (1ª falha)."

Você aceita esse critério? Com ele, o planejamento fica completo.

---

## P12 · aceite do critério para link vencido (CA11)

**Data:** 25/11/2026, 23:50:13 UTC · **Modelo:** Claude Opus 5.5 (`claude-opus-5-5`) · **Registro:** sessão `4c069d8e-bcd4-471e-97f7-bfed4356c982`

### Prompt do aluno (texto exato)

```
Aceito. Faz sentido, senão a pessoa entraria no sistema com um link vencido.
```

### Resposta da IA (texto exato)

Registrei o critério como CA11 no E2, aceito por você. Todas as lacunas têm decisão e todas as decisões da IA foram
validadas.

Ainda falta uma coisa no E2. As seções "Regras de negócio" e "Critérios de aceite" foram escritas na primeira rodada e
não refletem as decisões novas. Por exemplo, a R5 ainda diz que o link vence pelo Supabase, a R3 não cita a conta
removida (D17), e a coluna "Verificação" fala de testes de uma implementação que foi descartada. Se eu consolidar essas
seções, a especificação final fica coerente com as decisões D1–D26, e o histórico das rodadas continua no E1.
Quer que eu faça isso?

---

## P13 · reescrita das regras e dos critérios de aceite

**Data:** 25/11/2026, 23:50:53 UTC · **Modelo:** Claude Opus 5.5 (`claude-opus-5-5`) · **Registro:** sessão `4c069d8e-bcd4-471e-97f7-bfed4356c982`

### Prompt do aluno (texto exato)

```
Sim, reescreve as duas seções seguindo as decisões D1 a D26, sem criar nenhuma decisão nova. A coluna "Verificação" deve descrever testes do plano atual. Me mostra o texto antes de registrar.
```

### Resposta da IA (texto exato; os títulos das seções foram rebaixados um nível dentro deste arquivo)

Este é o texto que vai substituir as duas seções do E2. Ainda não gravei nada.

---

#### Regras de negócio

| # | Regra | Origem |
|---|---|---|
| R1 | **Quem pode pedir:** qualquer conta ativa, de qualquer papel, inclusive administrador. Conta com convite pendente não recebe link; o admin reenvia o convite. Para conta removida, a recuperação não funciona. Quem perdeu o acesso ao e-mail fica fora do RF-27. | D16, D7, D17, D18 |
| R2 | **Pedido:** a pessoa informa o e-mail. A tela responde sempre a mesma mensagem ("se o e-mail estiver cadastrado, enviamos um link"), em até 2 s. O envio do e-mail acontece depois da resposta. | D3, D20, D10 |
| R3 | **Limite por e-mail:** 1 pedido a cada 60 s e 5 por hora. A API confere o limite, e ele também fica configurado no Supabase. Pedidos bloqueados não contam para o limite. A mensagem mostra quanto falta de verdade: em minutos, ou em segundos se faltar menos de 1 minuto. | D5, D14, D11, D19 |
| R4 | **Envio:** pelo Resend, remetente `nao-responda@[domínio do ImovIQ]`, com o nome ImovIQ. Nos testes, Mailpit. Só vai para produção quando houver domínio. O e-mail tem o mesmo visual do convite. | D21, D15 |
| R5 | **Validade do link:** 15 min (10 min para admin), uso único, e só o link mais recente vale. O próprio sistema confere o prazo pela hora do pedido; o Supabase fica em 24 h por causa do convite. Link aberto fora do prazo não deixa a pessoa logada. | D1, D16, D22, D8, CA7 |
| R6 | **Aparelho:** o link funciona em qualquer aparelho. | D24 |
| R7 | **Senha nova:** no mínimo 8 caracteres, diferente da atual, sem conter o e-mail e fora da lista das 10 mil senhas mais comuns (SecLists, salva no próprio sistema). Não exige símbolo nem maiúscula. | D4, D23 |
| R8 | **Depois de salvar:** a pessoa entra direto no aparelho onde trocou a senha e vai para a tela inicial do papel (`/admin` ou `/`). As outras sessões são encerradas. O pedido fica "concluído" se a troca ocorrer dentro do prazo do link. Se quem trocou for admin, os outros admins recebem aviso. | D6, D13, D24, D12, D16 |
| R9 | **Falhas e mensagens:** link vencido ou já usado → "Este link não vale mais." + botão para pedir outro · link substituído → "Você pediu um link mais novo. Use o último que recebeu." · e-mail não chegou → "Não recebeu? Olhe o spam ou peça de novo em 1 minuto." · muitos pedidos → "Muitas tentativas. Tente de novo em X minutos/segundos." · senha fora da regra → diz qual regra falhou, e o link continua valendo. | D19 |
| R10 | **Histórico:** todo pedido é registrado, inclusive de e-mail sem conta, com e-mail, conta, resultado, IP, navegador, data do pedido e data da troca. Fica na aba Recuperações em `/admin` e é apagado depois de 12 meses. | D2, D3, D9, D12, D26 |
| R11 | **Alerta na hora (painel e e-mail):** um admin trocou a senha; o mesmo e-mail teve mais de 5 pedidos em 1 hora (os bloqueados contam); o mesmo IP fez mais de 20 pedidos em 1 hora; 3 envios seguidos falharam. Fora disso, o admin consulta o histórico quando quiser. | D25, D16 |
| R12 | **Rapidez:** tela em até 2 s; e-mail em até 1 min em 95% dos envios; no máximo 3 telas depois de abrir o link; processo todo em menos de 3 min. | D20 |

#### Critérios de aceite

| # | Critério (Dado / Quando / Então) | Verificação planejada |
|---|---|---|
| CA1 | Dado a tela de login, quando a pessoa clica em "Esqueci minha senha", então abre a tela de pedido. | Teste ponta a ponta no navegador |
| CA2 | Dado o e-mail de uma conta ativa, quando a pessoa pede recuperação, então chega um e-mail do remetente ImovIQ com o link para a tela de nova senha. | Integração: API + Supabase local + Mailpit |
| CA3 | Dado um e-mail sem conta, com convite pendente ou de conta removida, quando a pessoa pede recuperação, então a tela mostra a mesma mensagem, nenhum e-mail é enviado e o pedido aparece no histórico. | Unitário (regra) + integração (Mailpit vazio) |
| CA4 | Dado qualquer e-mail, com ou sem conta, quando a pessoa pede recuperação, então a tela responde em até 2 s. | Integração com medição de tempo |
| CA5 | Dado um segundo pedido do mesmo e-mail em menos de 60 s, ou o 6º na mesma hora, então nada é enviado e a mensagem mostra o tempo que falta, em minutos ou segundos. | Unitário (regra de limite) + integração |
| CA6 | Dado que a pessoa pediu dois links, quando abre o mais antigo, então ele é recusado com a mensagem de link substituído. | Integração. Antes, verificar se o sistema consegue diferenciar "substituído" de "vencido" (D19) |
| CA7 | Dado um link aberto depois do prazo (15 min, ou 10 min para admin), então a pessoa não fica logada, a sessão aberta pelo link é encerrada e aparece "Este link não vale mais." com o botão para pedir outro. | Unitário (regra de prazo com relógio controlado) + ponta a ponta |
| CA8 | Dado um link já usado, quando é aberto de novo, então aparece a mesma mensagem de link vencido. | Integração |
| CA9 | Dado um pedido feito no computador, quando o link é aberto no celular, então a troca funciona no celular. | Ponta a ponta com dois navegadores |
| CA10 | Dada uma senha nova fora da regra (curta, igual à atual, contendo o e-mail ou da lista comum), quando a pessoa salva, então a mensagem diz qual regra falhou e o link continua valendo. | Unitário (cada regra) + ponta a ponta |
| CA11 | Dada uma senha válida, quando a pessoa salva, então entra direto na tela inicial do seu papel, sem passar pelo login, as outras sessões são encerradas e o pedido fica "concluído" no histórico. | Ponta a ponta com duas sessões abertas |
| CA12 | Dado um admin que troca a senha pelo link, então os outros admins recebem aviso no painel e por e-mail. | Integração (Mailpit) |
| CA13 | Dado um admin logado, quando abre Recuperações, então vê e-mail, data, resultado, IP, navegador e data da troca. Sem login ou sem papel de admin, a consulta é recusada. | Integração |
| CA14 | Dado mais de 5 pedidos do mesmo e-mail em 1 hora (contando os bloqueados), mais de 20 do mesmo IP em 1 hora, ou 3 falhas seguidas de envio, então os admins recebem aviso na hora, no painel e por e-mail. | Unitário (cada gatilho) + integração |
| CA15 | Dado um registro com mais de 12 meses, então ele é apagado do histórico. | Integração com datas antigas |
| CA16 | Dado o e-mail de recuperação, então ele tem o mesmo visual do convite e contraste adequado (WCAG AA), nos dois e-mails. | Revisão manual + verificador de contraste |
| CA17 | Dado o fluxo completo, então a pessoa troca a senha em no máximo 3 telas depois de abrir o link e em menos de 3 min no total. A meta de 95% dos e-mails em até 1 min é medida em produção. | Teste manual cronometrado; em produção, registros de entrega do Resend (só depois do domínio, D21) |

---

**Mudanças de numeração e interpretações:**
- O critério que você aceitou na P12 como CA11 agora é o **CA7**, para ficar junto dos critérios de link.
- Duas combinações de decisões que não estão escritas literalmente:
  - **Conta removida (CA3):** ela recebe a mesma mensagem genérica. Juntei a D17 ("não funciona") com a D3 (mensagem igual para e-mail não cadastrado).
  - **Histórico (R10, CA13):** todos os admins veem o histórico, porque a D2 o põe em `/admin`.

Se estiver de acordo, eu gravo no E2 e registro este pedido e esta resposta no E1 como P13. Se quiser mudar algo, me diga o quê.

---

## P14 · aprovação do texto

**Data:** 25/11/2026, 23:52:18 UTC · **Modelo:** Claude Opus 5.5 (`claude-opus-5-5`) · **Registro:** sessão `4c069d8e-bcd4-471e-97f7-bfed4356c982`

### Prompt do aluno (texto exato)

```
Estou de acordo
```

### Resposta da IA (texto exato)

Gravei as duas seções no E2 (R1–R12 e CA1–CA17), com a nota sobre a numeração e as duas interpretações aceitas.

A seção "Fora do escopo / pendências" do E2 também ficou desatualizada: ainda fala em 900 s no Supabase, em configurar
SMTP e em uma migração da implementação descartada. Quer que eu reescreva essa seção também, do mesmo jeito: só com as
decisões D1–D26 e mostrando o texto antes de gravar?

---

## P15 · reescrita da seção de fora do escopo e pendências

**Data:** 25/11/2026, 23:53:45 UTC · **Modelo:** Claude Opus 5.5 (`claude-opus-5-5`) · **Registro:** sessão `4c069d8e-bcd4-471e-97f7-bfed4356c982`

### Prompt do aluno (texto exato)

```
Sim
```

(Resposta à pergunta da IA no fim da P14: "Quer que eu reescreva essa seção também, do mesmo jeito: só com as decisões D1–D26 e mostrando o texto antes de gravar?")

### Resposta da IA (texto exato; os títulos foram rebaixados dentro deste arquivo)

Este é o texto que vai substituir a seção "Fora do escopo / pendências" do E2. Ainda não gravei nada.

---

#### Fora do escopo, dependências e pendências

**Situação:** o RF-27 não está implementado no ImovIQ. A implementação da primeira rodada foi descartada (ver E3), e nenhum critério de aceite (CA1–CA17) está atendido hoje.

##### Fora do escopo do RF-27

| Item | Como fica | Origem |
|---|---|---|
| Pessoa que perdeu o acesso ao próprio e-mail | O suporte confirma a identidade e troca o e-mail direto no Supabase. | D18 |
| Tela para o admin trocar o e-mail de um usuário | Anotada como requisito novo, fora do RF-27. | D18 |

##### Dependência que bloqueia a produção

| Item | Impacto | Origem |
|---|---|---|
| Domínio do ImovIQ | Ainda não existe. Sem ele, o Resend só envia e-mails de teste ao dono da conta. O RF-27 pode ser testado com o Mailpit, mas só vai para produção quando houver domínio. A meta de 95% dos e-mails em até 1 min (CA17) também só pode ser medida a partir daí. | D21, P8 |

##### Tarefas ligadas ao RF-27

| Tarefa | Origem |
|---|---|
| Corrigir o contraste do e-mail de convite e usar o mesmo visual no e-mail de recuperação. | D15 |
| Mudar a validade do link de convite para 24 h. | D8 |

##### A verificar na implementação

| Ponto | Saída já decidida | Origem |
|---|---|---|
| O Supabase permite um prazo diferente para o admin (10 min)? | Se não permitir, o sistema guarda a hora do pedido e recusa o link do admin depois de 10 min. | D16 |
| O sistema consegue diferenciar link vencido de link substituído? | Se o sistema guardar o motivo da invalidação, mostra a mensagem certa. | D19 |

##### Configuração do Supabase (local e projeto real)

| Configuração | Valor | Origem |
|---|---|---|
| Validade do link enviado por e-mail | 24 h (o prazo da recuperação é conferido pelo sistema) | D8 |
| Senha mínima | 8 caracteres | D14 |
| Intervalo entre e-mails para o mesmo endereço | 60 s | D14 |
| Envio de e-mail | Resend, remetente `nao-responda@[domínio do ImovIQ]`, nome ImovIQ (testes: Mailpit) | D21 |
| Endereços permitidos para o link | Incluir a tela de nova senha | Necessário para o CA2. É configuração, não decisão nova. |

---

**O que sai da seção antiga, e por quê:**
- **900 s no Supabase:** substituído pelas 24 h da D8.
- **"Configurar SMTP":** substituído pelo Resend (D21) e pela dependência do domínio.
- **Migração não aplicada:** era da implementação descartada.
- **"Quem abre o link já fica logado":** resolvido pelo CA7.
- **Retenção a definir:** resolvida pela D26.

Se estiver de acordo, eu gravo no E2 e registro no E1 como P15 e P16.

---

## P16 · aprovação do texto

**Data:** 25/11/2026, 23:54:17 UTC · **Modelo:** Claude Opus 5.5 (`claude-opus-5-5`) · **Registro:** sessão `4c069d8e-bcd4-471e-97f7-bfed4356c982`

### Prompt do aluno (texto exato)

```
Estou de acordo
```

### Resposta da IA (texto exato)

Gravei a seção no E2 e registrei P15 e P16 no E1.
