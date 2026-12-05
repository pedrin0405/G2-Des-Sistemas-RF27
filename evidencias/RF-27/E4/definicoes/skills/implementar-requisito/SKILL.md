---
name: implementar-requisito
description: Inicia a implementação de um requisito (RF-xx) a partir da especificação aprovada em evidencias/<RF>/E2-especificacao.md. Use quando o aluno chamar /implementar-requisito <RF>.
argument-hint: <RF-xx>
---

# Implementar requisito a partir do E2

Caminho original no repositório do ImovIQ: `.claude/skills/implementar-requisito/SKILL.md`
Criada em 25/11/2026, depois que o PR #61 (rodada 1 do RF-27) foi fechado.

## Antes de escrever código

1. Ler `evidencias/$ARGUMENTS/E2-especificacao.md` inteiro e o `CLAUDE.md`.
2. Usar o subagente Explore para mapear só o código que o requisito toca. Não ler o repositório inteiro.
3. Montar um plano em tabela: tarefa → arquivos → critérios de aceite (CA) que cobre. Todo CA precisa aparecer em pelo
   menos uma tarefa, ou estar marcado como manual.
4. Listar os "pontos a verificar" do E2 e dizer como cada um vai ser verificado.
5. Listar toda mudança em configuração compartilhada (`supabase/config.toml`, variáveis de ambiente, templates de e-mail
   de outros fluxos) e a decisão do E2 que pede cada uma. Sem decisão, não muda.
6. Perguntar quem escreve os testes ponta a ponta. Mostrar o plano e **esperar o "pode seguir"**.

## Durante

- Escrever o teste do CA antes do código.
- **Nunca alterar um teste escrito por pessoa para fazer ele passar.** Se o teste parecer errado, parar e perguntar.
- **Nunca desligar uma regra em ambiente de teste** (`NODE_ENV === 'test'`) para o teste passar.
- **Não tomar decisão que não está no E2.** Se faltar informação, parar e perguntar. A resposta vira decisão nova no
  E2, marcada com quem decidiu.
- Rodar `npm test` no `backend/` e no `frontend/` depois de cada tarefa.

## No fim

- Chamar o subagente `revisor-ca` e corrigir o que ele apontar.
- Registrar os prompts no E3 com a skill `registrar-evidencia`.
