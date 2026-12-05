# Evidências do RF-27 · Recuperação de acesso

**Sistema:** ImovIQ · **Responsável pelo requisito:** Pedro · **Equipe:** Camila, Rafael e Pedro
**Período:** 23/11/2026 a 02/12/2026 · **Resultado:** PR #68 com merge em 02/12/2026 (o PR #61, da rodada 1, foi fechado sem merge)
**Modelos usados:** Claude Opus 5.5 (Claude Code), Claude Sonnet 5.5 (claude.ai na P2.1 e subagente `revisor-ca`)

## Itens

| Item | O que é | Arquivo |
|---|---|---|
| **E1** | Prompts usados para detalhar o requisito: 17 entradas (P1–P16 e P2.1), com data, modelo e sessão, inclusive os 2 descartados (P1 e P2.1). | [E1-prompts-detalhamento.md](E1-prompts-detalhamento.md) |
| **E2** | Especificação final: requisito, contexto, decisões D1–D27 (com quem decidiu e se foi aceita ou rejeitada), regras R1–R12, critérios de aceite CA1–CA17, fora do escopo, pendências, situação na entrega e histórico de versões. | [E2-especificacao.md](E2-especificacao.md) |
| **E3** | Prompts usados na implementação: 15 entradas (I1–I15), inclusive as 3 que falharam (I3, I7, I10), e os comentários de revisão dos PRs #61 e #68. | [E3-prompts-implementacao.md](E3-prompts-implementacao.md) |
| **E4** | Skills (`registrar-evidencia`, `implementar-requisito`), subagentes (`Explore`, `revisor-ca`) e MCPs (Supabase somente leitura, Playwright), com o motivo de cada um e o que foi considerado e não usado. | [E4-skills-subagentes-mcps.md](E4-skills-subagentes-mcps.md) |
| | Arquivos de definição | [E4/definicoes/skills/registrar-evidencia/SKILL.md](E4/definicoes/skills/registrar-evidencia/SKILL.md) · [E4/definicoes/skills/implementar-requisito/SKILL.md](E4/definicoes/skills/implementar-requisito/SKILL.md) · [E4/definicoes/agents/revisor-ca.md](E4/definicoes/agents/revisor-ca.md) · [E4/definicoes/mcp.json](E4/definicoes/mcp.json) |
| **E5** | CLAUDE.md da equipe antes e depois do RF-27, com o motivo de cada mudança. A equipe não usa AGENTS.md. | [E5-claude-md.md](E5-claude-md.md) · [E5/CLAUDE-antes.md](E5/CLAUDE-antes.md) · [E5/CLAUDE-depois.md](E5/CLAUDE-depois.md) |

## Como ler

1. **E2** primeiro, para saber o que foi decidido.
2. **E1** para ver como cada decisão surgiu (a coluna "Origem" do E2 aponta para a entrada).
3. **E3** para ver a implementação e onde a IA errou.
4. **E4** e **E5** para ver o que a equipe mudou no próprio processo depois dos erros.

As respostas das Questões 1 a 4 estão em [`docs/respostas-RF-27.md`](../../docs/respostas-RF-27.md).

## Linha do tempo

| Data | O que aconteceu | Evidência |
|---|---|---|
| 23/11 | P1: pedido de análise, e a IA já implementou. P2: D1–D6 e E2 v1. I3: testes "consertados" desligando a D5. | E1, E3 |
| 24/11 | Revisão da Camila; PR #61 fechado. P2.1 descartado (Sonnet, sem contexto). | E3, E1 |
| 25/11 | Skill `implementar-requisito`, subagente `revisor-ca` e primeira parte do CLAUDE.md novo. Rodada 2 do detalhamento (P3–P16). | E4, E5, E1 |
| 26/11 | Revisão do E2 pela Camila e pelo Rafael. Início da implementação pela skill. D27. | E2, E3 |
| 27/11 | Erro do CA11 (I7) e correção (I8). | E3 |
| 28–29/11 | Alertas, retenção (I10 falhou, I11 corrigiu), e-mails e configuração. | E3 |
| 30/11 | Revisão pelo `revisor-ca`. | E3 |
| 01–02/12 | PR #68, revisão do Rafael, correções, CI verde e merge. | E3, E2 seção 7 |
