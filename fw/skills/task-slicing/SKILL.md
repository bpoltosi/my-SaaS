---
name: task-slicing
description: Fatia um plan.md em tarefas pequenas, verticais e verificáveis. Use sempre ao gerar ou revisar tasks.md via /speckit.tasks.
---

# Fatiar Tarefas

Uma tarefa só entra em `tasks.md` se atender a TODAS as regras:
- **Tamanho:** no máximo 3 arquivos em `owns:` e ~150 linhas alteradas (código + testes).
- **Fatia vertical:** entrega um comportamento observável por vez (nunca fatie horizontalmente como "tarefa só de tipos" ou "tarefa só de CSS").
- **Aceite único:** exatamente 1 critério de aceite no formato `"QUANDO <gatilho> ENTÃO o sistema DEVE <resultado observável>"` + 1 a 3 casos negativos (`"NÃO DEVE..."`).
- **Propriedade explícita:** declara `owns: [...]` (arquivos que pode editar) e `reads: [...]` (arquivos apenas de leitura). Arquivos compartilhados não podem ter dois donos simultâneos.
- **Verificação nomeada:** lista os comandos exatos de terminal (`npx vitest run ...`, `npx tsc --noEmit`, `npm run lint`) antes do código existir.
- **Dependências:** declara `depends_on: [ids]` sem dependências ocultas.