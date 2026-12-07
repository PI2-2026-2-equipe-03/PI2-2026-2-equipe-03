# KT — Banco de Dados e Persistência

Banco: PostgreSQL 16 (Docker Compose), único para a API, o Better Auth e os scripts (`DATABASE_URL`). Estado documentado: migrações `001` a `017` aplicadas, 26 tabelas, 3 funções e 3 triggers.

Documentos relacionados: `docs/validacao-recontrucao-banco.md` (B6-03), `docs/backup-restore.md` (B6-04), `docs/kt/infraestrutura.md`, `docs/kt/backend-arquitetura.md`.

## 1. Visão geral

As tabelas se dividem em dois grupos, ligados por `usuario_auth`:

- Produto (21 tabelas): `usuario`, `perfil`, `gestor_arena`, `administrador`, `arena`, `quadra`, `camera`, `replay`, `patrocinador`, `quadra_patrocinador`, `replay_metadado`, `gravacao_log`, `replay_auditoria`, `replay_download_event`, `media_deletion_job`, `manager_request`, `agente`, `usuario_auth`, `auth_login_attempt`, `password_recovery`, `password_recovery_request`.
- Better Auth (5 tabelas, nomes e colunas em camelCase com aspas): `"user"`, `"session"`, `"account"`, `"verification"`, `"rateLimit"`.

Convenções: chaves UUID (`gen_random_uuid()`) nas entidades de negócio e `BIGINT GENERATED ALWAYS AS IDENTITY` em logs e filas; datas em `TIMESTAMPTZ`; nomes em português e snake_case; valores de `status` restritos por `CHECK`; `id_auth` nas tabelas de auditoria é o id do Better Auth (`"user".id`) sem FK, para o histórico sobreviver ao encerramento da conta.

## 2. MER

```mermaid
erDiagram
    perfil ||--o{ usuario : "id_perfil"
    usuario ||--o| gestor_arena : "id_usuario"
    usuario ||--o| administrador : "id_usuario"
    usuario ||--o{ manager_request : "id_usuario"
    usuario ||--o| usuario_auth : "id_usuario"
    auth_user ||--o| usuario_auth : "id_auth"
    auth_user ||--o{ auth_session : "userId"
    auth_user ||--o{ auth_account : "userId"
    auth_user ||--o{ password_recovery : "id_auth"
    gestor_arena ||--o{ arena : "id_gestor"
    gestor_arena ||--o{ patrocinador : "id_gestor"
    arena ||--o{ quadra : "id_arena"
    arena ||--o{ agente : "id_arena"
    quadra ||--o{ camera : "id_quadra"
    quadra ||--o{ replay : "id_quadra"
    quadra ||--o{ quadra_patrocinador : "id_quadra"
    patrocinador ||--o{ quadra_patrocinador : "id_patrocinador"
    replay ||--o| replay_metadado : "id_replay"
    replay ||--o| media_deletion_job : "id_replay"
    replay ||--o{ replay_auditoria : "id_replay"
    replay ||--o{ replay_download_event : "id_replay"
    replay |o--o{ gravacao_log : "id_replay"
    quadra ||--o{ gravacao_log : "id_quadra"
    camera |o--o{ gravacao_log : "id_camera"
    camera |o--o{ replay_metadado : "id_camera"
 
    usuario {
        uuid id_usuario PK
    }
    gestor_arena {
        uuid id_usuario PK
    }
    arena {
        uuid id_arena PK
    }
    quadra {
        uuid id_quadra PK
    }
    replay {
        uuid id_replay PK
    }
    auth_user {
        uuid id PK
    }
    auth_session {
        uuid id PK
    }
    auth_account {
        uuid id PK
    }
```

Relações sem FK (lógicas): `replay_auditoria.id_auth` e `replay_download_event.id_auth` → `"user".id`. Tabelas sem relacionamento: `auth_login_attempt` (chave `email, ip`), `password_recovery_request`, `"verification"`, `"rateLimit"`. `manager_request.analisado_por` também referencia `usuario`.

Regras de exclusão relevantes:

- `arena.id_gestor` → `gestor_arena`: RESTRICT (gestor com arena não é removido).
- `replay_auditoria`, `replay_download_event`, `media_deletion_job` → `replay`: sem ação (NO ACTION). Replay com esses registros não pode ser apagado fisicamente; o fluxo normal só muda o status para `excluido`. Por isso a API bloqueia a exclusão de quadra que tenha replays.
- `replay_metadado.id_camera`, `gravacao_log.id_camera` e `gravacao_log.id_replay`: SET NULL.
- Demais FKs: CASCADE.

## 3. Dicionário de dados

Legenda: PK chave primária, FK chave estrangeira, NN not null, UQ único.

### perfil

| Coluna | Tipo | Restrições | Descrição |
|---|---|---|---|
| id_perfil | SMALLINT | PK | 1 ADM, 2 CLI, 3 USR |
| codigo | CHAR(3) | NN, UQ, CHECK in (ADM, CLI, USR) | Código usado no RBAC |
| nome | VARCHAR(50) | NN | Administrador, Cliente, Usuário |

### usuario

| Coluna | Tipo | Restrições | Descrição |
|---|---|---|---|
| id_usuario | UUID | PK, default gen_random_uuid() | Identidade no produto |
| nome | VARCHAR(150) | NN | Nome; vira "Conta encerrada" no encerramento |
| email | VARCHAR(150) | NN | Unicidade por índice `uq_usuario_email_lower` (lower(email)) |
| senha_hash | VARCHAR(255) | nulo | Legado; credenciais ficam em `"account".password` |
| telefone | VARCHAR(20) | nulo | Unicidade normalizada (só dígitos) por `uq_usuario_telefone_normalizado` |
| id_perfil | SMALLINT | NN, default 3, FK perfil | Perfil de acesso; sincronizado por triggers |
| criado_em | TIMESTAMPTZ | NN, default now() | |
| encerrado_em | TIMESTAMPTZ | nulo | Data do encerramento da conta (`DELETE /me`) |

Índices: `idx_usuario_perfil`, `idx_usuario_encerrado_em` (parcial, não nulo).

### usuario_auth

| Coluna | Tipo | Restrições | Descrição |
|---|---|---|---|
| id_usuario | UUID | NN, UQ, FK usuario CASCADE | |
| id_auth | UUID | NN, UQ, FK "user" CASCADE | |
| criado_em | TIMESTAMPTZ | NN, default now() | |

PK composta `(id_usuario, id_auth)`. Criada automaticamente pela trigger `trg_vincular_novo_usuario_auth`.

### gestor_arena

| Coluna | Tipo | Restrições | Descrição |
|---|---|---|---|
| id_usuario | UUID | PK, FK usuario CASCADE | |
| razao_social | VARCHAR(150) | NN | |
| cpf | CHAR(11) | NN, UQ, CHECK `^[0-9]{11}$` | |
| cnpj | CHAR(14) | UQ, CHECK `^[0-9]{14}$` | Opcional |
| endereco | VARCHAR(255) | NN | Endereço concatenado na aprovação do `manager_request` |
| criado_em | TIMESTAMPTZ | NN, default now() | |

### administrador

| Coluna | Tipo | Restrições | Descrição |
|---|---|---|---|
| id_usuario | UUID | PK, FK usuario CASCADE | |
| criado_em | TIMESTAMPTZ | NN, default now() | |

### manager_request

| Coluna | Tipo | Restrições | Descrição |
|---|---|---|---|
| id | BIGINT | PK, identity | |
| id_usuario | UUID | NN, FK usuario CASCADE | Solicitante |
| cpf | CHAR(11) | NN, CHECK 11 dígitos | |
| cnpj | CHAR(14) | CHECK 14 dígitos | Opcional |
| razao_social | VARCHAR(150) | NN | |
| quantidade_quadra | INTEGER | NN, CHECK > 0 | |
| logradouro | VARCHAR(150) | NN | |
| bairro | VARCHAR(100) | NN | |
| cep | VARCHAR(8) | NN | |
| cidade | VARCHAR(100) | NN | |
| estado | CHAR(2) | NN | |
| status | VARCHAR(10) | NN, default PENDING, CHECK in (PENDING, APPROVED, REJECTED) | |
| criado_em | TIMESTAMPTZ | NN, default now() | |
| analisado_em | TIMESTAMPTZ | nulo | |
| analisado_por | UUID | FK usuario | Administrador que analisou |

Índice único parcial `uq_manager_request_pending_user (id_usuario) WHERE status = 'PENDING'`: no máximo uma solicitação pendente por usuário.

### arena

| Coluna | Tipo | Restrições | Descrição |
|---|---|---|---|
| id_arena | UUID | PK | |
| id_gestor | UUID | NN, FK gestor_arena RESTRICT | |
| nome | VARCHAR(150) | NN | |
| cidade | VARCHAR(100) | NN | |
| endereco | VARCHAR(255) | NN | |
| foto_url | VARCHAR(500) | nulo | |
| codigo_arena | VARCHAR(10) | NN, UQ `uq_arena_codigo`, default gerar_codigo_arena(), CHECK `^ARENA-[2-9A-HJ-NP-Z]{4}$` | Código legível usado pelo agente |
| criado_em | TIMESTAMPTZ | NN, default now() | |

Índices: `idx_arena_cidade`, `idx_arena_gestor`, `idx_arena_nome`.

### quadra

| Coluna | Tipo | Restrições | Descrição |
|---|---|---|---|
| id_quadra | UUID | PK | |
| id_arena | UUID | NN, FK arena CASCADE | |
| nome | VARCHAR(100) | NN | UQ com `id_arena` |
| disponivel | BOOLEAN | NN, default true | Quadra indisponível não gera replay |
| foto_url | VARCHAR(500) | nulo | |

### camera

| Coluna | Tipo | Restrições | Descrição |
|---|---|---|---|
| id_camera | UUID | PK | |
| id_quadra | UUID | NN, FK quadra CASCADE | |
| identificador | VARCHAR(100) | NN | Canal do DVR; UQ com `id_quadra` |
| status | VARCHAR(20) | NN, default ativa, CHECK in (ativa, inativa, manutencao) | |

### replay

| Coluna | Tipo | Restrições | Descrição |
|---|---|---|---|
| id_replay | UUID | PK | |
| id_quadra | UUID | NN, FK quadra CASCADE | |
| arquivo_url | VARCHAR(500) | nulo | Chave do objeto no R2 (ou URL externa legada); NULL após exclusão |
| data_geracao | DATE | NN | Data do clique (America/Fortaleza) |
| hora_geracao | TIME | NN | Hora do clique |
| status | VARCHAR(20) | NN, default pendente, CHECK in (pendente, disponivel, excluido) | |
| criado_em | TIMESTAMPTZ | NN, default now() | Instante do clique |
| expira_em | TIMESTAMPTZ | NN, default now() + 7 dias | Criação pela API usa criado_em + 168 h |
| duracao_segundos | SMALLINT | NN, default 30, CHECK = 30 | RN-02 |
| patrocinadores | JSONB | NN, default `[]` | Snapshot dos patrocinadores no clique |

Índices: `idx_replay_quadra_data (id_quadra, data_geracao, hora_geracao)`, `idx_replay_expira_em (expira_em) WHERE status <> 'excluido'`.

### replay_metadado

| Coluna | Tipo | Restrições | Descrição |
|---|---|---|---|
| id_replay | UUID | PK, FK replay CASCADE | |
| id_camera | UUID | FK camera SET NULL | |
| tamanho_bytes | BIGINT | CHECK > 0 | |
| resolucao | VARCHAR(11) | CHECK `^[0-9]{3,5}x[0-9]{3,5}$` | |
| formato | VARCHAR(10) | NN, default mp4 | |
| codec | VARCHAR(30) | nulo | |
| checksum_sha256 | CHAR(64) | CHECK `^[0-9a-f]{64}$` | |
| criado_em | TIMESTAMPTZ | NN, default now() | |

### gravacao_log

| Coluna | Tipo | Restrições | Descrição |
|---|---|---|---|
| id | BIGINT | PK, identity | |
| id_quadra | UUID | NN, FK quadra CASCADE | |
| id_camera | UUID | FK camera SET NULL | |
| id_replay | UUID | FK replay SET NULL | |
| origem | VARCHAR(10) | NN, default botoeira, CHECK in (botoeira, api) | |
| resultado | VARCHAR(10) | NN, CHECK in (sucesso, falha) | |
| erro_mensagem | TEXT | `chk_log_erro`: obrigatório quando resultado = falha | |
| criado_em | TIMESTAMPTZ | NN, default now() | |

Índices: `idx_gravacao_log_quadra (id_quadra, criado_em DESC)`, `idx_gravacao_log_replay (id_replay) WHERE id_replay IS NOT NULL`.

### replay_auditoria

| Coluna | Tipo | Restrições | Descrição |
|---|---|---|---|
| id | BIGINT | PK, identity | |
| id_replay | UUID | NN, FK replay | |
| id_auth | UUID | NN | Quem excluiu (sem FK) |
| motivo | TEXT | NN, CHECK 3 a 500 caracteres (após trim) | |
| criado_em | TIMESTAMPTZ | NN, default now() | |

Índice `idx_replay_auditoria_replay`. Substitui a antiga `auditoria_exclusao_replay` (removida na 016).

### replay_download_event

| Coluna | Tipo | Restrições | Descrição |
|---|---|---|---|
| id | BIGINT | PK, identity | |
| id_replay | UUID | NN, FK replay | |
| id_auth | UUID | NN | Quem pediu o link (sem FK) |
| criado_em | TIMESTAMPTZ | NN, default now() | |

Alimenta as métricas de acesso. Índice `idx_replay_download_event_replay`.

### media_deletion_job

| Coluna | Tipo | Restrições | Descrição |
|---|---|---|---|
| id_replay | UUID | PK, FK replay | |
| arquivo_url | TEXT | NN | Chave preservada até o R2 confirmar a exclusão |
| motivo | TEXT | NN | Ex.: "Retenção de 168 horas" ou motivo manual |
| criado_em | TIMESTAMPTZ | NN, default now() | |
| concluido_em | TIMESTAMPTZ | nulo | Preenchido após exclusão no storage |
| tentativas | SMALLINT | NN, default 0 | |
| proxima_tentativa_em | TIMESTAMPTZ | nulo | Backoff exponencial, máximo de 24 h |

### patrocinador

| Coluna | Tipo | Restrições | Descrição |
|---|---|---|---|
| id_patrocinador | UUID | PK | |
| id_gestor | UUID | NN, FK gestor_arena CASCADE | |
| nome | VARCHAR(150) | NN | Único por gestor sem diferenciar caixa (`uq_patrocinador_nome_lower`) |
| foto_url | VARCHAR(500) | nulo | Logo |
| duracao | INTEGER | NN, CHECK > 0 | Segundos de exibição (a API limita a 30) |
| valor | NUMERIC(10,2) | NN, CHECK >= 0 | |

### quadra_patrocinador

| Coluna | Tipo | Restrições | Descrição |
|---|---|---|---|
| id_quadra | UUID | PK, FK quadra CASCADE | |
| id_patrocinador | UUID | PK, FK patrocinador CASCADE | |

PK composta. Índice `idx_quadra_patrocinador_patrocinador`.

### agente

| Coluna | Tipo | Restrições | Descrição |
|---|---|---|---|
| id_agente | UUID | PK | |
| id_arena | UUID | NN, FK arena CASCADE | |
| token_hash | CHAR(64) | NN, UQ, CHECK hex 64 | SHA-256 do token; o token nunca é salvo |
| ativo | BOOLEAN | NN, default true | Rotação e revogação desativam, não apagam |
| ultimo_contato_em | TIMESTAMPTZ | nulo | Atualizado a cada chamada autenticada |
| criado_em | TIMESTAMPTZ | NN, default now() | |

Índice `idx_agente_arena`.

### auth_login_attempt

| Coluna | Tipo | Restrições | Descrição |
|---|---|---|---|
| email | TEXT | PK (com ip) | Em minúsculas |
| ip | TEXT | PK (com email) | |
| tentativas_login | SMALLINT | NN, default 0 | Chega a 5 |
| bloqueado_ate | TIMESTAMPTZ | nulo | 15 min após a 5ª falha (RN-03) |

### password_recovery_request

| Coluna | Tipo | Restrições | Descrição |
|---|---|---|---|
| id | BIGINT | PK, identity | |
| email | TEXT | NN | |
| ip | TEXT | NN | |
| criado_em | TIMESTAMPTZ | NN, default now() | Base do limite de 3 envios/e-mail e 20/IP por hora |

Índices por `(email, criado_em)` e `(ip, criado_em)`.

### password_recovery

| Coluna | Tipo | Restrições | Descrição |
|---|---|---|---|
| id | UUID | PK (sem default) | Parte do token enviado ao usuário |
| id_auth | UUID | NN, FK "user" CASCADE | |
| token_hash | TEXT | NN | HMAC-SHA256 do token |
| expires_at | TIMESTAMPTZ | NN, default now() + 10 min | RN-07 |
| attempts | SMALLINT | NN, default 0 | Máximo de 3 |
| used_at | TIMESTAMPTZ | nulo | Uso único |
| criado_em | TIMESTAMPTZ | NN, default now() | |

### "user" (Better Auth)

| Coluna | Tipo | Restrições | Descrição |
|---|---|---|---|
| id | UUID | PK | |
| name | TEXT | NN | |
| email | TEXT | NN, UQ | |
| emailVerified | BOOLEAN | NN | |
| image | TEXT | nulo | |
| createdAt, updatedAt | TIMESTAMPTZ | NN, default CURRENT_TIMESTAMP | |
| phone | TEXT | nulo, índice único parcial `uq_auth_phone` | Campo adicional do cadastro |

### "session" (Better Auth)

`id` UUID PK; `expiresAt` TIMESTAMPTZ NN; `token` TEXT NN UQ; `createdAt` TIMESTAMPTZ NN; `updatedAt` TIMESTAMPTZ NN; `ipAddress` TEXT; `userAgent` TEXT; `userId` UUID NN FK `"user"` CASCADE (índice `session_userId_idx`). A inatividade de 30 min (RN-06) é aplicada pelo `requireAuth` sobre `updatedAt`.

### "account" (Better Auth)

`id` UUID PK; `accountId` TEXT NN; `providerId` TEXT NN (`credential` para e-mail/senha); `userId` UUID NN FK `"user"` CASCADE (índice `account_userId_idx`); `accessToken`, `refreshToken`, `idToken`, `scope` TEXT; `accessTokenExpiresAt`, `refreshTokenExpiresAt` TIMESTAMPTZ; `password` TEXT (hash bcrypt, ou hash legado do Better Auth); `createdAt` TIMESTAMPTZ NN; `updatedAt` TIMESTAMPTZ NN.

### "verification" e "rateLimit" (Better Auth)

`"verification"`: `id` UUID PK; `identifier` TEXT NN (índice); `value` TEXT NN; `expiresAt` TIMESTAMPTZ NN; `createdAt`, `updatedAt` TIMESTAMPTZ NN.
`"rateLimit"`: `id` UUID PK; `key` TEXT NN UQ; `count` INTEGER NN; `lastRequest` BIGINT NN.

### Funções e triggers

| Objeto | Definição | Função |
|---|---|---|
| `gerar_codigo_arena()` | Função SQL (014) | Gera `ARENA-XXXX` com 4 caracteres de um alfabeto de 32 (sem 0, O, 1, I). Usada no DEFAULT de `arena.codigo_arena`; colisão é tratada com nova tentativa na API |
| `vincular_novo_usuario_auth()` + `trg_vincular_novo_usuario_auth` | AFTER INSERT em `"user"` (005, atualizada na 006) | Cria `usuario` (e-mail em minúsculas, telefone) e `usuario_auth` na mesma transação |
| `sincronizar_perfil_usuario()` + `trg_perfil_gestor`, `trg_perfil_admin` | AFTER INSERT em `gestor_arena` e `administrador` (011) | Atualiza `usuario.id_perfil` para 2 (CLI) ou 1 (ADM). Gestor não rebaixa um ADM |

As triggers atuam só em INSERT: ao encerrar a conta, a API zera o perfil (`id_perfil = 3`) explicitamente.

## 4. Histórico de migrações

Arquivos em `src/db/init/`, aplicados em ordem alfabética.

| Arquivo | Conteúdo |
|---|---|
| 001_schema | Tabelas base: usuario, gestor_arena, administrador, arena, quadra, camera, replay, patrocinador, quadra_patrocinador |
| 002_auditoria_exclusao_replay | Auditoria antiga (removida na 016) |
| 003_indices | Índices de arena e e-mail único em minúsculas |
| 004_better_auth_integracao | Tabelas do Better Auth e `usuario_auth` |
| 005_vinculo_auth_atomico | Trigger de criação de `usuario` e vínculo |
| 006_rotas_reais | `phone`, duração e patrocinadores do replay, `replay_auditoria`, `auth_login_attempt`, `replay_download_event`, índices únicos |
| 007_recuperacao_senha | `password_recovery_request`, `password_recovery` |
| 008_retencao_midias | `media_deletion_job` |
| 009_manager_requests | `manager_request` |
| 010_retry_exclusao_midias | `tentativas`, `proxima_tentativa_em` |
| 011_perfis_acesso | `perfil`, `usuario.id_perfil`, triggers de sincronização |
| 012_metadados_e_log_gravacao | `replay_metadado`, `gravacao_log` |
| 013_agente | `agente` |
| 014_codigo_arena | `codigo_arena` e `gerar_codigo_arena()` |
| 015_foto_quadra | `quadra.foto_url` |
| 016_refatoracao_modelo_dados | Remove `auditoria_exclusao_replay`, colunas de bloqueio de `usuario` e `"user"`, constraints de unicidade substituídas por índices; cria `idx_arena_nome` |
| 017_encerramento_conta | `usuario.encerrado_em` e `senha_hash` nulo |

## 5. Como criar uma nova migração

Não há tabela de controle de versões: o Postgres só executa os arquivos quando o volume está vazio (`docker-init.sh`, com `ON_ERROR_STOP=1`). Bancos existentes recebem a migração manualmente, uma única vez.

1. Crie `src/db/init/018_descricao_curta.sql` (próximo número, 3 dígitos, snake_case). A ordem alfabética define a ordem de execução.
2. Escreva o arquivo dentro de `BEGIN; ... COMMIT;`, com comentário de uma linha explicando o motivo. Prefira `IF NOT EXISTS`/`IF EXISTS` quando possível.
3. Nunca edite uma migração já aplicada em algum ambiente; corrija com uma nova.
4. Se a alteração afetar o seed, ajuste `src/db/seed/seed.sql` e `src/scripts/seed.ts` no mesmo PR: o `seed.sql` roda logo após as migrações e uma falha interrompe a inicialização.

Exemplo:

```sql
-- 018: observação do replay
BEGIN;
ALTER TABLE replay ADD COLUMN IF NOT EXISTS observacao VARCHAR(255);
COMMIT;
```

Validação do zero (ambiente descartável; `-v` apaga os dados):

```bash
docker compose down -v
docker compose up -d --build
docker compose logs db | grep -E "docker-init|ERROR"
docker compose ps
```

Esperado: uma linha `docker-init: aplicando /migrations/0NN_*.sql` por arquivo, mais `/seed/seed.sql`, nenhuma linha `ERROR` e `db` healthy. Em seguida rode `src/db/tests/integridade.sql` (procedimento em `docs/validacao-recontrucao-banco.md`, seção 4) e adicione ali os testes de qualquer nova constraint.

Aplicação em banco existente (faça backup antes, ver seção 7):

```bash
docker compose exec -T db sh -c 'psql -v ON_ERROR_STOP=1 -U "$POSTGRES_USER" -d "$POSTGRES_DB"' < src/db/init/018_descricao_curta.sql
```

Fora do Docker: `psql "$DATABASE_URL" -v ON_ERROR_STOP=1 -f src/db/init/018_descricao_curta.sql`.

Ao concluir, atualize este documento (dicionário e MER), os totais esperados em `docs/validacao-recontrucao-banco.md` (tabelas, contagens, nº de migrações) e registre na issue em quais ambientes a migração foi aplicada. Índices únicos novos falham se os dados existentes violarem a regra: trate os dados antes.

## 6. Seed

Existem dois mecanismos, ambos só para desenvolvimento. Nunca execute em produção: criam usuários com senhas conhecidas. O Compose de produção não monta `/seed` nem tem o serviço `seed`.

Seed SQL (`src/db/seed/seed.sql`): dados sintéticos de 20 usuários (10 gestores e 10 administradores, sem login e sem `usuario_auth`), arenas, quadras, câmeras, replays e patrocinadores, com `ON CONFLICT DO NOTHING`. É aplicado automaticamente após as migrações, apenas em volume novo.

Seed de demonstração (`src/scripts/seed.ts`): cria 5 usuários reais de login (`adm@`, `cli@`, `gestor2@`, `usr@`, `atleta@` em `tagravado.test`; senhas no próprio script), 6 arenas, 18 quadras, câmeras, patrocinadores e 14 replays por quadra disponível, com datas relativas a agora (retenção de 168 h). É idempotente: recria os replays, downloads, auditorias, jobs e logs das quadras de demonstração. Rode de novo perto de uma apresentação, pois os replays expiram em 7 dias, e os do dia só são gerados para horários já passados.

Execução:

```bash
docker compose run --rm seed        # no Docker (também roda sozinho no `up` de dev)
npm run db:seed                     # no host; exige DATABASE_URL
```

Resultado esperado no log: `Seed concluído: 5 usuários, 6 arenas, 18 quadras, N replays disponíveis`. Totais esperados após `seed.sql` + `seed.ts`: usuario 25, gestor_arena 12, administrador 11, arena 17, quadra 29, camera 34, patrocinador 16, perfil 3.

`src/db/tests/massa.sql` (20 mil arenas) e `explain.sql` servem apenas para testar índices e não fazem parte da reconstrução.

## 7. Backup e restauração

Escopo: apenas o banco (schema, dados, índices, constraints, triggers, funções, tabelas do Better Auth). Vídeos e imagens do Cloudflare R2 não entram; como os vídeos expiram em 7 dias, replays restaurados cujo objeto já foi removido ficam sem arquivo. O dump contém dados pessoais e hashes de senha: não versione nem anexe a issues.

Backup (raiz do projeto, stack no ar):

```bash
bash scripts/backup.sh
ls -l backups/
tail -n 3 backups/backup-*.sql   # deve terminar com "PostgreSQL database dump complete"
```

O script roda `pg_dump --format=plain --no-owner --no-privileges` no container `db`, grava em arquivo temporário e só renomeia para `backups/backup-<UTC>-<pid>.sql` se não estiver vazio. `backups/` é ignorado pelo git.

Restauração em ambiente limpo (nunca sobre o banco em uso):

```bash
docker run -d --name repeteco-db-restore \
  -e POSTGRES_USER=restore -e POSTGRES_PASSWORD=restore -e POSTGRES_DB=restore \
  postgres:16-alpine
until docker exec repeteco-db-restore pg_isready -h 127.0.0.1 -U restore -d restore; do sleep 1; done
bash scripts/restore.sh backups/<arquivo>.sql repeteco-db-restore restore restore
```

Argumentos do `restore.sh`: arquivo, container, usuário, banco. Ele recusa arquivo vazio, container de produção/dev e banco de destino que já tenha tabelas; aplica o dump com `ON_ERROR_STOP=1` e `--single-transaction` (tudo ou nada).

Validação (critério: `diff` sem saída):

```bash
docker compose exec -T db sh -c 'psql -U "$POSTGRES_USER" -d "$POSTGRES_DB" -At' < scripts/contagem.sql > origem.txt
docker exec -i repeteco-db-restore psql -U restore -d restore -At < scripts/contagem.sql > restaurado.txt
diff origem.txt restaurado.txt && echo IDENTICO
```

`contagem.sql` compara linhas por tabela, índices, constraints e triggers. Para resultado determinístico, pare o backend durante o teste (`docker compose stop backend`), pois sessões e rate limit gravam no banco.

Execução automatizada (backup, restauração, comparação e testes negativos, com evidências em `docs/testes/evidencias/b6-04/`):

```bash
docker compose up -d db
bash scripts/testar-backup-restore.sh
```

Limpeza: `docker rm -f repeteco-db-restore`. Não use `docker compose down -v` fora de ambientes descartáveis.

Rotina recomendada: backup diário (`0 3 * * * cd /caminho/projeto && bash scripts/backup.sh`), retenção dos 7 mais recentes (`ls -1t backups/backup-*.sql | tail -n +8 | xargs -r rm --`), cópia fora do servidor após cada backup, backup antes de toda migração e novo teste de restauração a cada mudança relevante de schema. Não há agendamento automático configurado. O formato `plain` só restaura por `psql`, sem restauração seletiva de tabelas.

## 8. Pontos de atenção

- Não há controle de versão das migrações no banco; o registro de onde cada uma foi aplicada fica nas issues.
- `usuario.senha_hash` é legado e fica nulo para contas criadas via Better Auth.
- A conta encerrada mantém a linha em `usuario` (anonimizada, com `encerrado_em`), enquanto `"user"`, `"session"` e `"account"` são removidos.
- `docs/rotina-backup-restore.md` usa nomes de container (`tagravado-db`, `tagravado-restore-teste`) diferentes dos do Compose atual (`repeteco-db`, `repeteco-db-dev`); este documento e `docs/backup-restore.md` seguem os nomes atuais.
- `docs/validacao-recontrucao-banco.md` cita as migrações 001 a 016; com a 017 passam a ser 17 arquivos.