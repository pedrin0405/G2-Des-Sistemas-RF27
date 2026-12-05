# E2 · Especificação final do RF-27: Recuperação de acesso

**Versão:** 2.1 (02/12/2026) · **Responsável:** Pedro · **Revisão da especificação:** Camila e Rafael (26/11/2026)
**Histórico das rodadas:** E1 (detalhamento) e E3 (implementação)

## 1. Requisito original

> Como usuário que esqueceu a senha, quero recuperar o acesso à minha conta pelo e-mail cadastrado, para não depender
> do suporte. O processo deve ser rápido e seguro. O link enviado deve funcionar por um tempo limitado. Depois de trocar
> a senha, o usuário já deve entrar direto no sistema. O administrador quer saber quem pediu recuperação de senha.

## 2. Contexto do ImovIQ

- Backend em NestJS + GraphQL + Prisma, frontend em React/Vite, login pelo Supabase Auth.
- As contas só são criadas por **convite do admin**. O convidado recebe um link por e-mail e define a senha no primeiro acesso.
- Papéis: comprador, investidor, corretor e administrador. A tela inicial do admin é `/admin`; a dos outros papéis é `/`.
- No Supabase, a validade dos links enviados por e-mail (`otp_expiry`) é **uma só para o projeto**. Ela vale para o
  convite e para a recuperação ao mesmo tempo. Foi por isso que a D8 deu problema (ver Questão 2).

## 3. Decisões

Quem decidiu: **aluno** = eu (Pedro) · **IA** = a IA decidiu sozinha e eu validei depois (P10).

| # | Decisão | Quem | Situação | Origem |
|---|---|---|---|---|
| D1 | O link vale 15 min e só pode ser usado uma vez. | aluno | valendo | P2 |
| D2 | O admin vê os pedidos em um histórico no painel `/admin`. | aluno | valendo, ampliada pela D25 | P2 |
| D3 | A tela mostra sempre a mesma mensagem, tenha o e-mail conta ou não. O pedido de e-mail sem conta também vai para o histórico. | aluno | valendo | P2 |
| D4 | A senha nova tem no mínimo 8 caracteres. | aluno | valendo, completada pela D23 | P2 |
| D5 | Limite por e-mail: 1 pedido a cada 60 s e 5 por hora. | aluno | valendo | P2 |
| D6 | Depois da troca, as sessões nos outros aparelhos são encerradas. | aluno | valendo | P2 |
| D7 | Conta com convite pendente não recebe link de recuperação; o admin reenvia o convite. | IA | **aceita** | P9, P10 |
| D8 | ~~O link do convite também passa a valer 15 min.~~ → O convite vale **24 h**. O prazo da recuperação é conferido pelo próprio sistema. | IA → aluno | **rejeitada** e substituída | P10, P11 |
| D9 | O histórico guarda também o navegador (user agent). | IA | **aceita** | P10 |
| D10 | A tela responde na hora e o e-mail sai em segundo plano; uma falha no envio aparece no histórico. | IA | **aceita** | P10 |
| D11 | Pedidos bloqueados pelo limite não contam para o limite (mas contam para o alerta, D25). | IA | **aceita** | P10 |
| D12 | O pedido fica "concluído" se a senha for trocada dentro do prazo do link (15 min; 10 min para admin). | IA | **aceita com ajuste** | P10 |
| D13 | Depois da troca, o admin vai para `/admin` e os outros papéis para `/`. | IA | **aceita** | P10 |
| D14 | Senha mínima de 8 e intervalo de 60 s também configurados no Supabase, não só na tela. | IA | **aceita** | P10 |
| D15 | ~~O e-mail de recuperação tem cores mais escuras que o do convite.~~ → Os dois e-mails têm o mesmo visual; o contraste do convite é corrigido. | IA → aluno | **rejeitada** e substituída | P10, P11 |
| D16 | O admin também pode recuperar a senha, pelo mesmo caminho, com duas diferenças: o link dele vale 10 min, e os outros admins recebem aviso quando ele troca a senha. | aluno | valendo | P5–P8 |
| D17 | Para conta removida, a recuperação não funciona. | aluno | valendo | P5 |
| D18 | Quem perdeu o acesso ao e-mail fica fora do RF-27: o suporte confirma a identidade e troca o e-mail direto no Supabase. A tela de troca de e-mail pelo admin vira requisito novo. | aluno | valendo | P5, P6 |
| D19 | Toda falha mostra o que fazer em seguida (mensagens na R9). | aluno | valendo | P5–P8 |
| D20 | Rapidez: tela em até 2 s; e-mail em até 1 min em 95% dos envios; no máximo 3 telas depois do link; menos de 3 min no total. | aluno | valendo | P5–P7 |
| D21 | Envio pelo Resend, remetente `nao-responda@[domínio do ImovIQ]`, nome ImovIQ. Nos testes, Mailpit. Produção só depois de existir domínio. | aluno | valendo, **bloqueada pelo domínio** | P5, P6, P8, P9 |
| D22 | Um pedido novo anula o link anterior. Só o mais recente vale. | aluno | valendo | P5 |
| D23 | Senha: mínimo 8, diferente da atual, sem conter o e-mail, fora das 10 mil mais comuns (SecLists, salva no sistema). Sem exigir símbolo nem maiúscula. | aluno | valendo | P5, P6 |
| D24 | O link funciona em qualquer aparelho; a pessoa entra no aparelho onde trocou a senha. | aluno | valendo | P5 |
| D25 | O admin fica sabendo depois, pelo histórico. Aviso na hora (painel e e-mail) só em 4 casos suspeitos (R11). | aluno | valendo | P5–P7 |
| D26 | O histórico é guardado por 12 meses e depois apagado (LGPD). | aluno | valendo | P5 |
| D27 | Se o admin que trocou a senha for o único admin ativo, não há aviso; a troca fica só no histórico. | aluno | valendo | E3, I6 (26/11) |

## 4. Regras de negócio

| # | Regra | Origem |
|---|---|---|
| R1 | **Quem pode pedir:** qualquer conta ativa, de qualquer papel, inclusive administrador. Conta com convite pendente não recebe link; o admin reenvia o convite. Para conta removida, a recuperação não funciona. Quem perdeu o acesso ao e-mail fica fora do RF-27. | D16, D7, D17, D18 |
| R2 | **Pedido:** a pessoa informa o e-mail. A tela responde sempre a mesma mensagem ("se o e-mail estiver cadastrado, enviamos um link"), em até 2 s. O envio do e-mail acontece depois da resposta. | D3, D20, D10 |
| R3 | **Limite por e-mail:** 1 pedido a cada 60 s e 5 por hora. A API confere o limite, e ele também fica configurado no Supabase. Pedidos bloqueados não contam para o limite. A mensagem mostra quanto falta de verdade: em minutos, ou em segundos se faltar menos de 1 minuto. | D5, D14, D11, D19 |
| R4 | **Envio:** pelo Resend, remetente `nao-responda@[domínio do ImovIQ]`, com o nome ImovIQ. Nos testes, Mailpit. Só vai para produção quando houver domínio. O e-mail tem o mesmo visual do convite. | D21, D15 |
| R5 | **Validade do link:** 15 min (10 min para admin), uso único, e só o link mais recente vale. O próprio sistema confere o prazo pela hora do pedido; o Supabase fica em 24 h por causa do convite. Link aberto fora do prazo não deixa a pessoa logada. | D1, D16, D22, D8, CA7 |
| R6 | **Aparelho:** o link funciona em qualquer aparelho. | D24 |
| R7 | **Senha nova:** no mínimo 8 caracteres, diferente da atual, sem conter o e-mail e fora da lista das 10 mil senhas mais comuns (SecLists, salva no próprio sistema). Não exige símbolo nem maiúscula. | D4, D23 |
| R8 | **Depois de salvar:** a pessoa entra direto no aparelho onde trocou a senha e vai para a tela inicial do papel (`/admin` ou `/`). As outras sessões são encerradas. O pedido fica "concluído" se a troca ocorrer dentro do prazo do link. Se quem trocou for admin, os outros admins recebem aviso (se houver outro admin ativo, D27). | D6, D13, D24, D12, D16, D27 |
| R9 | **Falhas e mensagens:** link vencido ou já usado → "Este link não vale mais." + botão para pedir outro · link substituído → "Você pediu um link mais novo. Use o último que recebeu." · e-mail não chegou → "Não recebeu? Olhe o spam ou peça de novo em 1 minuto." · muitos pedidos → "Muitas tentativas. Tente de novo em X minutos/segundos." · senha fora da regra → diz qual regra falhou, e o link continua valendo. | D19 |
| R10 | **Histórico:** todo pedido é registrado, inclusive de e-mail sem conta, com e-mail, conta, resultado, IP, navegador, data do pedido e data da troca. Fica na aba Recuperações em `/admin` e é apagado depois de 12 meses. | D2, D3, D9, D12, D26 |
| R11 | **Alerta na hora (painel e e-mail):** um admin trocou a senha; o mesmo e-mail teve mais de 5 pedidos em 1 hora (os bloqueados contam); o mesmo IP fez mais de 20 pedidos em 1 hora; 3 envios seguidos falharam. Fora disso, o admin consulta o histórico quando quiser. *Obs.: cada gatilho dispara no máximo uma vez por hora (E3, I9).* | D25, D16 |
| R12 | **Rapidez:** tela em até 2 s; e-mail em até 1 min em 95% dos envios; no máximo 3 telas depois de abrir o link; processo todo em menos de 3 min. | D20 |

## 5. Critérios de aceite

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

**Notas da P13:** o critério aceito na P12 como CA11 virou o **CA7**. Duas combinações de decisões aceitas: conta
removida recebe a mesma mensagem genérica (D17 + D3), e todos os admins veem o histórico (D2).

## 6. Fora do escopo, dependências e pendências

### Fora do escopo do RF-27

| Item | Como fica | Origem |
|---|---|---|
| Pessoa que perdeu o acesso ao próprio e-mail | O suporte confirma a identidade e troca o e-mail direto no Supabase. | D18 |
| Tela para o admin trocar o e-mail de um usuário | Anotada como requisito novo, fora do RF-27. | D18 |

### Dependência que bloqueia a produção

| Item | Impacto | Origem |
|---|---|---|
| Domínio do ImovIQ | Ainda não existe. Sem ele, o Resend só envia e-mails de teste ao dono da conta. O RF-27 pode ser testado com o Mailpit, mas só vai para produção quando houver domínio. A meta de 95% dos e-mails em até 1 min (CA17) também só pode ser medida a partir daí. | D21, P8 |

### Tarefas ligadas ao RF-27

| Tarefa | Origem | Situação (02/12) |
|---|---|---|
| Corrigir o contraste do e-mail de convite e usar o mesmo visual no e-mail de recuperação. | D15 | feita no PR #68 |
| Mudar a validade do link de convite para 24 h. | D8 | feita no PR #68 |

### A verificar na implementação

| Ponto | Saída já decidida | Resultado (E3) |
|---|---|---|
| O Supabase permite um prazo diferente para o admin (10 min)? | Se não permitir, o sistema guarda a hora do pedido e recusa o link do admin depois de 10 min. | **Não permite.** O backend guarda `pedidoEm` e o papel e confere o prazo (I6). |
| O sistema consegue diferenciar link vencido de link substituído? | Se o sistema guardar o motivo da invalidação, mostra a mensagem certa. | **Sim.** O link leva `?pedido=<id>` e o pedido guarda o motivo: `vencido`, `usado` ou `substituido` (I6). |

### Configuração do Supabase (local e projeto real)

| Configuração | Valor | Origem |
|---|---|---|
| Validade do link enviado por e-mail | 24 h (o prazo da recuperação é conferido pelo sistema) | D8 |
| Senha mínima | 8 caracteres | D14 |
| Intervalo entre e-mails para o mesmo endereço | 60 s | D14 |
| Envio de e-mail | Resend, remetente `nao-responda@[domínio do ImovIQ]`, nome ImovIQ (testes: Mailpit) | D21 |
| Endereços permitidos para o link | Incluir a tela de nova senha | Necessário para o CA2 |

## 7. Situação na entrega (04/12/2026)

Implementado no **PR #68** (branch `feat/rf-27-recuperacao-acesso`), com merge em 02/12/2026 depois da revisão do
Rafael e do CI verde. A rodada 1 (PR #61) foi fechada sem merge.

| CA | Situação | Como foi verificado |
|---|---|---|
| CA1 | atendido | Playwright `frontend/e2e/rf27-pedido.spec.ts` (Camila) |
| CA2 | atendido | Integração `backend/test/recuperacao.int-spec.ts` + Mailpit |
| CA3 | atendido | Unitário `pedido.service.spec.ts` + integração (Mailpit vazio) |
| CA4 | atendido | Integração com medição: maior tempo 0,6 s em 50 pedidos |
| CA5 | atendido | Unitário `limite.spec.ts` + integração |
| CA6 | atendido | Integração |
| CA7 | atendido | Unitário `prazo.spec.ts` (relógio controlado) + Playwright `rf27-link-vencido.spec.ts` (Camila) |
| CA8 | atendido | Integração |
| CA9 | atendido | Playwright com dois contextos (desktop e celular emulado) (Camila) |
| CA10 | atendido | Unitário `senha.spec.ts` + Playwright |
| CA11 | atendido depois da correção da I8 | Playwright `rf27-troca.spec.ts` com duas sessões (Camila) |
| CA12 | atendido | Integração (Mailpit) |
| CA13 | atendido | Integração (o caso "sem papel de admin" foi incluído depois do `revisor-ca`, I13) |
| CA14 | atendido | Unitário `alertas.spec.ts` + integração |
| CA15 | atendido | Integração com datas antigas (job diário `@Cron`, I11) |
| CA16 | atendido | Revisão manual do Pedro + verificador de contraste (texto 7,1:1, botão 4,9:1) |
| CA17 | **parcial** | Manual: 2 telas e 1 min 40 s. A meta de 95% em 1 min só pode ser medida com domínio (D21). |

## 8. Histórico de versões

| Versão | Data | O que mudou |
|---|---|---|
| 1.0 | 23/11/2026 | Criada pela IA na P2: D1–D6, R1–R9, CA1–CA10. A R5 (mensagem de link vencido), a R6 (senha diferente da anterior) e a R9 (todos os admins veem o histórico) foram escritas pela IA sem ela avisar que eram decisões dela. |
| 1.1 | 23/11/2026 | A IA acrescentou D7–D15 sozinha, durante a implementação da rodada 1. |
| 2.0 | 25/11/2026 | Rodada 2 (P3–P16): D16–D26, validação das D7–D15, R1–R12 e CA1–CA17 reescritas. |
| 2.1 | 26/11 e 02/12/2026 | D27 (I6); resultados dos pontos a verificar; situação na entrega. |
