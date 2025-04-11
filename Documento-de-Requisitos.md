**Documento de Requisitos de Software - Laravel 12 USP Starter Kit**

**Versão:** 2.0
**Data:** 2025-04-10

## 1. Introdução

### 1.1 Propósito

Este documento especifica os requisitos funcionais, não funcionais, de interface e de dados para os subsistemas de registro de usuários, gerenciamento de perfil, recuperação de senha e administração de usuários/papéis/permissões do Laravel 12 USP Starter Kit. O objetivo é fornecer uma descrição detalhada e abrangente de como usuários (comunidade USP e externos) interagem com o sistema para criar contas, gerenciar seus perfis e recuperar acesso, e como administradores gerenciam usuários, seus papéis e permissões associadas.

### 1.2 Escopo

O escopo deste documento abrange os seguintes processos e funcionalidades:
*   Autenticação de usuários USP via Senha Única (SU) e registro implícito no primeiro acesso.
*   Criação/atualização de registro de usuário local com base nos dados da SU e, opcionalmente, do Replicado.
*   Definição do estado inicial de senha (`null`) e verificação de email (`now()`) para usuários USP via SU.
*   Atribuição automática do papel `usp_user` para usuários autenticados via SU.
*   Sincronização opcional de permissões baseadas em vínculos USP ativos.
*   Registro manual de usuários externos ou usuários USP via formulário web.
*   Validação dos dados de registro manual.
*   Criação de registro local para usuários registrados manualmente com senha hasheada e `email_verified_at` nulo.
*   Atribuição automática dos papéis `external_user` ou `usp_user` para usuários registrados manualmente.
*   Fluxo de verificação de email iniciado após registro manual ou alteração de email no perfil.
*   Visualização e edição do perfil do usuário logado (nome, email).
*   Atualização da senha local do usuário logado (requer senha atual).
*   Fluxo completo de recuperação de senha local esquecida (solicitação de link e redefinição).
*   Gerenciamento de usuários por administradores (listar, visualizar, editar, deletar).
*   Gerenciamento de papéis por administradores (listar, criar, editar, deletar, atribuir/revogar permissões).
*   Visualização de permissões disponíveis no sistema por administradores.
*   Atribuição/revogação de papéis e permissões diretas a usuários por administradores.
*   Requisitos de localização (português brasileiro como padrão) para interface, mensagens e emails.

Funcionalidades como autenticação de dois fatores, gerenciamento de sessões em outros dispositivos, exclusão de conta pelo próprio usuário e auditoria detalhada estão fora do escopo deste documento.

### 1.3 Definições, Acrônimos e Abreviações

*   **USP:** Universidade de São Paulo.
*   **SU:** Senha Única USP (sistema de autenticação OAuth1).
*   **Replicado:** Banco de Dados Replicado da USP (MSSQL ou Sybase ASE).
*   **codpes:** Código USP (Número USP) - identificador único para membros da comunidade USP.
*   **Usuário USP:** Membro da comunidade USP com SU ou registrado manualmente com `codpes`.
*   **Usuário Externo:** Usuário sem `codpes` registrado manualmente.
*   **Admin:** Usuário com o papel `admin`, possuindo permissões administrativas elevadas.
*   **Manager (Gerente):** Usuário com o papel `manager`, possuindo um subconjunto de permissões administrativas (ex: gerenciar usuários, mas não papéis/permissões).
*   **Socialite:** Pacote Laravel para autenticação OAuth (incluindo implementação customizada para SU).
*   **Starter Kit:** O presente projeto base (Laravel 12 USP Starter Kit).
*   **Spatie Permission:** Pacote `spatie/laravel-permission` para gerenciamento de papéis e permissões.
*   **DRS:** Documento de Requisitos de Software.
*   **FR:** Requisito Funcional.
*   **NFR:** Requisito Não Funcional.
*   **IF:** Requisito de Interface.
*   **DT:** Requisito de Dados.
*   **DEVE (SHALL/MUST):** Indica um requisito mandatório.
*   **NÃO DEVE (SHALL NOT/MUST NOT):** Indica uma proibição mandatório.
*   **DEVERIA (SHOULD):** Indica uma recomendação forte.
*   **NÃO DEVERIA (SHOULD NOT):** Indica uma forte não recomendação.
*   **PODE (MAY):** Indica uma funcionalidade opcional ou permissível.
*   **`__()`:** Função helper do Laravel para localização/tradução de strings.
*   **Vínculo:** Relação de um usuário com a USP (ex: Servidor, Docente, Alunogr).
*   **Papel (Role):** Agrupamento de permissões (armazenado via Spatie Permission).
*   **Permissão (Permission):** Ação específica permitida no sistema (armazenado via Spatie Permission).
*   **Password Broker:** Serviço do Laravel responsável pela lógica de reset de senha (facade `Password`).
*   **Form Request:** Classe customizada de Request no Laravel para encapsular lógica de validação e autorização.
*   **CRUD:** Create, Read, Update, Delete (operações básicas de gerenciamento de dados).
*   **Guard:** Mecanismo de autenticação do Laravel (ex: `web`, `api`).

### 1.4 Referências

*   Documentação oficial do Laravel 12.
*   Documentação do pacote `spatie/laravel-permission`.
*   Documentação do Laravel Socialite.
*   Documentação do Replicado USP.
*   Padrão IEEE 830 - Recommended Practice for Software Requirements Specifications.

### 1.5 Visão Geral do Documento

Este DRS é organizado nas seguintes seções principais:
*   **Seção 1:** Introdução, definindo o propósito, escopo, termos chave e referências.
*   **Seção 2:** Requisitos Funcionais, detalhando as funcionalidades específicas dos subsistemas de registro, verificação de email, gerenciamento de perfil, recuperação de senha e administração de usuários/papéis/permissões.
*   **Seção 3:** Requisitos Não Funcionais, abordando aspectos como segurança, localização, usabilidade, confiabilidade, manutenibilidade, testabilidade e tecnologia/UX.
*   **Seção 4:** Requisitos de Interface, descrevendo os elementos visuais e interações necessárias para as funcionalidades definidas.
*   **Seção 5:** Requisitos de Dados, especificando a estrutura das tabelas de banco de dados relevantes e os dados iniciais necessários.

## 2. Requisitos Funcionais

### 2.1 Registro de Usuário USP (Implícito via Senha Única)

*   **FR001:** O sistema **DEVE** apresentar um elemento de interface (ex: botão ou link) claramente identificado com o texto traduzível `__('Entrar com Senha Única USP')` na página de login (`/login`).
*   **FR002:** Ao clicar no elemento (FR001), o sistema **DEVE** iniciar o fluxo OAuth1 com o provedor Socialite `senhaunica`, redirecionando o usuário para o servidor de autenticação Senha Única USP (`Socialite::driver('senhaunica')->redirect()`).
*   **FR003:** O redirecionamento para a Senha Única (FR002) **DEVE** incluir o `callback_id` configurado na variável de ambiente `SENHAUNICA_CALLBACK_ID`.
*   **FR004:** O sistema **DEVE** prover uma rota de callback (configurada pela variável `SENHAUNICA_CALLBACK_URI`) que receba a resposta do servidor Senha Única.
*   **FR005:** Ao receber um callback bem-sucedido, a rota (FR004) **DEVE** invocar `Socialite::driver('senhaunica')->user()` para obter os dados do usuário autenticado.
*   **FR006:** O provedor Socialite `senhaunica` **DEVE** realizar a troca de tokens OAuth1 e buscar os dados do usuário no endpoint `usuariousp` da Senha Única.
*   **FR007:** Os dados retornados pelo provedor Socialite (FR006) **DEVEM** conter, no mínimo: `codpes` (Número USP), `nompes` (nome completo), `email` (email principal definido na SU), `emailUsp`, `emailAlternativo`, `telefone` e `vinculo` (um array estruturado contendo os vínculos do usuário com a USP).
*   **FR008:** O sistema **DEVE** usar o `codpes` (FR007) como identificador primário para localizar ou criar um usuário na tabela `users` local.
*   **FR009:** O sistema **DEVE** pesquisar na tabela `users` por um registro onde a coluna `codpes` corresponda ao `codpes` retornado (FR007) (`User::where('codpes', $codpes)->first()`).
*   **FR010:** Se nenhum usuário for encontrado (FR009), o sistema **DEVE** proceder com a criação de um novo usuário USP, seguindo os requisitos FR011 a FR018. Este cenário representa o primeiro acesso via Senha Única para este `codpes`.
*   **FR011:** Para criar um novo usuário USP, a determinação do email a ser armazenado **DEVE** seguir **ESTRITAMENTE** a seguinte ordem de prioridade, parando na primeira opção que retornar um valor não vazio/nulo:
    1.  O `email` principal retornado pelo provedor Socialite (FR007).
    2.  O email principal obtido via `ReplicadoService::buscarEmailPrincipal($codpes)`.
    3.  O email USP obtido via `ReplicadoService::buscarEmailUsp($codpes)`.
    4.  Qualquer email obtido via `ReplicadoService::buscarQualquerEmail($codpes)`.
*   **FR012:** Se, após todas as tentativas (FR011), nenhum email válido for encontrado, o sistema **DEVE** interromper o fluxo de login/registro, redirecionar para a página de login (`/login`) e apresentar uma mensagem de erro flash traduzível (`__('Falha ao obter e-mail da Senha Única USP ou Sistemas Corporativos. Por favor, tente novamente ou contate o suporte.')`).
*   **FR013:** A criação do novo usuário USP (FR010) **DEVE** ser feita usando `User::updateOrCreate()`, com `['codpes' => $codpes]` como identificador único e um array contendo `name` (vindo de `nompes`) e `email` (determinado em FR011) como dados.
*   **FR014:** O registro do novo usuário USP (FR013) **DEVE** ter o campo `email_verified_at` preenchido com a data e hora atuais (`now()`). O campo `password` **NÃO DEVE** ser definido ou alterado neste fluxo, permanecendo `null` por padrão para novos usuários SU.
*   **FR015:** Após a criação/atualização do usuário USP (FR013), o sistema **DEVE** atribuir-lhe o papel `usp_user` (guard `web`), garantindo que ele não possua mais o papel `external_user` (se aplicável). (`$user->syncRoles(['usp_user'])`).
*   **FR016:** Se um usuário USP existente for encontrado (FR009) e a variável de ambiente `SENHAUNICA_SYNC_USER_DATA_ON_LOGIN` for `true`, o sistema **DEVE** atualizar os campos `name` e `email` (usando a lógica de prioridade FR011) do usuário local com os dados mais recentes da SU *durante* a operação `updateOrCreate` (FR013). A senha **NÃO DEVE** ser alterada. O campo `email_verified_at` **DEVE** ser atualizado para `now()` se o email foi alterado *e* o novo email difere do antigo.
*   **FR017:** Se a variável de ambiente `SENHAUNICA_SYNC_PERMISSIONS_ON_LOGIN` for `true`, o sistema **DEVE**, após criar ou encontrar o usuário USP (FR013/FR016):
    1.  Obter a lista de vínculos USP ativos, prioritariamente do objeto Socialite (FR007) ou, se indisponível, via `ReplicadoService::buscarVinculosAtivos($codpes)`.
    2.  Mapear estes vínculos para nomes de permissões correspondentes (ex: `Servidor`, `Docente`) usando uma lógica definida (ex: `ReplicadoService::mapearVinculosParaPermissoes($vinculos)`).
    3.  Sincronizar (`$user->syncPermissions($permissions)`) as permissões mapeadas com o usuário, utilizando o guard especificado por `SENHAUNICA_PERMISSION_GUARD`.
*   **FR018:** Após concluir com sucesso a criação/atualização/sincronização (FR013-FR017), o sistema **DEVE** autenticar o usuário na sessão atual (`Auth::login($user)`).
*   **FR019:** Após autenticar o usuário (FR018), o sistema **DEVE** redirecioná-lo para a URL que ele tentava acessar antes da autenticação ou, caso contrário, para a rota `HOME` (`redirect()->intended(RouteServiceProvider::HOME)`).
*   **FR020:** Se o usuário negar a autorização na interface da Senha Única, o servidor SU **DEVE** redirecionar para a rota de callback (FR004) com um parâmetro indicando o erro (ex: `error=access_denied`).
*   **FR021:** Se a rota de callback detectar um erro de autorização negada (FR020), o sistema **DEVE** redirecionar para a página de login (`/login`) com uma mensagem de erro flash traduzível (`__('Você precisa autorizar a aplicação para continuar.')`).
*   **FR022:** Se ocorrer qualquer exceção durante a interação com o servidor Senha Única (FR005, FR006), o sistema **DEVE** capturá-la.
*   **FR023:** Ao capturar uma exceção da Senha Única (FR022), o sistema **DEVE** registrar os detalhes do erro usando `report($exception)`.
*   **FR024:** Ao capturar uma exceção da Senha Única (FR022), o sistema **DEVE** redirecionar para a página de login (`/login`) com uma mensagem de erro flash genérica e traduzível (`__('Falha ao autenticar com a Senha Única USP. Por favor, tente novamente ou contate o suporte.')`).
*   **FR025:** Se a configuração `onlyLocalUsers` no arquivo `config/auth.php` (ou via variável de ambiente correspondente) for `true`, o sistema **DEVE** verificar se o `codpes` do usuário autenticado via SU (FR007) existe na tabela `users` local ou se está presente nas listas `SENHAUNICA_ADMINS`, `SENHAUNICA_GERENTES` ou `SENHAUNICA_USERS` (configuradas via variáveis de ambiente).
*   **FR026:** Se `onlyLocalUsers` for `true` e a verificação (FR025) falhar (usuário não existe localmente e não está nas listas de permissão), o sistema **DEVE** invalidar a sessão atual (`session()->invalidate()`), regenerar o token CSRF (`session()->regenerateToken()`), e redirecionar para a página de login (`/login`) adicionando `?message=noLocalUser` à URL.
*   **FR027:** A página de login (`/login`) **DEVE** detectar o parâmetro `message=noLocalUser` (FR026) e exibir a mensagem de erro traduzível `__('O sistema só aceita usuários previamente cadastrados.')` de forma clara.

### 2.2 Registro de Usuário (Manual)

*   **FR028:** O sistema **DEVE** fornecer uma rota `GET /register` (nomeada `register`) que renderize a view `auth.register`. Esta rota **DEVE** ser acessível apenas para usuários não autenticados (middleware `guest`).
*   **FR029:** A view `auth.register` **DEVE** conter um formulário HTML com os seguintes campos de entrada:
    *   `name` (tipo texto, label `__('Nome')`, placeholder `__()`).
    *   `email` (tipo email, label `__('Email')`, placeholder `__()`).
    *   `user_type` (grupo de botões radio com valores `external_user` e `usp_user`, labels `__('Usuário Externo')` e `__('Usuário USP')`).
    *   `codpes` (tipo número, label `__('Número USP')`, placeholder `__()`, **condicionalmente visível** apenas quando `user_type` for `usp_user`).
    *   `password` (tipo password, label `__('Senha')`, placeholder `__()`).
    *   `password_confirmation` (tipo password, label `__('Confirmar Senha')`, placeholder `__()`).
    *   Um campo oculto para o token CSRF (`@csrf`).
    *   Um botão de submissão (texto `__('Registrar')`).
*   **FR030:** O formulário de registro (FR029) **DEVE** submeter os dados via método POST para a rota `/register`.
*   **FR031:** A rota POST `/register` **DEVE** utilizar um Form Request dedicado (ex: `App\Http\Requests\Auth\RegisterRequest`) para validação e autorização (a autorização `authorize()` DEVE retornar `true`).
*   **FR032:** As regras de validação (`rules()`) no Form Request (FR031) **DEVEM** ser:
    *   `name`: `['required', 'string', 'max:255']`.
    *   `email`: `['required', 'string', 'lowercase', 'email', 'max:255', Rule::unique('users', 'email')]`.
    *   `user_type`: `['required', Rule::in(['external_user', 'usp_user'])]`.
    *   `codpes`: `['required_if:user_type,usp_user', 'nullable', 'integer', 'digits_between:1,8', Rule::unique('users', 'codpes')->where('user_type', 'usp_user')]`.
    *   `password`: `['required', 'confirmed', Password::defaults()]`.
*   **FR033:** Se a validação (FR032) falhar, Laravel **DEVE** automaticamente redirecionar o usuário de volta para a página de registro (`/register`) com os erros de validação e os dados de entrada (exceto senha) flashados na sessão.
*   **FR034:** Se a validação (FR032) for bem-sucedida, a lógica do controlador ou ação associada **DEVE** criar um novo registro na tabela `users` usando `User::create()`.
*   **FR035:** Os dados passados para `User::create()` (FR034) **DEVEM** incluir:
    *   `name`: `$request->name`.
    *   `email`: `$request->email`.
    *   `password`: `Hash::make($request->password)`.
    *   `codpes`: `$request->codpes` (será `null` se `user_type` for `external_user`).
    *   `email_verified_at`: `null`.
    *   `user_type`: `$request->user_type`.
*   **FR036:** Após a criação bem-sucedida do usuário (FR034), o sistema **DEVE** atribuir o papel correspondente ao `user_type` (`external_user` ou `usp_user`) ao novo usuário, utilizando o guard `web` (`$user->assignRole($request->user_type)`).
*   **FR037:** Após atribuir o papel (FR036), o sistema **DEVE** disparar o evento `Illuminate\Auth\Events\Registered` passando a instância do usuário recém-criado.
*   **FR038:** Após disparar o evento (FR037), o sistema **DEVE** autenticar o novo usuário (`Auth::login($user)`).
*   **FR039:** Após autenticar o usuário (FR038), o sistema **DEVE** redirecioná-lo para a rota definida pela constante `HOME` no `RouteServiceProvider`.

### 2.3 Verificação de Email

*   **FR040:** O modelo `App\Models\User` **DEVE** implementar a interface `Illuminate\Contracts\Auth\MustVerifyEmail`.
*   **FR041:** O listener `Illuminate\Auth\Listeners\SendEmailVerificationNotification` **DEVE** estar configurado para ouvir o evento `Illuminate\Auth\Events\Registered`.
*   **FR042:** Quando o evento `Registered` é disparado (FR037) ou quando um usuário atualiza seu endereço de email para um novo valor (FR066), o sistema **DEVE** enviar (ou enfileirar) uma notificação de verificação de email para o endereço de email do usuário (`$user->sendEmailVerificationNotification()`).
*   **FR043:** O conteúdo e o assunto da notificação de verificação de email **DEVEM** ser traduzíveis usando os arquivos de linguagem do Laravel ou uma [notificação customizada](#verification-email-customization).
*   **FR044:** A notificação (FR042) **DEVE** incluir um link temporário e assinado digitalmente (gerado por `URL::temporarySignedRoute`) apontando para a rota nomeada `verification.verify`, contendo os parâmetros `{id}` e `{hash}`.
*   **FR045:** O sistema **DEVE** prover uma rota `GET /email/verify` (nomeada `verification.notice`) acessível apenas para usuários autenticados (middleware `auth`).
*   **FR046:** Se um usuário autenticado, mas não verificado, tentar acessar uma rota protegida pelo middleware `verified`, ele **DEVE** ser redirecionado para a rota `verification.notice`.
*   **FR047:** A view `auth.verify-email` (retornada pela rota FR045) **DEVE**:
    *   Informar ao usuário (texto `__()`) que ele precisa verificar seu email clicando no link enviado.
    *   Exibir uma mensagem de sucesso (texto `__()`) se um novo link foi enviado recentemente (baseado na flash data `session('status') === 'verification-link-sent'`).
    *   Conter um formulário com um botão (texto `__('Reenviar Email de Verificação')`) que submete uma requisição POST para a rota `verification.send`.
*   **FR048:** O sistema **DEVE** prover uma rota `GET /email/verify/{id}/{hash}` (nomeada `verification.verify`) protegida pelos middlewares `auth` e `signed`.
*   **FR049:** A rota `verification.verify` **DEVE** utilizar o Form Request `Illuminate\Foundation\Auth\EmailVerificationRequest` para validação automática da assinatura e do hash do usuário.
*   **FR050:** Se a requisição (FR049) for válida e o usuário autenticado ainda não tiver seu email verificado (`! $request->user()->hasVerifiedEmail()`), a rota **DEVE** chamar o método `$request->fulfill()`.
*   **FR051:** O método `fulfill()` (FR050) **DEVE** invocar `markEmailAsVerified()` no usuário e disparar o evento `Illuminate\Auth\Events\Verified`.
*   **FR052:** O método `markEmailAsVerified()` **DEVE** atualizar a coluna `email_verified_at` do usuário com a data/hora atual e persistir a alteração no banco de dados.
*   **FR053:** Após a verificação bem-sucedida (FR051), a rota `verification.verify` **DEVE** redirecionar o usuário para a rota `HOME` e incluir uma mensagem flash `status` traduzível (`__('Seu email foi verificado com sucesso!')`).
*   **FR054:** O sistema **DEVE** prover uma rota `POST /email/verification-notification` (nomeada `verification.send`) protegida pelos middlewares `auth` e `throttle:6,1`.
*   **FR055:** A rota `verification.send` **DEVE** verificar se o usuário autenticado já possui o email verificado (`$request->user()->hasVerifiedEmail()`). Se sim, **DEVE** redirecionar para `HOME`.
*   **FR056:** Se o usuário (FR055) não estiver verificado, a rota `verification.send` **DEVE** invocar `$request->user()->sendEmailVerificationNotification()`.
*   **FR057:** Após invocar o método de envio (FR056), a rota **DEVE** redirecionar de volta (`back()`) com a mensagem flash `status` traduzível (`__('Um novo link de verificação foi enviado para o seu endereço de e-mail.')`).

### 2.4 Gerenciamento de Perfil do Usuário

*   **FR058:** O sistema **DEVE** prover uma rota `GET /profile` (nomeada `profile.edit`) protegida pelo middleware `auth`.
*   **FR059:** A rota `profile.edit` **DEVE** retornar a view `profile.edit`.
*   **FR060:** A view `profile.edit` **DEVE** exibir as informações atuais do usuário autenticado: `name` e `email`. Se o usuário possuir um `codpes` (não nulo), este **DEVE** ser exibido, mas **NÃO DEVE** ser editável.
*   **FR061:** A view `profile.edit` **DEVE** conter um formulário para atualização de informações do perfil (seção "Informações do Perfil").
*   **FR062:** O formulário de informações do perfil **DEVE** conter campos editáveis para `name` e `email` (com labels `__()`), preenchidos com os valores atuais (`old('name', $user->name)`, `old('email', $user->email)`).
*   **FR063:** O formulário de informações do perfil **DEVE** submeter os dados via método `PATCH` para a rota `/profile` (nomeada `profile.update`), protegido por CSRF.
*   **FR064:** A rota `PATCH /profile` **DEVE** utilizar um Form Request dedicado (ex: `App\Http\Requests\ProfileUpdateRequest`) para validação e autorização (`authorize()` DEVE retornar `true`).
*   **FR065:** As regras de validação (`rules()`) no Form Request (FR064) **DEVEM** ser:
    *   `name`: `['required', 'string', 'max:255']`.
    *   `email`: `['required', 'string', 'lowercase', 'email', 'max:255', Rule::unique('users')->ignore($this->user()->id)]`.
*   **FR066:** Se a validação (FR065) falhar, Laravel **DEVE** redirecionar de volta para `/profile` com erros e input flashados.
*   **FR067:** Se a validação (FR065) for bem-sucedida, a lógica do controlador/ação **DEVE** preencher o modelo do usuário autenticado (`$request->user()`) com os dados validados (`$request->safe()->only(['name', 'email'])`).
*   **FR068:** Se o valor do campo `email` foi alterado (`$request->user()->isDirty('email')`), o sistema **DEVE** definir o campo `email_verified_at` do usuário como `null`.
*   **FR069:** Após preencher os dados (FR067) e potencialmente resetar a verificação (FR068), o sistema **DEVE** salvar o usuário (`$request->user()->save()`).
*   **FR070:** Se `email_verified_at` foi definido como `null` (FR068), o sistema **DEVE** imediatamente após salvar (FR069), disparar o envio da notificação de verificação de email para o *novo* endereço (`$request->user()->sendEmailVerificationNotification()`).
*   **FR071:** Após salvar com sucesso (FR069), o sistema **DEVE** redirecionar de volta para a rota `profile.edit` com a mensagem flash `status` igual a `'profile-updated'`.
*   **FR072:** A view `profile.edit` **DEVE** detectar a sessão flash `status === 'profile-updated'` e exibir uma mensagem de sucesso traduzível (`__('Perfil atualizado.')`).
*   **FR073:** A view `profile.edit` **DEVE** conter um formulário separado para atualização de senha (seção "Atualizar Senha").
*   **FR074:** O formulário de atualização de senha **DEVE** conter campos para `current_password` (tipo password, label `__('Senha Atual')`), `password` (nova senha, tipo password, label `__('Nova Senha')`) e `password_confirmation` (tipo password, label `__('Confirmar Nova Senha')`).
*   **FR075:** O formulário de atualização de senha **DEVE** submeter os dados via método `PUT` para a rota `/password` (nomeada `password.update`), protegido por CSRF.
*   **FR076:** A rota `PUT /password` **DEVE** validar os dados usando `$request->validate()` ou um Form Request. As regras **DEVEM** ser:
    *   `current_password`: `['required', 'string', 'current_password']`.
    *   `password`: `['required', 'string', 'confirmed', Password::defaults()]`.
*   **FR077:** Se a validação (FR076) falhar, Laravel **DEVE** redirecionar de volta para `/profile` com erros (potencialmente em um error bag nomeado `updatePassword`) e input flashados.
*   **FR078:** Se a validação (FR076) for bem-sucedida, a lógica do controlador/ação **DEVE** atualizar o campo `password` do usuário autenticado com `Hash::make($request->input('password'))` e salvar o usuário (`$request->user()->save()`).
*   **FR079:** Após salvar a nova senha (FR078), o sistema **DEVE** redirecionar de volta para a rota `profile.edit` com a mensagem flash `status` igual a `'password-updated'`.
*   **FR080:** A view `profile.edit` **DEVE** detectar a sessão flash `status === 'password-updated'` e exibir uma mensagem de sucesso traduzível (`__('Senha atualizada.')`).
*   **FR081:** A seção de atualização de senha (FR073) na view `profile.edit` **DEVE** ser exibida apenas se o usuário autenticado possuir uma senha local definida (campo `password` não é `null`). Se for `null`, **DEVE** exibir uma mensagem informativa traduzível (`__('Usuários autenticados via Senha Única devem definir uma senha local antes de poder alterá-la.')` ou similar).

### 2.5 Recuperação de Senha (Esqueci Minha Senha)

*   **FR082:** O sistema **DEVE** prover uma rota `GET /forgot-password` (nomeada `password.request`) acessível apenas para usuários não autenticados (middleware `guest`).
*   **FR083:** A rota `password.request` **DEVE** retornar a view `auth.forgot-password`.
*   **FR084:** A view `auth.forgot-password` **DEVE** conter um formulário com um campo `email` (tipo email, label `__()`) e um botão (texto `__('Enviar Link de Redefinição de Senha')`). **DEVE** também exibir mensagens de status ou erro flashadas (ver FR087).
*   **FR085:** O formulário (FR084) **DEVE** submeter via POST para a rota `/forgot-password` (nomeada `password.email`), protegida por CSRF.
*   **FR086:** A rota `password.email` **DEVE** validar o campo `email` (`['required', 'email']`). Se falhar, **DEVE** redirecionar de volta com erro.
*   **FR087:** Se a validação (FR086) for bem-sucedida, a rota **DEVE** invocar `Password::sendResetLink($request->only('email'))`. O sistema **DEVE** então redirecionar de volta (`back()`) com a mensagem flash `status` (se sucesso, `__($status)`) ou com erro no campo `email` (se falha, `__($status)`).
*   **FR088:** O sistema **DEVE** prover uma rota `GET /reset-password/{token}` (nomeada `password.reset`) acessível apenas para usuários não autenticados (middleware `guest`).
*   **FR089:** A rota `password.reset` **DEVE** retornar a view `auth.reset-password`, passando o parâmetro `$token` da rota para a view.
*   **FR090:** A view `auth.reset-password` **DEVE** conter um formulário com campos `email`, `password` (tipo password), `password_confirmation` (tipo password), um campo oculto `token` (preenchido com o `$token` da rota) e um botão (texto `__('Redefinir Senha')`). Os labels **DEVEM** ser traduzíveis.
*   **FR091:** O formulário (FR090) **DEVE** submeter via POST para a rota `/reset-password` (nomeada `password.update`), protegida por CSRF.
*   **FR092:** A rota `password.update` **DEVE** validar os dados (`['token' => 'required', 'email' => 'required|email', 'password' => ['required', 'confirmed', Password::defaults()]]`). Se falhar, **DEVE** redirecionar de volta com erros e input `email` flashado.
*   **FR093:** Se a validação (FR092) for bem-sucedida, a rota **DEVE** invocar `Password::reset($credentials, $callback)`, onde `$credentials` contém `email`, `password`, `password_confirmation`, `token`.
*   **FR094:** O callback passado para `Password::reset` (FR093) **DEVE** receber `$user` e `$password` e executar: `$user->forceFill(['password' => Hash::make($password)])->setRememberToken(Str::random(60)); $user->save(); event(new PasswordReset($user));`.
*   **FR095:** Se `Password::reset` (FR093) retornar `Password::PasswordReset`, a rota **DEVE** redirecionar para `/login` com a mensagem flash `status` (`__($status)`).
*   **FR096:** Se `Password::reset` (FR093) retornar qualquer outro status (erro), a rota **DEVE** redirecionar de volta (`back()`) com input `email` flashado e um erro no campo `email` (`__($status)`).

### 2.6 Administração de Usuários, Papéis e Permissões

*   **FR097:** O sistema **DEVE** fornecer uma interface de administração (acessível via um grupo de rotas prefixado, ex: `/admin`) protegida por middleware `auth` e uma verificação de permissão (ex: `can:access admin panel`).
*   **FR098 (Listar Usuários):** O sistema **DEVE** fornecer uma rota `GET /admin/users` (nome `admin.users.index`, permissão `list users`) que exiba uma lista paginada de todos os usuários registrados. A lista **DEVE** incluir ID, Nome, Email, `codpes` (se aplicável), Papel(éis) Principal(is) e status de verificação de email. **DEVE** incluir links para visualizar/editar e deletar cada usuário.
*   **FR099 (Visualizar Usuário):** O sistema **DEVE** fornecer uma rota `GET /admin/users/{user}` (nome `admin.users.show`, permissão `view users`) que exiba os detalhes de um usuário específico, incluindo todos os seus papéis e permissões diretas.
*   **FR100 (Editar Usuário - View):** O sistema **DEVE** fornecer uma rota `GET /admin/users/{user}/edit` (nome `admin.users.edit`, permissão `edit users`) que exiba um formulário para editar o nome e o email do usuário, e para atribuir/revogar papéis.
*   **FR101 (Editar Usuário - Formulário):** O formulário (FR100) **DEVE** permitir a modificação dos campos `name` e `email`. **DEVE** apresentar uma lista (ex: checkboxes, multi-select) de todos os papéis disponíveis no guard `web`, marcando os papéis atualmente atribuídos ao usuário. **PODE** opcionalmente apresentar uma lista similar para permissões diretas.
*   **FR102 (Atualizar Usuário - Ação):** O sistema **DEVE** fornecer uma rota `PUT/PATCH /admin/users/{user}` (nome `admin.users.update`, permissão `edit users`) para processar a submissão do formulário (FR101).
*   **FR103 (Atualizar Usuário - Lógica):** A rota (FR102) **DEVE** validar os dados (nome obrigatório, email obrigatório/único ignorando o próprio usuário). Se válido, **DEVE** atualizar os detalhes do usuário e sincronizar seus papéis (usando `$user->syncRoles($request->input('roles', []))`). Se permissões diretas forem gerenciadas, **DEVE** sincronizá-las também (`$user->syncPermissions(...)`). **DEVE** redirecionar para a página de visualização ou edição com mensagem de sucesso (`__()`). Se inválido, redirecionar de volta com erros.
*   **FR104 (Deletar Usuário - Ação):** O sistema **DEVE** fornecer uma rota `DELETE /admin/users/{user}` (nome `admin.users.destroy`, permissão `delete users`) para remover um usuário.
*   **FR105 (Deletar Usuário - Lógica):** A rota (FR104) **DEVE** solicitar confirmação (via JavaScript ou página intermediária). Se confirmado, **DEVE** deletar o usuário (`$user->delete()`, considerando soft deletes se aplicável) e redirecionar para a lista de usuários com mensagem de sucesso (`__()`).
*   **FR106 (Listar Papéis):** O sistema **DEVE** fornecer uma rota `GET /admin/roles` (nome `admin.roles.index`, permissão `manage roles`) que exiba uma lista de todos os papéis definidos no guard `web`. A lista **DEVE** incluir o nome do papel e links para editar/deletar. **DEVE** incluir um link para criar um novo papel.
*   **FR107 (Criar Papel - View):** O sistema **DEVE** fornecer uma rota `GET /admin/roles/create` (nome `admin.roles.create`, permissão `manage roles`) que exiba um formulário para criar um novo papel.
*   **FR108 (Criar Papel - Formulário):** O formulário (FR107) **DEVE** conter um campo para o nome do papel e uma lista (ex: checkboxes, multi-select) de todas as permissões disponíveis no guard `web`.
*   **FR109 (Salvar Papel - Ação):** O sistema **DEVE** fornecer uma rota `POST /admin/roles` (nome `admin.roles.store`, permissão `manage roles`) para processar a criação do novo papel.
*   **FR110 (Salvar Papel - Lógica):** A rota (FR109) **DEVE** validar o nome do papel (obrigatório, único na tabela `roles` para o guard `web`). Se válido, **DEVE** criar o papel (`Role::create(['name' => ..., 'guard_name' => 'web'])`) e sincronizar as permissões selecionadas (`$role->syncPermissions($request->input('permissions', []))`). **DEVE** redirecionar para a lista de papéis com mensagem de sucesso (`__()`). Se inválido, redirecionar de volta com erros.
*   **FR111 (Editar Papel - View):** O sistema **DEVE** fornecer uma rota `GET /admin/roles/{role}/edit` (nome `admin.roles.edit`, permissão `manage roles`) que exiba um formulário para editar um papel existente, preenchido com os dados atuais (nome e permissões selecionadas).
*   **FR112 (Atualizar Papel - Ação):** O sistema **DEVE** fornecer uma rota `PUT/PATCH /admin/roles/{role}` (nome `admin.roles.update`, permissão `manage roles`) para processar a atualização do papel.
*   **FR113 (Atualizar Papel - Lógica):** A rota (FR112) **DEVE** validar o nome do papel (obrigatório, único ignorando o papel atual). Se válido, **DEVE** atualizar o nome do papel e sincronizar suas permissões (`$role->syncPermissions(...)`). **DEVE** redirecionar para a lista de papéis com mensagem de sucesso (`__()`). Se inválido, redirecionar de volta com erros.
*   **FR114 (Deletar Papel - Ação):** O sistema **DEVE** fornecer uma rota `DELETE /admin/roles/{role}` (nome `admin.roles.destroy`, permissão `manage roles`) para remover um papel.
*   **FR115 (Deletar Papel - Lógica):** A rota (FR114) **DEVE** solicitar confirmação. Se confirmado, **DEVE** deletar o papel (`$role->delete()`) e redirecionar para a lista de papéis com mensagem de sucesso (`__()`). Papéis atribuídos a usuários **NÃO DEVEM** ser deletáveis diretamente (a interface DEVE impedir ou a lógica DEVE falhar com erro).
*   **FR116 (Listar Permissões):** O sistema **DEVE** fornecer uma rota `GET /admin/permissions` (nome `admin.permissions.index`, permissão `manage permissions` ou `manage roles`) que exiba uma lista de todas as permissões disponíveis no guard `web`.

### 2.7 Log de Atividades do Sistema

*   **FR117 (Rastreamento de Ações):** O sistema **DEVE** registrar (logar) as principais ações realizadas pelos usuários autenticados e pelo sistema. As ações a serem registradas **DEVEM** incluir, no mínimo:
    *   **Autenticação:** Login bem-sucedido (SU e local), Logout, Falha de login (com email/IP).
    *   **Registro:** Criação de novo usuário (manual e SU implícito).
    *   **Verificação de Email:** Solicitação de reenvio de link, Confirmação de email bem-sucedida.
    *   **Recuperação de Senha:** Solicitação de link de reset, Reset de senha bem-sucedido.
    *   **Gerenciamento de Perfil:** Atualização de informações do perfil (com detalhes das alterações se possível), Atualização de senha local.
    *   **Admin - Usuários:** Criação (se aplicável), Atualização (com detalhes), Deleção (incluindo soft delete/force delete), Atribuição/Revogação de Papéis, Atribuição/Revogação de Permissões Diretas.
    *   **Admin - Papéis:** Criação, Atualização (com detalhes das permissões alteradas), Deleção.
*   **FR118 (Dados do Log):** Cada entrada de log (FR117) **DEVE** armazenar, no mínimo:
    *   Identificador do usuário que realizou a ação (Causer: ID e Tipo - ex: `App\Models\User`). Se a ação for do sistema ou por usuário não autenticado (ex: falha de login), o causer **PODE** ser nulo ou indicar 'system'.
    *   Tipo e ID do objeto principal afetado pela ação (Subject: ID e Tipo - ex: `App\Models\User`, `App\Models\Role`). O subject **PODE** ser nulo para ações gerais (ex: logout).
    *   Nome ou descrição da ação/evento (ex: 'created', 'updated', 'logged in', 'role assigned').
    *   Um campo de propriedades (JSON) para armazenar dados contextuais adicionais relevantes (ex: endereço IP na falha de login, papéis/permissões atribuídos/revogados, dados alterados em uma atualização `['old' => ..., 'attributes' => ...]`).
    *   Timestamp da ocorrência da ação.
*   **FR119 (Implementação de Log):** A implementação do log de atividades **DEVERIA** utilizar o pacote `spatie/laravel-activitylog` para aproveitar seus recursos de observação de modelos, rastreamento de causador/sujeito e armazenamento de propriedades.
*   **FR120 (Registro Automático de CRUD):** O pacote `spatie/laravel-activitylog` **DEVERIA** ser configurado para registrar automaticamente eventos de `created`, `updated`, `deleted` para os modelos `User` e `Role` (e outros relevantes, se houver). Os eventos registrados **DEVEM** incluir os atributos alterados no log (`logChanges()`).
*   **FR121 (Registro de Eventos de Autenticação):** Listeners **DEVEM** ser criados e registrados para os eventos de autenticação padrão do Laravel (`Login`, `Logout`, `Failed`, `Registered`, `PasswordReset`, `Verified`) para registrar as atividades correspondentes (FR117) usando o serviço de log.
*   **FR122 (Registro de Ações Manuais):** Ações que não são cobertas automaticamente por observers de modelo ou listeners de eventos padrão (ex: atribuição/revogação de papéis/permissões, solicitação de reset de senha, reenvio de verificação) **DEVEM** ser registradas manualmente nos respectivos controladores/ações/serviços usando o helper `activity()` ou método equivalente do `spatie/laravel-activitylog`.
*   **FR123 (Contexto Automático):** O sistema **PODE** utilizar o [Laravel Context](/docs/12.x/context) para adicionar automaticamente informações como `trace_id` ou `user_id` (se autenticado) a *todas* as entradas de log geradas durante uma requisição ou job, incluindo os logs de atividade.
*   **FR124 (Visualização de Logs - Rota):** O sistema **DEVE** fornecer uma rota `GET /admin/logs` (nome `admin.logs.index`, permissão `view activity log`) que exiba a interface de visualização de logs de atividade.
*   **FR125 (Visualização de Logs - Conteúdo):** A interface (FR124) **DEVE** exibir uma lista paginada e em ordem cronológica inversa dos logs de atividade registrados (FR118).
*   **FR126 (Visualização de Logs - Detalhes):** A lista (FR125) **DEVE** exibir colunas para Timestamp, Causador (Nome ou identificador), Ação/Evento, Sujeito (Tipo e ID clicável, se aplicável) e uma breve descrição ou resumo.
*   **FR127 (Visualização de Logs - Filtros):** A interface (FR124) **DEVERIA** fornecer opções para filtrar os logs por:
    *   Causador (ex: selecionar um usuário).
    *   Tipo de Sujeito (ex: `User`, `Role`).
    *   Ação/Evento (ex: `created`, `updated`, `logged in`).
    *   Intervalo de Datas.
*   **FR128 (Visualização de Logs - Detalhe Completo):** A interface **DEVERIA** permitir visualizar todos os detalhes de uma entrada de log específica, incluindo o conteúdo completo do campo de propriedades (JSON).

## 3. Requisitos Não Funcionais

*   **NFR001 (Segurança):** Todas as senhas locais **DEVEM** ser armazenadas utilizando hashing seguro e atualizado (`Hash::make()`).
*   **NFR002 (Segurança):** Credenciais de serviços externos (SU, Replicado, Mailer, etc.) **DEVEM** ser gerenciadas exclusivamente via variáveis de ambiente e o arquivo `.env` **NÃO DEVE** ser versionado.
*   **NFR003 (Segurança):** Todas as rotas `web` que alteram estado (POST, PUT, PATCH, DELETE) **DEVEM** ser protegidas contra CSRF.
*   **NFR004 (Segurança):** Links de verificação de email e reset de senha **DEVEM** ser assinados digitalmente (`signed` middleware) e ter um tempo de expiração limitado (configurável via `auth.verification.expire` e `auth.passwords.{broker}.expire`).
*   **NFR005 (Segurança):** O acesso às rotas de administração (`/admin/*`) **DEVE** ser restrito a usuários autenticados com papéis/permissões apropriados (ex: `admin`, `manager` e permissões granulares como `list users`, `edit users`, etc.). A verificação **DEVE** ser feita via middleware (`can:`).
*   **NFR006 (Localização):** Toda a interface textual visível ao usuário (views, mensagens de erro/sucesso, emails) **DEVE** ser internacionalizável usando as funções `__()` ou `trans_choice()` e arquivos de linguagem (`lang/`). O idioma padrão **DEVE** ser Português do Brasil (`pt_BR`).
*   **NFR007 (Usabilidade):** Os fluxos de usuário (registro, login, perfil, recuperação de senha) e de administração **DEVEM** ser intuitivos. Mensagens de feedback (sucesso, erro, informação) **DEVEM** ser claras, concisas, traduzidas e apresentadas de forma consistente.
*   **NFR008 (Confiabilidade):** Falhas temporárias na comunicação com serviços externos (SU, Replicado, Mailer) **DEVEM** ser registradas (`report()`) e tratadas graciosamente, informando o usuário sobre a impossibilidade de completar a ação, sem travar a aplicação.
*   **NFR009 (Manutenibilidade):** O código PHP **DEVE** aderir ao padrão PSR-12. Laravel Pint **DEVE** ser configurado para verificar e corrigir o estilo.
*   **NFR010 (Manutenibilidade):** A lógica de validação e autorização para requisições HTTP **DEVE** ser encapsulada em Form Requests.
*   **NFR011 (Manutenibilidade):** A lógica de interação com o banco de dados Replicado **DEVE** estar centralizada em uma classe de serviço (`App\Services\ReplicadoService`).
*   **NFR012 (Testabilidade):** Todos os Requisitos Funcionais **DEVEM** ter cobertura de testes automatizados (Feature e/ou Unit). Dependências externas **DEVEM** ser mockadas/fakadas (`Mail::fake()`, `Notification::fake()`, `Password::fake()`, mocks para Socialite/ReplicadoService). Testes **DEVEM** verificar redirecionamentos, estado da sessão, dados flash, conteúdo de views (quando aplicável) e interações com o banco de dados (`assertDatabaseHas`, `assertDatabaseMissing`).
*   **NFR013 (Performance):** Consultas ao Replicado **DEVEM** ser otimizadas e, se possível, cacheadas para evitar sobrecarga no sistema de origem. Opcionalmente, pode-se usar filas para sincronização de dados em background.
*   **NFR014 (Tecnologia):** O Starter Kit **PODE** oferecer variantes usando Livewire ou Inertia (Vue/React) para as interfaces de perfil e administração, mas a funcionalidade principal **DEVE** ser garantida com Blade puro e formulários HTML tradicionais.
*   **NFR015 (Performance - Log):** O registro de logs de atividade (FR117) **NÃO DEVE** introduzir latência perceptível nas operações do usuário. A implementação (`spatie/laravel-activitylog` ou customizada) **PODE** utilizar filas para registrar logs de forma assíncrona se necessário para performance.
*   **NFR016 (Armazenamento - Log):** Uma política de retenção de logs **DEVERIA** ser implementada. O sistema **DEVE** fornecer (ou utilizar a funcionalidade do `spatie/laravel-activitylog`) um comando Artisan (ex: `activitylog:clean`) que **PODE** ser agendado (`schedule`) para remover entradas de log mais antigas que um período configurável (ex: 90 dias, definido via variável de ambiente `ACTIVITY_LOG_RETENTION_DAYS`).
*   **NFR017 (Segurança - Log):** O acesso à interface de visualização de logs (FR124) **DEVE** ser estritamente controlado pela permissão `view activity log`. Dados sensíveis registrados no log (ex: valores antigos/novos de campos específicos) **DEVEM** ser revisados para garantir que não expõem informações confidenciais indevidamente. O pacote `spatie/laravel-activitylog` oferece recursos para mascarar ou evitar o log de atributos específicos (`dontLogIfAttributesChangedOnly`, `logExcept`).
*   **NFR018 (Manutenibilidade - Log):** A lógica de log **DEVE** ser centralizada e desacoplada da lógica de negócio principal, preferencialmente usando listeners, observers e o pacote `spatie/laravel-activitylog`.

## 4. Requisitos de Interface

*   **IF001 (Login - /login):** **DEVE** conter campos para `email` e `password` (com labels `__()`), checkbox "Lembrar-me" (`__()`), botão de login local (`__('Entrar')`), botão/link para Senha Única (`__('Entrar com Senha Única USP')`), link para esqueci senha (`__('Esqueceu sua senha?')`), link para registro (se habilitado, `__('Registrar-se')`), e áreas para exibir erros (flash `email`, `status`, mensagem `noLocalUser`).
*   **IF002 (Registro - /register):** **DEVE** conter campos `name`, `email`, `password`, `password_confirmation` (labels/placeholders `__()`), radio buttons `user_type` (`__('Externo')`, `__('USP')`), campo `codpes` (label/placeholder `__()`) visível condicionalmente, botão (`__('Registrar')`), e áreas de erro de validação (`@error`).
*   **IF003 (Aviso Verificação Email - /email/verify):** **DEVE** exibir mensagem informativa (`__()`), mensagem de sucesso de reenvio (se `status == 'verification-link-sent'`, `__()`), e botão/formulário para reenviar (POST para `verification.send`, texto `__('Reenviar Email de Verificação')`).
*   **IF004 (Edição de Perfil - /profile):** **DEVE** conter duas seções distintas:
    *   **Informações:** Campos `name` e `email` (editáveis, labels `__()`, preenchidos com dados atuais/`old()`). Exibição não editável de `codpes` se usuário for USP (label `__()`). Botão `__('Salvar')`. Mensagem de status pós-salvamento (flash `status == 'profile-updated'`, `__('Perfil atualizado.')`). Área para erros de validação. Indicação se o email não está verificado (`__()`).
    *   **Atualizar Senha:** Campos `current_password`, `password`, `password_confirmation` (tipo password, labels `__()`). Botão `__('Salvar')`. Mensagem de status pós-salvamento (flash `status == 'password-updated'`, `__('Senha atualizada.')`). Área para erros de validação. Esta seção **DEVE** estar visualmente distinta e indicar (ou estar desabilitada) se o usuário não possui senha local definida.
*   **IF005 (Solicitar Reset Senha - /forgot-password):** **DEVE** conter campo `email` (label `__()`) e botão (`__('Enviar Link de Redefinição de Senha')`). Link para Login (`__('Voltar ao Login')`). Área para mensagens de status/erro flash (`status`, `email`).
*   **IF006 (Redefinir Senha - /reset-password/{token}):** **DEVE** conter campos `email`, `password`, `password_confirmation` (labels `__()`, `email` preenchido com `old('email')`), campo oculto `token`, e botão (`__('Redefinir Senha')`). Área para erros de validação (`@error`).
*   **IF007 (Admin - Listar Usuários - /admin/users):** **DEVE** apresentar uma tabela paginada com colunas para ID, Nome, Email, Número USP (se aplicável), Papel(éis), Status Verificação Email. **DEVE** conter links/botões para "Visualizar", "Editar", "Deletar" por usuário. **DEVE** conter um botão/link para "Criar Usuário" (se aplicável, pode ser via registro manual apenas).
*   **IF008 (Admin - Visualizar/Editar Usuário - /admin/users/{user}/edit):** **DEVE** apresentar os detalhes do usuário. **DEVE** permitir edição de `name` e `email`. **DEVE** apresentar uma interface clara (ex: multi-select, checkboxes) para visualizar e modificar os papéis associados ao usuário (guard `web`). **PODE** apresentar interface similar para permissões diretas. **DEVE** conter botão "Salvar Alterações" (`__()`).
*   **IF009 (Admin - Listar Papéis - /admin/roles):** **DEVE** apresentar uma tabela com Nome do Papel. **DEVE** conter links/botões para "Editar", "Deletar" por papel. **DEVE** conter um botão/link para "Criar Papel" (`__()`).
*   **IF010 (Admin - Criar/Editar Papel - /admin/roles/create, /admin/roles/{role}/edit):** **DEVE** apresentar campo para `name` (nome do papel). **DEVE** apresentar interface (ex: multi-select, checkboxes) para selecionar as permissões (guard `web`) a serem associadas a este papel. **DEVE** conter botão "Salvar" (`__()`).
*   **IF011 (Admin - Listar Permissões - /admin/permissions):** **DEVE** apresentar uma lista (não necessariamente tabela) de todas as permissões registradas no guard `web`.
*   **IF012 (Consistência Visual):** Todas as interfaces administrativas e de usuário **DEVEM** seguir um estilo visual consistente, preferencialmente utilizando os componentes e estilos definidos pelo Starter Kit (ex: Tailwind, Livewire/Flux, Inertia/shadcn).
*   **IF013 (Feedback de Ações):** Ações de CRUD na área administrativa (criar, atualizar, deletar) **DEVEM** fornecer feedback claro ao administrador (ex: mensagens flash `__()` de sucesso ou erro). Ações destrutivas (deletar) **DEVEM** requerer confirmação.
*   **IF014 (Admin - Visualização de Logs - /admin/logs):**
    *   **DEVE** apresentar uma tabela paginada com logs em ordem cronológica inversa.
    *   Colunas da tabela **DEVEM** incluir: Data/Hora, Usuário (Causador), Ação, Recurso (Sujeito), Descrição/Detalhes (Resumo).
    *   **DEVE** incluir controles de filtro (dropdowns/campos de texto) para Usuário, Ação e Tipo de Recurso. **DEVE** incluir seletores de data (inicial/final) para filtrar por período.
    *   **DEVE** incluir um link/botão em cada linha para visualizar os detalhes completos do log.
    *   **PODE** incluir um modal ou página separada para exibir os detalhes completos, incluindo o campo `properties` formatado.

## 5. Requisitos de Dados

*   **DT001 (Tabela `users`):** **DEVE** conter, no mínimo, as colunas: `id` (PK, auto-increment), `name` (string), `email` (string, unique), `email_verified_at` (timestamp, nullable), `password` (string, nullable), `remember_token` (string, nullable), `created_at` (timestamp), `updated_at` (timestamp), `codpes` (integer/string, nullable, **deve ter índice único condicional ou validação única**). **DEVE** incluir `user_type` (string, index) para diferenciar `usp_user` de `external_user`.
*   **DT002 (Tabela `password_reset_tokens`):** **DEVE** existir conforme padrão Laravel (`email` [index], `token` [primary], `created_at`).
*   **DT003 (Tabelas Spatie Permission):** As tabelas `roles`, `permissions`, `model_has_roles`, `model_has_permissions`, `role_has_permissions` **DEVEM** existir conforme padrão do pacote, configuradas para os guards `web` e `SENHAUNICA_PERMISSION_GUARD`.
*   **DT004 (Seeder - Papéis):** Um Seeder **DEVE** existir para garantir a criação dos papéis base no guard `web`: `admin`, `manager`, `usp_user`, `external_user`.
*   **DT005 (Seeder - Permissões):** Um Seeder **DEVE** existir para garantir a criação das permissões administrativas básicas no guard `web`: `access admin panel`, `list users`, `view users`, `edit users`, `delete users`, `manage roles`, `manage permissions`. **PODE** opcionalmente criar permissões baseadas em vínculos USP (ex: `Servidor`, `Docente`) no guard `SENHAUNICA_PERMISSION_GUARD`.
*   **DT007 (Tabela `activity_log`):** Se o pacote `spatie/laravel-activitylog` for utilizado (FR119), a tabela `activity_log` **DEVE** ser criada usando a migração fornecida pelo pacote. A estrutura mínima esperada inclui colunas para `log_name`, `description`, `subject_type`, `subject_id`, `event`, `causer_type`, `causer_id`, `properties`, `batch_uuid`, `created_at`, `updated_at`. **DEVEM** existir índices apropriados nessas colunas para otimizar a consulta e filtragem (normalmente já inclusos na migração do pacote).
*   **DT008 (Permissão - Log):** Uma permissão chamada `view activity log` **DEVE** ser criada (DT005) e atribuída ao papel `admin` (DT004) no guard `web`. **PODE** ser atribuída ao papel `manager` também, se desejado.