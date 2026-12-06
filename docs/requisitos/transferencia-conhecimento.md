# Documento de Transferência de Conhecimento: Plataforma de Replays Esportivos (Repeteco / TaGravado)

A transição técnica e operacional de um sistema de software exige mais do que o repasse de código-fonte: requer clareza sobre o que foi especificado, quais políticas governam o comportamento da aplicação em produção, quem pode executar cada ação e onde residem as lacunas documentais que demandam validação. Este documento consolida a base de conhecimento da plataforma de replays esportivos referenciada nos artefatos do projeto sob dois nomes distintos — **Repeteco** (conforme o `README.md` e a matriz de rotas) e **TaGravado** (conforme a especificação de perfis e a matriz de rastreabilidade multidimensional, datada de 18/10/2026 em sua versão 0.1). Ao longo das seções a seguir, o conteúdo é organizado em quatro blocos complementares: o escopo funcional e não funcional entregue com suas fronteiras de fase, o conjunto de regras de negócio ativas, a matriz de permissões e rotas por perfil de usuário, e o glossário técnico e de domínio.

---

## 1. Escopo Entregue e Fronteiras do Projeto

### 1.1 Como a Solução Se Divide Entre Captura de Replays (Fase 1) e Reserva de Horários (Fase 2)

A documentação do projeto estrutura a plataforma em duas fases evolutivas, sendo o escopo especificado até o momento integralmente concentrado na **Fase 1**, voltada à captura automatizada, processamento, exibição com marca de patrocinadores e download de lances esportivos de 30 segundos. Conforme registrado na matriz de rastreabilidade multidimensional, a **Fase 2**, destinada ao módulo de **Reserva de Horários**, não possui nenhum Requisito Funcional (RF) especificado, servindo como fronteira explícita entre o escopo entregue e a expansão futura — sendo que a própria continuidade do projeto pós-semestre ainda consta como item em estudo.

Os objetivos gerais e específicos levantados na matriz de rastreabilidade indicam que a solução prevê uma aplicação web conteinerizada com deploy simplificado via Docker, sustentada por um banco de dados relacional para armazenamento de metadados e logs de auditoria, além de protótipo de alta fidelidade no Figma e governança de versionamento via Git. O inventário listado no `README.md` (sob a estrutura de repositório `PI-2026-2-equipe-3/docs/`) registra oito artefatos documentais, incluindo o plano de projeto (`plano-de-projeto.md`) e a entrevista com o cliente (`entrevista-proj-integrador.md`), que complementam o conjunto de requisitos, regras de negócio, perfis e matrizes aqui consolidados. Contudo, enquanto o levantamento de requisitos funcionais e não funcionais foi concluído na Sprint 1, itens de infraestrutura e hardware — especificamente a instalação física de botoeiras, fiação e microcontroladores nas arenas, bem como requisitos de deploy em contêineres — permanecem sem especificação técnica detalhada nos artefatos de requisitos.

### 1.2 Catálogo de Requisitos Funcionais: Da Especificação Base (RF-01 a RF-12) à Expansão de Infraestrutura (RF-13 a RF-17)

Embora a matriz de rastreabilidade (versão 0.1) consolide **12 Requisitos Funcionais (`RF-01` a `RF-12`)** distribuídos em **33 cenários Gherkin**, o arquivo `requisitos_funcionais_gherkin.md` apresenta **17 Requisitos Funcionais (`RF-01` a `RF-17`)**, incorporando cinco requisitos adicionais voltados à confirmação de gestores (`RF-13`), gestão de câmeras (`RF-14` e `RF-15`) e gestão de quadras (`RF-16` e `RF-17`). Essa distinção é crítica para a equipe receptora: os requisitos `RF-13` a `RF-17` preenchem na prática lacunas que a matriz de rastreabilidade havia sinalizado como descobertas, especialmente no cadastro de quadras pelo Cliente.

Para facilitar a leitura arquitetural, os 17 requisitos agrupam-se em quatro fluxos principais. O primeiro cobre **identidade, acesso e governança de contas** (`RF-01`, `RF-02`, `RF-11`, `RF-12` e `RF-13`), garantindo o cadastro único de atletas, autenticação, recuperação de senha por e-mail ou SMS e o fluxo de solicitação e aprovação para que um usuário comum se torne Cliente (gestor de quadra). O segundo fluxo abrange o **núcleo de captura e ciclo de vida dos replays** (`RF-05`, `RF-06`, `RF-08`, `RF-09` e `RF-10`), conectando o acionamento do botão físico ou virtual na arena à gravação dos últimos 30 segundos, associação automática de metadados, busca hierárquica para download, expiração automática em 7 dias e exclusão manual auditada. O terceiro fluxo trata da **gestão de ativos e monetização da arena** (`RF-07`, `RF-14`, `RF-15`, `RF-16` e `RF-17`), permitindo ao Cliente gerenciar quadras, câmeras e patrocinadores com marca d'água. Por fim, o quarto fluxo entrega **visibilidade analítica** por meio de dashboards de métricas para Administradores (`RF-03`) e Clientes (`RF-04`).

A tabela abaixo consolida todos os requisitos funcionais documentados, suas prioridades, atores declarados e comportamentos-chave validados em Gherkin.

| ID | Requisito Funcional | Prioridade | Ator(es) Declarado(s) | Comportamento Principal e Critérios em Gherkin |
| :--- | :--- | :--- | :--- | :--- |
| **RF-01** | Cadastro de usuário | Essencial | Usuário (Visitante na prática) | Permite criar conta com nome completo, telefone, e-mail e senha (`"Conta cadastrada com sucesso"`); valida campos obrigatórios e impede duplicidade de e-mail e de CPF (exibe `"CPF já cadastrado"`). |
| **RF-02** | Login de usuário | Essencial | Usuário | Autentica por e-mail e senha e redireciona à área principal; rejeita credenciais inválidas ou campos vazios. |
| **RF-03** | Métricas para o administrador | Importante | Administrador | Exibe dashboard global de uso após login; caso não existam dados, exibe `"Ainda não há dados para exibir"` sem valores zerados ou inconsistentes. |
| **RF-04** | Métricas para o cliente | Importante | Cliente | Exibe dashboard de uso restrito ao perfil do Cliente; quando sem dados, exibe `"Ainda não há dados para exibir"` sem valores zerados. |
| **RF-05** | Gravar vídeo | Essencial | Usuário (jogador) | Armazena os últimos 30 segundos da câmera quando o botão na arena é pressionado e segurado por 2 segundos; não grava se a câmera estiver com defeito ou se o botão for solto imediatamente. |
| **RF-06** | Baixar vídeo | Essencial | Usuário | Usuário logado filtra por cidade, arena/quadra e horário para visualizar ou baixar o vídeo; trata `"cidade não encontrada"`, `"arena não encontrada"` e `"Horário sem vídeos gravados"`. |
| **RF-07** | Cadastrar patrocinadores | Importante | Cliente | Cadastra patrocinador (nome, foto/logo, duração, valor) e vincula à(s) quadra(s) para aplicação automática de marca d'água nos novos replays. |
| **RF-08** | Tempo de disponibilidade dos vídeos | Importante | Sistema | Rotina automática (cronjob) exclui do storage vídeos com mais de 7 dias e marca o registro como expirado, removendo-o das buscas. |
| **RF-09** | Associar informações ao replay | Essencial | Sistema | Grava automaticamente metadados no banco (como `cidade: "Crateús"`, `quadra: "Quadra 2"`, `data_hora: "2026-09-24 19:30:00"`, `patrocinador id: 5`); em caso de falha, mantém o replay pendente para nova tentativa. |
| **RF-10** | Exclusão de vídeos | Desejável | Cliente e Administrador | Permite remoção manual imediata de um vídeo específico informando o motivo (ex.: `"Solicitação do usuário"`), gerando log de auditoria. |
| **RF-11** | Solicitação de recuperação de senha | Importante | Usuário | Envia código de verificação por e-mail ou SMS; valida código, exige digitação da nova senha duas vezes e aplica critérios mínimos de segurança; retorna `"Não encontramos uma conta com esses dados"` se inexistente. |
| **RF-12** | Solicitação de cadastro como gestor de quadra | Essencial | Cliente e Administradores | Usuário solicita perfil de gestor; fica pendente até avaliação; administrador pode aprovar, reprovar (se não for dono de quadra) ou indeferir para correção e reenvio de dados. |
| **RF-13** | Confirmação de cadastro como gestor de quadra | Não informada | Cliente e Administradores | Complementa o `RF-12`: aprovação converte o usuário comum para o perfil Cliente; reprovação retorna a mensagem `"Solicitação Reprovada"`. |
| **RF-14** | Cadastro câmeras | Não informada | Cliente | Dono de quadra cadastra câmera em sua arena na tela Câmeras; exibe `"Câmera Cadastrada"` ou `"Câmera não Cadastrada"` se dados estiverem incompletos. |
| **RF-15** | Excluir câmeras | Não informada | Cliente | Dono de quadra exclui câmera na tela Câmeras (`"Câmera Excluída"`); se não houver câmeras cadastradas, permanece/retorna à tela Câmeras. |
| **RF-16** | Cadastrar Quadras | Não informada | Cliente | Dono de quadra cadastra quadra em sua arena (`"Quadra Cadastrada"` ou `"Quadra não Cadastrada"` se faltar informação). |
| **RF-17** | Excluir quadra | Não informada | Cliente | Dono de quadra exclui quadra (`"quadra Excluída"`); se não houver quadras cadastradas, retorna à tela quadra. |

### 1.3 Requisitos Não Funcionais e Métricas de Aceite (RNF-01 a RNF-05)

O comportamento transversal da interface web, desempenho, segurança e usabilidade é regido por cinco Requisitos Não Funcionais (`RNF-01` a `RNF-05`). Eles estabelecem parâmetros mensuráveis que incidem sobre praticamente todas as telas autenticadas e fluxos de consulta, com destaque para o tempo máximo de download no `RF-06` e o controle de concorrência e tentativas de login no `RF-02`.

| ID | Requisito Não Funcional | Descrição | Métrica de Aceite |
| :--- | :--- | :--- | :--- |
| **RNF-01** | Tema escuro e tema claro | Alternância entre os temas claro e escuro por usuários e administradores. | A troca de tema deve funcionar e ser aplicada a 100% das telas disponíveis do sistema. |
| **RNF-02** | Responsividade | Adaptação da interface a diferentes formatos de tela. | Adaptação correta às resoluções de mobile, tablet e desktop sem perda das funcionalidades principais. |
| **RNF-03** | Tempo de resposta | Agilidade na navegação e na entrega dos arquivos de vídeo. | Resposta das telas em menos de **2 segundos** e conclusão do download de vídeos em menos de **10 segundos** em condições normais. |
| **RNF-04** | Segurança de acesso | Controle de tentativas de login e suporte a acessos simultâneos. | Máximo de **5 tentativas de login** antes do bloqueio temporário; suporte a até **20 usuários simultâneos** sem degradação perceptível de desempenho. |
| **RNF-05** | Usabilidade | Interface intuitiva que dispense treinamento prévio para tarefas centrais. | Pelo menos **80% dos usuários** em teste de usabilidade devem realizar as principais tarefas sem auxílio; mensagens de erro devem ser claras e orientar a correção. |

### 1.4 Lacunas de Rastreabilidade e Pontos de Atenção na Transição

A análise cruzada realizada na matriz de rastreabilidade revela lacunas importantes que a equipe receptora precisa endereçar antes de considerar a especificação fechada para evolução:

*   **Baixa rastreabilidade bilateral entre requisitos e regras:** Entre os 12 requisitos mapeados na matriz, apenas **3 vínculos RF↔RN são bilaterais** (`RF-07/RN-05`, `RF-08/RN-01` e `RF-10/RN-04`). Além disso, `RN-01` referencia o `RNF-03` como métrica de armazenamento e desempenho, embora o `RNF-03` trate exclusivamente de tempo de resposta e download (sem métricas de armazenamento), e as regras de segurança de credenciais (`RN-07` e `RN-10`) não possuem nenhum RNF correspondente.
*   **Edição do próprio perfil sem requisito funcional:** O documento `perfis-de-usuario.md` atribui ao Usuário a permissão de visualizar e editar o próprio perfil, mas não existe nenhum RF ou cenário Gherkin especificando essa tela e suas validações.
*   **Alteração de senha com sessão ativa ausente:** Os perfis de acesso preveem "recuperação ou alteração de senha", porém o `RF-11` cobre apenas o fluxo de recuperação via código por e-mail ou SMS a partir da tela de login, sem contemplar a troca de senha dentro da conta já autenticada.
*   **Métricas de dashboard indefinidas:** Tanto o `RF-03` (Administrador) quanto o `RF-04` (Cliente) exigem a exibição de métricas estratégicas de uso, mas nenhum artefato define quais indicadores compõem esses painéis nem os vincula a regras de negócio.
*   **Latência de processamento do replay não especificada:** Embora o `RNF-03` limite o download a menos de 10 segundos, nenhum RNF define o tempo máximo tolerado entre o acionamento do botão na quadra (`RF-05`) e a disponibilização do vídeo processado na galeria (`RF-06`).
*   **Ausência de modelo de dados e requisitos de implantação:** O banco de dados relacional e o deploy em Docker constam nos objetivos do plano de projeto, mas carecem de diagramas de entidades ou requisitos não funcionais de infraestrutura, assim como a instalação física de botoeiras e microcontroladores.

---

## 2. Regras de Negócio Ativas e Políticas Operacionais

As Regras de Negócio (`RN-01` a `RN-10`) definem as restrições inegociáveis que governam o funcionamento do sistema. Para fins de transferência de conhecimento, elas estão organizadas abaixo segundo o domínio operacional que regulam, preservando os parâmetros exatos de tempo, limite e auditoria definidos em `regras-de-negocio.md`.

### 2.1 Captura, Metadados, Patrocínio e Retenção de Mídia (RN-01, RN-02, RN-04, RN-05)

O ciclo de vida do replay inicia-se na borda (câmera da quadra) e termina na limpeza automática ou manual do armazenamento. Todo o fluxo obedece a parâmetros rígidos de duração, identificação visual e governança de exclusão:

1.  **Janela Fixa e Buffer Circular de 30 Segundos (`RN-02`):** As câmeras das quadras devem manter em memória um buffer circular contínuo dos últimos **30 segundos** de gravação. Ao receber o sinal de captura (botão físico ou virtual pressionado por 2 segundos, conforme `RF-05`), o buffer é empacotado, associado à quadra e ao horário (`RF-09`) e enviado para processamento. Usuários comuns não podem solicitar gravações avulsas com duração menor ou maior que 30 segundos.
2.  **Vinculação Obrigatória de Patrocinador (`RN-05`):** Todo vídeo disponibilizado para visualização e download deve exibir a marca d'água ou vinheta do patrocinador ativo vinculado à respectiva quadra no momento do processamento (`RF-07`, `RF-09`). Caso haja múltiplos patrocinadores ativos na mesma quadra, o sistema deve alterná-los em rodízio (*round-robin*) ou exibir a marca principal configurada pelo Cliente; na ausência de patrocinador cadastrado, aplica-se a marca padrão da plataforma ou da quadra.
3.  **Retenção e Exclusão Automática em 7 Dias (`RN-01`):** Cada vídeo possui vida útil máxima de **7 dias corridos (168 horas)** a contar da data e hora exatas de sua geração (`data_criacao`). Uma rotina automática diária (*cronjob*) verifica os registros que ultrapassaram 7 dias, remove o arquivo do armazenamento (storage/S3) e atualiza o status no banco para `EXPIRADO` (ou remove o registro). Vídeos expirados não podem ser recuperados, listados em buscas nem baixados (`RF-08`).
4.  **Exclusão Manual Restrita e Auditada (`RN-04`):** A remoção antecipada de um vídeo antes dos 7 dias é permitida exclusivamente ao **Administrador do Sistema** ou ao **Cliente Proprietário da Quadra** onde o vídeo foi gravado (`RF-10`). Usuários comuns/atletas não possuem permissão de exclusão. Toda remoção manual exige o registro de um log de auditoria contendo `usuario_id`, `video_id`, `data_hora` e `motivo`.

### 2.2 Autenticação, Sessão, Cadastro e Credenciais (RN-03, RN-06, RN-07, RN-09, RN-10)

A camada de identidade e segurança aplica controles contra ataques automatizados, sequestro de sessão e duplicidade de contas:

*   **Bloqueio Temporário por Força Bruta (`RN-03`):** O sistema contabiliza falhas consecutivas de login (`RF-02`) por combinação de **e-mail e endereço IP**. Ao atingir **5 tentativas incorretas** sem sucesso intermediário, a conta é bloqueada por **15 minutos**. Durante o bloqueio, novas requisições devem retornar erro `HTTP 429 Too Many Requests` ou mensagem de conta temporariamente suspensa, sem sequer consultar o hash da senha (alinhado ao `RNF-04`).
*   **Logout Automático por Inatividade (`RN-06`):** Sessões autenticadas permanecem ativas mediante um token de acesso cuja contagem expira após **30 minutos sem atividade**. Qualquer operação realizada pelo usuário no sistema reinicia o temporizador; transcorridos 30 minutos ociosos, o logout é efetuado automaticamente.
*   **Validade e Limites do Código de Recuperação de Senha (`RN-07`):** O código enviado por e-mail ou SMS na recuperação de senha (`RF-11`) tem validade de **10 minutos**, é de **uso único** e possui limite de **3 tentativas** de inserção e **3 reenvios por hora**. Tentativas após os 10 minutos devem exibir a mensagem `"Código expirado"`.
*   **Unicidade de E-mail e Telefone por Conta (`RN-09`):** Um mesmo e-mail ou número de telefone só pode estar vinculado a uma única conta (`RF-01`). Caso o solicitante tente reutilizar e-mail ou telefone já cadastrado, o sistema bloqueia o registro e informa a duplicidade; o mesmo usuário só pode criar uma segunda conta utilizando e-mail e telefone distintos. Complementarmente, o cenário Gherkin do `RF-01` também valida a unicidade de **CPF**, impedindo novo cadastro quando o CPF já existe na base.
*   **Complexidade e Não Reutilização de Senha (`RN-10`):** Toda nova senha cadastrada deve ser **diferente da senha anterior** e cumprir os requisitos mínimos de segurança: pelo menos **8 caracteres**, contendo obrigatoriamente **uma letra maiúscula**, **uma letra minúscula**, **um número** e **um caractere especial**.

### 2.3 Controle de Acesso a Downloads e Conflito Documental na RN-08

> **Ponto de Atenção — Inconsistência Documental na RN-08:** A leitura combinada de `regras-de-negocio.md` e da matriz de rastreabilidade (observação `I-22`) evidencia uma duplicidade de escopo dentro da própria **RN-08**. Enquanto o título (*"Visualização e download de vídeos apenas por usuários cadastrados"*) e a política operacional da regra determinam que apenas usuários com conta criada e autenticada podem visualizar e baixar vídeos (`RF-06`), o campo de **descrição** da mesma regra trata de um comportamento físico da quadra: impedir novos acionamentos do botão de gravação antes que tenham se passado **30 segundos** desde o último clique, evitando replays duplicados ou sobrepostos (`RF-05`).

Na prática, ambas as restrições são operacionais e complementares: a equipe técnica deve garantir tanto a exigência de login para acesso à galeria/download (`RF-06`) quanto o *cooldown* de 30 segundos entre acionamentos da botoeira na quadra (`RF-05`), recomendando-se desmembrar essas duas políticas em regras distintas na próxima revisão documental.

---

## 3. Perfis de Acesso, Matriz de Permissões e Rotas

### 3.1 Papéis de Usuário e Atores do Sistema

A arquitetura de acesso é estruturada em **três perfis humanos autenticados** definidos em `perfis-de-usuario.md` e no `README.md`, complementados por **dois atores operacionais** identificados nos requisitos funcionais e na matriz de rastreabilidade:

*   **Visitante:** Usuário ainda não autenticado que acessa a tela inicial para realizar o cadastro de conta (`RF-01`) ou solicitar recuperação de senha (`RF-11`). Não pode visualizar nem baixar replays (`RN-08`).
*   **Usuário (Atleta):** Jogador comum que utiliza a plataforma para buscar quadras e baixar seus lances. Tem acesso restrito ao próprio perfil e aos próprios dados, podendo visualizar e editar o próprio perfil, buscar/visualizar/baixar gravações (`RF-06`), solicitar recuperação ou alteração de senha (`RF-11`) e enviar solicitação para se tornar Cliente/gestor de quadra (`RF-12`).
*   **Cliente (Dono ou Gestor de Quadra):** Perfil obtido somente após a aprovação de uma solicitação por um Administrador (`RF-12` e `RF-13`). Herda todas as permissões do Usuário comum e passa a gerenciar **exclusivamente as quadras de sua propriedade**: pode cadastrar e excluir suas quadras (`RF-16`, `RF-17`) e câmeras (`RF-14`, `RF-15`), vincular patrocinadores às suas quadras (`RF-07`), visualizar o dashboard de métricas referente às suas próprias quadras (`RF-04`) e excluir manualmente vídeos gravados em suas quadras (`RF-10`, `RN-04`).
*   **Administrador:** Conta da equipe responsável pela operação e desenvolvimento da plataforma. Possui acesso irrestrito a todas as quadras, arenas e usuários: pode criar, editar e excluir quadras de qualquer Cliente, avaliar/aprovar/indeferir solicitações de Usuários que desejam se tornar Clientes (`RF-12`, `RF-13`), visualizar o dashboard consolidado de métricas globais do sistema (`RF-03`), excluir vídeos manualmente (`RF-10`) e validar gestores e arenas.
*   **Sistema:** Ator automatizado responsável pelas rotinas de *backend* sem intervenção direta de tela, executando a associação de metadados no processamento do replay (`RF-09`) e a rotina diária (*cronjob*) de expiração e remoção de vídeos após 7 dias (`RF-08`, `RN-01`).

### 3.2 Matriz Consolidada de Permissões por Funcionalidade

A matriz a seguir cruza os perfis e atores com as ações e requisitos funcionais do sistema, incorporando as restrições de propriedade e auditoria estabelecidas nas regras de negócio.

| Funcionalidade / Ação | RF / RN | Visitante | Usuário (Atleta) | Cliente (Dono de Quadra) | Administrador | Sistema |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| Cadastrar conta na plataforma | RF-01, RN-09 | Permitido | Não aplicável | Não aplicável | Não aplicável | Valida unicidade |
| Realizar login na plataforma | RF-02, RN-03, RN-06 | Não aplicável | Permitido | Permitido | Permitido | Bloqueia após 5 falhas |
| Recuperar senha (e-mail / SMS) | RF-11, RN-07, RN-10 | Permitido | Permitido | Permitido | Permitido | Valida código (10 min) |
| Visualizar e editar próprio perfil | Perfis (sem RF) | Negado | Permitido | Permitido (herança) | Permitido (próprio) | — |
| Acionar gravação na arena (30s) | RF-05, RN-02, RN-08 | Pessoa na arena | Permitido | Permitido (herança) | — | Captura buffer de 30s |
| Associar metadados ao replay | RF-09, RN-05 | Negado | Negado | Negado | Negado | Automático |
| Buscar, visualizar e baixar vídeos | RF-06, RN-08, RNF-03 | Negado | Permitido | Permitido (herança) | Permitido (rotas) | Filtra não expirados |
| Solicitar cadastro como gestor | RF-12, RF-13 | Negado | Permitido | Não aplicável | Não aplicável | Notifica Admin |
| Validar, aprovar ou indeferir gestores | RF-12, RF-13 | Negado | Negado | Negado | Permitido | Notifica solicitante |
| Cadastrar e excluir próprias quadras | RF-16, RF-17 | Negado | Negado | Permitido (só suas) | Permitido (qualquer) | — |
| Cadastrar e excluir câmeras | RF-14, RF-15 | Negado | Negado | Permitido (só suas) | Permitido (rotas) | — |
| Cadastrar patrocinadores na quadra | RF-07, RN-05 | Negado | Negado | Permitido (só suas) | Permitido (rotas) | Aplica marca d'água |
| Visualizar dashboard de métricas | RF-03, RF-04 | Negado | Negado | Apenas próprias quadras | Global (todos Clientes) | — |
| Excluir vídeo manualmente | RF-10, RN-04 | Negado | Negado | Apenas próprias quadras | Qualquer vídeo | Registra log de auditoria |
| Expirar e excluir vídeos (7 dias) | RF-08, RN-01 | Negado | Negado | Negado | Negado | Automático (cronjob) |

### 3.3 Matriz de Rotas e Divergências Entre Artefatos

O documento `matriz-rotas-permissoes.md` mapeia o acesso às rotas da aplicação web para os três perfis autenticados (`Usuário`, `Cliente` e `Administrador`). A reprodução fiel dessas rotas facilita o alinhamento imediato entre *frontend* e *backend* no controle de acesso baseado em papéis.

| Rota / Fluxo de Navegação | Usuário | Cliente | Administrador |
| :--- | :--- | :--- | :--- |
| `tela-de-login/ Tela de Cadastro/` | Permitido | — | Permitido |
| `tela-de-login/ inicio/ Selecionar Cidade / Selecionar Arena/ Selecionar Quadra/ Selecionar data e Hora/ Selecionar vídeo` | Permitido | Permitido | Permitido |
| `tela-de-login/recuperar-senha -> email ou sms -> tela-de-login` | Permitido | Permitido | — |
| `tela-de-login/ inicio/ Torne-se um de Gestor de Quadra/ Solicitar cadastro/ Tela de Cadastro` | Permitido | — | — |
| `Login/ Inicio/ gestão de quadra/ painel administrativo` | — | Permitido | Permitido |
| `Login/ Inicio/ gestão de quadra/ Cadastrar Patrocinador` | — | Permitido | Permitido |
| `Login/ Inicio/ gestão de quadra/ Cadastrar Camera` | — | Permitido | Permitido |
| `Login/ Inicio/ gestão de quadra/ Cadastrar Quadra` | — | Permitido | Permitido |
| `Login/ inicio/ validar gestores` | — | — | Permitido |
| `Login/ inicio/ validar arenas` | — | — | Permitido |

O cruzamento entre a matriz de rotas, os perfis de usuário e os requisitos funcionais expõe **quatro divergências que exigem decisão de engenharia** durante a continuidade do projeto:

1.  **Recuperação de senha para Administrador:** `perfis-de-usuario.md` e a matriz de rastreabilidade estabelecem que todos os perfis (incluindo o Administrador) podem solicitar recuperação ou alteração de senha (`RF-11`), mas a `matriz-rotas-permissoes.md` marca a rota `recuperar-senha` apenas para `Usuário` e `Cliente`.
2.  **Gestão de patrocinadores pelo Administrador:** A `matriz-rotas-permissoes.md` libera a rota `Cadastrar Patrocinador` tanto para `Cliente` quanto para `Administrador`, enquanto `perfis-de-usuario.md` e `RF-07` não mencionam explicitamente o gerenciamento de patrocinadores pelo Administrador (apontado como indefinido na matriz de rastreabilidade).
3.  **Validação de arenas:** A rota `Login/ inicio/ validar arenas` consta exclusivamente para o `Administrador` na matriz de rotas, porém não há requisito funcional ou cenário Gherkin descrevendo o fluxo de aprovação ou validação de arenas.
4.  **Permissões implícitas nos RFs ausentes em `perfis-de-usuario.md`:** A exclusão manual de vídeos (`RF-10`) e o cadastro de patrocinadores (`RF-07`) estão especificados nos RFs e nas regras de negócio (`RN-04` e `RN-05`), mas não foram listados no texto descritivo de permissões de `perfis-de-usuario.md`.

---

## 4. Glossário

Os termos a seguir consolidam o vocabulário de negócio, técnico e de engenharia de requisitos empregado nos artefatos da plataforma, mantendo estritamente os conceitos definidos nas fontes.

*   **Administrador:** Perfil de acesso pertencente à equipe de desenvolvimento e operação da plataforma, com permissão irrestrita para gerenciar quadras de qualquer Cliente, aprovar ou indeferir solicitações de novos gestores, validar arenas, excluir vídeos manualmente e consultar o dashboard global de métricas.
*   **Arena:** Espaço esportivo vinculado a uma cidade onde estão localizadas uma ou mais quadras equipadas com câmeras e botão de captura de replays.
*   **Botoeira / Botão de Captura:** Dispositivo físico instalado na arena (ou botão virtual) que, ao ser pressionado e segurado por 2 segundos, dispara o empacotamento e armazenamento dos últimos 30 segundos gravados pela câmera da quadra.
*   **Buffer Circular:** Estrutura de armazenamento temporário em memória mantida continuamente pelas câmeras da quadra com os últimos 30 segundos de gravação, permitindo extrair o lance imediatamente anterior ao acionamento do botão.
*   **Cliente (Dono de Quadra / Gestor de Quadra):** Perfil de usuário aprovado por um Administrador após solicitação formal, habilitado a gerenciar exclusivamente suas próprias quadras, câmeras e patrocinadores, visualizar métricas de suas arenas e excluir manualmente vídeos gravados nelas.
*   **Cronjob (Rotina Automática de Limpeza):** Processo automatizado executado diariamente pelo Sistema para identificar vídeos com mais de 7 dias corridos desde a criação, removê-los do armazenamento e marcar seus registros como expirados.
*   **Força Bruta / HTTP 429 Too Many Requests:** Tentativa repetida de autenticação com senhas incorretas; após 5 falhas consecutivas para a mesma combinação de e-mail e IP, a conta é bloqueada por 15 minutos e passa a retornar erro HTTP 429 ou aviso de suspensão temporária.
*   **Gherkin:** Linguagem estruturada no formato *Dado / Quando / Então* utilizada em `requisitos_funcionais_gherkin.md` para descrever cenários de comportamento e critérios de aceite testáveis dos requisitos funcionais.
*   **Indeferimento:** Decisão administrativa aplicada a uma solicitação de cadastro como gestor de quadra quando os dados enviados estão incorretos ou incompletos, indicando ao solicitante o que precisa ser corrigido para reenvio.
*   **Log de Auditoria:** Registro obrigatório gerado pelo sistema em toda exclusão manual de vídeo (`RF-10`, `RN-04`), armazenando `usuario_id`, `video_id`, `data_hora` e `motivo`.
*   **Marca d'Água (Watermark) / Vinheta:** Identificação visual do patrocinador ativo vinculado à quadra (ou marca padrão da plataforma na ausência de patrocinador), aplicada automaticamente sobre todo vídeo processado para visualização e download.
*   **Matriz de Rastreabilidade:** Artefato multidimensional que cruza objetivos do plano de projeto, perfis, requisitos funcionais, regras de negócio, requisitos não funcionais e cenários Gherkin para análise de cobertura e impacto.
*   **Metadados do Replay:** Conjunto de informações associadas automaticamente a cada vídeo no momento da gravação (`cidade`, `quadra`, `data_hora` e `patrocinador id`), utilizadas para indexação e busca na galeria.
*   **Patrocinador:** Empresa ou marca cadastrada pelo Cliente com nome, imagem de logo, duração e valor, vinculada a uma ou mais quadras para exibição nos replays gerados.
*   **Quadra:** Unidade esportiva específica dentro de uma arena, associada a câmeras de gravação e patrocinadores, sobre a qual ocorrem as capturas de replay.
*   **Replay:** Clipe de vídeo com duração exata e fixa de 30 segundos anteriores ao momento do acionamento do botão na quadra, disponibilizado por até 7 dias corridos para visualização e download.
*   **Repeteco / TaGravado:** As duas denominações atribuídas à plataforma de replays esportivos nos documentos do projeto (*Repeteco* no `README.md` e matriz de rotas; *TaGravado* em `perfis-de-usuario.md` e matriz de rastreabilidade).
*   **Requisito Funcional (RF):** Especificação de uma funcionalidade que o sistema deve oferecer aos usuários ou executar automaticamente (`RF-01` a `RF-17`).
*   **Requisito Não Funcional (RNF):** Critério transversal de qualidade, desempenho, segurança, interface ou usabilidade que o sistema deve atender (`RNF-01` a `RNF-05`).
*   **Regra de Negócio (RN):** Política, restrição ou lógica operacional obrigatória que rege o funcionamento das funcionalidades da plataforma (`RN-01` a `RN-10`).
*   **Rodízio (Round-Robin):** Método de alternância automática utilizado quando uma quadra possui múltiplos patrocinadores ativos, revezando suas marcas nos replays gerados (alternativamente à exibição da marca principal configurada).
*   **Sistema:** Ator não humano responsável pela execução de rotinas automáticas de backend, como vinculação de metadados (`RF-09`) e expiração de vídeos (`RF-08`).
*   **Status EXPIRADO:** Estado atribuído ao registro de vídeo no banco de dados após ultrapassar 7 dias corridos de retenção e ter seu arquivo removido do armazenamento (`storage/S3`), impedindo listagem ou download futuro.
*   **Storage / S3:** Camada de armazenamento de arquivos de vídeo onde os replays permanecem hospedados durante o período de retenção de 7 dias.
*   **Token de Acesso:** Credencial de sessão gerada após o login do usuário, cuja validade é reiniciada a cada operação e expirada automaticamente após 30 minutos de inatividade (`RN-06`).
*   **Usuário (Atleta):** Perfil padrão autenticado destinado aos jogadores que frequentam as arenas, permitindo editar o próprio perfil, buscar e baixar replays, recuperar senha e solicitar promoção ao perfil Cliente.
*   **Visitante:** Pessoa ainda não autenticada que interage apenas com as telas públicas de cadastro e login/recuperação de senha.
