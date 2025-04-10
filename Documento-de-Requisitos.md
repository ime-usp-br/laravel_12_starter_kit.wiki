# Documento de Requisitos de Software - Laravel 12 USP Starter Kit

**Versão:** 0.1
**Data:** 2025-04-10

**Nota:** Este documento de requisitos servirá como base para a criação de um plano de ação detalhado. A criação do plano de ação não faz parte do escopo deste documento.

## 1. Introdução

### 1.1 Propósito

Este documento especifica os requisitos funcionais e não funcionais para o subsistema de registro de usuários do Laravel 12 USP Starter Kit. O objetivo é detalhar exaustivamente como novos usuários, tanto da comunidade USP (via Senha Única) quanto externos (via registro manual), são incorporados ao sistema, incluindo a configuração inicial de seus dados, papéis, permissões e estado de verificação de email.

### 1.2 Escopo

O escopo deste documento abrange os seguintes processos e funcionalidades relacionados ao registro de usuários:
*   Registro implícito de usuários USP através da autenticação via Senha Única (primeiro acesso).
*   Criação de registro de usuário local com base nos dados fornecidos pela Senha Única e pelo Banco de Dados Replicado.
*   Definição do estado inicial da senha para usuários USP (`null`).
*   Definição do estado inicial de verificação de email para usuários USP (`email_verified_at = now()`).
*   Atribuição automática do papel `usp_user`.
*   Sincronização opcional de permissões de vínculo USP (baseado em configuração `.env`).
*   Registro manual de usuários externos através de formulário (nome, email, senha).
*   Validação dos dados fornecidos no registro manual.
*   Criação de registro de usuário local para usuários externos com senha hasheada e `email_verified_at` nulo.
*   Atribuição automática do papel `external_user`.
*   Disparo do evento `Registered` para usuários externos.
*   Início do fluxo de verificação de email para usuários externos.
*   Requisitos de localização para toda a interface e mensagens relacionadas ao registro.

Funcionalidades como login de usuários existentes, reset de senha, definição de senha local para usuários USP, e gerenciamento detalhado de permissões pós-registro estão fora do escopo deste documento específico, embora sejam mencionadas contextualmentes.

### 1.3 Definições, Acrônimos e Abreviações

*   **USP:** Universidade de São Paulo.
*   **Senha Única:** Sistema centralizado de autenticação OAuth1 da USP.
*   **codpes:** Código USP (Número USP), identificador numérico único para membros da comunidade USP.
*   **Replicado:** Banco de Dados Replicado da USP (MSSQL ou Sybase ASE, sendo MSSQL o recomendado).
*   **Usuário USP:** Membro da comunidade USP com Senha Única ativa.
*   **Usuário Externo:** Usuário sem vínculo formal com a USP ou que se registra manualmente.
*   **Socialite:** Pacote Laravel para autenticação OAuth. Neste contexto, refere-se à implementação customizada para Senha Única USP dentro do starter kit.
*   **Starter Kit:** O presente projeto base (Laravel 12 USP Starter Kit).
*   **TALL Stack:** Tailwind CSS, Alpine.js, Livewire, Laravel.
*   **DRS:** Documento de Requisitos de Software.
*   **FR:** Requisito Funcional.
*   **NFR:** Requisito Não Funcional.
*   **IF:** Requisito de Interface.
*   **DT:** Requisito de Dados.
*   **RFC 2119:** Termos chave (DEVE, NÃO DEVE, PODERIA, etc.) usados para indicar níveis de obrigatoriedade conforme tradução adotada.
*   `__()`: Função helper do Laravel para localização/tradução de strings.
*   **Vínculo:** Relação de um usuário com a USP (ex: Servidor, Docente, Alunogr).
*   **Papel (Role):** Agrupamento de permissões (ex: `admin`, `usp_user`).
*   **Permissão (Permission):** Ação específica permitida no sistema.

### 1.4 Referências

*   Documentação interna do Laravel 12 USP Starter Kit (arquivos `.md` fornecidos como contexto).
*   Documentação oficial do Laravel 12 (fornecida em `filtered_laravel_docs.md`).
*   Documentação do Spatie Laravel Permission ([link externo PODERIA ser adicionado](https://spatie.be/docs/laravel-permission/v6/introduction)).
*   Documentação do Laravel Socialite ([link externo PODERIA ser adicionado](https://laravel.com/docs/12.x/socialite)).
*   Padrão IEEE 830 - Recommended Practice for Software Requirements Specifications (Inspiração).

### 1.5 Visão Geral do Documento

Este DRS está estruturado em seções que detalham os Requisitos Funcionais, Requisitos Não Funcionais, Requisitos de Interface e Requisitos de Dados pertinentes ao processo de registro de usuários no Laravel 12 USP Starter Kit.

## 2. Requisitos Funcionais

### 2.1 Registro de Usuário USP (Implícito via Senha Única)

*   **FR001:** O sistema **DEVE** permitir que um usuário com Senha Única USP válida inicie o processo de registro/login clicando em um elemento de interface identificado com o texto traduzível `__('Entrar com Senha Única USP')`.
*   **FR002:** Ao ser acionado (FR001), o sistema **DEVE** redirecionar o usuário para o servidor de autenticação Senha Única USP, utilizando o provedor Socialite `senhaunica` configurado. (`Socialite::driver('senhaunica')->redirect()`).
*   **FR003:** O redirecionamento para a Senha Única **DEVE** incluir o `callback_id` configurado (`SENHAUNICA_CALLBACK_ID`).
*   **FR004:** O sistema **DEVE** possuir uma rota de callback (configurada por `SENHAUNICA_CALLBACK_URI`) para receber a resposta do servidor Senha Única após a autenticação/autorização do usuário.
*   **FR005:** Ao receber um callback bem-sucedido do servidor Senha Única, a rota de callback **DEVE** invocar o método `user()` do provedor Socialite `senhaunica` (`Socialite::driver('senhaunica')->user()`).
*   **FR006:** O método `user()` do provedor Socialite **DEVE** trocar os tokens OAuth1 e **DEVE** buscar os dados do usuário no endpoint `usuariousp`.
*   **FR007:** Os dados do usuário retornados pelo provedor Socialite **DEVEM** incluir, no mínimo: `codpes`, `nompes`, `email` (principal no SU), `emailUsp`, `emailAlternativo`, `telefone` (formatado) e `vinculo` (array de vínculos).
*   **FR008:** O sistema **DEVE** utilizar o `codpes` retornado como identificador único para buscar ou criar o usuário no banco de dados local (tabela `users`).
*   **FR009:** O sistema **DEVE** verificar se um usuário com o `codpes` retornado já existe na tabela `users` (`User::where('codpes', $codpes)->first()`).
*   **FR010:** Se nenhum usuário local for encontrado para o `codpes` (considerado primeiro acesso via SU), o sistema **DEVE** executar os procedimentos de criação de novo usuário USP (FR011 a FR019).
*   **FR011:** Para criar um novo usuário USP, o sistema **DEVE** determinar o endereço de email a ser armazenado, seguindo **ESTRITAMENTE** esta ordem de prioridade:
    1.  Utilizar `emailPrincipalUsuario` (`$senhaUnicaUser->email`) retornado pelo Socialite.
    2.  Se o passo 1 resultar em valor vazio ou nulo, **DEVE** tentar buscar o email principal via `ReplicadoService::buscarEmailPrincipal($codpes)`.
    3.  Se o passo 2 resultar em valor vazio ou nulo, **DEVE** tentar buscar o email USP via `ReplicadoService::buscarEmailUsp($codpes)`.
    4.  Se o passo 3 resultar em valor vazio ou nulo, **DEVE** tentar buscar qualquer email via `ReplicadoService::buscarQualquerEmail($codpes)`.
    5.  Se o passo 4 resultar em valor vazio ou nulo, **DEVE** utilizar um email de fallback no formato `{codpes}@usp.br`.
*   **FR012:** Se o email de fallback (FR011.5) for utilizado, o sistema **DEVE** registrar uma entrada de log no nível `warning` contendo o `codpes` e o email de fallback gerado.
*   **FR013:** Ao criar o novo registro na tabela `users` para um usuário USP, o sistema **DEVE** utilizar o método `User::create()` ou `User::updateOrCreate()`.
*   **FR014:** O novo registro de usuário USP **DEVE** ter os seguintes valores iniciais:
    *   `codpes`: O `codpes` retornado pela Senha Única.
    *   `name`: O `nompes` retornado pela Senha Única (ou o nome social obtido via `ReplicadoService`, se implementado e priorizado).
    *   `email`: O email determinado conforme a lógica de prioridade (FR011).
    *   `password`: **DEVE** ser explicitamente definido como `null`.
    *   `email_verified_at`: **DEVE** ser definido com a data e hora atuais (`now()`).
*   **FR015:** Após a criação bem-sucedida do novo usuário USP, o sistema **DEVE** atribuir-lhe o papel `usp_user` no guard `web` (`$user->assignRole('usp_user')`).
*   **FR016:** Se a variável de ambiente `SENHAUNICA_SYNC_USER_DATA_ON_LOGIN` estiver definida como `true`, o sistema **DEVE**, após encontrar um usuário USP existente, buscar os dados mais recentes (`name`, `email` conforme lógica FR011) e atualizar o registro local (`$user->update([...])`).
*   **FR017:** Se um usuário USP existente for encontrado e possuir o papel `external_user`, mas não o papel `usp_user`, o sistema **DEVE** remover o papel `external_user` e **DEVE** adicionar o papel `usp_user`.
*   **FR018:** Se a variável de ambiente `SENHAUNICA_SYNC_PERMISSIONS_ON_LOGIN` estiver definida como `true`, o sistema **DEVE**, após criar ou encontrar o usuário USP:
    1.  Obter a lista de vínculos ativos do usuário, usando `vinculo` do objeto Socialite ou, se vazio, chamando `ReplicadoService::buscarVinculosAtivos($codpes)`.
    2.  Mapear os vínculos para uma lista de nomes de permissões (ex: `Docente`, `Alunogr`, `Servidor.8`) usando a lógica definida (ex: `ReplicadoService::mapearVinculosParaPermissoes($vinculos)`).
    3.  A lógica de mapeamento (FR018.2) **DEVE** considerar o código da unidade definido em `SENHAUNICA_CODIGO_UNIDADE` para diferenciar permissões de vínculos locais versus vínculos gerais da USP, se essa distinção for necessária pela aplicação.
    4.  Sincronizar as permissões mapeadas com o usuário (`$user->syncPermissions($permissions)`) utilizando o guard especificado em `SENHAUNICA_PERMISSION_GUARD`.
*   **FR019:** Após a conclusão bem-sucedida do processo de criação/atualização/sincronização do usuário USP, o sistema **DEVE** autenticá-lo na sessão local (`Auth::login($user)`).
*   **FR020:** Após a autenticação (FR019), o sistema **DEVE** redirecionar o usuário para a URL originalmente pretendida antes da autenticação (`redirect()->intended()`) ou para a rota `/dashboard` como fallback.
*   **FR021:** Se o usuário negar a autorização no servidor Senha Única, o callback **DEVE** receber um parâmetro de erro (ex: `error=access_denied`).
*   **FR022:** Se o callback receber um erro de autorização negada (FR021), o sistema **DEVE** redirecionar o usuário para a página de login (`/login`) com uma mensagem de erro flash traduzível (`__('Você precisa autorizar a aplicação para continuar.')`).
*   **FR023:** Se ocorrer uma exceção durante a comunicação com a Senha Única (ex: troca de token, busca de dados do usuário), o sistema **DEVE** capturar a exceção.
*   **FR024:** Ao capturar uma exceção da Senha Única (FR023), o sistema **DEVE** registrar o erro detalhado usando o helper `report()`.
*   **FR025:** Ao capturar uma exceção da Senha Única (FR023), o sistema **DEVE** redirecionar o usuário para a página de login (`/login`) com uma mensagem de erro flash genérica e traduzível (`__('Falha ao autenticar com a Senha Única USP. Por favor, tente novamente ou contate o suporte.')`).
*   **FR026:** Se a configuração `onlyLocalUsers` for `true` e um usuário USP autenticar via Senha Única mas não existir no banco local e não estiver listado em `SENHAUNICA_ADMINS`, `SENHAUNICA_GERENTES` ou `SENHAUNICA_USERS`, o sistema **DEVE** invalidar a sessão (`session()->invalidate()`), regenerar o token (`session()->regenerateToken()`) e redirecionar para `/login?msg=noLocalUser`.
*   **FR027:** A view exibida para `msg=noLocalUser` (FR026) **DEVE** conter a mensagem traduzível `__('Usuário sem acesso!')`.

### 2.2 Registro de Usuário Externo (Manual)

*   **FR028:** O sistema **DEVE** fornecer uma rota `GET /register` que exibe o formulário de registro manual, se habilitado.
*   **FR029:** O formulário de registro manual **DEVE** conter campos para `name`, `email`, `password` e `password_confirmation`.
*   **FR030:** O formulário de registro **DEVE** submeter os dados via método POST para a rota `/register`.
*   **FR031:** Ao receber a submissão do registro (FR030), o sistema **DEVE** validar os dados utilizando um Form Request (ex: `RegisterRequest`).
*   **FR032:** A validação do registro manual (FR031) **DEVE** aplicar as seguintes regras mínimas:
    *   `name`: `required`, `string`.
    *   `email`: `required`, `string`, `email` (formato válido), `unique:users,email`.
    *   `password`: `required`, `string`, `confirmed` (deve corresponder a `password_confirmation`), [regras padrão de senha do Laravel/Fortify ou `Password::defaults()`](#rule-confirmed), [mínimo de 8 caracteres](#rule-min).
*   **FR033:** Se a validação (FR031) falhar, o sistema **DEVE** redirecionar de volta para `/register`, exibindo mensagens de erro traduzíveis (`__()`) e repopulando os campos (exceto senha) com os valores antigos (`old()`).
*   **FR034:** Se a validação (FR031) for bem-sucedida, o sistema **DEVE** criar um novo registro na tabela `users` usando `User::create()`.
*   **FR035:** O novo registro de usuário externo (FR034) **DEVE** ter os seguintes valores:
    *   `name`: valor fornecido no formulário.
    *   `email`: valor fornecido no formulário.
    *   `password`: hash bcrypt (`Hash::make()`) da senha fornecida.
    *   `codpes`: `null`.
    *   `email_verified_at`: `null`.
*   **FR036:** Após criar o usuário externo (FR034), o sistema **DEVE** atribuir-lhe o papel `external_user` no guard `web`.
*   **FR037:** Após criar e atribuir o papel ao usuário externo (FR034, FR036), o sistema **DEVE** disparar o evento `Illuminate\Auth\Events\Registered` passando a instância do novo usuário.
*   **FR038:** Após disparar o evento `Registered` (FR037), o sistema **DEVE** autenticar o novo usuário na sessão (`Auth::login($user)`).
*   **FR039:** Após autenticar o novo usuário (FR038), o sistema **DEVE** redirecioná-lo para a rota definida pela constante `HOME` no `RouteServiceProvider` (pode ser `/dashboard` ou `/email/verify`).

### 2.3 Verificação de Email (Iniciada Pós-Registro Externo)

*   **FR040:** O model `App\Models\User` **DEVE** implementar a interface `Illuminate\Contracts\Auth\MustVerifyEmail`.
*   **FR041:** O listener padrão `Illuminate\Auth\Listeners\SendEmailVerificationNotification` **DEVE** ser registrado para o evento `Registered`.
*   **FR042:** Quando o evento `Registered` for disparado para um usuário com `email_verified_at` igual a `null` (FR037), o listener (FR041) **DEVE** enviar (ou enfileirar) uma notificação de verificação para o email do usuário (`$user->sendEmailVerificationNotification()`).
*   **FR043:** O conteúdo da notificação de verificação de email **DEVE** ser traduzível, utilizando as chaves de localização padrão do Laravel ou uma notificação customizada.
*   **FR044:** A notificação de verificação (FR042) **DEVE** conter um link temporário e assinado digitalmente para a rota nomeada `verification.verify`.
*   **FR045:** O sistema **DEVE** possuir uma rota `GET /email/verify` (nome `verification.notice`).
*   **FR046:** A view retornada pela rota `verification.notice` (`auth.verify-email`) **DEVE** instruir o usuário (texto traduzível `__()`) a verificar seu email.
*   **FR047:** A view `auth.verify-email` **DEVE** conter um mecanismo (botão/formulário com texto traduzível `__()`) para solicitar o reenvio do link de verificação (POST para a rota `verification.send`).
*   **FR048:** O sistema **DEVE** possuir uma rota `GET /email/verify/{id}/{hash}` (nome `verification.verify`) que utilize os middlewares `auth` e `signed`.
*   **FR049:** A rota `verification.verify` **DEVE** utilizar o Form Request `EmailVerificationRequest`.
*   **FR050:** Se a requisição para `verification.verify` for válida e o email do usuário autenticado (`$request->user()`) não estiver verificado (`hasVerifiedEmail()` retorna `false`), o sistema **DEVE** invocar `$request->fulfill()`.
*   **FR051:** A invocação de `$request->fulfill()` (FR050) **DEVE** resultar na chamada de `markEmailAsVerified()` no usuário e no disparo do evento `Verified`.
*   **FR052:** A chamada a `markEmailAsVerified()` **DEVE** definir o campo `email_verified_at` do usuário com a data/hora atual.
*   **FR053:** Após a verificação bem-sucedida (FR051), a rota `verification.verify` **DEVE** redirecionar para a rota `HOME` com a mensagem flash traduzível `__('Email verificado com sucesso!')`.
*   **FR054:** O sistema **DEVE** possuir uma rota `POST /email/verification-notification` (nome `verification.send`) que utilize os middlewares `auth` e `throttle:6,1`.
*   **FR055:** A rota `verification.send` **DEVE**, se o usuário autenticado não tiver o email verificado, invocar `$request->user()->sendEmailVerificationNotification()`.
*   **FR056:** Após a tentativa de reenvio (FR055), a rota `verification.send` **DEVE** redirecionar de volta com a mensagem flash traduzível `__('Um novo link de verificação foi enviado.')`.
*   **FR057:** O middleware `verified` **DEVE**, quando aplicado a uma rota, redirecionar usuários autenticados mas não verificados para a rota nomeada `verification.notice`.

## 3. Requisitos Não Funcionais

*   **NFR001 (Segurança):** Senhas locais **DEVEM** ser armazenadas usando `Hash::make()` (bcrypt por padrão).
*   **NFR002 (Segurança):** Credenciais de sistemas externos (Senha Única, Replicado, Email) **DEVEM** ser configuradas exclusivamente via variáveis de ambiente (`.env`) e o arquivo `.env` **NÃO DEVE** ser commitado.
*   **NFR003 (Segurança):** Todas as rotas `web` que modificam estado (POST, PUT, PATCH, DELETE) **DEVEM** ser protegidas por CSRF.
*   **NFR004 (Segurança):** Links enviados por email (verificação, reset de senha) **DEVEM** ser assinados e ter tempo de expiração limitado.
*   **NFR005 (Localização):** Todo texto apresentado ao usuário final (views, mensagens de erro/sucesso, emails) **DEVE** ser recuperado usando a função `__()` ou `trans_choice()`.
*   **NFR006 (Localização):** A aplicação **DEVE** utilizar arquivos JSON (`lang/xx.json`) para armazenamento de strings de tradução, seguindo a convenção de usar o texto no idioma padrão como chave.
*   **NFR007 (Localização):** O locale da aplicação **DEVE** ser definido dinamicamente pelo middleware `SetLocaleMiddleware` baseado na sessão, cabeçalho `Accept-Language`, ou fallback do `.env`.
*   **NFR008 (Usabilidade):** Os fluxos de registro (USP e Externo) **DEVEM** ser distintos e claramente identificados na interface de login. Mensagens de erro e sucesso **DEVEM** ser informativas e traduzidas.
*   **NFR009 (Confiabilidade):** Falhas na comunicação com Senha Única ou Replicado durante o registro/login USP **DEVEM** ser registradas (log) e **NÃO DEVEM** impedir o acesso à página de login, apresentando uma mensagem de erro traduzível apropriada.
*   **NFR010 (Manutenibilidade):** O código PHP **DEVE** seguir o padrão PSR-12, verificado pelo Laravel Pint.
*   **NFR011 (Manutenibilidade):** A lógica de validação de registro **DEVE** residir em Form Requests.
*   **NFR012 (Manutenibilidade):** A lógica de interação com o Replicado **DEVE** ser encapsulada em um `ReplicadoService`.
*   **NFR013 (Testabilidade):** Todos os requisitos funcionais de registro **DEVEM** possuir testes automatizados (Feature/Unit), utilizando mocks/fakes para dependências externas e verificando a localização correta das mensagens/textos.

## 4. Requisitos de Interface

*   **IF001:** A interface de login (`/login`) **DEVE** apresentar:
    *   Campos para entrada de `email` e `password` locais (com labels/placeholders `__()`).
    *   Um botão de submissão para login local (texto `__()`).
    *   Um botão/link distinto para iniciar o login via Senha Única (texto `__('Entrar com Senha Única USP')`).
    *   Um link para a recuperação de senha local (`/forgot-password`, texto `__()`).
    *   Um link para a página de registro manual (`/register`), se habilitada (texto `__()`).
*   **IF002:** A interface de registro (`/register`) **DEVE** apresentar:
    *   Campos para entrada de `name`, `email`, `password`, `password_confirmation` (com labels/placeholders `__()`).
    *   Um botão de submissão (texto `__()`).
*   **IF003:** A interface de aviso de verificação de email (`/email/verify`, view `auth.verify-email`) **DEVE** exibir:
    *   Mensagem instruindo o usuário a verificar o email (texto `__()`).
    *   Botão/formulário para solicitar o reenvio do link (texto `__()`).
*   **IF004:** Mensagens de erro de validação **DEVEM** ser exibidas de forma clara, preferencialmente próximas aos campos inválidos, e ser traduzíveis.
*   **IF005:** Mensagens de status ou sucesso (flash messages) **DEVEM** ser exibidas de forma proeminente (ex: topo da página) e ser traduzíveis.

## 5. Requisitos de Dados

*   **DT001:** A tabela `users` **DEVE** incluir as colunas: `id`, `name` (string), `email` (string, unique), `email_verified_at` (timestamp, nullable), `password` (string, **nullable**), `remember_token` (string, nullable), `created_at` (timestamp), `updated_at` (timestamp), `codpes` (integer ou string, **nullable**, unique). **PODERIA** incluir `locale` (string, nullable).
*   **DT002:** A tabela `password_reset_tokens` **DEVE** existir com a estrutura padrão do Laravel.
*   **DT003:** As tabelas do pacote `spatie/laravel-permission` (`roles`, `permissions`, `model_has_roles`, `model_has_permissions`, `role_has_permissions`) **DEVEM** existir.
*   **DT004:** O seeder `RolesAndPermissionsSeeder` **DEVE** criar os papéis `admin`, `manager`, `usp_user`, `external_user` (guard `web`) e as permissões de vínculo base (ex: `Servidor`, `Docente`, etc.) no guard configurado (`SENHAUNICA_PERMISSION_GUARD`).