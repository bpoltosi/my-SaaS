---
name: tdd-red-green
description: Impõe o ciclo Red-Green-Refactor na implementação de tarefas. Use sempre durante /speckit.implement antes de escrever código de produção.
---

# Ciclo TDD (Red → Green → Refactor)

1. **Red:** Crie ou atualize primeiro o arquivo de teste (`*.test.ts` / `*.test.tsx`) cobrindo o critério de aceite e os casos negativos da tarefa. Rode o teste e confirme que ele **falha** pelo motivo esperado.
2. **Green:** Escreva apenas o código mínimo dentro dos arquivos listados em `owns:` para fazer o teste passar, respeitando a `constitution.md` da Rota B.
3. **Refactor:** Limpe duplicações mantendo os testes verdes, sem tocar em arquivos fora de `owns:`.
4. Nunca escreva código de regra de negócio (precificação, FIFO, validações Zod, parsers) sem um teste falhando antes.