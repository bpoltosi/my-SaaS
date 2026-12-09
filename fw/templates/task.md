---
id: T1
title: Criar tabela de convites com RLS por tenant
spec-ref: specs/convite/spec.md#US1
depends_on: []
owns: [supabase/migrations/*convite*, src/lib/convites.ts]
reads: [specs/convite/plan.md, src/lib/supabase.ts]
max-ciclos: 3
---

## Objetivo (1 frase)
Usuário de um tenant convida outro e-mail para o próprio tenant.

## Aceite (EARS)
QUANDO um admin do tenant A enviar um convite ENTÃO o sistema
DEVE gravar o convite com tenant_id = A e status pendente.

## Casos negativos
- NÃO DEVE permitir que usuário do tenant B leia convites de A.
- NÃO DEVE aceitar convite sem tenant_id.

## Verificação (rodar e colar a saída literal no handoff)
- npm test -- convites
- supabase test db
- npx tsc --noEmit

## Pronto quando
- [ ] Aceite passa pelo comando acima
- [ ] Teste de dois tenants passa (RLS)
- [ ] Lint + tipos verdes
- [ ] git status limpo fora de owns:
- [ ] handoff-T1.md escrito