# Relatório de Medição dos Requisitos Não Funcionais

**Projeto:** Plataforma de Captura e Gestão de Replays Esportivos<br>
**Issue:** B6-10 – Medição Executiva dos RNFs (#54)<br>
**Data:** 09/12/2026

## 1. Objetivo e método

Este relatório consolida as evidências obtidas na análise do frontend e backend, nos testes automatizados, nas verificações de segurança e nas medições de desempenho e concorrência.

A análise de qualidade da Sprint 1 utiliza três critérios, conforme o relatório de QA:

1. Clareza e compreensão;
2. Verificabilidade e testabilidade;
3. Ausência de conflitos.

Esses critérios orientam a análise da qualidade dos requisitos, mas não constituem, por si só, um protocolo de medição de desempenho. A documentação consultada não estabelece um procedimento quantitativo específico para essas medições.

Por isso, foram realizadas verificações práticas no ambiente local de desenvolvimento, com registro dos resultados observados. As medições de API não devem ser interpretadas como certificação de desempenho em produção ou como substitutas dos testes de interface.

Os resultados distinguem evidências verificadas de validações ainda pendentes.

## 2. Resultados por requisito

### RNF-01 – Tema escuro e tema claro

**Meta:** permitir alternância entre os temas claro e escuro, aplicada a todas as telas.

**Evidências:** foi identificado o `ThemeProvider`, com suporte aos temas claro e escuro por meio de `next-themes`. O componente de alternância está presente nos layouts administrativo, principal e de autenticação.

**Resultado:** implementação identificada no código. Não foi realizada validação visual manual de todas as telas.

**Status:** parcialmente validado.

### RNF-02 – Responsividade

**Meta:** adaptação para dispositivos móveis, tablets e desktops sem perda das funcionalidades principais.

**Evidências:** foram encontrados utilitários responsivos (`sm`, `md`, `lg` e `xl`) em componentes e páginas do frontend. A compilação de produção do frontend foi concluída com sucesso por `npm run build`.

**Resultado:** há evidências de implementação responsiva e o frontend compila. Não foram executados testes visuais sistemáticos nas resoluções de mobile, tablet e desktop.

**Status:** parcialmente validado.

### RNF-03 – Tempo de resposta

**Meta:** telas com resposta inferior a 2 segundos e download de vídeos inferior a 10 segundos.

**Medições complementares da API:**

As medições foram realizadas no ambiente local de desenvolvimento, utilizando requisições HTTP sequenciais e simultâneas.

**Endpoint `GET /api/arenas`:**

- Teste sequencial: 10 requisições.
- Requisições bem-sucedidas: 10/10.
- Respostas HTTP: 200.
- Tempo médio: 4,00 ms.
- Tempo mínimo: 2,04 ms.
- Tempo máximo: 14,91 ms.

**Teste simultâneo de `GET /api/arenas`:**

- Requisições simultâneas: 20.
- Requisições bem-sucedidas: 20/20.
- Falhas: 0.
- Respostas HTTP: 200.
- Tempo médio: 61,46 ms.
- Tempo mínimo: 56,98 ms.
- Tempo máximo: 62,34 ms.

**Endpoint `GET /api/courts`:**

- Teste sequencial: 10 requisições.
- Requisições bem-sucedidas: 10/10.
- Respostas HTTP: 200.
- Tempo médio: 12,54 ms.
- Tempo máximo: 30,34 ms.

**Teste simultâneo de `GET /api/courts`:**

- Requisições simultâneas: 20.
- Requisições bem-sucedidas: 20/20.
- Falhas: 0.
- Respostas HTTP: 200.
- Tempo médio: 45,68 ms.
- Tempo máximo: 46,33 ms.

**Medição anterior de endpoint administrativo:**

- Endpoint: `GET /api/admin/metrics`.
- Requisições simultâneas: 20.
- Requisições bem-sucedidas: 20.
- Falhas: 0.
- Tempo médio: 321,88 ms.
- Tempo máximo: 336,83 ms.
- Tempo total: 341,43 ms.

**Limitações:** as medições avaliam o tempo de resposta de endpoints da API, não o tempo de renderização das telas no navegador. Além disso, as requisições simultâneas não representam necessariamente usuários independentes. As medições foram feitas em ambiente local, não em ambiente de produção.

O teste automatizado de vídeo CT-005 foi aprovado em relação ao tempo, mas aceita resposta HTTP 404. Assim, não comprova a conclusão de um download real em menos de 10 segundos.

**Resultado:** os endpoints avaliados apresentaram tempos de resposta inferiores a 2 segundos. Entretanto, ainda não há comprovação do tempo de carregamento das telas nem do download real de vídeos em menos de 10 segundos.

**Status:** parcialmente validado.

### RNF-04 – Segurança de acesso e concorrência

**Meta:** bloqueio temporário após no máximo 5 tentativas de login e suporte a 20 usuários simultâneos sem degradação perceptível.

**Segurança de acesso:**

- O teste automatizado de bloqueio após 5 tentativas inválidas foi aprovado.
- O teste específico `account-lockout.test.ts` apresentou 4 testes aprovados.
- A resposta HTTP 429 (Too Many Requests) está registrada nas evidências anteriores.
- O teste específico de bloqueio é automatizado e utiliza dependências simuladas, não sendo uma validação completa de autenticação com usuários reais.

**Concorrência:**

Foram realizadas medições com 20 requisições simultâneas nos seguintes endpoints:

- `GET /api/arenas`: 20 respostas HTTP 200, sem falhas e tempo médio de 61,46 ms.
- `GET /api/courts`: 20 respostas HTTP 200, sem falhas e tempo médio de 45,68 ms.
- `GET /api/admin/metrics`: 20 requisições bem-sucedidas, sem falhas e tempo médio de 321,88 ms.

**Limitação:** as medições representam requisições simultâneas, não 20 contas independentes autenticadas executando fluxos completos. Portanto, ainda não comprovam integralmente o cenário de 20 usuários simultâneos.

**Resultado:** há evidências positivas do funcionamento do bloqueio de acesso e da resposta da API sob concorrência preliminar. O teste com 20 usuários independentes permanece pendente.

**Status:** parcialmente validado.

### RNF-05 – Usabilidade

**Meta:** pelo menos 80% dos participantes devem concluir as principais tarefas sem auxílio; mensagens de erro devem ser claras e orientar a correção.

**Evidências:** os testes automatizados verificaram algumas rejeições de dados inválidos, como senha fraca, confirmação de senha divergente e e-mail duplicado.

**Limitação:** não foi realizado teste de usabilidade com participantes. Não há amostra, quantidade de tarefas concluídas ou percentual calculado.

**Resultado:** não é possível confirmar a meta de 80% com as evidências disponíveis.

**Status:** não validado.

## 3. Resultado geral dos testes automatizados

### Backend – Testes de RNFs

Na execução específica anteriormente registrada:

- 23 testes executados.
- 17 aprovados.
- 6 reprovados.

Entre os resultados positivos estão o bloqueio após tentativas inválidas, controle de acesso por perfil, rejeição de acessos não autenticados e validações de credenciais.

Parte das falhas está relacionada a registros de teste indisponíveis ou expirados, permissões e configuração de recuperação de senha.

### Backend – Testes de cenários

Na execução anteriormente registrada:

- 10 testes executados.
- 4 aprovados.
- 6 reprovados.

O teste de download de vídeo não comprova um download efetivo, pois aceita resposta HTTP 404.

### Backend – Execução complementar da suíte automatizada

Na execução de `npm test` realizada em 09/12/2026:

- 16 arquivos de teste aprovados.
- 123 testes aprovados.
- Nenhum teste reprovado.
- Tempo de execução aproximado: 3,50 segundos.

Foram apresentados avisos relacionados à configuração da URL base do Better Auth e à validação do esquema do banco de dados em testes de quadras. Apesar dos avisos, a suíte foi concluída com sucesso.

O teste específico de bloqueio de conta também foi executado separadamente:

- 4 testes aprovados.
- Nenhum teste reprovado.

Esses resultados correspondem a testes automatizados, não substituindo as validações de comportamento com usuários reais.

### Backend – Compilação

- `npm run build` executado em 09/12/2026.
- Compilação TypeScript concluída sem erros.

### Frontend – Compilação

- Dependências instaladas.
- `npm run build` concluído com sucesso na execução anteriormente registrada.
- Foram apresentados avisos de tamanho de bundle e de comentários de dependências, sem impedir a compilação.

## 4. Comparação das metas

| Requisito | Meta | Evidência obtida | Situação |
|---|---|---|---|
| RNF-01 | Alternância de tema em todas as telas | Provider e botão identificados nos layouts | Parcial |
| RNF-02 | Adaptação mobile, tablet e desktop | Classes responsivas e build concluído | Parcial |
| RNF-03 | Telas < 2 s e vídeos < 10 s | Endpoints avaliados abaixo de 2 s; carregamento de telas e download real pendentes | Parcial |
| RNF-04 | Bloqueio após 5 tentativas e 20 usuários simultâneos | Teste automatizado de bloqueio aprovado e 20 requisições simultâneas bem-sucedidas | Parcial |
| RNF-05 | 80% de sucesso em teste de usabilidade | Sem teste com participantes | Não validado |

## 5. Limitações e ações recomendadas

1. Validar visualmente todas as telas em resoluções de celular, tablet e desktop.
2. Medir o carregamento real das telas no navegador, registrando tempos de resposta em diferentes execuções.
3. Executar download real de vídeos válidos e medir o tempo até a conclusão.
4. Repetir o teste de concorrência com 20 usuários autenticados independentes e fluxos representativos.
5. Realizar teste de usabilidade com participantes, registrar tarefas concluídas sem auxílio e calcular o percentual de sucesso.
6. Investigar as falhas das execuções específicas de testes de RNFs e cenários, considerando as diferenças de ambiente e configuração.
7. Revisar os avisos de configuração do Better Auth e de validação do esquema do banco de dados nos testes automatizados.

## 6. Conclusão

As evidências demonstram implementação de funcionalidades relacionadas aos RNFs e resultados positivos em testes automatizados, segurança de acesso e desempenho preliminar da API.

As medições complementares dos endpoints `/api/arenas` e `/api/courts` apresentaram 100% de sucesso nas requisições realizadas, inclusive nos testes com 20 requisições simultâneas. Os tempos médios observados ficaram abaixo de 100 ms nesses endpoints.

Entretanto, essas medições não comprovam integralmente as metas de tempo de carregamento das telas, download real de vídeos ou suporte a 20 usuários independentes.

Os RNFs-01, RNF-02, RNF-03 e RNF-04 possuem evidências parciais. O RNF-05 permanece sem validação quantitativa por ausência de teste com participantes.

Este relatório registra os resultados efetivamente observados, distingue testes automatizados de validações reais e evita considerar como aprovadas metas que ainda precisam de medição complementar.