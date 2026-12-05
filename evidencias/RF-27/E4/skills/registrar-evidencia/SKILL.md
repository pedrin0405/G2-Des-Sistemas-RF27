---
name: registrar-evidencia
description: Registra um prompt e a resposta da IA nos arquivos de evidência de um requisito (E1 para detalhamento, E3 para implementação), com data UTC, modelo e sessão. Use quando o aluno pedir para registrar no E1 ou no E3.
---

# Registrar evidência

Caminho no repositório do ImovIQ: `.claude/skills/registrar-evidencia/SKILL.md`

1. Escolher o arquivo: detalhamento → `evidencias/<RF>/E1-prompts-detalhamento.md`; implementação →
   `evidencias/<RF>/E3-prompts-implementacao.md`.
2. Usar o próximo número (`P<n>` no E1, `I<n>` no E3). Nunca renumerar entradas antigas.
3. Cabeçalho: `## P<n> · <assunto>` e a linha
   `**Data:** dd/mm/aaaa, hh:mm:ss UTC · **Modelo:** <nome> (<id>) · **Registro:** sessão <id>`.
4. Copiar o prompt do aluno sem nenhuma alteração, num bloco de código.
5. Copiar a resposta da IA sem resumir. Se rebaixar títulos, avisar entre parênteses.
6. Prompts descartados ou que falharam também entram, com `**Situação:**` e o motivo.
7. Mostrar ao aluno o trecho gravado.
