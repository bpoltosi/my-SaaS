# Matriz de permissões dos agentes

Esta matriz define o menor conjunto de permissões esperado. Ela é uma política documental: a configuração efetiva de Ask for approval, who-can-ask, filesystem/worktree e ferramentas deve ser inspecionada no Orca antes de declarar conformidade.

| Papel | Ler | Escrever | Executar comandos | Despachar | Aprovar tasks | Merge |
|---|---|---|---|---|---|---|
| Planner | Planejamento, Constitution, specs, plans, templates, Issues | Artefatos spec/plan/tasks ainda não aprovados | Comandos Spec Kit e verificações de documentação autorizados | Não | Não | Não |
| Implementer | Task aprovada, arquivos em reads, código e testes necessários | Somente arquivos em owns na worktree própria; handoff da task | Testes/lint/typecheck declarados na task; pedir aprovação para ações fora do permitido | Não | Não | Não |
| Orchestrator | Estado do projeto, Issues, tasks aprovadas, branches, handoffs, logs | run.md e quality-log; metadados de execução autorizados | Comandos de inspeção Git e verificações de handoff | Uma task pronta por vez, após gate humano | Não | Não |
| Responsável humano | Todo o projeto | Qualquer alteração aprovada | Conforme necessidade | Pode autorizar | Sim | Sim |

## Regras de segurança

- Todos os agentes devem operar com **Ask for approval**; nunca presumir Full access.
- A identidade autorizada a solicitar ações deve ser somente o responsável humano do projeto.
- Não colocar tokens, chaves ou segredos em prompts, arquivos de instrução, handoffs, logs ou commits.
- Não usar service_role key em tarefas de implementação.
- Não executar migrations em banco compartilhado/produção sem autorização humana específica.
- Não alterar auth, JWT, RLS, políticas de tenant ou dados persistidos fora do escopo aprovado.
- Implementer não escreve em main nem compartilha worktree com outro worker.
- Orchestrator não escreve código de produto e não faz merge.
- Planner não implementa nem despacha.
- Permissões reais devem ser verificadas por inspeção read-only e ensaio controlado; a existência deste arquivo não é prova de enforcement.
