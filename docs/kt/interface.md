# KT de Interface e Design — Repeteco

**Projeto:** Repeteco  
**Versão:** 1.0  
**Área:** Interface e Design  
**Finalidade:** Transferência de conhecimento (Knowledge Transfer — KT)

---

## 1. Apresentação

Este documento foi elaborado para registrar as principais informações sobre a interface e o design do Repeteco.

O objetivo é facilitar a continuidade do trabalho pela equipe, permitindo que outros integrantes entendam como o protótipo foi organizado, quais padrões visuais foram utilizados e como realizar futuras alterações.

A documentação foi baseada no protótipo final do Figma, considerando as telas e os fluxos da versão implementada.

O Repeteco é uma aplicação voltada para a visualização e o acesso a replays de partidas esportivas. A interface permite que os usuários encontrem arenas, quadras e vídeos, enquanto os responsáveis pelo gerenciamento podem administrar as informações relacionadas ao funcionamento da aplicação.

## 2. Acesso ao protótipo

O Figma é a ferramenta utilizada para criar, organizar e manter o protótipo navegável do Repeteco.

O arquivo reúne as telas da aplicação, os elementos visuais e os fluxos de navegação utilizados como referência para o desenvolvimento.

**Link do protótipo final:** [Acessar o Figma do Repeteco](https://www.figma.com/design/zLz9JwG8iKX8twcxCNoUO2/repeteco?node-id=0-1)

O protótipo deve ser consultado sempre que houver dúvidas sobre a aparência de uma tela, a organização dos elementos ou o comportamento esperado de uma interação.

## 3. Identidade visual

A identidade visual do Repeteco utiliza principalmente o azul e o amarelo, acompanhados de tons neutros para manter a interface organizada e facilitar a leitura das informações.

A proposta visual busca transmitir uma identidade esportiva, moderna e simples de utilizar.

### 3.1. Paleta de cores

As cores abaixo foram identificadas no quadro de identidade visual do Figma.

| Cor | Código HEX | Aplicação |
|---|---|---|
| Azul principal | `#0D47A1` | Elementos principais da interface e identificação visual do projeto. |
| Amarelo secundário | `#FFD600` | Destaques e elementos importantes da interface. |
| Preto suave | `#020618` | Fundos e elementos escuros. |
| Branco suave | `#FBFAF5` | Fundos claros e áreas de conteúdo. |

Os códigos devem ser mantidos nas futuras alterações para que a interface continue seguindo a identidade visual definida.

Não é recomendado substituir essas cores por outras sem verificar o impacto nas telas e na versão implementada.

### 3.2. Tipografia

A fonte utilizada na identidade visual do Repeteco é a **Poppins**.

A tipografia deve ser aplicada de forma consistente, respeitando a hierarquia entre títulos, subtítulos, textos, informações auxiliares e botões.

Durante a criação ou edição de telas, é importante:

- Manter os estilos de texto já definidos no Figma.
- Evitar misturar fontes diferentes sem necessidade.
- Garantir que os textos sejam legíveis.
- Preservar a hierarquia visual das informações.
- Evitar textos muito pequenos ou difíceis de ler.

### 3.3. Espaçamentos e organização

A interface utiliza diferentes áreas de conteúdo, cards, campos de formulário e elementos de navegação.

Para manter a organização visual, recomenda-se:

- Preservar os alinhamentos entre os elementos.
- Manter espaçamentos consistentes entre campos, títulos e botões.
- Evitar que os elementos fiquem muito próximos ou sobrepostos.
- Utilizar os mesmos padrões de organização em telas semelhantes.
- Respeitar as dimensões e os espaçamentos dos componentes existentes.

## 4. Organização das telas

O protótipo reúne telas voltadas tanto para os usuários da aplicação quanto para as pessoas responsáveis pelo gerenciamento.

### 4.1. Acesso e cadastro

As telas de acesso permitem que o usuário entre na aplicação ou crie uma conta.

O fluxo contempla:

- Tela inicial do Repeteco.
- Tela de login.
- Tela de criação de conta.
- Recuperação de senha.

Na tela de login, o usuário informa seu e-mail e senha. Também estão disponíveis as opções de lembrar o acesso, recuperar a senha e criar uma conta.

Na criação de conta, são solicitados nome completo, e-mail, senha e confirmação de senha. A interface também apresenta os requisitos necessários para a senha.

Na recuperação de senha, o usuário pode escolher entre receber o código de verificação por e-mail ou telefone.

### 4.2. Página inicial e busca de replays

A página inicial apresenta a proposta do Repeteco e permite que o usuário comece a procurar seus replays.

A interface possui elementos como:

- Identificação visual do Repeteco.
- Chamada para encontrar replays.
- Acesso à busca de arenas.
- Seção de arenas favoritas.
- Informações sobre o funcionamento da aplicação.

O fluxo de busca permite selecionar uma arena, escolher uma quadra e consultar os replays disponíveis.

As informações das arenas são apresentadas em cards, com imagens, nomes e localização.

### 4.3. Arenas, quadras e vídeos

As telas de busca e visualização apresentam as informações necessárias para que o usuário encontre a quadra desejada e consulte os vídeos disponíveis.

A organização dessas informações deve facilitar a identificação da arena, da quadra e dos replays relacionados.

Os elementos de interface utilizados nessa área incluem cards, imagens, informações de localização e opções de navegação.

### 4.4. Área de gerenciamento

O protótipo também apresenta telas de gerenciamento, voltadas para a administração das informações da aplicação.

A área de gerenciamento possui:

- Dashboard.
- Gerenciamento de quadras.
- Gerenciamento de arenas.
- Gerenciamento de patrocinadores.
- Informações sobre câmeras e seus estados.

O dashboard apresenta indicadores relacionados às quadras cadastradas, câmeras ativas, câmeras em manutenção e quadras indisponíveis.

Na área de quadras, é possível consultar informações como nome, arena vinculada, disponibilidade e vínculo com câmeras.

A interface também apresenta opções para cadastrar, editar e excluir quadras.

### 4.5. Detalhes de quadras e registros

O protótipo apresenta uma área de detalhes da quadra, com informações sobre a quadra selecionada e opções de gerenciamento.

Entre os elementos identificados estão:

- Informações da quadra.
- Câmeras vinculadas.
- Registros de gravações.
- Abas de câmeras, replay, marcas e log.
- Opções para editar ou excluir a quadra.

A interface também apresenta mensagens para situações em que ainda não existem registros de gravação.

Essas mensagens são importantes para que o usuário entenda o estado atual da informação, mesmo quando não há dados disponíveis.

## 5. Biblioteca de componentes de interface

Os componentes são elementos reutilizáveis que ajudam a manter a consistência visual da aplicação.

No Repeteco, os principais elementos identificados no protótipo são:

| Componente | Utilização |
|---|---|
| Botões | Executar ações, como entrar, criar conta, continuar e realizar operações de gerenciamento. |
| Campos de formulário | Receber informações de cadastro, login e outras operações. |
| Cards | Apresentar arenas, quadras e informações relacionadas. |
| Menus de navegação | Permitir o acesso às diferentes áreas da aplicação. |
| Abas | Organizar informações relacionadas, como câmeras, replays, marcas e logs. |
| Indicadores | Apresentar informações resumidas no dashboard. |
| Mensagens de estado | Informar quando não existem registros ou quando uma informação está indisponível. |
| Modais de confirmação | Apresentar informações importantes antes de confirmar uma ação. |

### 5.1. Cuidados com os componentes

Antes de criar um novo componente, é importante verificar se já existe um elemento semelhante no arquivo do Figma.

Sempre que possível, deve-se reutilizar os componentes existentes, evitando que elementos com a mesma função tenham aparências diferentes.

Ao realizar alterações, é necessário verificar:

- Cores e tipografia.
- Dimensões e espaçamentos.
- Alinhamento dos elementos.
- Estados de interação.
- Comportamento em diferentes tamanhos de tela.

## 6. Fluxos de navegação

Os fluxos de navegação representam o caminho que o usuário percorre para realizar uma ação dentro da aplicação.

Eles devem ser mantidos atualizados sempre que houver mudanças nas telas ou nas funcionalidades.

### 6.1. Fluxo de login

1. O usuário acessa a tela inicial.
2. Seleciona a opção de entrar.
3. Informa o e-mail e a senha.
4. Aciona o botão de entrada.
5. Acessa a aplicação após a autenticação.

Caso não possua uma conta, o usuário pode acessar a tela de criação de conta.

### 6.2. Fluxo de criação de conta

1. O usuário acessa a opção de criar conta.
2. Preenche os campos solicitados.
3. Confirma a senha.
4. Verifica se os requisitos da senha foram atendidos.
5. Aciona o botão de criação de conta.

### 6.3. Fluxo de recuperação de senha

1. O usuário acessa a opção de recuperar senha.
2. Escolhe o meio de recebimento do código de verificação.
3. Seleciona e-mail ou telefone.
4. Prossegue com a recuperação.

### 6.4. Fluxo de busca de replays

1. O usuário acessa a página inicial.
2. Seleciona a opção de encontrar seu replay.
3. Escolhe a arena desejada.
4. Seleciona a quadra.
5. Consulta os replays disponíveis.
6. Acessa o vídeo desejado.

O fluxo deve permitir que o usuário entenda em qual etapa da busca está e como voltar para as etapas anteriores.

### 6.5. Fluxo de gerenciamento de quadras

1. O responsável acessa a área de gerenciamento.
2. Consulta o dashboard ou a listagem de quadras.
3. Seleciona uma quadra para visualizar seus detalhes.
4. Consulta as informações da quadra e seus registros.
5. Realiza a operação desejada, como editar ou excluir.

Antes de excluir uma quadra, a interface apresenta uma confirmação informando que a ação também remove informações relacionadas, como câmeras vinculadas, vínculos com patrocinadores e replays gravados.

Essa confirmação é importante porque a exclusão não pode ser desfeita.

## 7. Instruções para edição no Figma

As alterações no protótipo devem ser feitas com cuidado para não comprometer a organização das telas e os fluxos já definidos.

### 7.1. Como editar uma tela

1. Acesse o arquivo oficial do Repeteco no Figma.
2. Localize a tela que precisa ser alterada.
3. Verifique se os elementos utilizados são componentes reutilizáveis.
4. Realize a alteração necessária.
5. Confira se as cores, fontes e espaçamentos continuam seguindo os padrões do projeto.
6. Atualize as interações caso a mudança envolva navegação.
7. Revise a tela e teste o fluxo no protótipo navegável.

### 7.2. Cuidados durante a edição

- Evite alterar componentes compartilhados sem verificar as outras telas que os utilizam.
- Não crie novos estilos visuais sem necessidade.
- Preserve os elementos que já estão alinhados à versão implementada.
- Utilize nomes claros para páginas e componentes.
- Mantenha a organização do arquivo para facilitar o trabalho da equipe.
- Verifique se os links de navegação continuam funcionando após as alterações.

## 8. Exportação de ativos

Os ativos gráficos utilizados no projeto podem ser exportados diretamente do Figma.

A exportação deve ser feita de acordo com a finalidade do elemento e com os requisitos da aplicação.

### 8.1. Como exportar um ativo

1. Abra o arquivo do Repeteco no Figma.
2. Selecione o elemento que deseja exportar.
3. Localize a seção de exportação nas propriedades do elemento.
4. Escolha o formato adequado.
5. Configure a escala necessária.
6. Clique em exportar e selecione o local de destino.

### 8.2. Formatos de exportação

| Formato | Quando utilizar |
|---|---|
| PNG | Imagens e elementos que precisam de transparência. |
| SVG | Ícones, logotipos e elementos vetoriais. |
| JPG | Fotografias e imagens que não precisam de transparência. |

Sempre que possível, deve-se utilizar o formato mais adequado para manter a qualidade do elemento sem gerar arquivos desnecessariamente grandes.

### 8.3. Cuidados com os ativos

- Preserve as proporções dos elementos.
- Evite alterar a identidade visual dos ativos.
- Utilize nomes claros para os arquivos exportados.
- Confira se o ativo exportado corresponde à versão atual do protótipo.
- Antes de substituir um ativo utilizado na aplicação, verifique se ele está sendo utilizado em outras telas.

## 9. Responsividade e consistência

O protótipo apresenta telas para dispositivos móveis e para a área de gerenciamento em uma interface de maior dimensão.

Ao realizar novas alterações, é importante verificar se os elementos continuam organizados nos diferentes tamanhos de tela.

A interface deve preservar:

- Legibilidade dos textos.
- Organização dos campos e botões.
- Espaçamento entre os elementos.
- Facilidade de navegação.
- Consistência visual entre as telas.

As alterações devem seguir a versão implementada do Repeteco, evitando que o protótipo fique diferente da aplicação.

## 10. Manutenção da documentação

Este documento deve ser atualizado sempre que houver mudanças relevantes na identidade visual, nos componentes ou nos fluxos de navegação.

A manutenção do KT ajuda a garantir que os próximos integrantes da equipe consigam compreender o trabalho realizado e continuar o desenvolvimento sem perder as decisões de design já tomadas.

Sempre que uma tela for alterada, recomenda-se:

1. Atualizar o protótipo no Figma.
2. Verificar os componentes e os fluxos afetados.
3. Atualizar esta documentação, quando necessário.
4. Conferir se o protótipo continua alinhado à versão implementada.

---

**Documento de transferência de conhecimento da área de Interface e Design — Repeteco v1.0.**