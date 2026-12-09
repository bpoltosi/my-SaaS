# Auditoria de skills por papel

Data da inspeção: 2026-12-09. Escopo: inventário somente leitura do checkout local, das pastas vinculadas aos bots e do CLI Orca instalado. Nenhuma skill foi instalada, copiada, vinculada ou compartilhada nesta auditoria.

## Inventário observado

| Local | Estado observado |
|---|---|
| `fw/skills/spec-writing/SKILL.md` | Existe; especificação funcional sem detalhes de implementação |
| `fw/skills/task-slicing/SKILL.md` | Existe; tasks verticais pequenas, owns/reads, dependências e verificações |
| `fw/skills/tdd-red-green/SKILL.md` | Existe; ciclo Red-Green-Refactor |
| `fw/skills/verification-before-completion/SKILL.md` | Existe; evidência literal de testes e status Git no handoff |
| `.claude/skills/` do projeto | Contém skills do Spec Kit (`speckit-*`); as quatro skills de `fw/skills` não estão neste diretório |
| `%APPDATA%/orca/bot-linked-skills/<bot-id>/skills` | Diretórios vazios para Planner, Implementer e Orchestrator |
| `%APPDATA%/orca/bot-linked-skills/<bot-id>/.claude/skills` | Diretórios vazios para os três bots |
| `%USERPROFILE%/.claude/skills` | Skills globais `orca-cli` e `orchestration` presentes |
| Configuração Orca | `agentSkillSharingEnabled=false` no estado consultado anteriormente |

Os três bots estão configurados com o agente `claude`. O diretório `fw/skills` é atualmente um repositório de instruções, não uma prova de que Claude/Orca o descubra automaticamente.

## Mapeamento funcional recomendado

| Papel | Skills do projeto | Skills/commands complementares |
|---|---|---|
| Planner | `spec-writing`, `task-slicing` | `speckit.specify`, `speckit.plan`, `speckit.tasks` |
| Implementer | `tdd-red-green`, `verification-before-completion` | `speckit.implement` |
| Orchestrator | `verification-before-completion` para validar handoffs | Skills globais `orchestration` e `orca-cli`; contratos em `fw/agents/orchestrator.md` |

As skills devem complementar, não duplicar, `SOUL.md`, `AGENTS.md`, `CLAUDE.md`, a Constituição e os contratos em `fw/agents/`.

## O que o CLI permite comprovar

A versão instalada do Orca informa que `orca skills install --local` instala skills em uma pasta compartilhada `.agents/skills` do projeto e cria links para pastas de skills dos agentes detectados. O parâmetro `--agent` seleciona o tipo de agente/provedor (por exemplo, `claude`), não um dos três bots por ID. A instalação global é o padrão; a opção `--local` evita alterar todos os projetos.

O CLI não expõe, nos comandos documentados consultados, uma opção de atribuição de skill por ID de bot. Isso não prova que a interface/plugin de perfis não tenha tal recurso; apenas impede afirmar que a atribuição pode ser feita com segurança pelo CLI.

## Decisão e próximos passos

1. Manter `agentSkillSharingEnabled=false` até decisão humana; habilitá-lo pode ampliar o compartilhamento para além deste repositório.
2. Confirmar na interface do plugin/Orca se os diretórios `bot-linked-skills/<id>` são o mecanismo suportado para atribuição por bot e como ele é persistido.
3. Escolher entre skills compartilhadas no escopo do projeto (com ativação por descrição/papel) ou atribuição realmente isolada por bot.
4. Só então instalar/vincular as quatro skills e validar cada papel em sessão controlada.

## Limitações da auditoria

- Não foram iniciadas sessões de Planner, Implementer ou Orchestrator.
- Não foi alterado `agentSkillSharingEnabled`.
- Não foram copiados arquivos para `%APPDATA%/orca/bot-linked-skills`, `.agents/skills` ou homes dos bots.
- A Issue #15 continua necessária para provar descoberta/carregamento real e comportamento de cada papel.
