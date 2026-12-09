# Artefatos por feature

Cada feature aprovada usa um diretório próprio: fw/spec/<feature-slug>/.

## Artefatos

- spec.md — necessidade, usuários, critérios observáveis e casos negativos.
- plan.md — arquitetura, contratos, dados, riscos e verificações.
- tasks.md — tarefas fatiadas, dependências, owns/reads e comandos exatos.
- approval.md — registro da aprovação humana da versão exata de tasks.md, com responsável, data, commit SHA e decisão.
- run.md — índice de dispatches, estados, revisões e handoffs.
- handoff-<task-id>.md — evidências entregues pelo Implementer para uma task.

## Regras

- Não criar diretório de feature apenas como placeholder; criar quando uma feature for solicitada.
- Não editar tasks já despachadas. Mudança de escopo exige nova revisão e nova aprovação.
- O registro de aprovação deve identificar o commit SHA de tasks.md; alterações posteriores invalidam a aprovação anterior.
- O Orchestrator deve verificar approval.md e o SHA antes de despachar.
- Handoffs e logs não podem conter segredos ou dados reais de clientes.
- A aprovação é humana; presença de arquivo, checkbox ou status do bot não substitui a confirmação do responsável.
