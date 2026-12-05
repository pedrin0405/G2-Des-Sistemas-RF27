# E4 · Skills, subagentes e MCPs usados no RF-27

Ferramenta principal: **Claude Code** com Claude Opus 5.5, aberto na raiz do repositório do ImovIQ. As cópias dos
arquivos de definição estão em [`E4/definicoes/`](E4/definicoes/); o caminho original no repositório aparece em cada linha.

Na rodada 1 (P1, P2, I1–I3) **não usei nenhuma** skill, subagente ou MCP da equipe, só o Claude Code puro. As três
ferramentas da equipe abaixo foram criadas em 25/11/2026, depois que o PR #61 foi fechado. Cada uma responde a um
problema que apareceu na rodada 1.

## Skills

| Skill | Arquivo de definição | Onde usei | Por que usei |
|---|---|---|---|
| `registrar-evidencia` | [`E4/definicoes/skills/registrar-evidencia/SKILL.md`](E4/definicoes/skills/registrar-evidencia/SKILL.md) (original: `.claude/skills/registrar-evidencia/SKILL.md`) | Todas as entradas do E1 e do E3. P1, P2 e I1–I3 foram registradas depois, em 25/11, a partir do histórico da sessão. | O trabalho pede os prompts "todos, inclusive os descartados, com data e modelo". Copiando na mão eu esquecia data e modelo e "arrumava" o texto. A skill obriga a copiar sem mudar nada e a registrar também o que falhou. |
| `implementar-requisito` | [`E4/definicoes/skills/implementar-requisito/SKILL.md`](E4/definicoes/skills/implementar-requisito/SKILL.md) (original: `.claude/skills/implementar-requisito/SKILL.md`) | I4 (início da rodada 2) | Na rodada 1 a IA implementou sem especificação, decidiu D7–D15 sozinha, mexeu no `config.toml` de todo mundo e desligou uma regra para o teste passar. A skill força plano antes do código, CA → teste, parada em toda lacuna e proíbe mudar teste escrito por pessoa. A IA ainda assim descumpriu essa última regra uma vez (I7). |

## Subagentes

| Subagente | Arquivo de definição | Onde usei | Por que usei |
|---|---|---|---|
| `Explore` (vem com o Claude Code) | Sem arquivo da equipe: é um subagente embutido, somente leitura | I4, chamado pela skill `implementar-requisito` | Mapear só o código de autenticação (login, sessão, papéis, convite) sem encher o contexto da conversa principal com arquivos inteiros. |
| `revisor-ca` | [`E4/definicoes/agents/revisor-ca.md`](E4/definicoes/agents/revisor-ca.md) (original: `.claude/agents/revisor-ca.md`) | I13, antes de abrir o PR #68 | Conferir o diff contra cada CA com uma "segunda leitura" que não escreveu o código. É somente leitura (não pode "consertar" nada escondido) e roda com outro modelo (Sonnet) para não repetir o raciocínio de quem implementou. Achou o caso que faltava no CA13. |

## MCPs

Configuração: [`E4/definicoes/mcp.json`](E4/definicoes/mcp.json) (original: `.mcp.json` na raiz do ImovIQ). Os tokens
ficam em variáveis de ambiente de cada um, fora do repositório.

| MCP | Onde usei | Por que usei |
|---|---|---|
| Supabase (`@supabase/mcp-server-supabase`, modo `--read-only`) | I5 e I12 | Ler a configuração de Auth do projeto real (validade dos links, intervalo entre e-mails, URLs permitidas) e comparar com o `config.toml` local. É **somente leitura** de propósito: foi uma mudança de configuração feita pela IA (D8) que quebrou o convite na rodada 1. Mudança no projeto real é feita por pessoa. |
| Playwright (`@playwright/mcp`) | Usado pela Camila ao escrever os testes ponta a ponta (CA1, CA7, CA9, CA11) e por mim no CA17 | Andar pelo fluxo no navegador (inclusive celular emulado) para ver os seletores e as telas antes de escrever o teste. Os testes em si foram escritos pela Camila. |

## Considerados e não usados

| Ferramenta | Por que não |
|---|---|
| MCP do GitHub | O `gh` no terminal já resolve PR e comentários. Mais um MCP só aumentaria o contexto. |
| Mailpit por MCP | O Mailpit tem API HTTP; os testes de integração leem os e-mails direto por ela. |
| Gerar os testes ponta a ponta com a IA | Decisão da equipe: quem escreve o teste ponta a ponta é uma pessoa, a partir do CA, sem olhar o código. Assim o teste não "herda" o erro da implementação. Foi isso que pegou o erro do CA11 (Questão 3). |
