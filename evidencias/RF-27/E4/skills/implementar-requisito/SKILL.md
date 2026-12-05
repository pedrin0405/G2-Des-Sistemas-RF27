---
name: implementar-requisito
description: Inicia a implementação de um requisito (RF-xx) a partir da especificação aprovada em evidencias/<RF>/E2-especificacao.md. Use quando o aluno chamar /implementar-requisito <RF>.
argument-hint: <RF-xx>
---

# Implementar requisito a partir do E2

Caminho no repositório do ImovIQ: `.claude/skills/implementar-requisito/SKILL.md`

## Antes de escrever código

1. Ler `evidencias/$ARGUMENTS/E2-especificacao.md` inteiro e o `AGENTS.md`.
2. Usar o subagente Explore para mapear só o código que o requisito toca.
3. Montar um plano em tabela: tarefa → critérios de aceite (CA). Todo CA aparece em uma tarefa ou é marcado como manual.
4. Listar os "pontos a verificar" do E2 e como cada um vai ser verificado.
5. Listar toda mudança em configuração compartilhada (`supabase/config.toml`, templates de e-mail, variáveis de
   ambiente) e a decisão do E2 que pede cada uma. Sem decisão, não muda.
6. Perguntar quem escreve os testes ponta a ponta e esperar o "pode seguir".

## Durante

- Escrever o teste do CA antes do código.
- Não tomar decisão que não está no E2. Se faltar informação, parar e perguntar; a resposta vira decisão no E2, com quem decidiu.
- Não alterar teste escrito por pessoa para ele passar.
- Registrar os prompts no E3 com a skill `registrar-evidencia`.
