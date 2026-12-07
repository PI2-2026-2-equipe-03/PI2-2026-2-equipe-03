# Transferência de Conhecimento (KT) - Garantia da Qualidade (QA)
**Sistema Repeteco - Plataforma de Captura e Gestão de Replays Esportivos**  
*Documentação Técnica e Guia Operacional de Testes (Sprint 6 / Marco Final)*

---

## 1. Visão Geral e Estratégia de Qualidade

A estratégia de Garantia da Qualidade (QA) do projeto **Repeteco** foi concebida para assegurar que cada funcionalidade desenvolvida no ecossistema (Backend Fastify, Banco PostgreSQL e Frontend Web/Mobile) esteja alinhada aos Requisitos Funcionais, Requisitos Não Funcionais e Regras de Negócio estabelecidos no Projeto Integrador II. A arquitetura de testes cobre desde a validação de regras de permissão (RBAC) e integridade de dados até o comportamento da aplicação em ambiente containerizado limpo.

O plano de testes é estruturado em três níveis complementares de verificação:
* **Testes de Integração e Regras de Negócio de API**: Executados via Vitest/Jest diretamente contra os endpoints HTTP do servidor Fastify, utilizando credenciais sintéticas fornecidas pelo script de *seed*.
* **Testes End-to-End (E2E) e Interface**: Focados na navegação e nos fluxos do atleta e do gestor de arena, simulando chamadas de tela e comportamentos de sessão.
* **Validação em Máquina Limpa**: Execução autônoma de suítes de regressão em contêineres Docker, garantindo que o ambiente possa ser reconstruído do zero sem resíduos de dados passados.

---

## 2. Matriz de Cobertura e Estrutura das Suítes

A organização dos testes divide-se em suítes funcionais e suítes de regras de negócio. Cada suíte agrupa um conjunto coerente de cenários com o objetivo de facilitar a execução modular e a rápida identificação de falhas em ambiente de integração contínua.

### Mapeamento das Suítes de Teste Funcionais

As suítes funcionais cobrem os ciclos operacionais do usuário comum e das áreas administrativas da plataforma:

| Código da Suíte | Nome da Suíte | Requisitos Cobertos | Descrição Operacional |
| :--- | :--- | :--- | :--- |
| **ST-01** | Gestão de Acesso e Contas | RF-01, RF-02, RNF-04 | Cadastro de atletas, autenticação via e-mail e senha, emissão de sessão Better Auth e verificação de perfil no endpoint `/me`. |
| **ST-02** | Captura e Processamento de Replay | RF-05, RF-09, RN-02 | Acionamento da gravação de replay de 30 segundos, vinculação de metadados da quadra, data, horário e patrocinadores ativos. |
| **ST-03** | Consulta, Download e Manutenção | RF-06, RF-08, RN-01, RNF-03 | Busca por filtros (cidade, quadra, data), verificação do tempo de download do arquivo MP4 (<10s) e validação de expiração. |
| **ST-04** | Gestão e Perfil de Gestor | RF-12, RF-13 | Solicitação de perfil de gestor de arena, bloqueio de duplicidades e fluxo de aprovação ou indeferimento pelo Administrador. |
| **ST-05** | Dashboards e Métricas | RF-03, RF-04 | Exibição do painel de métricas globais para Administrador e painel isolado por arena para Gestor de Quadra. |
| **ST-06** | Gestão de Câmeras e Quadras | RF-14, RF-15, RF-16, RF-17 | Cadastro e exclusão de quadras e câmeras na arena pelo Gestor responsável. |

### Mapeamento das Suítes de Regras de Negócio (RN)

As regras de negócio definem os limites de segurança, retenção de dados e políticas operacionais do sistema:

| Código da Suíte | Regra de Negócio | Requisito Relacionado | Comportamento Esperado |
| :--- | :--- | :--- | :--- |
| **ST-RN-01** | **RN-01** (Retenção de 7 Dias) | RF-08, RNF-03 | Replays criados há mais de 168 horas (7 dias) ficam indisponíveis para consulta/download e têm suas mídias excluídas. |
| **ST-RN-02** | **RN-02** (Buffer de 30 Segundos) | RF-05, RF-09 | A gravação é fixada em exatamente 30 segundos e bloqueia reacionamentos em menos de 30s. |
| **ST-RN-03** | **RN-03** (Bloqueio de Login) | RF-02, RNF-04 | Bloqueia temporariamente o login por 15 minutos (retornando HTTP 429) após 5 tentativas incorretas consecutivas. |
| **ST-RN-04** | **RN-04** (Exclusão Manual Restrita) | RF-10 | Apenas o Gestor dono da quadra ou o Administrador pode excluir mídias ativas, registrando o motivo em auditoria. |
| **ST-RN-05** | **RN-05** (Patrocinadores em Replays) | RF-07, RF-09 | Mídias e respostas JSON de replays vinculam automaticamente os patrocinadores cadastrados para aquela quadra. |
| **ST-RN-06** | **RN-06** (Duração da Sessão) | RF-02 | Sessão de acesso expira após 30 minutos de inatividade (1800 segundos), exigindo novo login. |
| **ST-RN-07** | **RN-07** (Recuperação de Senha) | RF-11 | Validade de 10 minutos para token de recuperação, com resposta genérica para evitar enumeração de e-mails. |

---

## 3. Guia de Execução dos Testes Manuais

A execução manual é recomendada para homologação de usabilidade e verificação visual em dispositivos móveis e navegadores desktop antes das entregas oficiais.

### Passos para Validação Manual

1. **Acessar a Aplicação**: Abra o navegador na URL da aplicação (`http://localhost:5173` ou ambiente de demonstração).
2. **Testar o Fluxo de Atleta (`ST-01` e `ST-03`)**:
   * Navegue até a tela `/cadastro`, preencha os dados e confirme a criação da conta.
   * Realize o login com as credenciais cadastradas e verifique o direcionamento para a tela inicial.
   * Selecione uma cidade, escolha uma arena e acesse os replays disponíveis para visualização ou download.
3. **Testar o Fluxo de Gestor de Arena (`ST-02`, `ST-04` e `ST-06`)**:
   * Faça login com a conta de gestor padrão (`cli@tagravado.test` / `Cli@Tagravado2026`).
   * Acessar o Dashboard do Gestor (`/manager/metrics`) e confirme se apenas as métricas das quadras vinculadas são exibidas.
   * Cadastre um novo patrocinador na rota de gestão de patrocinadores e confirme o vínculo com a quadra.
   * Tente acessar a rota de métricas globais (`/admin/metrics`) e confirme a exibição da tela ou mensagem de acesso negado (HTTP 403).

---

## 4. Guia de Execução dos Testes Automatizados

A suíte de testes automatizados do backend utiliza o **Vitest** como motor principal de execução. Os testes realizam requisições HTTP reais contra a API, simulando o comportamento de clientes e mantendo a sessão através de cookies e tokens Bearer.

### Estrutura dos Arquivos de Teste Automatizado

Os testes estão localizados na pasta `tests/` do projeto backend:
* **`tests/testesEssenciais.test.js`**: Cobre os fluxos essenciais do sistema (`ST-01` a `ST-04`), incluindo cadastro, login, acionamento de replay e solicitações de gestor.
* **`tests/testesRegrasNegocio.test.js`**: Cobre as regras de negócio operacionais e de segurança (`RN-01` a `RN-10`), focando em validações de RBAC, bloqueio por força bruta e retenção de 7 dias.
* **`tests/fluxo-atleta.test.js`**: Teste de integração sequencial simulando a jornada completa de um atleta logado.
* **`tests/fluxo-gestor.test.js`**: Teste de integração sequencial simulando as operações diárias de um gestor de arena.

### Comandos de Execução dos Testes

Para executar a suíte de testes no ambiente local ou de integração:

```bash
# Executar suíte de Regras de Negócio e Permissões (RBAC)
npm run test:rn

# Executar suíte de Testes Essenciais
npm run test:es

# Executar suíte de Testes Não-Essenciais (Marcados como Importante ou outros)
npm run test:n-es

# Executar fluxos ponta a ponta (E2E Backend)
npm run test:fluxo-atleta
npm run test:fluxo-gestor

# Executar toda a suíte de testes automatizados
npm run test:all
```

---

## 5. Procedimento de Regressão em Máquina Limpa

A validação em máquina limpa consiste em subir toda a infraestrutura e executar as suítes de teste a partir de um clone novo do repositório, garantindo que o sistema não dependa de configurações preexistentes na máquina do desenvolvedor.

### Roteiro de Execução do Zero (Docker)

1. **Clonar o Repositório**:
   ```bash
   git clone https://github.com/PI2-2026-2-equipe-03/pi2-backend.git
   cd pi2-backend
   npm install
   ```

2. **Configurar as Variáveis de Ambiente**:
   Crie o arquivo `.env.test` copiando o modelo de exemplo:
   ```bash
   cp .env.example .env
   ```
   *Certifique-se de que `NODE_ENV=development`, `CORS_ORIGINS` e `TRUSTED_ORIGINS` contenham `http://localhost:5173,http://localhost:3000` e que `CRON_SECRET` esteja preenchido.*

3. **Subir os Containers e Limpar Volumes Antigos**:
   ```bash
   docker compose down -v
   docker compose up -d --build
   ```

4. **Executar as Migrações e Povoar a Base Sintética (Seed)**:
   ```bash
   npm run db:seed
   ```
   *O script de seed insere no PostgreSQL as contas padrão para os testes (`adm@tagravado.test`, `cli@tagravado.test`, `usr@tagravado.test`), além de 10 arenas, 10 quadras, câmeras e replays com datas relativas (`CURRENT_DATE - 8` para testes de expiração).*

5. **Disparar a Regressão Automática Completa**:
   ```bash
   npm run test:all
   ```

---

## 6. Gestão de Defeitos e Padronização de Evidências

Durante o ciclo de vida do projeto, qualquer divergência entre o resultado esperado de um caso de teste e o comportamento obtido gera a abertura de uma *Issue* de defeito no repositório GitHub.

### Padronização de Evidências de Teste

Toda falha observada em teste manual ou automatizado deve possuir um registro fotográfico ou de log armazenado no repositório no caminho:
`/docs/testes/evidencias/CT-XXX-En.png`

Onde:
* **`CT-XXX`**: Representa o identificador único do caso de teste (ex.: `CT-001`, `CT-RN-003`).
* **`En`**: Representa o número da evidência sequencial (ex.: `E1`, `E2`).

### Estrutura para Registro de Issue no GitHub

Ao cadastrar uma *Issue* de defeito, utilize o seguinte modelo:
* **Título**: `[BUG] <Descrição sucinta da falha>`
* **Rótulos (Labels)**: `bug`, mais a etiqueta do requisito afetado (ex.: `RF-02`, `RN-03`).
* **Conteúdo**:
  1. **Descrição da Falha**: Resumo do problema observado.
  2. **Passos para Reproduzir**: Lista numerada de ações executadas.
  3. **Resultado Esperado**: O comportamento conforme especificação.
  4. **Resultado Obtido**: O comportamento incorreto ou código de erro HTTP (ex.: HTTP 404/500).
  5. **Anexo de Evidência**: Link para a imagem na pasta `/docs/testes/evidencias/` ou log do terminal.

---

## 7. Manutenção de Suítes e Extensão do Projeto

Para futuros mantenedores do projeto **Repeteco**, a adição de novos casos de teste deve seguir as seguintes diretrizes:
* **Manter Isolamento com Usuários Descartáveis**: Para testes que envolvam fluxos de alteração de senha ou bloqueio por tentativas de login, utilize sempre a função `criarUsuarioDescartavel()` para evitar invalidar as contas sintéticas do *seed* principal (`adm@tagravado.test`, `cli@tagravado.test`, `usr@tagravado.test`).
* **Garantir Headers de Origem (CORS)**: Em todas as chamadas HTTP dos testes, certifique-se de enviar os cabeçalhos `Origin: http://localhost:5173` e `Referer: http://localhost:5173/` para atender aos requisitos de segurança do middleware do Better Auth.
* **Preservar a Limpeza no Teardown**: Sempre registre recursos criados dinamicamente nos testes em arrays de acompanhamento e execute a exclusão manual no bloco `afterAll()` utilizando credenciais administrativas.
