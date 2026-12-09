# Auditoria de modelos e provedores dos bots

Data da inspeção: 2026-12-09. Escopo: metadados locais de perfis e registros dos três bots. Valores de tokens/chaves foram deliberadamente omitidos; nenhuma sessão de agente foi iniciada e nenhuma configuração foi alterada.

## Estado dos bots

| Papel | Agente registrado | Override no registro do bot | O que é possível concluir |
|---|---|---|---|
| Planner | `claude` | Nenhum override explícito observado | Modelo efetivo não comprovado |
| Implementer | `claude` | `combo[1m]` | Override existe, mas provedor/modelo efetivo não comprovado |
| Orchestrator | `claude` | Nenhum override explícito observado | Modelo efetivo não comprovado |

## Perfis encontrados no plugin local

| Perfil | Modelo | Provedor |
|---|---|---|
| OpenRouter Free (Auto) | `openrouter/free` | OpenRouter |
| Gemma 4 31B (Free) | `google/gemma-4-31b-it:free` | OpenRouter |
| Nemotron 3 Ultra (Free) | `nvidia/nemotron-3-ultra-550b-a55b:free` | OpenRouter |
| Nemotron 3.5 Lightning (Free) | `nvidia/nemotron-3.5-lightning:free` | OpenRouter |
| Nemotron Reasoning (Free) | `nvidia/nemotron-3-nano-omni-30b-a3b-reasoning:free` | OpenRouter |
| Nemotron 3 Ultra | `nvidia/nvidia/nemotron-3-ultra-550b-a55b` | 9Router |

O perfil registrado como último selecionado é **Gemma 4 31B (Free)**. Isso é apenas metadado de seleção mais recente do plugin, não prova que esse perfil esteja ativo em cada bot ou sessão.

O endpoint do provedor OpenRouter está configurado como `https://openrouter.ai/api`; o 9Router aponta para `http://localhost:20128`. A existência dos perfis e endpoints não comprova disponibilidade, autenticação válida, limites gratuitos ou compatibilidade de cada modelo com o agente.

## Matriz operacional ainda não ratificada

| Papel | Modelo/provedor efetivo | Fallback | Estado |
|---|---|---|---|
| Planner | A confirmar | A definir | Pendente de sessão controlada |
| Implementer | A confirmar; override `combo[1m]` | A definir | Pendente de sessão controlada |
| Orchestrator | A confirmar | A definir | Pendente de sessão controlada |

O override observado do Implementer é `combo[1m]`, mas não há perfil com esse modelo entre os seis perfis listados. Portanto, não há evidência de que esse override esteja roteado pelo plugin para OpenRouter/9Router. Planner e Orchestrator não têm override de modelo registrado; não há prova de que herdem o perfil Gemma apenas porque ele é o último selecionado.

## Próximos passos seguros

1. Decidir os modelos preferidos por papel, considerando qualidade de planejamento, implementação, orquestração e custo.
2. Confirmar se o override `combo[1m]` do Implementer é intencional ou legado.
3. Verificar no plugin/Orca se há seleção por bot ou somente seleção global.
4. Depois da decisão, executar uma sessão controlada de cada papel e registrar apenas o identificador do modelo/provedor efetivamente selecionado, sem tokens, cabeçalhos ou dados secretos.
5. Definir fallback explícito e procedimento de escalonamento quando o provedor gratuito atingir limites.

A documentação do plugin também informa que sessões retomadas/restauradas não passam pelo hook de lançamento; mesmo uma seleção de perfil correta não deve ser presumida em sessões já abertas.

Nenhum perfil foi alterado nesta auditoria. Não se deve inferir modelo efetivo a partir de `lastProfileId`, nome do perfil ou override incompleto.
