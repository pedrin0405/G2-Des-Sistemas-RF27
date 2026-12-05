# Evidências · RF-27 Recuperação de acesso

| Item | Conteúdo | Arquivo |
|---|---|---|
| **E1** | Prompts usados para detalhar o requisito (P3–P16), com data, modelo e sessão. Os descartados da primeira rodada (P1, P2) estão no E3 como I1 e I2. | [E1-prompts-detalhamento.md](E1-prompts-detalhamento.md) |
| **E2** | Especificação final: decisões D1–D26 (quem decidiu, aceitas e rejeitadas), regras R1–R12, critérios de aceite CA1–CA17, fora do escopo e pendências. | [E2-especificacao.md](E2-especificacao.md) |
| **E3** | Prompts usados na implementação: I1 (falhou), I2 (descartado) e I3 (início pela skill a partir do E2). | [E3-prompts-implementacao.md](E3-prompts-implementacao.md) |
| **E4** | Skills `registrar-evidencia` e `implementar-requisito`, subagente `Explore` e MCP do Supabase (somente leitura), com o arquivo de definição e o motivo do uso. | [E4-skills-subagentes-mcps.md](E4-skills-subagentes-mcps.md) · [E4/](E4/) |
| **E5** | AGENTS.md da equipe antes e depois do RF-27. O CLAUDE.md da equipe tem só a linha `@AGENTS.md` e não mudou. | [E5/AGENTS-antes.md](E5/AGENTS-antes.md) · [E5/AGENTS-depois.md](E5/AGENTS-depois.md) |

## O que mudou no AGENTS.md (E5) e por quê

| Mudança | Motivo |
|---|---|
| Convite aberto horas depois + validade do link compartilhada | A IA não sabia e mudou o convite para 15 min (D8, rejeitada na P10). |
| O ImovIQ ainda não tem domínio | Bloqueia o envio em produção (D21, P8). |
| Pedido de análise é só análise | No P1 (E3, I1) a IA foi direto para o código. |
| Não decidir fora do E2; suposição escrita como suposição | D7–D15 decididas pela IA sem avisar (P4). |
| Não mudar configuração compartilhada sem decisão | D8 mudou outro fluxo sem ninguém pedir. |
| Teste antes do código; skills da equipe | Processo da segunda rodada (E3, I3; E4). |

## Prints das conversas (E1)

Capturas da sessão do Claude Code (Claude Opus 5.5, 04/12/2026, horário local UTC−3) que comprovam as entradas do E1.

| Print | Entradas do E1 |
|---|---|
| [1.png](prints/1.png) | P3: requisito com outras palavras, atores e trechos vagos |
| [2.png](prints/2.png) | P4: lacunas × decisões D1–D15 |
| [3.png](prints/3.png) | P5: decisões do aluno para as 11 lacunas |
| [4.png](prints/4.png) | P6: complementos das decisões e conflitos apontados |
| [5.png](prints/5.png) | P7: resolução dos conflitos |
| [6.png](prints/6.png) | P8: D16, D19 e domínio; início da P9 |
| [7.png](prints/7.png) | P9: decisões da IA (D7–D15) para validar |
| [8.png](prints/8.png) | P10: aceite e rejeição das D7–D15; início da P11 |
| [9.png](prints/9.png) | P11: prazo do convite e proposta do critério para link vencido; P12 |
| [10.png](prints/10.png) | P12: aceite do critério; pedido da P13 |
| [11.png](prints/11.png) | P13: texto dos critérios CA1–CA17 antes de gravar |
| [12.png](prints/12.png) | P14: aprovação; pedido da P15 |

As respostas das Questões 1 a 4 estão em [respostas-RF-27.md](../../respostas-RF-27.md).
