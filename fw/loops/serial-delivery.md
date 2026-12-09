# Runbook — entrega serial por agentes

## Objetivo

Executar uma task aprovada por vez, em branch/worktree isolada, com evidências reproduzíveis. Este runbook descreve a sequência esperada; não substitui os gates humanos do workflow Spec Kit.

## Pré-condições

- Projeto/workspace e branch foram confirmados.
- Spec e plan foram revisados e aprovados.
- Tasks foram revisadas e aprovadas explicitamente pelo responsável.
- Cada task declara aceite, casos negativos, depends_on, owns, reads e comandos de verificação.
- Nenhuma task possui conflito de ownership com outra task em execução.

## Ciclo

1. **Selecionar:** Orchestrator escolhe uma única task não concluída cujas dependências estejam concluídas.
2. **Preparar:** confirmar branch/worktree exclusiva, diretório correto, status Git inicial e limites de escrita.
3. **Despachar:** fornecer ao Implementer somente a task aprovada e seu contexto de leitura.
4. **Implementar:** Implementer executa Red → Green → Refactor; não amplia escopo nem edita arquivos fora de owns.
5. **Verificar:** executar exatamente os comandos declarados na task; guardar saída literal e status Git.
6. **Handoff:** registrar arquivos, comandos/saídas, testes, limitações, pendências e estado do Git em handoff-<id>.md.
7. **Revisar:** Orchestrator confere ownership, aceite, evidências e handoff. Evidência ausente significa task não concluída.
8. **Escalonar:** ambiguidades, falhas repetidas, segredo, mudança de escopo ou alteração de auth/RLS interrompem o ciclo e são encaminhadas ao humano.
9. **Registrar:** atualizar run.md da feature e o quality-log global sem sobrescrever histórico anterior.
10. **Próxima task:** somente depois de concluir/reprovar formalmente a task atual; nunca iniciar outra task na mesma sessão do Implementer.

## Estados mínimos de execução

- `blocked`: falta pré-condição, dependência ou decisão.
- `ready`: pré-condições atendidas e task elegível.
- `dispatched`: worker recebeu task; ainda não significa implementação concluída.
- `in_progress`: implementação começou.
- `needs_review`: handoff entregue, aguardando revisão.
- `completed`: aceite e evidências verificados.
- `failed`: falha documentada; não equivale a cancelamento.
- `cancelled`: cancelamento autorizado e justificado.

Não converter automaticamente estados antigos nem apagar registros para “limpar” o histórico.
