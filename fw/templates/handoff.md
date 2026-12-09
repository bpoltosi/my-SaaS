# Handoff — <TASK-ID>

## Identificação
- Feature: <feature-slug>
- Task: <TASK-ID>
- Approval SHA: <full commit SHA>
- Branch/worktree: <branch and worktree path>
- Commit: <commit SHA or "not committed">

## Resultado
- Estado: <completed | failed | blocked>
- Critério de aceite: <evidência observável do resultado>

## Arquivos
| Arquivo | Ação | Está em owns? |
|---|---|---|
| <path> | <added/modified/deleted> | <yes/no> |

## TDD
- Red: <teste executado e falha observada>
- Green: <implementação mínima e teste verde>
- Refactor: <ajustes e confirmação de regressão>

## Verificações
Para cada comando listado na task, registrar comando literal, código de saída e saída relevante sem omitir falhas.

| Comando literal | Exit code | Resultado/evidência |
|---|---:|---|
| <command> | <code> | <literal output or log path> |

## Limites e pendências
- Fora de escopo não realizado: <itens>
- Limitações: <itens>
- Bloqueios/decisões necessárias: <itens>
- Segredos ou dados reais: não incluir; registrar somente que a checagem foi feita.

## Estado Git
- `git status --short --branch`: <saída literal>
- Arquivos fora de owns alterados: <none or list>
- Commit/PR: <reference or none>

## Confirmação do Implementer
<Confirme que a task foi a única executada nesta sessão, que owns foi respeitado e que as verificações foram realmente executadas.>
