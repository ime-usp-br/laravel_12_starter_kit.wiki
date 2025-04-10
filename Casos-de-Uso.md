# Casos de Uso Principais

**Versão:** 0.1
**Data:** 2025-04-10

Compreender os fluxos de interação do usuário com o sistema é fundamental para um desenvolvimento eficaz. A documentação de casos de uso, especialmente com diagramas de sequência e atividade, ajuda a visualizar e validar esses fluxos.

**Importância:** Antes de iniciar o desenvolvimento de funcionalidades específicas sobre este starter kit, **DEVE-SE** mapear e detalhar exaustivamente os casos de uso relevantes para a aplicação final. Isso inclui não apenas os "caminhos felizes", mas também cenários de erro, validações e casos de borda. Os diagramas servem como um guia essencial para a implementação e testes. Todo texto visível ao usuário mencionado nos fluxos (mensagens, labels, botões) **DEVE** ser tratado como traduzível, idealmente referenciado com `__('chave.de.traducao')` ou `__('Texto Padrão')`.

**Ferramenta:** Utilize **Mermaid** para criar os diagramas diretamente neste Wiki, garantindo que eles sejam facilmente atualizáveis e versionados junto com a documentação.

A seguir, exemplos de casos de uso comuns já contemplados (ou facilitados) pelo starter kit, **expandidos com mais detalhes e cenários alternativos**. Utilize-os como base e **CRIE DIAGRAMAS EXAUSTIVOS PARA TODOS OS CASOS DE USO** da sua aplicação específica.

## Exemplos de Casos de Uso

### UC01: Login via Senha Única USP (Primeiro Acesso)

*   **Ator:** Usuário USP (Novo no sistema local)
*   **Pré-condição:** Usuário possui Senha Única ativa e aplicação está cadastrada na USP. Usuário não existe no banco de dados local (`users` table). Configurações de `.env` (`SENHAUNICA_*`) estão corretas. `ReplicadoService` está funcional.
*   **Fluxo Principal:**
    1.  Usuário acessa a página de login da aplicação (`/login`).
    2.  Usuário clica no botão/link `__('Entrar com Senha Única USP')`.
    3.  Aplicação (Controller de Login Socialite) chama `Socialite::driver('senhaunica')->redirect()`.
    4.  Aplicação redireciona o usuário para o servidor de autenticação Senha Única USP (OAuth1 Request Token -> Authorize).
    5.  Usuário insere suas credenciais USP na página da Senha Única (se não estiver logado na sessão SSO da USP).
    6.  Usuário autoriza a aplicação a acessar seus dados (se for o primeiro acesso *desta aplicação específica* via Senha Única).
    7.  Servidor Senha Única redireciona de volta para a URL de callback configurada (`SENHAUNICA_CALLBACK_URI`, ex: `/callback/senhaunica`) com um token temporário (`oauth_token` e `oauth_verifier`).
    8.  Aplicação (Controller de Callback) recebe a requisição.
    9.  Aplicação chama `Socialite::driver('senhaunica')->user()`.
        *   *Internamente:* O provider troca o token temporário por um token de acesso (OAuth1 Access Token).
        *   *Internamente:* O provider usa o token de acesso para chamar o endpoint `usuariousp` e obter dados (codpes, nome, email, vínculos).
    10. Aplicação recebe o objeto `$senhaUnicaUser` com os dados.
    11. Aplicação extrai `codpes`.
    12. Aplicação verifica se o `codpes` existe no banco de dados local (`User::where('codpes', $codpes)->first()`).
    13. **Resultado:** Usuário não encontrado.
    14. Aplicação determina o email a ser usado:
        *   Verifica `$senhaUnicaUser->email`.
        *   Se vazio, chama `ReplicadoService::buscarEmailPrincipal($codpes)`.
        *   Se vazio, chama `ReplicadoService::buscarEmailUsp($codpes)`.
        *   Se vazio, chama `ReplicadoService::buscarQualquerEmail($codpes)`.
        *   Se vazio, usa fallback `$codpes . '@usp.br'` e loga um warning (o log em si não precisa ser traduzido).
    15. Aplicação cria um novo registro `User` usando `User::create()` ou `updateOrCreate()`:
        *   `codpes`: `$senhaUnicaUser->codpes`
        *   `name`: `$senhaUnicaUser->nompes` (ou nome social via ReplicadoService)
        *   `email`: Email determinado no passo anterior.
        *   `password`: `null`
        *   `email_verified_at`: `now()`
    16. Aplicação atribui o papel `usp_user` ao novo usuário (`$user->assignRole('usp_user')`).
    17. Se `SENHAUNICA_SYNC_PERMISSIONS_ON_LOGIN` for `true`:
        *   Aplicação obtém vínculos de `$senhaUnicaUser->vinculo` ou via `ReplicadoService::buscarVinculosAtivos($codpes)`.
        *   Aplicação mapeia vínculos para permissões (ex: `Docente`, `Alunogr.81003`, `Servidorusp`) usando `ReplicadoService::mapearVinculosParaPermissoes()`.
        *   Aplicação sincroniza as permissões do usuário no guard configurado (`$user->syncPermissions($permissions)`).
    18. Aplicação autentica o usuário localmente (`Auth::login($user)`).
    19. Aplicação redireciona o usuário para o dashboard (`/dashboard`) ou página pretendida (`redirect()->intended('/dashboard')`).
*   **Fluxo Alternativo (Usuário Nega Autorização na USP):**
    *   (Passos 1-6)
    *   7a. Servidor Senha Única redireciona para o callback com parâmetro de erro (ex: `error=access_denied`).
    *   8a. Aplicação (Controller de Callback) detecta o erro.
    *   9a. Aplicação redireciona para `/login` com mensagem de erro: `__('Você precisa autorizar a aplicação para continuar.')`
*   **Fluxo Alternativo (Erro na Comunicação com Senha Única/usuariousp):**
    *   (Passos 1-9)
    *   10a. O método `Socialite::driver('senhaunica')->user()` lança uma exceção (ex: `IdentityProviderException`, `ConnectException`, ou genérica `\Exception`).
    *   11a. O bloco `catch` captura a exceção.
    *   12a. Aplicação loga o erro detalhado usando `report($e)`.
    *   13a. Aplicação redireciona para `/login` com mensagem de erro genérica: `__('Falha ao autenticar com a Senha Única USP.')`
*   **Diagrama de Sequência (Mermaid):**
    ```mermaid
    sequenceDiagram
        participant U as Usuário
        participant App as Aplicação (Browser/Laravel)
        participant SU as Servidor Senha Única USP
        participant CB as Controller Callback
        participant SocP as Socialite Provider (SenhaUnica)
        participant DB as Banco de Dados Local
        participant RS as ReplicadoService
        participant Log as Sistema de Log

        U->>App: Acessa /login
        U->>App: Clica "__('Entrar com Senha Única')"
        App->>SocP: Socialite::driver('senhaunica')->redirect()
        SocP->>SU: Redireciona para Autorização OAuth1
        U->>SU: Insere Credenciais (se necessário)
        U->>SU: Autoriza Aplicação (se necessário)
        SU-->>App: Redireciona para /callback com token temp
        App->>CB: Rota /callback acionada
        CB->>SocP: Socialite::driver('senhaunica')->user()
        SocP->>SU: Troca token temp por token de acesso
        SU-->>SocP: Retorna token de acesso
        SocP->>SU: Solicita dados /usuariousp (com token acesso)
        SU-->>SocP: Retorna dados (codpes, nome, email, vinculos)
        SocP-->>CB: Retorna objeto SenhaUnicaUser
        CB->>DB: User::where('codpes', codpes)->first()
        DB-->>CB: Usuário não encontrado (null)
        CB->>RS: buscarEmailPrincipal(codpes) ? (se $user->email vazio)
        RS-->>CB: Retorna email (ou null)
        CB->>RS: buscarEmailUsp(codpes) ? (se ainda vazio)
        RS-->>CB: Retorna email (ou null)
        CB->>RS: buscarQualquerEmail(codpes) ? (se ainda vazio)
        RS-->>CB: Retorna email (ou null)
        alt Email ainda Vazio
          CB-->>CB: Define email = codpes + '@usp.br'
          CB->>Log: Log::warning("Fallback de email para {codpes}...")
        end
        CB->>DB: User::create({... dados ..., password: null, email_verified_at: now()})
        DB-->>CB: Retorna instância User (criada)
        CB->>DB: user->assignRole('usp_user')
        alt SENHAUNICA_SYNC_PERMISSIONS_ON_LOGIN == true
            CB->>RS: buscarVinculosAtivos(codpes) ? (se $user->vinculo vazio)
            RS-->>CB: Retorna vinculos
            CB->>RS: mapearVinculosParaPermissoes(vinculos)
            RS-->>CB: Retorna lista de permissões
            CB->>DB: user->syncPermissions(permissions)
        end
        CB->>App: Auth::login(user)
        App-->>U: Redireciona para /dashboard
    ```

### UC02: Login via Senha Única USP (Usuário Existente)

*   **Ator:** Usuário USP
*   **Pré-condição:** Usuário possui Senha Única ativa, já acessou a aplicação antes e possui registro no banco de dados local (`users` table com `codpes` correspondente). Configurações `.env` corretas.
*   **Fluxo Principal:**
    1.  (Passos 1-11 idênticos ao UC01)
    2.  Aplicação verifica se o `codpes` existe no banco de dados local (`User::where('codpes', $codpes)->first()`).
    3.  **Resultado:** Usuário encontrado. Aplicação carrega o registro `$user` existente.
    4.  Se `SENHAUNICA_SYNC_USER_DATA_ON_LOGIN` for `true`:
        *   Aplicação obtém o email mais recente (via SenhaÚnica ou `ReplicadoService`, como em UC01).
        *   Aplicação obtém o nome mais recente (via `$senhaUnicaUser->nompes` ou `ReplicadoService`).
        *   Aplicação atualiza o registro do usuário: `$user->update(['name' => $latestName, 'email' => $latestEmail])`.
    5.  Se `SENHAUNICA_SYNC_PERMISSIONS_ON_LOGIN` for `true`:
        *   (Lógica de obtenção e sincronização de permissões idêntica ao UC01, passo 17).
    6.  Aplicação autentica o usuário localmente (`Auth::login($user)`).
    7.  Aplicação redireciona o usuário para o dashboard (`/dashboard`) ou página pretendida.
*   **Fluxo Alternativo (Usuário era `external_user`):**
    *   (Passos 1-11)
    *   12. Aplicação encontra usuário existente.
    *   13. Aplicação verifica se o usuário possui o papel `external_user` (`$user->hasRole('external_user')`).
    *   14. Se sim, remove o papel `external_user` (`$user->removeRole('external_user')`).
    *   15. Se não possui o papel `usp_user`, adiciona (`$user->assignRole('usp_user')`).
    *   (Continua com sincronização de dados/permissões e login)
*   **Diagrama de Sequência (Mermaid):**
    ```mermaid
    sequenceDiagram
        participant U as Usuário
        participant App as Aplicação (Browser/Laravel)
        participant SU as Servidor Senha Única USP
        participant CB as Controller Callback
        participant SocP as Socialite Provider (SenhaUnica)
        participant DB as Banco de Dados Local
        participant RS as ReplicadoService

        %% --- Passos Iniciais Idênticos a UC01 ---
        U->>App: Acessa /login
        U->>App: Clica "__('Entrar com Senha Única')"
        App->>SocP: Socialite::driver('senhaunica')->redirect()
        SocP->>SU: Redireciona para Autorização OAuth1
        U->>SU: Insere Credenciais (se necessário)
        SU-->>App: Redireciona para /callback com token temp
        App->>CB: Rota /callback acionada
        CB->>SocP: Socialite::driver('senhaunica')->user()
        %% ... comunicação interna SocP <-> SU ...
        SocP-->>CB: Retorna objeto SenhaUnicaUser
        %% --- Fim dos Passos Iniciais ---

        CB->>DB: User::where('codpes', codpes)->first()
        DB-->>CB: Usuário encontrado (instância User)
        alt User tinha Role 'external_user' E NAO 'usp_user'
             CB->>DB: user->removeRole('external_user')
             CB->>DB: user->assignRole('usp_user')
        end
        alt SENHAUNICA_SYNC_USER_DATA_ON_LOGIN == true
            CB->>RS: (Opcional) Busca/Define email mais recente
            CB->>RS: (Opcional) Busca nome mais recente
            CB->>DB: user->update({name: latestName, email: latestEmail})
        end
        alt SENHAUNICA_SYNC_PERMISSIONS_ON_LOGIN == true
            CB->>RS: (Opcional) buscarVinculosAtivos(codpes)
            RS-->>CB: Retorna vinculos
            CB->>RS: mapearVinculosParaPermissoes(vinculos)
            RS-->>CB: Retorna lista de permissões
            CB->>DB: user->syncPermissions(permissions)
        end
        CB->>App: Auth::login(user)
        App-->>U: Redireciona para /dashboard
    ```

### UC03: Login Local

*   **Ator:** Usuário Registrado (Externo ou USP com senha local definida)
*   **Pré-condição:** Usuário possui registro no banco de dados local com `email` e `password` (não nulo).
*   **Fluxo Principal:**
    1.  Usuário acessa a página de login (`/login`).
    2.  Usuário preenche o formulário com Email e Senha local (labels e placeholders traduzíveis via `__()`).
    3.  Usuário submete o formulário (POST para `/login`).
    4.  Aplicação (Controller de Login, ex: `AuthenticatedSessionController::store`) recebe a requisição.
    5.  Aplicação usa o `LoginRequest` (Form Request) para validar os dados (`email`, `password`). Mensagens de erro **DEVEM** ser traduzíveis.
    6.  Se a validação falhar, redireciona de volta para `/login` com erros (traduzíveis).
    7.  `LoginRequest` tenta autenticar o usuário (`Auth::attempt()`).
        *   *Internamente:* Laravel busca o usuário pelo `email`. Se encontrado, compara o hash da `password` fornecida com o hash armazenado no banco.
    8.  Se a autenticação falhar (email não existe ou senha incorreta), o `LoginRequest` lança `ValidationException` com erro de credenciais inválidas (traduzível). Aplicação redireciona de volta para `/login` com o erro.
    9.  Se a autenticação for bem-sucedida:
        *   Regenera o ID da sessão (`request->session()->regenerate()`).
        *   Aplicação redireciona o usuário para o dashboard (`/dashboard`) ou página pretendida.
*   **Fluxo Alternativo (Usuário USP Tenta Login Local Sem Senha Definida):**
    1.  (Passos 1-6 idênticos)
    2.  `LoginRequest` busca o usuário pelo email. Usuário é encontrado.
    3.  `LoginRequest` (ou o Controller, dependendo da implementação) verifica se `$user->password` é `null`.
    4.  Se `password` for `null`:
        *   Redireciona para `/definir-senha-local` (ou rota similar).
        *   Inclui uma mensagem flash traduzível: `__('Você acessou anteriormente com Senha Única. Por favor, defina uma senha local para usar esta forma de login.')`
*   **Diagrama de Sequência (Mermaid):**
    ```mermaid
    sequenceDiagram
        participant U as Usuário
        participant App as Aplicação (Browser/Laravel)
        participant LoginReq as LoginRequest (Form Request)
        participant AuthServ as Authentication Service (Auth::attempt)
        participant DB as Banco de Dados Local

        U->>App: Acessa /login
        U->>App: Preenche e Submete Formulário (Email, Senha)
        App->>LoginReq: Valida dados e tenta autenticar
        LoginReq->>DB: Busca User por email
        alt Email não encontrado
            LoginReq-->>App: Lança ValidationException (__('auth.failed'))
            App-->>U: Redireciona para /login com Erro
        else Email encontrado (User existe)
            alt User.password == null
                LoginReq-->>App: Redireciona para /definir-senha-local com msg flash
                App-->>U: Exibe página Definir Senha Local
            else User.password != null
                LoginReq->>AuthServ: Auth::attempt(credentials)
                AuthServ->>DB: Compara hash da senha fornecida com hash BD
                alt Senha Incorreta
                    AuthServ-->>LoginReq: Retorna false
                    LoginReq-->>App: Lança ValidationException (__('auth.failed'))
                    App-->>U: Redireciona para /login com Erro
                else Senha Correta
                    AuthServ-->>LoginReq: Retorna true
                    LoginReq->>App: Regenera Sessão
                    LoginReq-->>App: Autenticação OK
                    App-->>U: Redireciona para /dashboard
                end
            end
        end
    ```

### UC04: Registro de Usuário Externo

*   **Ator:** Visitante (Usuário Externo sem vínculo USP)
*   **Pré-condição:** Registro manual está habilitado (`/register` acessível).
*   **Fluxo Principal:**
    1.  Visitante acessa a página de registro (`/register`).
    2.  Visitante preenche o formulário (`name`, `email`, `password`, `password_confirmation`). Labels e placeholders **DEVEM** usar `__()`.
    3.  Visitante submete o formulário (POST para `/register`).
    4.  Aplicação (Controller de Registro, ex: `RegisteredUserController::store`) recebe a requisição.
    5.  Aplicação usa um `RegisterRequest` (Form Request) para validar os dados (required, email unique, password confirmed, etc.). Mensagens de erro **DEVEM** ser traduzíveis.
    6.  Se a validação falhar, redireciona de volta para `/register` com erros (traduzíveis).
    7.  Aplicação cria um novo registro `User` no banco de dados local:
        *   `name`: fornecido
        *   `email`: fornecido
        *   `password`: `Hash::make(password_fornecida)`
        *   `codpes`: `null`
        *   `email_verified_at`: `null` (requer verificação)
    8.  Aplicação atribui o papel padrão `external_user` (`$user->assignRole('external_user')`).
    9.  Aplicação dispara o evento `Registered` (`event(new Registered($user))`).
    10. Listener `SendEmailVerificationNotification` (padrão do Laravel) escuta o evento e enfileira/envia o email de verificação para o `$user->email`. O conteúdo do email **DEVE** ser traduzível.
    11. Aplicação autentica o novo usuário (`Auth::login($user)`).
    12. Aplicação redireciona o usuário para a rota definida após o registro (geralmente `/dashboard` ou `RouteServiceProvider::HOME`, mas pode ser redirecionado para `/email/verify` se a rota `HOME` exigir `verified` middleware).
*   **Diagrama de Sequência (Mermaid):**
    ```mermaid
    sequenceDiagram
        participant U as Visitante
        participant App as Aplicação (Browser/Laravel)
        participant RegCtrl as RegisteredUserController
        participant RegReq as RegisterRequest
        participant DB as Banco de Dados Local
        participant Evt as Event Dispatcher
        participant Listener as SendEmailVerificationNotification
        participant Mail as Serviço de Email/Queue

        U->>App: Acessa /register
        U->>App: Preenche e Submete Formulário
        App->>RegCtrl: Rota POST /register acionada
        RegCtrl->>RegReq: Valida dados (unique email, etc)
        alt Validação Falha
            RegReq-->>App: Redireciona para /register com Erros (Traduzidos)
            App-->>U: Exibe erros no formulário
        else Validação OK
            RegCtrl->>DB: User::create({name, email, password: HASHED, codpes:null, email_verified_at:null})
            DB-->>RegCtrl: Retorna instância User (criada)
            RegCtrl->>DB: user->assignRole('external_user')
            RegCtrl->>Evt: event(new Registered(user))
            Evt->>Listener: Notifica Listener
            Listener->>Mail: Envia/Enfileira Email de Verificação (Traduzido)
            RegCtrl->>App: Auth::login(user)
            App-->>U: Redireciona para /dashboard ou /email/verify
        end
    ```

### UC05: Verificação de Email (Usuário Externo)

*   **Ator:** Usuário Externo Recém-Registrado
*   **Pré-condição:** Usuário se registrou (UC04), recebeu email de verificação (traduzido), está logado mas `email_verified_at` é `null`.
*   **Fluxo Principal:**
    1.  Usuário clica no link de verificação no email recebido. O link aponta para `/email/verify/{id}/{hash}` e é assinado.
    2.  Browser acessa a URL de verificação.
    3.  Aplicação (Rota `verification.verify`) recebe a requisição.
    4.  Middleware `auth` garante que o usuário está logado (necessário para identificar o usuário `id`).
    5.  Middleware `signed` valida a assinatura da URL (garante que não foi adulterada e tem tempo de expiração). Se inválida, retorna 403.
    6.  Controller de Verificação (`VerifyEmailController`) é acionado.
    7.  Verifica se o ID na URL corresponde ao ID do usuário logado (`request->user()->getKey() != $request->route('id')`). Se diferente, não autorizado.
    8.  Verifica se o hash na URL corresponde ao hash esperado para o usuário logado (`sha1($request->user()->getEmailForVerification())`). Se diferente, não autorizado.
    9.  Verifica se o email já está verificado (`$request->user()->hasVerifiedEmail()`). Se sim, redireciona para `HOME`.
    10. Marca o email como verificado (`$request->user()->markEmailAsVerified()`). Isso dispara o evento `Verified`.
    11. Aplicação redireciona para `HOME` com mensagem de sucesso flash traduzível: `__('Email verificado com sucesso!')`.
*   **Fluxo Alternativo (Tentativa de Acesso a Rota Protegida):**
    1.  Usuário (logado, não verificado) tenta acessar uma rota protegida por `middleware('verified')`, ex: `/profile`.
    2.  Middleware `verified` detecta que `$request->user()->hasVerifiedEmail()` é `false`.
    3.  Redireciona o usuário para a rota `verification.notice` (`/email/verify`).
    4.  View `auth.verify-email` é exibida, com texto traduzível informando para checar o email e oferecendo um botão (traduzível) para reenviar o link.
*   **Fluxo Alternativo (Reenvio do Email):**
    1.  Usuário (na página `auth.verify-email`) clica no botão `__('Reenviar Email de Verificação')`.
    2.  Formulário submete POST para `/email/verification-notification` (rota `verification.send`).
    3.  Middleware `auth` e `throttle:6,1` (limita reenvios) são aplicados.
    4.  Controller (`EmailVerificationNotificationController`) é acionado.
    5.  Verifica se o email já está verificado. Se sim, redireciona para `HOME`.
    6.  Chama `$request->user()->sendEmailVerificationNotification()`. (Notificação traduzível)
    7.  Redireciona de volta para `/email/verify` com mensagem de sucesso flash traduzível: `__('Um novo link de verificação foi enviado.')`.
*   **Diagrama de Atividade (Mermaid):**
    ```mermaid
    graph TD
        subgraph Verificação via Link
            A[Recebe Email Verificação (Traduzido)] --> B{Clica no Link};
            B --> C[Acessa /email/verify/{id}/{hash}];
            C --> D{Middleware Auth/Signed};
            D -- Inválido --> E[Erro 403];
            D -- Válido --> F[Controller VerifyEmail];
            F --> G{ID/Hash Correspondem?};
            G -- Não --> E;
            G -- Sim --> H{Já Verificado?};
            H -- Sim --> J[Redireciona HOME];
            H -- Não --> I[Marca Email Verificado (BD)];
            I --> K[Dispara Evento Verified];
            K --> L[Redireciona HOME c/ Sucesso (Traduzido)];
        end
        subgraph Acesso Bloqueado e Reenvio
            M[Tenta Acessar Rota 'verified'] --> N{Middleware Verified};
            N -- Verificado --> O[Acesso Permitido];
            N -- Não Verificado --> P[Redireciona /email/verify];
            P --> Q[Exibe Página '__('Verifique seu Email')'];
            Q --> R{Clica '__('Reenviar Email')'?};
            R -- Sim --> S[POST /email/verification-notification];
            S --> T{Middleware Auth/Throttle};
            T -- OK --> U[Controller Reenvio];
            U --> V{Já Verificado?};
            V -- Sim --> J;
            V -- Não --> W[Envia Novo Email Verificação (Traduzido)];
            W --> X[Redireciona /email/verify c/ Sucesso (Traduzido)];
            R -- Não --> Q;
        end
    ```

### UC06: Reset de Senha Local

*   **Ator:** Usuário Registrado (Externo ou USP com senha local definida e esquecida)
*   **Pré-condição:** Usuário esqueceu sua senha local (`password` não é `null`). Serviço de email está configurado.
*   **Fluxo Principal:**
    1.  Usuário acessa `/forgot-password`. View com texto traduzível.
    2.  Usuário informa seu email (`email` registrado no sistema) e submete.
    3.  Aplicação (Controller `PasswordResetLinkController::store`) recebe a requisição.
    4.  Valida o `email` (required, email format). Mensagens de erro traduzíveis.
    5.  Usa o Password Broker (`Password::sendResetLink($request->only('email'))`) para:
        *   Verificar se o usuário com o email existe.
        *   Gerar um token de reset seguro.
        *   Armazenar o hash do token e email na tabela `password_reset_tokens`.
        *   Enviar a notificação `ResetPassword` (conteúdo traduzível) para o email do usuário.
    6.  Se o envio for bem-sucedido (`Password::RESET_LINK_SENT`), redireciona de volta para `/forgot-password` com mensagem de status flash (traduzível).
    7.  Se o usuário não for encontrado ou ocorrer outro erro, redireciona de volta com erro flash (traduzível).
    8.  Usuário recebe o email (traduzido) e clica no link.
    9.  Browser acessa `/reset-password/{token}?email=...`.
    10. Aplicação (Controller `NewPasswordController::create`) exibe a view `auth.reset-password` (com texto traduzível) passando o token e email.
    11. Usuário preenche o formulário: email (pré-preenchido), nova senha, confirmação de senha, e o token (em campo hidden). Labels e placeholders traduzíveis.
    12. Usuário submete o formulário (POST para `/reset-password`).
    13. Aplicação (Controller `NewPasswordController::store`) recebe a requisição.
    14. Valida os dados (`token`, `email`, `password` required, confirmed). Mensagens de erro traduzíveis.
    15. Usa o Password Broker (`Password::reset($request->only(...), closure)`) para:
        *   Verificar se existe um token válido na tabela `password_reset_tokens` para o email e token fornecidos.
        *   Se válido, executa a *Closure* passada:
            *   Busca o usuário pelo email.
            *   Atualiza o hash da senha do usuário no banco (`$user->forceFill(['password' => Hash::make(...)])->save()`).
            *   Dispara o evento `PasswordReset`.
        *   Remove o token da tabela `password_reset_tokens`.
    16. Se o reset falhar (token inválido/expirado, email não corresponde), redireciona de volta para o formulário com erro flash (traduzível).
    17. Se o reset for bem-sucedido (`Password::PASSWORD_RESET`), redireciona para `/login` com mensagem de sucesso flash traduzível: `__('Sua senha foi redefinida!')`.
*   **Diagrama de Sequência (Mermaid):**
    ```mermaid
     sequenceDiagram
        participant U as Usuário
        participant App as Aplicação (Browser/Laravel)
        participant PrlCtrl as PasswordResetLinkController
        participant NpCtrl as NewPasswordController
        participant Broker as Password Broker
        participant DB as Banco de Dados Local
        participant Mail as Serviço de Email

        %% --- Solicitação ---
        U->>App: Acessa /forgot-password
        U->>App: Submete Email
        App->>PrlCtrl: Rota POST /forgot-password
        PrlCtrl->>Broker: Password::sendResetLink(email)
        Broker->>DB: Busca User por email
        alt User Existe
            Broker->>DB: Gera/Armazena Token em password_reset_tokens
            Broker->>Mail: Envia Notificação ResetPassword (Traduzida)
            Broker-->>PrlCtrl: Retorna Status::RESET_LINK_SENT
            PrlCtrl->>App: Redireciona /forgot-password com status (__('passwords.sent'))
            App-->>U: Exibe msg status
        else User Não Existe
             Broker-->>PrlCtrl: Retorna Status::INVALID_USER
             PrlCtrl->>App: Redireciona /forgot-password com erro (__('passwords.user'))
             App-->>U: Exibe msg erro
        end

        %% --- Execução ---
        Mail-->>U: Entrega Email (Traduzido)
        U->>App: Clica no Link (/reset-password/{token}?email=...)
        App->>NpCtrl: Rota GET /reset-password/{token}
        NpCtrl-->>App: Retorna View auth.reset-password (Traduzida)
        App-->>U: Exibe Formulário de Reset
        U->>App: Submete Nova Senha, Confirmação, Email, Token
        App->>NpCtrl: Rota POST /reset-password
        NpCtrl->>Broker: Password::reset(dados, closure)
        Broker->>DB: Valida Token e Email em password_reset_tokens
        alt Token/Email Inválido
            Broker-->>NpCtrl: Retorna Status::INVALID_TOKEN ou ::INVALID_USER
            NpCtrl->>App: Redireciona /reset-password com erro (__('passwords.token') ou __('passwords.user'))
            App-->>U: Exibe msg erro
        else Token/Email Válido
            Broker->>DB: Executa Closure: Atualiza User.password (hash)
            Broker->>App: Dispara Evento PasswordReset
            Broker->>DB: Remove token de password_reset_tokens
            Broker-->>NpCtrl: Retorna Status::PASSWORD_RESET
            NpCtrl->>App: Redireciona /login com sucesso (__('passwords.reset'))
            App-->>U: Exibe msg sucesso
        end
    ```

### UC07: Acesso à Área Administrativa

*   **Ator:** Administrador
*   **Pré-condição:** Usuário está autenticado e possui o papel `admin` (guard `web`).
*   **Fluxo Principal:**
    1.  Administrador tenta acessar uma rota protegida, ex: `/admin/users` (GET).
    2.  Aplicação processa os middlewares associados à rota.
    3.  Middleware `auth` (grupo `web`) confirma que o usuário está logado.
    4.  Middleware `role:admin` (do Spatie) verifica se o usuário logado possui o papel `admin`.
    5.  Como o usuário tem o papel, o middleware permite que a requisição prossiga.
    6.  Controller da Área Administrativa (`AdminUserController::index`) é acionado.
    7.  Controller busca os usuários (com paginação, filtros, etc.).
    8.  Controller retorna a View (`admin.users.index`) com os dados. A view **DEVE** usar `__()` para todo texto.
    9.  Aplicação renderiza e envia a página HTML para o administrador.
*   **Fluxo Alternativo (Não Autorizado):**
    1.  Usuário (autenticado, mas sem papel `admin`) tenta acessar `/admin/users`.
    2.  (Passo 3 idêntico)
    3.  Middleware `role:admin` verifica que o usuário **NÃO** possui o papel `admin`.
    4.  Middleware lança uma `UnauthorizedException` (ou `AccessDeniedHttpException`).
    5.  Exception Handler do Laravel captura a exceção.
    6.  Handler renderiza a view de erro padrão para 403 (`errors::403`). O texto da view de erro **DEVE** ser traduzível.
    7.  Aplicação envia a resposta HTTP 403 (Forbidden) para o usuário.
*   **Diagrama de Sequência (Mermaid):**
    ```mermaid
     sequenceDiagram
        participant U as Usuário (Admin/Não Admin)
        participant App as Aplicação (Browser/Laravel)
        participant AuthMW as Middleware 'auth'
        participant RoleMW as Middleware 'role:admin' (Spatie)
        participant Controller as AdminUserController
        participant ExHandler as Exception Handler

        U->>App: Acessa /admin/users
        App->>AuthMW: Processa Middleware 'auth'
        AuthMW-->>App: Usuário Autenticado, continua
        App->>RoleMW: Processa Middleware 'role:admin'
        RoleMW->>App: Verifica se user->hasRole('admin')
        alt Possui Papel 'admin'
            RoleMW-->>App: Permissão Concedida, continua
            App->>Controller: Chama index()
            Controller->>DB: Busca Usuários
            Controller-->>App: Retorna View('admin.users.index', data) (Traduzida)
            App-->>U: Exibe Página Admin Users
        else Não Possui Papel 'admin'
            RoleMW-->>ExHandler: Lança UnauthorizedException
            ExHandler-->>App: Retorna Response(view('errors::403'), 403) (Traduzida)
            App-->>U: Exibe Página de Erro 403
        end
    ```

### UC08: Criação de Usuário USP (Via Admin)

*   **Ator:** Administrador
*   **Pré-condição:** Administrador está autenticado e autorizado (papel `admin`). Conexão com Banco de Dados Replicado está configurada e funcional. `ReplicadoService` implementado. O `codpes` do novo usuário existe no Replicado, mas não no banco local.
*   **Fluxo Principal:**
    1.  Admin acessa a interface de gerenciamento (`/admin/users`).
    2.  Admin clica em `__('Adicionar Usuário USP')`.
    3.  Interface exibe campo de busca (ex: componente `x-senhaunica::select-pessoa` ou similar, com label/placeholder traduzível).
    4.  Admin busca pelo nome ou número USP. Componente faz requisição (Ajax/Livewire) para um endpoint de busca no Replicado (ex: `GET /admin/replicado/pessoas?search=...`).
    5.  Endpoint de busca (ex: `ReplicadoController::searchPessoas`) usa `ReplicadoService` para consultar `PESSOA` (ou view/tabela apropriada) no Replicado por `codpes` ou `nompesfon`. Retorna lista de resultados (codpes, nome).
    6.  Interface exibe resultados; Admin seleciona a pessoa desejada (`codpes`).
    7.  Interface submete o `codpes` selecionado para a rota de criação (ex: `POST /admin/users/usp`).
    8.  Controller (`AdminUserController::storeUsp`) recebe o `codpes`.
    9.  Controller valida o `codpes` (required, numeric, etc.) e verifica se já existe um usuário local com esse `codpes`. Se existir, retorna erro de validação (traduzível).
    10. Controller chama `ReplicadoService::buscarDadosPessoa($codpes)` para obter nome, email principal, etc. do Replicado.
    11. Se `ReplicadoService` não encontrar a pessoa, retorna erro de validação `__('Pessoa não encontrada no Replicado')`.
    12. Controller usa `User::create()`:
        *   `codpes`: `$codpes`
        *   `name`: Nome obtido do `ReplicadoService`
        *   `email`: Email obtido do `ReplicadoService` (com fallbacks, se necessário)
        *   `password`: `null`
        *   `email_verified_at`: `now()`
    13. Controller atribui o papel `usp_user` ao novo usuário.
    14. **(Opcional) Sincronização de Vínculos:**
        *   Verifica se a opção `__('Sincronizar Vínculos/Permissões Agora')` foi marcada na UI.
        *   Se sim:
            *   Chama `ReplicadoService::buscarVinculosAtivos($codpes)`.
            *   Chama `ReplicadoService::mapearVinculosParaPermissoes($vinculos)`.
            *   Chama `$user->syncPermissions($permissions)`.
    15. Controller redireciona para a lista de usuários (`/admin/users`) com mensagem de sucesso (traduzível).
*   **Fluxo Alternativo (Busca Falha / Pessoa não Encontrada):**
    *   (Passos 1-5)
    *   6a. Endpoint de busca retorna lista vazia ou erro.
    *   7a. Interface exibe `__('Nenhuma pessoa encontrada')`. Admin não pode prosseguir.
    *   OU (Passos 1-10)
    *   11a. `ReplicadoService::buscarDadosPessoa` retorna `null` ou lança exceção.
    *   12a. Controller retorna erro de validação (traduzível) para a UI.
*   **Diagrama de Sequência (Mermaid):**
    ```mermaid
    sequenceDiagram
        participant Admin as Administrador
        participant UI as Interface Admin (Browser)
        participant AdUsrCtrl as AdminUserController
        participant ReplCtrl as ReplicadoController (Endpoint Busca)
        participant RS as ReplicadoService
        participant DBLocal as BD Local
        participant DBRepl as BD Replicado

        Admin->>UI: Acessa /admin/users
        Admin->>UI: Clica "__('Add Usuário USP')"
        Admin->>UI: Digita nome/codpes no campo busca
        UI->>ReplCtrl: GET /admin/replicado/pessoas?search=... (Ajax/Livewire)
        ReplCtrl->>RS: buscarPessoasReplicado(search_term)
        RS->>DBRepl: SELECT codpes, nompes FROM PESSOA WHERE ...
        DBRepl-->>RS: Retorna resultados
        RS-->>ReplCtrl: Retorna lista pessoas [ {codpes, name}, ... ]
        ReplCtrl-->>UI: Retorna JSON resultados
        UI->>Admin: Exibe lista sugestões
        Admin->>UI: Seleciona Pessoa (codpes)
        UI->>AdUsrCtrl: POST /admin/users/usp (codpes=12345, sync_perms=true/false)
        AdUsrCtrl->>AdUsrCtrl: Valida codpes (formato, não existe localmente)
        AdUsrCtrl->>RS: buscarDadosPessoa(codpes)
        RS->>DBRepl: SELECT nompes, email, ... FROM PESSOA/EMAILPESSOA WHERE codpes = ?
        alt Pessoa não encontrada no Replicado
            DBRepl-->>RS: Retorna null
            RS-->>AdUsrCtrl: Retorna null
            AdUsrCtrl-->>UI: Retorna erro validação "__('Pessoa não encontrada')"
        else Pessoa encontrada
            DBRepl-->>RS: Retorna dados (nome, email)
            RS-->>AdUsrCtrl: Retorna dadosPessoa
            AdUsrCtrl->>DBLocal: User::create({codpes, name, email, password: null, email_verified_at: now()})
            DBLocal-->>AdUsrCtrl: Retorna instância User
            AdUsrCtrl->>DBLocal: user->assignRole('usp_user')
            alt Opção "__('Sincronizar Vínculos')" marcada
                AdUsrCtrl->>RS: buscarVinculosAtivos(codpes)
                RS->>DBRepl: SELECT ... FROM VINCULOPESSOAUSP WHERE ...
                DBRepl-->>RS: Retorna Vínculos
                RS-->>AdUsrCtrl: Retorna lista vinculos
                AdUsrCtrl->>RS: mapearVinculosParaPermissoes(vinculos)
                RS-->>AdUsrCtrl: Retorna lista permissões
                AdUsrCtrl->>DBLocal: user->syncPermissions(permissions)
            end
            AdUsrCtrl->>UI: Redireciona para /admin/users com sucesso (__('Usuário criado.'))
            UI->>Admin: Exibe lista atualizada
        end
    ```

### UC09: Definição de Senha Local por Usuário USP

*   **Ator:** Usuário USP (Autenticado via Senha Única, `password` é `null`)
*   **Cenário A: Via Página Dedicada (`/definir-senha-local`)**
    *   **Pré-condição:** Usuário tentou login local e foi redirecionado, OU clicou em um link específico (ex: na página de login). Usuário está autenticado (sessão ativa via Senha Única).
    *   **Fluxo:**
        1.  Usuário acessa `/definir-senha-local`. Rota protegida por `middleware('auth')`.
        2.  Controller (`SetLocalPasswordController::create`) verifica se `auth()->user()->password === null`. Se não for `null`, redireciona para `/dashboard`.
        3.  Retorna a view `auth.define-local-password` (com texto traduzível).
        4.  Usuário preenche formulário: `password`, `password_confirmation`. Labels e placeholders traduzíveis.
        5.  Usuário submete POST para `/definir-senha-local`.
        6.  Controller (`SetLocalPasswordController::store`) recebe a requisição.
        7.  Valida os dados (`password` required, confirmed). Mensagens de erro traduzíveis.
        8.  Busca o usuário logado (`$user = auth()->user()`).
        9.  Atualiza a senha: `$user->update(['password' => Hash::make($request->password)])`.
        10. Redireciona para `/dashboard` (ou `/profile`) com mensagem de sucesso traduzível: `__('Senha local definida com sucesso!')`.
*   **Cenário B: Via Perfil do Usuário (`/profile`)**
    *   **Pré-condição:** Usuário está logado (via Senha Única), `password` é `null`.
    *   **Fluxo:**
        1.  Usuário acessa a página de perfil (`/profile`).
        2.  View do perfil (traduzível) detecta que `auth()->user()->password === null` e exibe o formulário/seção `__('Definir Senha Local')` (em vez de `__('Alterar Senha')`).
        3.  Usuário preenche `password`, `password_confirmation`. Labels traduzíveis.
        4.  Usuário submete o formulário (ex: POST para `/user/set-local-password`).
        5.  Controller (ex: `ProfileController::setLocalPassword`) recebe a requisição.
        6.  (Passos 7-10 idênticos ao Cenário A, redirecionando de volta para `/profile` com sucesso (traduzível)).
*   **Diagrama de Atividade (Mermaid):**
    ```mermaid
    graph TD
        subgraph Trigger
            A(Tenta Login Local c/ email USP) --> B{User Existe?};
            B -- Sim --> C{User.password == null?};
            C -- Sim --> D[Redireciona /definir-senha-local c/ msg traduzível];
            C -- Não --> E[Erro Credenciais (__('auth.failed')) / Login OK];
            B -- Não --> E;
            F[Logado via SU] --> G{Acessa /profile};
            G --> H{User.password == null?};
            H -- Sim --> I[Exibe form '__('Definir Senha')' no Perfil];
            H -- Não --> J[Exibe form '__('Alterar Senha')' no Perfil];
        end
        subgraph Definição
            K(Acessa /definir-senha-local OU Submete form Perfil) --> L{Rota Protegida 'auth'};
            L -- OK --> M[Controller];
            M --> N{Valida Senha e Confirmação};
            N -- Falha --> O[Retorna com Erro (Traduzido)];
            N -- OK --> P[Busca User Logado];
            P --> Q[Atualiza user.password c/ Hash];
            Q --> R[Redireciona Dashboard/Profile c/ Sucesso (Traduzido)];
        end
        D --> K;
        I --> K;
    ```

Lembre-se de criar diagramas similares e detalhados para *todos* os fluxos críticos da sua aplicação final, incluindo funcionalidades específicas, edições, exclusões, e fluxos de erro. As mensagens e textos visíveis nos diagramas **DEVEM** refletir a natureza traduzível do texto (`__('...')`).
