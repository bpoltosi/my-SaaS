---
feature: "<feature-slug>"
decision: "approved"
reviewer: "<human reviewer>"
reviewed_at: "YYYY-MM-DD"
tasks_path: "fw/spec/<feature-slug>/tasks.md"
tasks_commit_sha: "<full commit SHA containing this tasks.md version>"
---

## Escopo da revisão

- [ ] Critérios de aceite observáveis e casos negativos
- [ ] Dependências explícitas e sem ciclos
- [ ] owns/reads corretos, sem colisão entre tasks
- [ ] Limite de arquivos e tamanho por task
- [ ] Comandos de verificação executáveis e compatíveis com o repositório
- [ ] Restrições de segurança, tenant, dados e migrações respeitadas

## Decisão e observações

<Registre por que a versão foi aprovada ou quais alterações são necessárias.>

## Regra de validade

Esta aprovação vale somente para o commit SHA indicado acima. Qualquer mudança posterior em `tasks.md` exige nova revisão humana e novo `approval.md`. Planner e Orchestrator não podem criar ou aprovar este registro em nome do responsável humano.
