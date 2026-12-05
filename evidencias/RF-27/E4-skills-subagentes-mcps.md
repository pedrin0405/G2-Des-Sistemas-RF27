# E4 · Skills, subagentes e MCPs usados no RF-27

Ferramenta: **Claude Code** com Claude Opus 5.5, aberto na raiz do repositório do ImovIQ.

| Tipo | Nome | Arquivo de definição | Onde usei | Motivo |
|---|---|---|---|---|
| Skill | `registrar-evidencia` | [E4/skills/registrar-evidencia/SKILL.md](E4/skills/registrar-evidencia/SKILL.md) | Registro das entradas do E1 (P13–P16 pedem "registro no E1") e do E3 | Copiar prompt e resposta sem alterar, com data, modelo e sessão, inclusive os descartados. Copiando à mão eu esquecia a data e o modelo e "arrumava" o texto. |
| Skill | `implementar-requisito` | [E4/skills/implementar-requisito/SKILL.md](E4/skills/implementar-requisito/SKILL.md) | E3, I3 | Na primeira rodada (I1, I2) a IA implementou sem especificação e decidiu D7–D15 sozinha. A skill obriga a partir do E2 aprovado, mostrar o plano CA → tarefa, esperar o "pode seguir" e parar em qualquer lacuna. |
| Subagente | `Explore` (embutido no Claude Code) | Não tem arquivo: vem com o Claude Code e só lê | E3, I3 (chamado pela skill) | Mapear só o código de autenticação sem encher o contexto da conversa principal com arquivos inteiros. |
| MCP | Supabase (`@supabase/mcp-server-supabase`, `--read-only`) | [E4/mcp.json](E4/mcp.json) (no ImovIQ: `.mcp.json`) | E1, P7 e P11 | Conferir a configuração de Auth do projeto: a validade do link é uma só para o projeto e vai no máximo até 24 h. Fica **somente leitura** porque na primeira rodada a IA mudou uma configuração compartilhada (D8). |

Não usamos subagentes próprios nem outros MCPs. O Mailpit dos testes vem com o Supabase local e não precisa de MCP.
