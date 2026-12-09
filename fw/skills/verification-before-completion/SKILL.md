---
name: verification-before-completion
description: Exige prova literal de execução dos comandos de verificação antes de concluir qualquer tarefa. Use antes de gravar o handoff e disparar worker_done.
---

# Verificação Antes da Conclusão

Antes de declarar uma tarefa concluída:
1. Execute todos os comandos listados na seção `Verificação` da tarefa (`npx vitest run`, `npx tsc --noEmit`, `npm run lint`) no diretório da worktree.
2. Verifique com `git status --short` se nenhum arquivo fora de `owns:` foi modificado ou criado.
3. Cole a **saída literal completa** dos comandos dentro de `handoff-<id>.md`. Afirmações em prosa como "os testes passaram" invalidam o handoff.
4. Se qualquer comando falhar, corrija dentro do limite de 3 ciclos; na 3ª falha, registre o log no handoff e escale para o humano.