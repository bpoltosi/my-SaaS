# Contrato operacional entre Planner, Orchestrator e Implementer

Este documento define a interface de trabalho entre os três papéis. Ele complementa os arquivos `fw/agents/*.md`, o workflow Spec Kit e os templates de task/approval/handoff. Não substitui aprovação humana nem comprova enforcement do Orca.

## Fonte única de verdade

Ordem de autoridade para uma feature:

1. Planejamento Mestre e Constituição ratificada do projeto.
2. `fw/spec/<feature>/spec.md`: necessidade, usuários, regras de negócio e aceite.
3. `fw/spec/<feature>/plan.md`: arquitetura, contratos, dados, riscos e verificações.
4. `fw/spec/<feature>/tasks.md`: decomposição executável, dependências, owns/reads e comandos.
5. `fw/spec/<feature>/approval.md`: aprovação humana da versão exata de `tasks.md`.
6. `fw/spec/<feature>/run.md` e `handoff-<task-id>.md`: execução e evidências.

Prompts, memória dos bots, comentários de Issue e estado de sessão não substituem esses artefatos.

## Contratos de entrada e saída

| Papel | Entrada obrigatória | Saída autorizada | Não pode |
|---|---|---|---|
| Planner | Brief humano, planejamento e Constituição | spec.md, plan.md, tasks.md | Implementar, despachar ou aprovar |
| Responsável humano | spec/plan/tasks revisados | approval.md com decisão e SHA | Delegar a aprovação ao bot |
| Orchestrator | Artefatos aprovados, approval.md, dependências | run.md, dispatches e revisão de handoffs | Implementar código, alterar tasks aprovadas ou fazer merge |
| Implementer | Uma task pronta, approval SHA, worktree/branch, owns/reads e verificações | Código/testes dentro de owns e handoff-<task-id>.md | Planejar, ampliar escopo, despachar ou iniciar outra task na mesma sessão |

## Ciclo e gates

1. Planner produz spec → plan → tasks.
2. Responsável humano revisa cada gate do workflow e, obrigatoriamente, a decomposição final.
3. Para aprovar tasks, o humano registra decisão, reviewer, data e commit SHA em `approval.md`.
4. Orchestrator compara o SHA aprovado com a versão atual de `tasks.md`; qualquer diferença invalida a aprovação.
5. Orchestrator confere dependências, owns/reads, aceite, casos negativos e comandos antes do dispatch.
6. Implementer executa uma task por sessão, em worktree/branch isolada, com TDD e limite de escrita.
7. Implementer entrega handoff com evidências literais; `worker_done` apenas sinaliza entrega, não comprova conclusão.
8. Orchestrator revisa o handoff e só então marca a task como concluída.
9. Merge de PR permanece decisão humana.

## Mudança de escopo

- Se a task exigir alteração fora de owns, novo requisito, alteração de regra de negócio ou dependência não prevista, Implementer interrompe e reporta.
- Orchestrator não altera a task para acomodar a implementação.
- Planner revisa spec/plan/tasks com o feedback; nova versão de tasks exige nova aprovação humana.
- A aprovação anterior é invalidada quando o SHA de tasks muda.
- Nenhum dispatch novo ocorre enquanto a revisão estiver pendente.

## Estados e significado

- `blocked`: falta decisão, dependência ou pré-condição.
- `ready`: task aprovada e elegível.
- `dispatched`: envio ao worker aceito; não significa que o trabalho começou ou terminou.
- `in_progress`: execução confirmada.
- `needs_review`: handoff entregue, aguardando validação.
- `completed`: aceite e evidências conferidos.
- `failed`: execução falhou e a evidência foi registrada.
- `cancelled`: cancelamento autorizado e justificado.

Não inferir `completed` a partir de silêncio, presença resting/gone, terminal fechado ou mensagem de dispatch. Reconciliação de estado deve usar ferramentas suportadas do Orca e preservar histórico.

## Arquivos gerenciados pelo Orca

Arquivos gerados/gerenciados pelo Orca, como `AGENTS.md`, `CLAUDE.md`, `bot.json` e configurações de homes, devem ser alterados pelo mecanismo suportado do Orca/plugin. Este repositório mantém contratos e templates de referência, não cópias divergentes desses arquivos locais.

## Limites de validação

A documentação define o contrato esperado. O ensaio completo ainda depende de:
- workspace do my-SaaS registrado e isolado para os três bots (Issue #18);
- skills descobertas e carregadas no papel correto (Issue #19);
- gates e contratos aprovados e validados em ambiente descartável (Issue #13);
- validação operacional do ciclo completo (Issue #15).

Não iniciar bots nem alterar a configuração local do Orca como parte deste PR.
