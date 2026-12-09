---
name: task-slicing
description: Fatia um plano em tarefas pequenas e verificáveis. Use sempre que for gerar ou revisar um tasks.md a partir de um plan.md.
---

# Fatiar tarefas

Uma tarefa só entra na lista se passar em TODAS as regras:
- 1 critério de aceite só, testável, no formato:
  "QUANDO <gatilho> ENTÃO o sistema DEVE <resultado observável>"
- No máximo 3 arquivos tocados e ~150 linhas alteradas (código + testes)
- Declara owns: [arquivos que pode editar] e reads: [arquivos que só lê]
- Traz os comandos de verificação escritos ANTES do código existir
- Traz depends_on: [ids das tarefas anteriores] — sem dependência oculta

Se uma tarefa falhar em qualquer regra, divida em fatias verticais
(um comportamento visível por vez). Nunca fatie por camada
(uma tarefa de banco, outra de API, outra de tela).