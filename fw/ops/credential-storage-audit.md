# Auditoria de armazenamento de credenciais do plugin de perfis

Data da inspeção: 2026-12-09. Auditoria local somente leitura. Nenhum token, chave ou valor de credencial foi copiado para este documento, logs, Issues ou commits.

## Arquivo examinado

- Local: `%APPDATA%/orca/plugins-data/erom.agent-profiles/storage.json`
- Tamanho observado: 2.570 bytes.
- O arquivo contém credenciais de provedores em valores legíveis no JSON (texto claro). Os valores não foram lidos nem reproduzidos na saída da auditoria.
- O diretório do plugin também contém `panel-state.json`; não foram encontrados arquivos de backup ao lado de `storage.json` durante a listagem local.

## ACLs NTFS observadas

O arquivo e seu diretório apresentam permissões explícitas para:
- Conta proprietária do Windows (usuário local): Full Control.
- `NT AUTHORITY\SYSTEM`: Full Control.
- `BUILTIN\Administrators`: Full Control.

Não foram observadas entradas para grupos amplos como `Users` ou `Everyone` na ACL consultada. Isso reduz a exposição a outras contas comuns, mas administradores locais e SYSTEM continuam tecnicamente capazes de ler o arquivo. ACL restritiva não equivale a criptografia em repouso.

## Mecanismo de proteção do Orca

O arquivo `%APPDATA%/orca/profiles/local-default/orca-secret-protection.json` continha somente `lastReportedGap: null`. Esse campo isolado não demonstra que o plugin de perfis criptografe seus tokens, use DPAPI, Windows Credential Manager ou outro cofre do sistema operacional.

A implementação do plugin e a documentação do fornecedor ainda precisam confirmar se existe API de armazenamento secreto apropriada e se o plugin a utiliza.

## Limites do que foi verificado

- ACLs do arquivo e diretório: verificadas.
- Presença de valores de credencial em texto claro no JSON: verificada sem reproduzir valores.
- Backups dentro da pasta do plugin: nenhum arquivo de backup identificado na listagem pontual.
- Histórico de backup do Windows, sincronização de pastas, cópias externas e todos os logs: não verificados.
- Não há evidência nesta auditoria de acesso indevido ou comprometimento.

## Recomendações

1. Manter as ACLs atuais; não ampliá-las.
2. Verificar com o mantenedor do plugin se existe suporte real a Credential Manager/DPAPI/secret store antes de migrar ou editar o arquivo.
3. Se não houver suporte, documentar o risco residual e evitar copiar a pasta para backups/sincronização sem proteção adequada.
4. Preferir substituir tokens literais por referências de variável de ambiente no formato suportado pelo plugin (por exemplo, `$OPENROUTER_API_KEY`), após configurar a variável no ambiente Windows do usuário e validar o lançamento. Não gravar o valor secreto em comandos, arquivos ou Issues.
5. Investigar logs/backups por procedimento que não imprima nem exporte valores secretos.
6. Rotacionar credenciais somente se surgir evidência de exposição, cópia indevida ou acesso não autorizado; não há evidência suficiente para recomendar rotação automática agora.

A Issue permanece aberta até que o mecanismo suportado seja confirmado e o escopo de backups/logs seja verificado.
