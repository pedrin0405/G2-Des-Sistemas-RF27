# RF-27 · Recuperação de acesso · Respostas

> Como usuário que esqueceu a senha, quero recuperar o acesso à minha conta pelo e-mail cadastrado, para não depender
> do suporte. O processo deve ser rápido e seguro. O link enviado deve funcionar por um tempo limitado. Depois de
> trocar a senha, o usuário já deve entrar direto no sistema. O administrador quer saber quem pediu recuperação de senha.

As referências P3–P16 apontam para o [E1](evidencias/RF-27/E1-prompts-detalhamento.md) e as I1–I3 para o
[E3](evidencias/RF-27/E3-prompts-implementacao.md). A lista das evidências está em [evidencias/RF-27/README.md](evidencias/RF-27/README.md).

## Como conduzi a IA

Na primeira tentativa (P1) mandei o requisito sem contexto e sem restrições. A IA foi direto para o código e decidiu
sozinha vários pontos (D7–D15). Descartei a implementação e mudei a forma de trabalhar:

1. **Separar planejamento de implementação.** No prompt: "Não escreva código nem proponha solução ainda" (P3).
2. **Dar o contexto que a IA não tem.** Stack, Supabase Auth e "contas só por convite do admin" (P3).
3. **Pedir as dúvidas antes das respostas.** Primeiro os trechos vagos (P3), depois a comparação com o que já estava
   decidido (P4).
4. **Eu decido, a IA confere.** Eu respondi as lacunas (P5–P8), e a IA apontou o que ficou contraditório ou impossível
   de testar (P6, P7).
5. **Validar uma por uma as decisões da IA.** Cada decisão com "aceito" ou "rejeito" e o motivo (P9, P10).
6. **Nada é gravado sem eu ler.** "Me mostra o texto antes de registrar" e "sem criar nenhuma decisão nova" (P13, P15).

---

## Questão 1

**Primeiro prompt de análise (P3).** O P1 não foi uma análise: a IA implementou direto e o resultado foi descartado. A
primeira análise de verdade foi a P3, em 04/12/2026, com o Claude Opus 5.5.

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

**Resposta (resumo; o texto completo está na P3 do E1):**

- **Reescrita:** "Uma pessoa que já tem conta no ImovIQ (criada por convite do admin) esqueceu a senha. [...] recebe
  por e-mail um link que deixa de valer depois de algum tempo. Quando usa o link e define a senha nova, já fica logada
  [...] O administrador precisa conseguir saber quem pediu recuperação."
- **Atores:** usuário de qualquer papel, "comprador, investidor, corretor e também administrador"; administrador;
  "Supabase Auth e serviço de e-mail: geram e enviam o link e validam quem o abre"; convidado pendente ("tem conta,
  mas nunca teve senha"); terceiro que digita o e-mail de outra pessoa; suporte ("não se sabe se existe hoje").
- **Trechos vagos:** 11, de "usuário que esqueceu a senha" até "quem pediu recuperação". A IA também listou as
  ausências: mensagens de erro, limite de pedidos e falha no envio.

**Suposições que a IA fez sem avisar.** Algumas dúvidas ela marcou como vagas. As suposições abaixo, não: estavam
escritas como fato, no meio da reescrita e da tabela de atores.

| # | Suposição (trecho da resposta) | Aceitei ou rejeitei | O que virou |
|---|---|---|---|
| 1 | O **administrador** também pode recuperar a senha ("e também administrador"). O texto não diz isso, e a própria IA depois classificou como "sem decisão" (P4). | **Aceitei com restrições** | D16: o link do admin vale 10 min, e os outros admins recebem aviso quando ele troca a senha (P6–P8) |
| 2 | O link é gerado pelo **Supabase** e existe um **serviço de e-mail** pronto. Mas, na tabela de trechos vagos, ela deixou "meio, remetente, link ou código" como dúvida. | **Aceitei o Supabase**; o serviço de e-mail foi decidido por mim | D21: envio pelo Resend e testes com o Mailpit. Produção só quando houver domínio (P8) |
| 3 | O usuário "**já fica logado**" quando usa o link e define a senha. No Supabase, abrir o link já cria a sessão, antes da troca. | **Aceitei** a leitura do requisito e **rejeitei** o comportamento do Supabase | CA7: link aberto fora do prazo não deixa a pessoa logada (P11, P12) |
| 4 | "Administrador quer saber" virou "**precisa conseguir saber**", ou seja, consultar depois. | **Rejeitei em parte** | D25: consulta pelo histórico, mas aviso na hora em casos suspeitos (P6, P7) |
| 5 | O **IP** seria guardado ("e-mail e IP são dados pessoais"). Ninguém tinha pedido isso. | **Aceitei** | D9 e R10 (IP e navegador no histórico), com retenção de 12 meses pela LGPD (D26) |
| 6 | O convidado pendente "**tem conta, mas nunca teve senha**". É um palpite sobre como o convite funciona. | **Aceitei** | D7: o convidado não recebe link; o admin reenvia o convite (P10) |
| 7 | "Seguro" é proteção contra um **terceiro** que digita o e-mail de outra pessoa. | **Aceitei e ampliei** | D3 (mensagem igual para todos), D5 (limite de pedidos), D22 (só o link mais recente vale), D23 (regras da senha) |

---

## Questão 2

**Informação que a IA não tinha como saber:** no ImovIQ, **o convite costuma ser aberto horas depois de enviado**. Isso é
o comportamento dos nossos usuários: não está no código nem no texto do RF-27. E, no Supabase, a validade do link é uma
configuração só, que vale para o convite e para a recuperação ao mesmo tempo.

**Como chegou ao contexto:** chegou **pelo prompt**, e tarde demais. Não estava no AGENTS.md nem em nenhuma skill.

**Erro que isso causou:** na primeira rodada, para cumprir os 15 minutos da D1, a IA mudou a validade do link do projeto
inteiro. Com isso, o convite também passou a valer 15 minutos, e ela registrou essa mudança como D8 sem me perguntar. A
P4 mostrou o problema: "A D8 é a mais grave, porque mudou outro fluxo sem ninguém pedir."

**Como corrigi:** a informação entrou pelo prompt na P10 ("Convite costuma ser aberto horas depois, e 15 minutos é
pouco"). Rejeitei a D8. Na P11 o convite passou a valer 24 h, e o prazo da recuperação (15 min, ou 10 min para admin)
passou a ser conferido pelo próprio sistema. Para não depender de alguém lembrar no prompt da próxima vez, essa
informação entrou no AGENTS.md da equipe ([E5](evidencias/RF-27/E5/AGENTS-depois.md)).

Outro exemplo, da mesma forma pelo prompt: **o ImovIQ ainda não tem domínio** (P8). Sem isso, a D21 (Resend) não
funcionaria em produção. A IA transformou a informação numa dependência bloqueante: o RF-27 é testado com o Mailpit e
só vai para produção quando houver domínio.

---

## Questão 3

**O prompt que iniciou a implementação** foi o P1 ([E3, I1](evidencias/RF-27/E3-prompts-implementacao.md)). Ele não tinha contexto nem restrições, e a IA foi direto para o
código:

```
Faça o RF-27 no ImovIQ:
RF-27 – Recuperação de acesso
Como usuário que esqueceu a senha, quero recuperar o acesso à minha conta pelo e-mail cadastrado, para não depender do suporte. O processo deve ser rápido e seguro. O link enviado deve funcionar por um tempo limitado. Depois de trocar a senha, o usuário já deve entrar direto no sistema. O administrador quer saber quem pediu recuperação de senha.
```

**Critério que a IA entendeu errado:** "**Depois de trocar a senha**, o usuário já deve entrar direto no sistema."

A IA entendeu como "quem abre o link já fica logado". É o comportamento padrão do Supabase: a sessão é criada quando o
link é aberto, **antes** da troca de senha. A especificação da primeira rodada não tratou disso como erro; deixou só
como pendência ("quem abre o link já fica logado"), sem decisão.

**Como percebi:**
1. **Na P4**, quando pedi para comparar as lacunas com as decisões. A tabela mostrou "Link interceptado ou repassado →
   parcial: o E2 registra como pendência que quem abre o link já fica logado, mas não decide nada". Ou seja, um link
   repassado dava acesso à conta sem trocar a senha.
2. **Na P11**, a IA mostrou que o problema piorava: com o Supabase em 24 h (por causa do convite), "um link de
   recuperação aberto depois de 15 min ainda cria uma sessão". O prazo da D1 deixaria de valer na prática.

**O que fiz:** aceitei um critério novo (P12), que ficou como CA7 na P13: "Dado um link aberto depois do prazo (15 min,
ou 10 min para admin), então a pessoa não fica logada, a sessão aberta pelo link é encerrada e aparece 'Este link não
vale mais.' com o botão para pedir outro." Também deixei claro, no CA11, que a pessoa entra direto **depois de salvar**
a senha nova.

A implementação da primeira rodada foi descartada. A segunda começou só depois da especificação aprovada (P13–P16),
com a skill `/implementar-requisito RF-27` (E3, I3; definição no E4). A skill proíbe decidir fora das decisões D1–D26.

---

## Questão 4

```mermaid
flowchart TD
    A["Requisito RF-27<br/>(professor)"] --> B["P1: IA implementa direto<br/>e decide D7–D15 sozinha"]:::ia
    B --> C["Aluno responde 6 perguntas<br/>D1–D6"]:::humano
    C --> D["Aluno descarta a implementação"]:::humano
    D --> E["P3: IA reescreve e lista os trechos vagos<br/>(sem código)"]:::ia
    E --> F["P4: IA compara as lacunas com as decisões"]:::ia
    F --> G["P5–P8: aluno decide D16–D26<br/>IA aponta os conflitos"]:::misto
    G --> H["P9–P10: aluno aceita ou rejeita<br/>cada decisão da IA"]:::humano
    H --> I["P11–P12: IA mostra a falha do link vencido<br/>aluno aceita o CA7"]:::misto
    I --> J["P13–P16: IA redige regras, CAs e pendências<br/>aluno aprova antes de gravar"]:::misto
    J --> K["Implementação a partir do E2<br/>IA escreve código e testes"]:::ia
    K --> L["Testes automáticos<br/>unitários, integração com Supabase local + Mailpit, ponta a ponta"]:::auto
    L --> M["Revisão humana do PR<br/>+ teste manual (CA16, CA17)"]:::humano
    M --> N["Merge"]:::humano

    classDef ia fill:#fde2e2,stroke:#b42318,color:#000
    classDef humano fill:#dcfce7,stroke:#166534,color:#000
    classDef auto fill:#dbeafe,stroke:#1d4ed8,color:#000
    classDef misto fill:#fef9c3,stroke:#a16207,color:#000
```

Vermelho = IA · verde = aluno/equipe · azul = teste automático · amarelo = IA e aluno juntos.

| Etapa | Quem fez | Onde a IA entrou | Conferência |
|---|---|---|---|
| Requisito | Professor | — | — |
| P1 (1ª rodada) | IA | Código, regras R5, R6 e R9, decisões D7–D15 | **Nenhuma na hora.** Só foi vista na P4. |
| D1–D6 | Aluno | Fez as perguntas | Humana |
| P3, P4 | IA, com restrição "sem código" | Trechos vagos e lacunas | Aluno leu e usou como lista de pendências |
| P5–P8 | Aluno | Apontou conflitos (D16 × D1, D19 × D5, D25 × D11) | Revisão nos dois sentidos |
| P9–P10 | Aluno | — | Aceite ou rejeição de cada D7–D15 (2 rejeitadas: D8 e D15) |
| P11–P12 | IA e aluno | Achou a falha do link vencido | Aluno aceitou o CA7 |
| P13–P16 | IA | Redação das regras, CAs e pendências | Aluno aprovou o texto antes de gravar |
| Implementação | IA | Código e testes | Testes automáticos (coluna "Verificação planejada" dos CAs) |
| PR | Colega da equipe | — | Revisão humana + testes manuais (CA16, CA17) |
| Merge | Equipe | — | Só com os testes passando e o PR aprovado |

**Em que etapa a IA trabalhou sem ninguém conferir depois?** Na **P1**, a primeira rodada. Com um prompt sem contexto e
sem restrições, a IA escreveu código e, por conta própria:
- decidiu D7–D15, entre elas a D8, que mudou a validade do convite, e a D15, que mudou a cor do e-mail;
- escreveu as regras R5, R6 e R9 como se fossem decisões minhas.

Ninguém conferiu na hora. Só percebi na P4, quando pedi a comparação entre lacunas e decisões: "Decididas só pela IA,
sem validação: D7, D9, D10 e D13, além do que ficou nas regras R5, R6 e R9." Daí em diante, nenhuma decisão da IA
entrou sem o meu aceite (P10), e nenhum texto foi gravado sem eu ler antes (P13–P16).
