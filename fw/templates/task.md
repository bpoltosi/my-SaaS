---
id: "<TASK-ID>"
title: "<verbo + resultado observável>"
spec-ref: "fw/spec/<feature-slug>/spec.md#<user-story-ou-requisito>"
plan-ref: "fw/spec/<feature-slug>/plan.md"
depends_on: []
owns: []
reads: []
max-ciclos: 3
---

## Objetivo
<Uma frase descrevendo o comportamento/resultado da task.>

## Critério de aceite (EARS)
QUANDO <gatilho e contexto> ENTÃO o sistema DEVE <resultado observável e verificável>.

## Casos negativos
- NÃO DEVE <comportamento inválido 1>.
- NÃO DEVE <comportamento inválido 2>.

## Limites de escopo
- Arquivos que podem ser alterados: somente os listados em owns.
- Arquivos somente para leitura: reads.
- owns deve conter no máximo 3 arquivos e o escopo deve buscar aproximadamente 150 linhas alteradas (código + testes).
- Um arquivo não pode pertencer a duas tasks simultaneamente.
- Não incluir credenciais, dados reais ou segredos em fixtures, testes ou logs.

## Verificação
Listar comandos exatos, executáveis a partir da raiz da worktree. Não usar comandos hipotéticos ou não configurados no repositório.

- [ ] `<comando de teste focado>`
- [ ] `<comando de lint/typecheck aplicável>`
- [ ] `git status --short`

## Handoff obrigatório
O Implementer deve criar handoff-<TASK-ID>.md contendo:
- arquivos alterados e confirmação de que respeitam owns;
- comandos literais executados, códigos de saída e saídas relevantes;
- teste que falhou antes da implementação (Red), quando aplicável;
- resultado final de testes/lint/typecheck;
- limitações, itens não realizados e bloqueios;
- branch, commit e status Git.

## Pronto quando
- [ ] Critério de aceite demonstrado.
- [ ] Casos negativos cobertos.
- [ ] Todos os comandos de verificação concluídos.
- [ ] Nenhum arquivo fora de owns foi modificado.
- [ ] Handoff completo foi revisado pelo Orchestrator.
- [ ] Task foi marcada completed somente após revisão das evidências.

## Observações e decisões
<Premissas, decisões aprovadas e perguntas em aberto. Não transformar perguntas em requisitos.>
