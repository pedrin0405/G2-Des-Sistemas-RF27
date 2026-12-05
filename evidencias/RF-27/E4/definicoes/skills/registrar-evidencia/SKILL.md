---
name: registrar-evidencia
description: Registra um prompt e a resposta da IA nos arquivos de evidência de um requisito (E1 para detalhamento, E3 para implementação), com data UTC, modelo e sessão. Use quando o aluno disser "registra no E1" ou "registra no E3", ou no fim de cada rodada de um requisito.
---

# Registrar evidência

Caminho original no repositório do ImovIQ: `.claude/skills/registrar-evidencia/SKILL.md`

1. Descobrir o requisito e o arquivo:
   - detalhamento → `evidencias/<RF>/E1-prompts-detalhamento.md`
   - implementação → `evidencias/<RF>/E3-prompts-implementacao.md`
2. Numerar com o próximo `P<n>` (E1) ou `I<n>` (E3). Nunca renumerar entradas antigas.
3. Cabeçalho da entrada:
   - `## P<n> · <assunto curto>`
   - `**Data:** dd/mm/aaaa, hh:mm:ss UTC · **Modelo:** <nome> (`<id do modelo>`) · **Registro:** sessão `<id da sessão>``
4. Copiar o prompt do aluno **sem nenhuma alteração**, dentro de um bloco de código. Não corrigir português nem acento.
5. Copiar a resposta da IA sem resumir. Se for preciso rebaixar títulos para não quebrar o arquivo, avisar entre
   parênteses no título da seção.
6. Prompts descartados ou que falharam também entram, com uma linha `**Situação:** descartado/falhou` e o motivo.
7. Não juntar entradas e não "melhorar" o texto de ninguém.
8. No fim, mostrar ao aluno o trecho gravado.
