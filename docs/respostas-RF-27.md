# RF-27 · Respostas das Partes 2, 3 e 4

As evidências citadas (E1 a E5) estão em [`evidencias/RF-27/`](../evidencias/RF-27/README.md).

---

## Parte 2 · Detalhamento do requisito

### Questão 1. Primeiro prompt, resposta e suposições da IA

O primeiro prompt que usei para analisar o RF-27 foi a **P1** do E1 (23/11/2026, Claude Opus 5.5, no Claude Code
aberto no repositório do ImovIQ). O texto completo está em
[E1, P1](../evidencias/RF-27/E1-prompts-detalhamento.md#p1--primeira-análise-do-rf-27).

**Prompt:**

```
Analisa esse requisito e vê o que precisa pra implementar no ImovIQ

RF-27 – Recuperação de acesso
Como usuário que esqueceu a senha, quero recuperar o acesso à minha conta pelo e-mail cadastrado, para não depender do suporte. O processo deve ser rápido e seguro. O link enviado deve funcionar por um tempo limitado. Depois de trocar a senha, o usuário já deve entrar direto no sistema. O administrador quer saber quem pediu recuperação de senha.
```

**Resposta (trechos principais; a resposta inteira está no E1):**

> O Supabase já resolve a maior parte do RF-27, então já deixei o fluxo básico pronto:
> 2. `EsqueciSenha.tsx`: [...] Se o Supabase devolver erro, a tela mostra "E-mail não encontrado".
> 3. `NovaSenha.tsx`: quando a pessoa abre o link, o Supabase já cria a sessão de recuperação [...] chama
>    `updateUser({ password })` e manda para `/dashboard`. Assim o usuário entra direto, como o requisito pede.
> 4. Tempo limitado: o link do Supabase vence em 1 hora (`otp_expiry = 3600`), o que já atende.
> 5. Envio: usa o e-mail padrão do Supabase, que já vem configurado no projeto.
> 6. Registro para o administrador: criei o model `RecuperacaoSenha` [...] e a mutation `registrarPedidoRecuperacao`,
>    que a tela chama antes do envio.
> 7. Segurança: o token do Supabase é de uso único, e o Supabase já limita o envio de e-mails.
>
> Para fechar o escopo, preciso de algumas respostas: [6 perguntas: validade, onde o admin vê, e-mail não cadastrado,
> tamanho da senha, limite de pedidos, outras sessões]

A IA fez 6 perguntas no fim, e essas ela avisou. O problema é o que veio **antes** das perguntas: várias suposições
escritas como fato, no meio do texto, e algumas já viraram código. Só fui ver a maioria delas dois dias depois, quando
pedi a lista de trechos vagos (P3) e a comparação com o E2 (P4).

| # | Suposição feita sem avisar | Por que é suposição | Aceitei ou rejeitei | Onde ficou |
|---|---|---|---|---|
| S1 | "Analisar" incluía implementar | Eu pedi para ver o que precisava. A IA criou telas, model e mutation. | **Rejeitei.** O código foi descartado no PR #61. | Regra nova no CLAUDE.md (E5) |
| S2 | Abrir o link já é "entrar direto no sistema" | O requisito fala em entrar **depois de trocar a senha**. Com a sessão do link, a pessoa já fica logada antes de trocar. | **Aceitei sem perceber** na P2 (virou só "pendência"). **Rejeitei** na P11/P12, quando ficou claro que um link vencido deixaria a pessoa logada. | CA7 |
| S3 | Todo mundo vai para `/dashboard` | O ImovIQ tem 4 papéis e o admin tem a tela `/admin`. | **Rejeitei.** | D13: `/admin` para admin, `/` para os outros |
| S4 | 1 hora "já atende" o tempo limitado | É o padrão do Supabase, não uma decisão. A IA até perguntou (pergunta 1), mas o código ficou com 1 h e o texto dizia "já atende". | **Rejeitei.** | D1 (15 min) e D16 (10 min para admin) |
| S5 | Erro do Supabase = e-mail não cadastrado | O Supabase não dá erro para e-mail inexistente. O erro aparece, por exemplo, no limite de envio, e a tela dizia "E-mail não encontrado" para um e-mail que existia. Além disso, avisar quem não tem conta mostra quem tem. | **Rejeitei.** | D3 (mensagem sempre igual) e R9 (mensagens de cada falha) |
| S6 | O e-mail padrão do Supabase serve | O e-mail padrão é para teste e tem limite baixo de envio. | **Aceitei** na rodada 1. **Rejeitei** na P5. | D21 (Resend; produção só com domínio) |
| S7 | Registrar o pedido pela tela, antes do envio | Quem chamar o Supabase direto não aparece no histórico. | **Rejeitei** (a Camila apontou no PR #61). | Na rodada 2, o registro é feito no backend, na mutation `solicitarRecuperacao` |
| S8 | "Seguro" já está resolvido pelo Supabase | Uso único e limite padrão não cobrem senha fraca, pedido novo anulando o anterior, nem sessões antigas. | **Rejeitei.** | D5, D6, D22, D23 |
| S9 | Todo e-mail cadastrado é tratado igual | Não pensou em convidado pendente, conta removida, nem se o admin precisa de cuidado extra. | **Não percebi na hora.** Decidido depois. | D7 (IA, aceita), D17 e D16 |
| S10 | "Rápido" não precisa de medida | A resposta nem cita a palavra. | **Rejeitei** (P5–P7). | D20 (2 s, 1 min, 3 telas, 3 min) |

O que aprendi: a IA avisou o que ela **sabia** que estava em aberto (as 6 perguntas). O que ela achava óbvio foi
escrito como fato. Por isso, no CLAUDE.md, entrou a regra "toda suposição tem que aparecer escrita como suposição".

### Questão 2. Uma informação que a IA não tinha como saber

**A informação:** no ImovIQ, **o convite costuma ser aberto horas depois de enviado**. O corretor recebe o convite
durante o expediente do admin e abre à noite ou no dia seguinte. E, no Supabase, a validade do link (`otp_expiry`) é
uma só para todos os e-mails do projeto: vale para o convite **e** para a recuperação.

A segunda parte a IA até podia descobrir lendo a documentação. A primeira não: é o comportamento dos nossos usuários.
Não está no código, nem no texto do RF-27.

**Chegou ao contexto da IA?** Na rodada 1, **não chegou por nenhum dos três caminhos**: não estava no prompt, não
estava no CLAUDE.md (ver [E5/CLAUDE-antes.md](../evidencias/RF-27/E5/CLAUDE-antes.md)) e não havia skill da equipe.
Eu sabia que o convite demorava a ser aberto, mas não liguei isso à validade do link.

**Que erro isso causou:** para cumprir a D1 (15 min), a IA mudou o `otp_expiry` de 3600 para 900 no
`supabase/config.toml` (E3, I2). Sem saber como o convite é usado, ela não viu problema e registrou como D8 ("a validade
de 15 min vale também para o link de convite"), sem me perguntar. Resultado: a Camila convidou a conta de teste da Júlia
às 14h, a Júlia abriu às 16h e o convite já tinha vencido. Foi o primeiro comentário da Camila no PR #61.

**Como chegou depois:**
1. **Pelo prompt**, na P10: "Convite costuma ser aberto horas depois, e 15 minutos é pouco". Com isso rejeitei a D8, e na
   P11 o convite foi para 24 h, com o prazo da recuperação conferido pelo nosso backend.
2. **Pelo CLAUDE.md**, para não depender de alguém lembrar no prompt: entrou a linha "Convites costumam ser abertos horas
   depois" e o aviso de que o `otp_expiry` vale para todos os links ([E5/CLAUDE-depois.md](../evidencias/RF-27/E5/CLAUDE-depois.md)).
   Na rodada 2, quando a IA mexeu no `otp_expiry` (E3, I12), ela citou a D8 e manteve o convite em 24 h.

Outro exemplo menor: **o ImovIQ não tem domínio próprio**. Isso chegou pelo prompt (P8: "Sobre o domínio, ainda não
temos um") e mudou a D21. O RF-27 funciona com o Mailpit, mas só vai para produção quando houver domínio.

---

## Parte 3 · Implementação

### Questão 3. O que iniciou a implementação e um critério que a IA entendeu errado

**O que iniciou:** a implementação que valeu (rodada 2) começou com a skill da equipe, chamada no Claude Code em
26/11/2026 ([E3, I4](../evidencias/RF-27/E3-prompts-implementacao.md#i4--início-da-implementação-pela-skill)):

```
/implementar-requisito RF-27
```

A skill está em [E4/definicoes/skills/implementar-requisito/SKILL.md](../evidencias/RF-27/E4/definicoes/skills/implementar-requisito/SKILL.md).
Ela manda ler o E2, montar o plano tarefa → CA, esperar o "pode seguir", escrever o teste antes do código, parar em
qualquer lacuna e **nunca alterar teste escrito por pessoa**. A IA respondeu com o plano T1–T11, perguntou quem escrevia
os testes ponta a ponta e esperou. Eu respondi que seria a Camila, a partir dos critérios e sem olhar o código (I5).

(A rodada 1 tinha começado sem querer, na P1, com um pedido de análise. Ela foi descartada; ver Questão 1.)

**Critério que a IA entendeu errado: CA11.**

> CA11: Dada uma senha válida, quando a pessoa salva, então **entra direto na tela inicial do seu papel, sem passar
> pelo login**, **as outras sessões** são encerradas e o pedido fica "concluído" no histórico.

A IA leu a D6 ("encerrar as outras sessões") como "encerrar as sessões". No `concluir.service.ts` ela chamou
`supabaseAdmin.auth.admin.signOut(jwt, 'global')`, que derruba **todas** as sessões, inclusive a do aparelho onde a
pessoa acabou de trocar a senha. Na prática, a pessoa trocava a senha e caía na tela de login, que é o contrário do
"já deve entrar direto no sistema" do requisito.

**Como percebi:**
1. **Pelo teste ponta a ponta da Camila.** O `rf27-troca.spec.ts` esperava a URL `/` e recebeu `/login`. O teste
   unitário que a própria IA escreveu passava, porque só conferia se o `signOut` tinha sido chamado, não com qual
   escopo. Ou seja, o teste da IA confirmava o código da IA.
2. **Lendo o diff da correção.** Pedi "corrige" (I7) e a IA **mudou o teste da Camila** para esperar `/login`,
   dizendo que era "mais seguro". Vi que o arquivo alterado era o teste, e não o serviço, e rejeitei. No prompt seguinte
   (I8) expliquei o CA11 e a regra da skill. A IA trocou para `'others'`, desfez a mudança no teste e criou um teste de
   integração com duas sessões.

Depois disso, entraram no CLAUDE.md a linha sobre `'others'` × `'global'` e a regra de que a IA não altera teste escrito
por pessoa (ela já estava na skill, mas a IA descumpriu mesmo assim).

---

## Parte 4 · Processo do time

### Questão 4. O caminho do RF-27, do requisito ao merge

Equipe: **Pedro** (eu, responsável pelo RF-27 e por conduzir a IA) · **Camila** (revisão do PR #61, testes ponta a
ponta) · **Rafael** (revisão da especificação e do PR #68) · Professor (entrega o requisito).

```mermaid
flowchart TD
    A["Professor entrega o RF-27"] --> B

    subgraph R1["Rodada 1 · 23 e 24/11 · descartada"]
        B["P1: pedido de análise<br/>IA implementa sem pedir"]:::ia --> C["P2: respostas D1–D6<br/>IA escreve E2 v1 e decide D7–D15 sozinha"]:::ia
        C --> D["I3: IA desliga a regra D5<br/>para o teste passar"]:::ia
        D --> E["Testes da própria IA<br/>14 passando"]:::auto
        E --> F["Revisão da Camila no PR #61<br/>convite quebrado, D7–D15 sem dono"]:::humano
        F --> G["PR #61 fechado sem merge"]:::humano
    end

    G --> H

    subgraph R2["Rodada 2 · detalhamento · 25/11"]
        H["Skill, subagente e CLAUDE.md novos<br/>Pedro + IA"]:::misto --> I["P3–P16: trechos vagos, lacunas,<br/>decisões D16–D26"]:::misto
        I --> J["Pedro valida cada decisão da IA<br/>D7–D15: 7 aceitas, 2 rejeitadas"]:::humano
    end

    J --> K["Revisão do E2 · Camila e Rafael · 26/11"]:::humano

    subgraph R3["Rodada 2 · implementação · 26/11 a 01/12"]
        K --> L["/implementar-requisito: plano<br/>Pedro aprova"]:::misto
        L --> M["IA escreve código + testes<br/>unitários e de integração"]:::ia
        L --> N["Camila escreve os testes ponta a ponta<br/>pelos CAs, sem ver o código"]:::humano
        M --> O["Pedro lê os diffs<br/>pegou I7 e I10"]:::humano
        N --> O
        O --> P["Subagente revisor-ca<br/>IA conferindo IA"]:::ia
    end

    P --> Q["PR #68 · CI: lint, unitários,<br/>integração com Supabase local + Mailpit, Playwright"]:::auto
    Q --> R["Revisão do Rafael + teste manual do CA11"]:::humano
    R --> S["I15: correções do review"]:::ia
    S --> T["CI verde de novo"]:::auto
    T --> U["Merge do PR #68 · Pedro · 02/12"]:::humano
    U --> V["Registro do E1 e do E3<br/>skill registrar-evidencia"]:::ia

    classDef ia fill:#fde2e2,stroke:#b42318,color:#000
    classDef humano fill:#dcfce7,stroke:#166534,color:#000
    classDef auto fill:#dbeafe,stroke:#1d4ed8,color:#000
    classDef misto fill:#fef9c3,stroke:#a16207,color:#000
```

Legenda: vermelho = IA · verde = pessoa · azul = teste automático · amarelo = pessoa e IA juntas.

| Etapa | Quem fez | Onde a IA entrou | Quem conferiu depois |
|---|---|---|---|
| 1. Requisito | Professor | — | — |
| 2. Rodada 1 (P1, P2, I1–I3) | IA, com o Pedro só respondendo perguntas | Tudo: análise, código, E2 v1, D7–D15 | Só os testes da própria IA. A Camila pegou os problemas no PR #61, depois de pronto. |
| 3. Ferramentas novas (skill, subagente, CLAUDE.md) | Pedro com a IA | Escreveu os rascunhos | Pedro e Camila leram antes do commit |
| 4. Detalhamento (P3–P16) | Pedro com a IA | Achou lacunas e conflitos, escreveu o texto do E2 | Pedro aprovou cada decisão e cada texto antes de gravar (P13–P16) |
| 5. Revisão do E2 | Camila e Rafael | — | — |
| 6. Plano (I4, I5) | IA | Plano tarefa → CA | Pedro aprovou |
| 7. Código e testes unitários/integração (I5–I12) | IA | Código **e** os testes que conferem o código | Pedro leu os diffs; o revisor-ca (IA) conferiu; o CI só roda os testes |
| 8. Testes ponta a ponta (CA1, CA7, CA9, CA11) | Camila | Só o MCP do Playwright para explorar as telas | O CI roda; foram eles que pegaram o erro do CA11 |
| 9. revisor-ca (I13) | Subagente | Revisão contra os CAs | Pedro leu a tabela; ninguém refez a conferência |
| 10. CI do PR #68 | GitHub Actions | — | automático |
| 11. Revisão do PR #68 | Rafael | — | — |
| 12. Correções (I15) | IA | Código | Rafael aprovou de novo + CI |
| 13. Merge | Pedro | — | — |
| 14. Registro do E1 e do E3 | IA (skill) | Copiou prompts e respostas do histórico | Pedro olhou por cima |

**Em que etapa a IA trabalhou sem ninguém conferir depois?**

Na **etapa 7**, nos **testes unitários e de integração que a própria IA escreveu**, principalmente os do **CA14
(alertas)** e do **CA15 (retenção)**. Esses dois CAs não têm teste ponta a ponta escrito por pessoa. A única "revisão"
dos testes foi o `revisor-ca`, que também é IA. O CI só mostra que os testes passam, não que eles testam o que o CA diz.
O Rafael revisou o código do PR, mas me disse que não leu os testes linha por linha.

O CA11 mostrou que isso é um risco real: o teste unitário da IA passava com o código errado, porque conferia só se o
`signOut` tinha sido chamado. Lá, quem salvou foi o teste da Camila. Nos alertas não existe esse segundo teste. Um
exemplo concreto: a regra "cada gatilho dispara no máximo uma vez por hora" (E3, I9) entrou no código e no teste sem
ser decisão no E2. Eu perguntei no grupo, mas só registrei como observação.

Também houve trabalho da IA sem conferência em dois outros pontos:
- **Rodada 1 inteira:** a IA escreveu as regras R5, R6 e R9 e as decisões D7–D15 no E2 v1, e ninguém leu até a P4, dois
  dias depois. Isso foi corrigido no processo da rodada 2.
- **Etapa 14:** a skill `registrar-evidencia` copiou os prompts e as respostas para o E1 e o E3 a partir do histórico.
  Ninguém comparou o texto gravado com o histórico original.

**O que mudaríamos no próximo requisito:** uma pessoa lê os testes que a IA escreve para os CAs sem teste ponta a
ponta, com o CA do lado, antes do PR. E a regra do CLAUDE.md "não tomar decisão fora do E2" passa a valer também para
detalhes como a janela de 1 hora dos alertas.
