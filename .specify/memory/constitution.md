# Constituição do my-SaaS

> **Status:** proposta para ratificação humana. Esta versão só passa a ser normativa após aprovação explícita do responsável pelo projeto e merge do PR correspondente.

## 1. Princípios fundamentais

### I. Produto orientado a pequenos comércios, sem expansão especulativa
O produto é um SaaS de gestão e inteligência operacional para docerias e pequenos comércios. Funcionalidades, regras de negócio e prioridades devem derivar do Planejamento Mestre aprovado. Não adicionar módulos, integrações, automações ou requisitos por conveniência técnica ou por sugestão de agentes sem especificação e aprovação humana.

**Implicações:** cada funcionalidade deve declarar o problema do usuário, o comportamento esperado, os limites e os critérios de aceite. Ideias futuras permanecem fora do escopo até serem aprovadas.

### II. Isolamento multi-tenant e confiança zero no cliente
O modelo inicial é **1 login = 1 loja**. O identificador da loja (store_id) deve estar vinculado à identidade autenticada (auth.uid()). Todas as tabelas de negócio devem possuir isolamento por Row-Level Security (RLS), com políticas testadas para impedir leitura ou escrita cruzada entre lojas.

A API nunca deve confiar em store_id enviado pelo cliente. O contexto da loja deve ser derivado exclusivamente de um JWT validado no backend. Chaves privilegiadas e segredos nunca podem ser enviados ao navegador.

**Implicações:** testes devem cobrir ao menos dois tenants independentes; qualquer mudança em autenticação, autorização, RLS ou escopo de tenant exige revisão humana antes da implementação.

### III. Integridade operacional, financeira e rastreabilidade
Cálculos financeiros e regras operacionais devem ser determinísticos, reproduzíveis e testáveis. O CMV, a precificação por markup divisor, a baixa FIFO por validade e os alertas de margem não podem depender de respostas probabilísticas de IA.

A baixa de estoque deve consumir lotes pela ordem de vencimento (expiration_date ASC). O preço mínimo deve seguir a fórmula aprovada no Planejamento Mestre:

\[
\text{Preço mínimo} = \frac{\text{CMV unitário} + \text{embalagem}}{1 - (\text{taxas} + \text{custos fixos} + \text{margem segura})}
\]

Entradas, mutações e efeitos relevantes devem ser validados e possuir testes que cubram limites, duplicidade, falhas e condições inválidas.

### IV. UI-first com contratos e fronteiras arquiteturais
A primeira etapa de desenvolvimento deve validar a experiência mobile-first/PWA localmente, usando Mock Repository por trás de hooks. Páginas e componentes de interface não podem acessar Supabase, serviços externos ou fetch diretamente.

Toda leitura e mutação da UI deve passar pelos hooks definidos. A troca de Mock Repository para serviços reais deve ocorrer por trás desses contratos, sem exigir reescrita dos componentes visuais.

**Implicações:** preservar a separação entre interface, domínio, repositórios, API e persistência. A integração cloud é uma etapa posterior e explícita, não um pré-requisito para prototipar a UI.

### V. Test-first, qualidade verificável e simplicidade
Regras de negócio, contratos e comportamentos críticos devem ser desenvolvidos com TDD (Red → Green → Refactor): primeiro um teste que falha pelo motivo esperado, depois a implementação mínima e, por fim, refatoração com testes verdes.

A CI deve executar lint, verificação de tipos TypeScript e testes Vitest. Não declarar uma tarefa concluída sem executar os comandos de verificação aplicáveis e registrar suas saídas reais. Preferir a solução mais simples que satisfaça os requisitos aprovados; não introduzir dependências ou abstrações sem necessidade demonstrável.

### VI. Segurança, privacidade e minimização de dados
Segredos devem permanecer em mecanismos de configuração/secret store apropriados e nunca em commits, Issues, logs, artefatos de handoff ou arquivos de exemplo com valores reais. Arquivos de ambiente locais devem ser ignorados pelo Git; somente nomes e valores fictícios podem constar em .env.example.

Imagens de NFC-e devem ser descartadas após a confirmação dos itens, conforme o fluxo aprovado. Dados pessoais e operacionais devem ser coletados e retidos somente quando necessários ao funcionamento documentado do produto. Logs não devem expor tokens, chaves, dados sensíveis ou conteúdo desnecessário de documentos fiscais.

### VII. IA como apoio delimitado, nunca como fonte de verdade financeira
Chamadas ao Gemini e aos modelos de embedding devem ocorrer pelo backend, nunca diretamente do navegador com chaves expostas. IA pode apoiar OCR/fallback de NFC-e, geração de insights e chat sob demanda, com respostas estruturadas e validação.

Métricas exatas, cálculos financeiros, estoque, autorização e decisões transacionais devem permanecer em código determinístico e/ou SQL/RPC validado. Respostas de IA não substituem dados persistidos nem podem alterar saldos ou preços sem validação explícita pelas regras do sistema.

### VIII. Edge-first, eficiência e custo controlado
A arquitetura aprovada é a Rota B: React + Vite + TypeScript como SPA/PWA, Hono em Cloudflare Pages Functions/Workers, Supabase PostgreSQL + pgvector e Gemini 2.5 Flash/embeddings conforme os casos de uso definidos.

O backend deve usar Web Standards e APIs compatíveis com o runtime Cloudflare; módulos Node.js e bibliotecas pesadas incompatíveis com Workers não devem ser introduzidos. O processamento local deve respeitar os limites de CPU e memória do plano efetivamente contratado, tomando como orçamento de projeto os limites descritos no Planejamento Mestre e revalidando-os antes do deploy.

A solução deve priorizar planos gratuitos e evitar custos recorrentes não aprovados. Qualquer serviço pago, aumento de plano ou consumo potencialmente oneroso exige decisão humana antes da contratação ou ativação.

## 2. Restrições arquiteturais e de domínio

- **Frontend:** React, Vite, TypeScript, TanStack Query, Tailwind e PWA; mobile-first.
- **Backend:** Hono + Hono RPC em Cloudflare Pages Functions/Workers.
- **Persistência:** Supabase PostgreSQL com RLS e pgvector; migrations versionadas no repositório.
- **Leitura fiscal:** QR-code e compressão WebP no cliente; scraping SEFAZ no backend; fallback Vision quando previsto.
- **Estoque:** lotes com controle FIFO por validade.
- **Precificação:** cálculo determinístico por markup divisor.
- **IA:** Gemini acessado somente pelo backend, com cache/uso limitado conforme o planejamento.
- **Ambiente local:** Mock Repository e dados de demonstração; nunca usar credenciais ou dados reais em fixtures.
- **Deploy:** Cloudflare Pages/Workers; variáveis e segredos configurados no ambiente, não versionados.

Qualquer alteração dessas decisões deve ser proposta como mudança arquitetural documentada, com motivação, alternativas, impacto em custo/segurança e aprovação humana. O Planejamento Mestre é a referência funcional e técnica detalhada; esta Constituição estabelece os princípios e guardrails que o complementam.

## 3. Fluxo de desenvolvimento e controles obrigatórios

1. **Especificação:** toda funcionalidade começa com uma spec que descreve o que e por quê, critérios observáveis e casos negativos.
2. **Plano:** o plano define arquitetura, contratos, dados, telas, riscos e comandos de verificação, sem ampliar o escopo aprovado.
3. **Tasks:** tarefas devem ser verticais, independentes e verificáveis, com no máximo três arquivos em owns: e aproximadamente 150 linhas alteradas por tarefa, salvo exceção aprovada.
4. **Aprovação humana das tasks:** nenhum agente ou pessoa inicia implementação antes da aprovação explícita do tasks.md. Tasks reprovadas retornam ao Planner.
5. **Implementação:** uma task por sessão/worktree isolada, com TDD e respeito estrito aos arquivos declarados em owns:.
6. **Handoff:** o Implementer registra arquivos alterados, comandos executados, saídas literais, testes, limitações, status Git e itens não realizados. Handoff incompleto não conclui a task.
7. **Revisão e merge:** mudanças entram por branch e Pull Request. A revisão humana do PR, CI verde e validação visual aplicável são obrigatórias. Agentes não fazem merge.
8. **Escalonamento:** ambiguidades, mudança de escopo, falhas repetidas, segredo encontrado ou alteração de auth/RLS fora do plano devem parar o fluxo e ser encaminhadas ao responsável humano.

### Papéis dos agentes

- **Planner:** cria/revisa spec, plan e tasks; explicita premissas e perguntas; não implementa nem despacha; aguarda aprovação humana.
- **Orchestrator:** verifica aprovação, dependências e ownership; despacha uma task pronta por vez em worktree isolada; valida handoff e registra a execução; não escreve código nem faz merge.
- **Implementer:** executa exatamente uma task por sessão, aplica TDD, roda as verificações e entrega handoff com evidências; não altera arquivos fora de owns:.

## 4. Governança

Esta Constituição, após ratificada, prevalece sobre instruções operacionais conflitantes, prompts de agentes, templates e convenções locais. Em caso de conflito com o Planejamento Mestre, a execução deve parar e solicitar resolução humana; agentes não escolhem silenciosamente qual documento prevalece.

Toda emenda exige Pull Request dedicado contendo:
- princípio ou regra alterada e justificativa;
- impacto em arquitetura, segurança, privacidade, custo e tarefas em andamento;
- arquivos/documentos que precisam ser atualizados;
- plano de migração, quando houver impacto em dados ou compatibilidade;
- aprovação explícita do responsável pelo projeto.

Nenhuma emenda é considerada ratificada apenas por ter sido proposta ou commitada. Após aprovação e merge, atualizar a versão e a data de alteração. Revisões de implementação devem verificar aderência a esta Constituição e registrar desvios aprovados.

**Versão proposta:** 0.1.0  
**Ratificação:** pendente de aprovação humana  
**Última atualização da proposta:** 2026-12-09
