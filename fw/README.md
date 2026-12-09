# Framework de agentes — inventário e rastreabilidade

Este diretório contém os contratos operacionais do Orca e os artefatos de execução do Spec Kit. O Planejamento Mestre em `docs/`/documento de planejamento aprovado é a referência funcional; a Constituição aprovada define os guardrails. Até a ratificação da Constituição, a proposta correspondente permanece sujeita à aprovação humana.

## Mapa de artefatos

| Artefato | Finalidade | Responsável primário | Estado |
|---|---|---|---|
| `agents/planner.md` | Especificar, planejar e fatiar tasks; aguardar aprovação | Planner | Inicial; alinhamento operacional pendente |
| `agents/orchestrator.md` | Verificar gates/dependências, despachar e registrar execução | Orchestrator | Inicial; alinhamento operacional pendente |
| `agents/implementer.md` | Executar uma task com TDD e entregar evidências | Implementer | Inicial; alinhamento operacional pendente |
| `skills/*/SKILL.md` | Procedimentos reutilizáveis de especificação, slicing, TDD e verificação | Dono de cada skill | Presentes |
| `templates/task.md` | Contrato neutro de task executável | Planner | Template do projeto |
| `loops/serial-delivery.md` | Runbook do ciclo serial | Orchestrator | Documentado |
| `jail/permissions.md` | Matriz de permissões pretendidas por papel | Responsável do projeto / Orca | Documentada; aplicação runtime deve ser validada |
| `ops/quality-log.md` | Registro auditável de verificações, falhas e decisões | Orchestrator | Estrutura inicial |
| `spec/README.md` | Convenção de organização dos artefatos por feature | Planner | Documentada |

## Rastreabilidade com o Planejamento Mestre

- Arquitetura Rota B e fronteiras UI/API/persistência: Constituição e planejamento; implementações futuras devem referenciar os caminhos concretos do repositório.
- Spec Kit + Orca: `spec/`, `agents/`, `skills/`, `loops/` e `templates/`.
- TDD e handoff verificável: `skills/tdd-red-green/`, `skills/verification-before-completion/`, `templates/task.md` e `ops/quality-log.md`.
- Segurança e escopo de escrita: `jail/permissions.md` mais as permissões efetivas configuradas no Orca.

## Limites importantes

- Documentação neste diretório não prova que o Orca aplicou permissões, carregou skills ou conectou o workspace correto. Esses pontos exigem ensaio operacional.
- Não inserir tokens, chaves, dados fiscais reais ou credenciais em nenhum artefato.
- Não criar feature specs ou tasks de produto sem pedido/especificação aprovada.
- Gates de aprovação humana pós-spec, pós-plan e pós-tasks devem permanecer explícitos no workflow; a alteração do workflow é tratada separadamente na Issue #13.
- Contratos de integração entre os três bots e o Spec Kit são detalhados na Issue #23.
