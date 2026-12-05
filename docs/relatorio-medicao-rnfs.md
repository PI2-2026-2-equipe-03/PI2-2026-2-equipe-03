# Relatório de Medição dos Requisitos Não Funcionais

**Projeto:** Plataforma de Captura e Gestão de Replays Esportivos
**Issue:** B6-10 – Medição Executiva dos RNFs (#54)
**Data:** 28/11/2026

## 1. Objetivo e método

Este relatório consolida as evidências obtidas na análise do frontend e backend, nos testes automatizados e nas medições de concorrência.

A análise de qualidade da Sprint 1 utiliza três critérios, conforme o relatório de QA:
1. Clareza e compreensão;
2. Verificabilidade e testabilidade;
3. Ausência de conflitos.

Esses critérios orientam a análise dos requisitos, mas não constituem, por si só, um protocolo de medição de desempenho. Por isso, os resultados abaixo distinguem evidências verificadas de validações ainda pendentes.

## 2. Resultados por requisito

### RNF-01 – Tema escuro e tema claro

**Meta:** permitir alternância entre os temas claro e escuro, aplicada a todas as telas.

**Evidências:** foi identificado o `ThemeProvider`, com suporte aos temas claro e escuro por meio de `next-themes`. O componente de alternância está presente nos layouts administrativo, principal e de autenticação.

**Resultado:** implementação identificada no código. Não foi realizada validação visual manual de todas as telas.

**Status:** parcialmente validado.

### RNF-02 – Responsividade

**Meta:** adaptação para dispositivos móveis, tablets e desktops sem perda das funcionalidades principais.

**Evidências:** foram encontrados utilitários responsivos (`sm`, `md`, `lg` e `xl`) em componentes e páginas do frontend. A compilação de produção foi concluída com sucesso por `npm run build`.

**Resultado:** há evidências de implementação responsiva e o frontend compila. Não foram executados testes visuais sistemáticos nas resoluções de mobile, tablet e desktop.

**Status:** parcialmente validado.

### RNF-03 – Tempo de resposta

**Meta:** telas com resposta inferior a 2 segundos e download de vídeos inferior a 10 segundos.

**Medição de concorrência em endpoint autenticado:**
- Endpoint: `GET /api/admin/metrics`.
- Requisições simultâneas: 20.
- Requisições bem-sucedidas: 20.
- Falhas: 0.
- Tempo médio: 321,88 ms.
- Tempo máximo: 336,83 ms.
- Tempo total: 341,43 ms.

**Observação:** essa medição avalia um endpoint da API, não o tempo de renderização de telas no navegador. As 20 requisições utilizaram a mesma sessão administrativa, portanto não representam 20 usuários distintos.

O teste automatizado de vídeo CT-005 foi aprovado em relação ao tempo, mas aceita resposta HTTP 404. Assim, não comprova a conclusão de um download real em menos de 10 segundos.

**Resultado:** a medição da API ficou abaixo de 2 segundos, mas não comprova o requisito de tempo das telas nem o download real de vídeos.

**Status:** parcialmente validado.

### RNF-04 – Segurança de acesso e concorrência

**Meta:** bloqueio temporário após no máximo 5 tentativas de login e suporte a 20 usuários simultâneos sem degradação perceptível.

**Segurança de acesso:**
- O teste automatizado de bloqueio após 5 tentativas inválidas foi aprovado.
- A resposta observada foi HTTP 429 (Too Many Requests).

**Concorrência:**
- Foram executadas 20 requisições simultâneas autenticadas ao endpoint administrativo.
- 20 concluídas com sucesso e nenhuma falha.
- Tempo médio: 321,88 ms.
- Tempo máximo: 336,83 ms.

**Limitação:** as requisições utilizaram a mesma sessão, não 20 contas independentes. Portanto, o teste não comprova integralmente o cenário de 20 usuários simultâneos.

**Resultado:** bloqueio de login validado; concorrência validada apenas de forma preliminar.

**Status:** parcialmente validado.

### RNF-05 – Usabilidade

**Meta:** pelo menos 80% dos participantes devem concluir as principais tarefas sem auxílio; mensagens de erro devem ser claras e orientar a correção.

**Evidências:** os testes automatizados verificaram algumas rejeições de dados inválidos, como senha fraca, confirmação de senha divergente e e-mail duplicado.

**Limitação:** não foi realizado teste de usabilidade com participantes. Não há amostra, quantidade de tarefas concluídas ou percentual calculado.

**Resultado:** não é possível confirmar a meta de 80% com as evidências disponíveis.

**Status:** não validado.

## 3. Resultado geral dos testes automatizados

### Backend – Testes de RNFs

- 23 testes executados.
- 17 aprovados.
- 6 reprovados.

Entre os resultados positivos estão o bloqueio após tentativas inválidas, controle de acesso por perfil, rejeição de acessos não autenticados e validações de credenciais.

Parte das falhas está relacionada a registros de teste indisponíveis ou expirados, permissões e configuração de recuperação de senha.

### Backend – Testes de cenários

- 10 testes executados.
- 4 aprovados.
- 6 reprovados.

O teste de download de vídeo não comprova um download efetivo, pois aceita resposta HTTP 404.

### Frontend – Compilação

- Dependências instaladas.
- `npm run build` concluído com sucesso.
- Foram apresentados avisos de tamanho de bundle e de comentários de dependências, sem impedir a compilação.

## 4. Comparação das metas

| Requisito | Meta | Evidência obtida | Situação |
|---|---|---|---|
| RNF-01 | Alternância de tema em todas as telas | Provider e botão identificados nos layouts | Parcial |
| RNF-02 | Adaptação mobile, tablet e desktop | Classes responsivas e build concluído | Parcial |
| RNF-03 | Telas < 2 s e vídeos < 10 s | API média 321,88 ms; download real não comprovado | Parcial |
| RNF-04 | Bloqueio após 5 tentativas e 20 usuários simultâneos | HTTP 429; 20 requisições com uma sessão | Parcial |
| RNF-05 | 80% de sucesso em teste de usabilidade | Sem teste com participantes | Não validado |

## 5. Limitações e ações recomendadas

1. Validar visualmente todas as telas em resoluções de celular, tablet e desktop.
2. Medir o carregamento real das telas no navegador, registrando tempos de resposta em diferentes execuções.
3. Executar download real de vídeos válidos e medir o tempo até a conclusão.
4. Repetir o teste de concorrência com 20 usuários autenticados independentes e fluxos representativos.
5. Realizar teste de usabilidade com participantes, registrar tarefas concluídas sem auxílio e calcular o percentual de sucesso.
6. Investigar as falhas restantes das suítes automatizadas e repetir os testes após os ajustes.

## 6. Conclusão

As evidências demonstram implementação de funcionalidades relacionadas aos RNFs e resultados positivos em testes de segurança e concorrência preliminar. Entretanto, nenhuma das cinco metas pode ser considerada integralmente validada com os dados disponíveis.

Os RNFs-01, RNF-02, RNF-03 e RNF-04 possuem evidências parciais. O RNF-05 permanece sem validação quantitativa por ausência de teste com participantes.

Este relatório registra os resultados efetivamente observados e evita considerar como aprovadas metas que ainda precisam de medição complementar.
