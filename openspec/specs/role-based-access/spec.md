# role-based-access Specification

## Purpose
Define o conjunto canônico de papéis de usuário do Arborize e assegura que autenticação, autorização e sessões usem esses valores de forma consistente após a consolidação dos papéis legados.

## Requirements

### Requirement: O sistema reconhece somente os papéis canônicos
O sistema MUST reconhecer e emitir somente `CIDADAO`, `ADMINISTRADOR_AMMA`, `FUNCIONARIO_AMMA`, `GESTOR_IFCE` e `BOLSISTA_IFCE` como papéis de usuário.

#### Scenario: Usuário realiza login com um papel canônico
- **WHEN** um usuário autenticado possui um dos cinco papéis canônicos
- **THEN** a resposta de login e a autoridade do token contêm somente o papel canônico correspondente

#### Scenario: Token contém um papel removido
- **WHEN** uma requisição apresenta um token com `ROLE_AMMA`, `ROLE_IFCE_GESTOR` ou `ROLE_IFCE_BOLSISTA`
- **THEN** o sistema não autentica a requisição com esse papel e exige novo login para acessar recursos protegidos

### Requirement: Registros com papéis legados são convertidos sem perder a conta
A atualização dos dados MUST converter os papéis `AMMA`, `IFCE_GESTOR` e `IFCE_BOLSISTA` para seus equivalentes canônicos, preservando os demais dados e a identidade de cada usuário.

#### Scenario: Papéis antigos são migrados
- **WHEN** a migração encontra um usuário com papel `AMMA`, `IFCE_GESTOR` ou `IFCE_BOLSISTA`
- **THEN** define, respectivamente, `FUNCIONARIO_AMMA`, `GESTOR_IFCE` ou `BOLSISTA_IFCE` e mantém os demais dados da conta

### Requirement: O papel canônico mantém as permissões do perfil equivalente
Após a conversão, cada usuário MUST receber as permissões do papel canônico correspondente; a consolidação MUST NOT ampliar nem reduzir o acesso dos demais papéis.

#### Scenario: Usuário migrado acessa sua área permitida
- **WHEN** um usuário convertido autentica com o papel canônico resultante
- **THEN** as regras de rota e API aplicáveis ao papel canônico são usadas, preservando as permissões dos outros papéis

#### Scenario: Bolsista migrado usa o Viveiro
- **WHEN** uma conta `IFCE_BOLSISTA` convertida autentica como `BOLSISTA_IFCE`
- **THEN** ela mantém o acesso de bolsista às páginas e operações autorizadas do Viveiro e ao próprio perfil

### Requirement: Sessões antigas direcionam o usuário a autenticar novamente
O frontend MUST descartar uma sessão local cujo papel deixou de ser reconhecido e direcionar o usuário ao fluxo de login.

#### Scenario: Navegador mantém papel removido no armazenamento local
- **WHEN** a aplicação inicia com uma sessão armazenada cujo papel é `ROLE_AMMA`, `ROLE_IFCE_GESTOR` ou `ROLE_IFCE_BOLSISTA`
- **THEN** a sessão local é limpa e o usuário é tratado como não autenticado

### Requirement: Login de bolsista direciona ao Viveiro
O sistema MUST direcionar usuários autenticados com papel `ROLE_BOLSISTA_IFCE` ao Viveiro após o login, independentemente do destino de retorno informado.

#### Scenario: Login de bolsista sem destino anterior
- **WHEN** um usuário com um dos papéis de bolsista conclui o login
- **THEN** o sistema abre a tela principal do Viveiro

#### Scenario: URL de retorno aponta para outra funcionalidade
- **WHEN** o login de um bolsista recebe um destino de retorno fora do Viveiro
- **THEN** o destino é ignorado e o usuário é direcionado ao Viveiro

### Requirement: Bolsista tem rotas explicitamente permitidas
Durante a sessão, o bolsista MUST acessar as páginas do Viveiro, seu perfil próprio e as áreas públicas de início, Eventos, Arborização e Biblioteca Digital, incluindo os detalhes públicos de eventos e os fluxos públicos de requerimento e acompanhamento de substituição botânica. Tentativas de abrir qualquer outra rota MUST redirecionar ao Viveiro.

#### Scenario: Bolsista tenta abrir uma rota não permitida
- **WHEN** um usuário autenticado como bolsista navega para uma rota fora do Viveiro, do perfil próprio, de Arborização, Biblioteca Digital e da página pública inicial
- **THEN** o sistema redireciona para a tela principal do Viveiro

#### Scenario: Bolsista abre o próprio perfil
- **WHEN** um usuário autenticado como bolsista seleciona o atalho Meu perfil ou abre a rota institucional do próprio perfil
- **THEN** o sistema exibe a tela de perfil com os dados da própria conta e permite editar os dados e a senha, sem permitir acesso ao perfil de outra pessoa

#### Scenario: Bolsista navega nas áreas públicas permitidas
- **WHEN** um usuário autenticado como bolsista seleciona Eventos, Arborização ou Biblioteca Digital no menu público, ou segue um link para um serviço público dessas áreas
- **THEN** o sistema exibe a página selecionada e seus fluxos públicos associados, mantendo as demais rotas bloqueadas

### Requirement: Bolsista vê somente a navegação do Viveiro
Para `ROLE_BOLSISTA_IFCE`, a navegação autenticada MUST exibir somente a entrada Viveiro no menu lateral. O cabeçalho MUST exibir o atalho para a página pública inicial, o atalho Meu perfil e o controle de encerramento de sessão; o atalho Meu perfil MUST abrir somente os dados da própria conta. Os demais atalhos de navegação administrativa MUST permanecer ocultos. Na página pública, Eventos, Arborização e Biblioteca Digital MUST funcionar para o bolsista.

#### Scenario: Menu do bolsista
- **WHEN** um usuário autenticado como bolsista visualiza o layout do sistema
- **THEN** o menu lateral contém somente a entrada Viveiro, o cabeçalho exibe os atalhos para a página pública e o perfil próprio além da saída da sessão, e Eventos, Arborização e Biblioteca Digital funcionam na navegação pública

### Requirement: Bolsista pode acessar as páginas internas do Viveiro
O sistema MUST permitir ao bolsista as páginas existentes que compõem o fluxo do Viveiro, incluindo lista, cadastro, detalhes e edição de espécies, além da tela institucional de perfil próprio.

#### Scenario: Navegação interna do Viveiro
- **WHEN** um usuário autenticado como bolsista abre uma rota de lista, cadastro, detalhes ou edição do Viveiro
- **THEN** a página solicitada é exibida

#### Scenario: Bolsista acessa a tela de perfil institucional
- **WHEN** um usuário autenticado como bolsista abre a rota `/sistema/perfil`
- **THEN** a tela institucional carrega os dados da própria conta e oferece as ações existentes de edição do perfil e da senha

### Requirement: APIs fora do Viveiro são proibidas para bolsistas
O backend MUST negar com HTTP 403 requisições de `ROLE_BOLSISTA_IFCE` fora da lista de APIs do Viveiro, do perfil próprio, de Arborização pública, Biblioteca Digital pública, login e preflight CORS. As APIs de perfil permitidas MUST limitar operações à identidade autenticada (`/usuarios/me`); endpoints de outras contas e todas as demais APIs, inclusive operações administrativas da Biblioteca, MUST permanecer bloqueadas.

#### Scenario: Bolsista acessa APIs das áreas permitidas
- **WHEN** um usuário autenticado como bolsista solicita uma destas APIs públicas:
  - `/especies/**`
  - `GET /eventos/**`
  - `GET /api/materials`, `GET /api/materials/{id}`, `GET /api/materials/{id}/cover` ou `GET /api/materials/{id}/download`
  - `POST /api/assistente-plantio/recomendar`
  - `GET /api/solicitacoes-muda/conversao` ou `POST /api/solicitacoes-muda`
  - `POST /api/substituicoes-botanicas` ou `POST /api/substituicoes-botanicas/acompanhar`
  - `GET /usuarios/me`, `PUT /usuarios/me` ou `PUT /usuarios/me/senha`
- **THEN** o endpoint processa a requisição conforme seu contrato atual

#### Scenario: Bolsista não acessa dados de outra conta
- **WHEN** um usuário autenticado como bolsista solicita endpoint de perfil que não seja `GET /usuarios/me`, `PUT /usuarios/me` ou `PUT /usuarios/me/senha`
- **THEN** o backend responde HTTP 403 sem executar a operação

#### Scenario: Bolsista chama endpoint não autorizado
- **WHEN** um usuário autenticado como bolsista chama uma API não listada, inclusive operações administrativas de materiais
- **THEN** o backend responde HTTP 403 e não executa a operação solicitada

### Requirement: Restrições de bolsista não alteram os demais perfis
O sistema MUST manter para visitantes sem sessão e para os demais papéis as permissões de páginas e endpoints que possuíam antes desta mudança.

#### Scenario: Visitante preserva acesso público
- **WHEN** uma pessoa sem sessão acessa uma página ou endpoint que já era público
- **THEN** o acesso continua disponível conforme as regras atuais

#### Scenario: Outro perfil preserva seu fluxo
- **WHEN** um usuário autenticado com papel diferente de `ROLE_BOLSISTA_IFCE` acessa uma rota ou endpoint permitido pelas regras atuais
- **THEN** a autorização e a navegação continuam conforme essas regras

### Requirement: Login do gestor IFCE direciona à Equipe do IFCE
O sistema MUST direcionar `ROLE_GESTOR_IFCE` à tela Equipe do IFCE após o login, sem permitir que um destino de retorno selecione outra página.

#### Scenario: Login do gestor sem destino anterior
- **WHEN** um usuário com papel `ROLE_GESTOR_IFCE` conclui o login
- **THEN** o sistema abre a tela Equipe do IFCE

#### Scenario: Login do gestor com destino de retorno
- **WHEN** o login do gestor recebe como destino uma rota diferente da Equipe do IFCE
- **THEN** o sistema ignora esse destino e abre a tela Equipe do IFCE

### Requirement: Gestor acessa somente as páginas autorizadas
Durante a sessão, `ROLE_GESTOR_IFCE` MUST acessar todo o site público disponível a visitantes, incluindo Eventos, o fluxo de requerimento e acompanhamento de substituição botânica, as páginas do Viveiro, Equipe do IFCE e o próprio perfil; qualquer outra rota MUST redirecionar à Equipe do IFCE. O escopo público inclui home, Arborização e Biblioteca Digital, mas não inclui dashboard nem perfil exclusivos do cidadão.

#### Scenario: Gestor abre uma página pública ou institucional permitida
- **WHEN** o gestor acessa as rotas públicas existentes de home, Eventos e seus detalhes, Arborização e seus fluxos de requerimento/acompanhamento, Biblioteca Digital, `/sistema/viveiro` e suas subpáginas, `/ifce/equipe` ou `/sistema/perfil`
- **THEN** o sistema exibe a página correspondente

#### Scenario: Gestor tenta abrir uma página privada de outro perfil ou administrativa
- **WHEN** o gestor acessa diretamente uma página fora do site público e das áreas autorizadas, incluindo dashboard geral, dashboard/perfil do cidadão ou páginas administrativas da AMMA
- **THEN** o sistema redireciona para Equipe do IFCE

### Requirement: Navegação do gestor mostra somente as áreas permitidas
O menu lateral de `ROLE_GESTOR_IFCE` MUST exibir somente Viveiro e Equipe do Laboratório IFCE. O cabeçalho MUST manter atalhos para a home pública, Equipe do IFCE, perfil próprio e saída, ocultando outros atalhos administrativos.

#### Scenario: Gestor visualiza os menus
- **WHEN** o gestor visualiza o layout autenticado em desktop ou dispositivo móvel
- **THEN** o menu apresenta somente Viveiro e Equipe, e o cabeçalho oferece home pública, Equipe, perfil e saída

#### Scenario: Gestor navega pela home pública
- **WHEN** o gestor acessa a home pública
- **THEN** a navegação pública mantém as opções disponíveis a visitantes, e a ação de voltar ao painel abre Equipe do IFCE

### Requirement: Gestor pode consultar e cadastrar bolsistas IFCE
A tela Equipe do IFCE MUST permitir ao gestor consultar a lista de bolsistas e cadastrar novos bolsistas pelos fluxos existentes.

#### Scenario: Gestor consulta e cadastra um bolsista
- **WHEN** o gestor abre Equipe do IFCE e consulta ou envia um cadastro válido de bolsista
- **THEN** o sistema lista os bolsistas ou cria o novo cadastro conforme o contrato atual

### Requirement: Gestor acessa somente o próprio perfil
O gestor MUST consultar e editar apenas os dados da própria conta e a própria senha pela tela institucional de perfil.

#### Scenario: Gestor atualiza os próprios dados ou senha
- **WHEN** o gestor consulta ou atualiza seus dados ou senha pela tela de perfil
- **THEN** o sistema processa a operação para a identidade autenticada

#### Scenario: Gestor tenta acessar perfil de outra conta
- **WHEN** o gestor solicita uma operação de perfil que identifica outra conta
- **THEN** o sistema nega a operação sem revelar ou alterar os dados dessa conta

### Requirement: APIs do gestor usam uma allowlist restrita
O backend MUST permitir ao gestor APIs do site público disponíveis a visitantes, APIs do Viveiro, consulta/cadastro de bolsistas, perfil próprio, login e preflight CORS; APIs privadas ou administrativas fora da allowlist MUST responder HTTP 403.

#### Scenario: Gestor usa APIs públicas e institucionais permitidas
- **WHEN** o gestor usa GET `/api/materials` e seus detalhes públicos, GET `/eventos/**`, POST `/api/substituicoes-botanicas` ou `/api/substituicoes-botanicas/acompanhar`, `/especies/**`, POST `/api/assistente-plantio/recomendar`, GET `/api/solicitacoes-muda/conversao`, POST `/api/solicitacoes-muda`, APIs de consulta/registro do Viveiro, GET/POST `/ifce/bolsistas`, GET/PUT `/usuarios/me` ou PUT `/usuarios/me/senha`
- **THEN** a API processa a requisição conforme seu contrato atual

#### Scenario: Gestor chama API fora da allowlist
- **WHEN** o gestor chama qualquer outra API, inclusive endpoints de dashboard, inventário, administração da Biblioteca ou endpoints administrativos da AMMA
- **THEN** o backend responde HTTP 403 sem executar a operação

### Requirement: Restrição do gestor não altera outros perfis
O sistema MUST preservar as permissões dos visitantes e dos papéis canônicos diferentes de `ROLE_GESTOR_IFCE`. Contas legadas convertidas para `ROLE_GESTOR_IFCE` MUST seguir a mesma restrição do gestor.

#### Scenario: Outro perfil mantém as permissões existentes
- **WHEN** visitante ou usuário autenticado com papel canônico diferente de `ROLE_GESTOR_IFCE` acessa uma página ou API já permitida
- **THEN** o sistema mantém o comportamento de autorização existente

#### Scenario: Gestor convertido segue a restrição canônica
- **WHEN** uma conta com o papel legado `ROLE_IFCE_GESTOR` é convertida e autentica como `ROLE_GESTOR_IFCE`
- **THEN** o sistema aplica a allowlist de páginas e APIs do gestor IFCE
