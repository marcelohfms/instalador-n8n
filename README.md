# Instalador n8n em Queue Mode para Easypanel

Página estática que gera os schemas do Easypanel para subir o n8n em **queue mode**:

- **Postgres 17** (`n8n_postgres`) e **Redis 7** (`redis_n8n`)
- **n8n** em três serviços: `n8n_editor` (editor), `n8n_webhook` (recebe webhooks) e `n8n_worker` (executa a fila)

As senhas do Postgres e do Redis e a chave de criptografia do n8n são geradas **no navegador** de quem usa a página, com `crypto.getRandomValues()`. Nenhum dado é enviado para servidor algum, então não existe backend para configurar.

## Como usar

Escolha uma das opções:

1. **Abrir o arquivo**: baixe o `index.html` e abra no navegador.
2. **Hospedar no Easypanel**: crie um serviço *App* apontando para este repositório. O `Dockerfile` serve a página com nginx na porta 80.
3. **Qualquer hospedagem estática** (GitHub Pages, Netlify, Vercel etc.): publique o `index.html`.

Depois, na página:

1. Informe o nome do projeto, o domínio do editor, o domínio do webhook e a versão do n8n.
2. **Guarde as três chaves** num gerenciador de senhas. Sem a chave de criptografia, um backup do banco não recupera as credenciais do n8n.
3. No Easypanel, crie o projeto com o mesmo nome e cole o schema do Postgres e do Redis.
4. Quando os dois estiverem rodando, cole o schema do n8n.
5. Acesse o domínio do editor e crie a conta de dono da instância.

Os dois domínios precisam apontar para o IP da VPS antes da instalação.

## Versão do n8n

A página usa uma versão fixa (padrão `3.4.4`) em vez de `latest`. Desde dezembro de 2026, as tags `latest` e `stable` do Docker Hub apontam para o n8n v3, e uma reimplantação com `latest` pode atualizar a instância sem aviso. Para atualizar, troque a tag da imagem nos três serviços n8n, sempre para a mesma versão.

No n8n v3, as execuções manuais (testes feitos pelo editor) sempre rodam no worker em queue mode, por isso a variável `OFFLOAD_MANUAL_EXECUTIONS_TO_WORKERS` não é mais gerada: ela foi removida no v3.

## Versão do Postgres

Novas instalações usam o Postgres 17. Não troque a imagem de um Postgres 16 que já está rodando para a 17: a mudança de versão principal exige migrar os dados (dump e restauração, ou `pg_upgrade`), e trocar só a imagem impede o banco de subir.

## Variáveis de ambiente geradas

| Grupo | Variáveis |
|---|---|
| Banco | `DB_TYPE`, `DB_POSTGRESDB_*` |
| Fila | `EXECUTIONS_MODE=queue`, `QUEUE_BULL_REDIS_*`, `QUEUE_HEALTH_CHECK_ACTIVE` |
| Execuções | `EXECUTIONS_DATA_PRUNE`, `EXECUTIONS_DATA_MAX_AGE=336` (14 dias) |
| Domínios | `N8N_HOST`, `N8N_PROTOCOL`, `N8N_EDITOR_BASE_URL`, `WEBHOOK_URL`, `N8N_PROXY_HOPS=1` |
| Segurança | `N8N_ENCRYPTION_KEY`, `N8N_DIAGNOSTICS_ENABLED=false` |
| Nós | `NODE_FUNCTION_ALLOW_EXTERNAL`, `N8N_COMMUNITY_PACKAGES_ALLOW_TOOL_USAGE` |
| Logs | `N8N_LOG_LEVEL=info`, `N8N_LOG_OUTPUT`, `N8N_LOG_FILE_LOCATION` |
| Fuso | `GENERIC_TIMEZONE`, `TZ` (America/Sao_Paulo) |

As métricas do Prometheus (`N8N_METRICS`) ficam desligadas de propósito: se ligadas, o `/metrics` ficaria público no domínio do editor. Ative só com o acesso restrito à rede interna.
