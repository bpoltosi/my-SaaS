# Registro de qualidade e execução

Este arquivo mantém um índice append-only dos ciclos relevantes. O detalhe de cada feature permanece em fw/spec/<feature>/run.md e nos handoffs correspondentes.

## Regras

- Adicionar uma entrada por execução/tentativa; não reescrever entradas históricas.
- Registrar fatos observados, não inferências.
- Incluir comandos e resultados reais ou links para o artefato que os contém.
- Nunca incluir tokens, chaves, credenciais, dados fiscais reais ou dados pessoais desnecessários.
- Diferenciar `dispatched`, `in_progress`, `needs_review` e `completed`.
- Falha de verificação deve registrar comando, resumo do erro, tentativa e próximo passo.
- Alterações de estado retroativas exigem justificativa e referência à evidência; não apagar registros.

## Modelo de entrada

```yaml
- run_id: "<id estável>"
  feature: "<slug da feature>"
  task_id: "<id da task ou null>"
  date: "YYYY-MM-DD"
  actor: "<Planner | Implementer | Orchestrator | Human>"
  branch: "<branch/worktree>"
  status: "<blocked | ready | dispatched | in_progress | needs_review | completed | failed | cancelled>"
  issue_or_pr: "<URL ou null>"
  changed_files: []
  checks:
    - command: "<comando literal>"
      exit_code: 0
      evidence: "<handoff ou log>"
  handoff: "<caminho ou null>"
  decision_or_blocker: "<fato, decisão ou null>"
```

## Histórico

Nenhuma execução foi registrada neste arquivo ainda. Não preencher retroativamente sem consultar as fontes de evidência.
