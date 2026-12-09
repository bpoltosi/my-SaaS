---
name: spec-writing
description: Escreve especificações funcionais claras e sem detalhes de implementação. Use sempre ao executar /speckit.specify para uma nova feature.
---

# Escrever Especificação (Spec Kit)

Ao criar `spec.md`:
1. Descreva exclusivamente **o quê** o usuário precisa e **por quê** (histórias de usuário, regras de negócio da doceria, fluxos de entrada/saída e casos de borda).
2. **Proibido** citar frameworks, bibliotecas, tabelas SQL ou rotas de API dentro do `spec.md` — detalhes técnicos pertencem apenas ao `plan.md`.
3. Toda história de usuário deve conter critérios de aceite observáveis e casos negativos explícitos.
4. Liste ao final todas as **Premissas assumidas** e **Perguntas em aberto** antes de avançar para o plano.