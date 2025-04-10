# Autenticação

**Versão:** 0.1
**Data:** 2025-04-10

O **Laravel 12 USP Starter Kit** oferece um sistema de autenticação híbrido, projetado para atender tanto aos membros da comunidade USP quanto a usuários externos, priorizando a segurança, a integração com os sistemas corporativos da Universidade e o suporte a múltiplos idiomas.

## Abordagem Híbrida

O sistema permite que os usuários se autentiquem de duas maneiras principais:

1.  **Senha Única USP:** Utiliza as credenciais institucionais da USP através de um provedor **Socialite customizado**, baseado no protocolo **OAuth1**. Ideal para alunos, docentes e servidores técnico-administrativos.
2.  **Autenticação Local:** Permite o registro e login via **Email e Senha** diretamente na aplicação. Útil para usuários externos que não possuem vínculo com a USP ou para casos específicos onde o uso da Senha Única não é aplicável (como administradores sem Senha Única ou usuários USP que optaram por definir uma senha local).

## Senha Única USP (Socialite Customizado)

Esta é a forma recomendada de autenticação para usuários com vínculo ativo na USP.

### Funcionamento

A integração é feita **sem** o pacote `uspdev/senhaunica-socialite`, utilizando um provedor Socialite customizado implementado diretamente no starter kit. Isso garante maior controle e aderência às funcionalidades nativas do Laravel.

1.  **Provedor Customizado:** Uma classe (`App\Providers\Socialite\SenhaUnicaProvider`) estende `Laravel\Socialite\AbstractProvider` e implementa a lógica específica do fluxo OAuth1 da Senha Única USP, de forma similar à encontrada em `uspdev/senhaunica-socialite`. Os endpoints (`request_token`, `authorize`, `access_token`, `usuariousp`) são configurados nesta classe, baseados na documentação oficial da USP ou inferidos de implementações de referência.
2.  **Configuração:** As credenciais (`key`, `secret`, `callback_id`) obtidas no cadastro da aplicação na USP **DEVEM** ser configuradas no arquivo `.env` (`SENHAUNICA_KEY`, `SENHAUNICA_SECRET`, `SENHAUNICA_CALLBACK_ID`). A URL de callback também **DEVE** ser configurada (`SENHAUNICA_CALLBACK_URI`, padrão `/callback/senhaunica`) e corresponder à registrada na USP. Estas variáveis são lidas no arquivo `config/services.php` para configurar o driver `senhaunica` do Socialite. O ambiente (desenvolvimento/produção) da Senha Única pode ser selecionado descomentando `SENHAUNICA_DEV` no `.env`.
    ```php
    // config/services.php
    'senhaunica' => [
        'client_id' => env('SENHAUNICA_KEY'),
        'client_secret' => env('SENHAUNICA_SECRET'),
        'callback_id' => env('SENHAUNICA_CALLBACK_ID'),
        'redirect' => env('APP_URL') . env('SENHAUNICA_CALLBACK_URI', '/callback/senhaunica'),
        'url_base' => env('SENHAUNICA_DEV') ?: 'https://uspdigital.usp.br/wsusuario/oauth', // Exemplo de como usar a URL base
    ],
    ```
3.  **Rotas:** Duas rotas principais são necessárias:
    *   **Redirecionamento:** Uma rota (ex: `/socialite/login/senhaunica`) que chama `Socialite::driver('senhaunica')->redirect();`.
    *   **Callback:** Uma rota (definida por `SENHAUNICA_CALLBACK_URI`, ex: `/callback/senhaunica`) que recebe a resposta do servidor Senha Única e utiliza `Socialite::driver('senhaunica')->user();` para obter os dados do usuário.
    ```php
    // routes/web.php (Exemplo)
    use Laravel\Socialite\Facades\Socialite;
    use App\Models\User;
    use Illuminate\Support\Facades\Auth;
    use Illuminate\Support\Facades\Log;
    use App\Services\ReplicadoService; // Assumindo um serviço para lógica do Replicado

    Route::get('/socialite/login/senhaunica', function () {
        return Socialite::driver('senhaunica')->redirect();
    })->name('senhaunica.login');

    Route::get(env('SENHAUNICA_CALLBACK_URI', '/callback/senhaunica'), function (ReplicadoService $replicadoService) {
        try {
            $senhaUnicaUser = Socialite::driver('senhaunica')->user();
            $codpes = $senhaUnicaUser->codpes; // Usar 'codpes' como identificador único

            // 1. Buscar/Definir Email: Prioriza Senha Única, depois Replicado, depois fallback
            $email = $senhaUnicaUser->email; // Email retornado pelo Socialite (pode ser vazio/null)
            if (empty($email)) {
                $email = $replicadoService->buscarEmailPrincipal($codpes); // Tenta buscar no Replicado
            }
            if (empty($email)) {
                 $email = $replicadoService->buscarEmailUsp($codpes); // Tenta buscar email USP no Replicado
            }
            if (empty($email)) {
                 $email = $replicadoService->buscarQualquerEmail($codpes); // Tenta buscar qualquer email no Replicado
            }
            if (empty($email)) {
                $email = $codpes . '@usp.br'; // Fallback final
                // Log message in default locale (usually English) for system logs
                Log::warning("User {$codpes} logged in via Senha Única without primary email defined at USP or Replicado. Using fallback: {$email}");
            }

            // 2. Lógica para encontrar ou criar o usuário local
            $user = User::updateOrCreate(
                ['codpes' => $codpes],
                [
                    'name' => $senhaUnicaUser->nompes, // Ou buscar nome social no Replicado, se preferir
                    'email' => $email,
                    // 'password' => null, // Define como null por padrão
                    'email_verified_at' => now(), // Considera verificado via Senha Única
                    // Mapear outros dados relevantes, se necessário (ex: via $replicadoService)
                ]
            );

            $isNewUser = $user->wasRecentlyCreated;
            $wasExternal = $user->hasRole('external_user');

            // 3. Atribuir papel padrão para usuários USP
            if (!$user->hasRole('usp_user')) {
                 $user->assignRole('usp_user');
                 // Se o usuário foi originalmente externo e logou com Senha Única, remover papel externo
                 if ($wasExternal && !$isNewUser) {
                    $user->removeRole('external_user');
                 }
            }

            // 4. (Opcional) Sincronizar dados do usuário (nome, email) se configurado
            if (config('services.senhaunica.sync_user_data_on_login', true)) {
                // Re-buscar nome/email se a lógica de prioridade mudou ou para garantir atualização
                $latestName = $senhaUnicaUser->nompes; // Ou $replicadoService->buscarNomeSocial($codpes) ?? $senhaUnicaUser->nompes;
                $latestEmail = $email; // Já calculado acima
                $user->update([
                    'name' => $latestName,
                    'email' => $latestEmail,
                ]);
            }

            // 5. (Opcional) Sincronizar permissões de vínculo se configurado
            if (config('services.senhaunica.sync_permissions_on_login', true)) {
                 $vinculos = $senhaUnicaUser->vinculo ?? [];
                 if (empty($vinculos)) {
                     // Se Senha Única não retornou vínculos, buscar no Replicado
                     $vinculos = $replicadoService->buscarVinculosAtivos($codpes);
                 }
                 // Lógica para mapear vínculos em permissões (considerando unidade local vs usp)
                 // Ex: $permissions = $replicadoService->mapearVinculosParaPermissoes($vinculos);
                 // $user->syncPermissions($permissions); // Usar o guard configurado
            }

            Auth::login($user);
            return redirect()->intended('/dashboard'); // Redireciona para o dashboard ou página anterior

        } catch (\Exception $e) {
            // Lidar com erros (log detalhado, mensagem genérica para usuário)
            report($e); // Usar helper report() é recomendado
            // Log message in default locale (usually English) for system logs
            Log::error('Senha Unica authentication failure: ' . $e->getMessage(), ['exception' => $e]);
            // User-facing error message MUST be translatable
            return redirect('/login')->withErrors(__('Falha ao autenticar com a Senha Única USP. Por favor, tente novamente ou contate o suporte.'));
        }
    })->name('senhaunica.callback');
    ```
4.  **Autenticação e Criação de Usuário:** No callback, o sistema verifica se o usuário (`codpes`) já existe no banco de dados local. Se sim, ele é autenticado. Se não, um novo registro de usuário é criado com os dados obtidos (nome, email prioritário, codpes), o campo `password` é definido como `null`, e o papel padrão `usp_user` é atribuído antes da autenticação. O email é considerado verificado. O papel `external_user` é removido se o usuário existia e logou via Senha Única. Dados e permissões podem ser sincronizados a cada login, se configurado.

## Autenticação Local (Email / Senha)

Esta forma de autenticação é destinada principalmente a usuários externos ou para administradores/usuários USP que definiram uma senha local.

### Funcionamento

O starter kit utiliza a estrutura padrão de autenticação do Laravel (geralmente baseada no Breeze ou Fortify, mas adaptada para o TALL stack e autenticação híbrida).

1.  **Rotas:** Rotas padrão como `/login`, `/register`, `/forgot-password`, `/reset-password` são definidas (geralmente em `routes/auth.php` ou `routes/web.php`).
2.  **Controllers:** Controllers em `app/Http/Controllers/Auth` (ou similar) lidam com as requisições de login, registro, etc.
3.  **Validação:** [Form Requests](filtered_laravel_docs#form-request-validation) em `app/Http/Requests/Auth` validam os dados de entrada. A lógica de login **DEVE** verificar se um usuário autenticando via Senha Única possui `password == null` e redirecioná-lo para a [definição de senha local](#fluxo-de-senha-local-para-usuarios-usp) se ele tentar usar o formulário de login local. As mensagens de erro de validação **DEVEM** usar a função `__()` para serem traduzíveis.
4.  **Views:** Views Blade (estilizadas com Tailwind) em `resources/views/auth` apresentam os formulários ao usuário. Todo o texto visível ao usuário (labels, placeholders, botões, mensagens) **DEVE** usar a função `__()`.
5.  **Autenticação:** O Laravel utiliza o guard `web` (padrão) e o provider `users` (Eloquent) para verificar as credenciais (email e senha hasheada) no banco de dados local.

## Registro de Usuários

O sistema permite dois fluxos de registro:

1.  **Usuário USP (Implícito):** Quando um usuário USP faz login pela **primeira vez** via Senha Única, seu registro é **criado automaticamente** no banco de dados local, associado ao papel `usp_user` e com `password` definido como `null`.
2.  **Usuário Externo (Manual):** Usuários sem vínculo USP podem se registrar manualmente através do formulário em `/register` (se habilitado).
    *   O formulário solicita `name`, `email`, `password`, `password_confirmation`. Labels e placeholders **DEVEM** usar `__()`.
    *   Após o registro, o usuário recebe o papel `external_user`.
    *   O processo de [Verificação de Email](#verificacao-de-email) é iniciado.

## Fluxo de Senha Local para Usuários USP

Usuários autenticados via Senha Única não possuem, inicialmente, uma senha local (`password` é `null`).

**Tentativa de Login Local Sem Senha Definida:**
Se um usuário USP (identificado pelo email) tentar fazer login pelo formulário local (`/login`) e o sistema verificar que seu `password` no banco é `null`, ele **DEVE** ser redirecionado para a página `/definir-senha-local` com uma mensagem explicativa (usando `__()` e flashed para a sessão).

**Definição da Senha Local:**
O starter kit **DEVE** fornecer mecanismos para que usuários USP possam *definir* sua senha local:

1.  **Página Dedicada (`/definir-senha-local`):** Acessível via link na página de login ou quando redirecionado de uma tentativa de login local falha (sem senha). Esta página (protegida por middleware `auth`, garantindo que o usuário acabou de logar via Senha Única ou já está logado via Senha Única) apresenta um formulário para definir a nova senha local (`password`, `password_confirmation`). Todo o texto (títulos, labels, botões) **DEVE** usar `__()`.
2.  **Perfil do Usuário (`/profile`):** Dentro da área logada, na seção de perfil, **DEVE** haver uma opção com texto traduzível (`__('Definir Senha Local')`) que só aparece para usuários autenticados via Senha Única que ainda não definiram uma senha (`password` é `null`). Após a definição, esta opção se transforma na funcionalidade padrão de `__('Alterar Senha')`.

Um controller e rota (ex: `POST /user/set-local-password`) são necessários para processar a definição da senha, hasheando-a e salvando no registro do usuário. Mensagens de sucesso **DEVEM** usar `__()`.

**Reset de Senha Local:**
O processo de *reset* de senha local (para usuários que *já definiram* uma senha local e a esqueceram) segue o fluxo padrão do Laravel:

1.  **Solicitação:** O usuário acessa `/forgot-password`, informa seu email (USP ou Externo). O texto na página **DEVE** usar `__()`.
2.  **Envio do Link:** O sistema envia um email (via notificação padrão `Illuminate\Auth\Notifications\ResetPassword`). O conteúdo do email **DEVE** ser traduzível (verifique/personalize a notificação).
3.  **Formulário de Reset:** O usuário clica no link, acessa a view `auth.reset-password` (que contém o token) e define uma nova senha. O texto na view **DEVE** usar `__()`.
4.  **Atualização:** O sistema valida o token, o email e a nova senha, atualiza o hash da senha no banco de dados e invalida o token. Mensagens de sucesso ou erro **DEVEM** usar `__()`.

## Verificação de Email

Para usuários que se registram manualmente (externos), é crucial verificar a posse do endereço de email informado. Usuários USP são considerados verificados no primeiro login via Senha Única.

### Funcionamento

1.  **Model `User`:** **DEVE** implementar a interface `Illuminate\Contracts\Auth\MustVerifyEmail`.
2.  **Evento `Registered`:** O evento `Illuminate\Auth\Events\Registered` **DEVE** ser disparado após o registro bem-sucedido de um usuário **externo**. O listener padrão do Laravel (`Illuminate\Auth\Listeners\SendEmailVerificationNotification`) enviará o email de verificação automaticamente. O conteúdo do email **DEVE** ser traduzível (personalize a notificação).
3.  **Rotas:**
    *   `verification.notice` (GET `/email/verify`): Exibe uma página informando o usuário para verificar seu email. O texto da página **DEVE** usar `__()`. Usuários não verificados tentando acessar rotas protegidas são redirecionados para cá.
    *   `verification.verify` (GET `/email/verify/{id}/{hash}`): Rota acessada pelo link no email. Utiliza middleware `auth` e `signed`. Valida a assinatura do link e marca o email do usuário como verificado (`email_verified_at`). Mensagens de sucesso **DEVEM** usar `__()`.
    *   `verification.send` (POST `/email/verification-notification`): Permite ao usuário solicitar o reenvio do email de verificação. Utiliza middleware `auth` e `throttle`. Mensagens de sucesso **DEVEM** usar `__()`.
4.  **Proteção de Rotas:** Rotas que exigem email verificado **DEVEM** usar o middleware `verified`:
    ```php
    Route::get('/profile', function () {
        // Só usuários com email verificado acessam
    })->middleware(['auth', 'verified']);
    ```

O starter kit **DEVE** incluir as views básicas (`auth.verify-email`) e as rotas necessárias para esse fluxo. Todo o texto visível ao usuário nessas views **DEVE** usar `__()`. Usuários criados via Senha Única terão o campo `email_verified_at` preenchido na criação/login, bypassando a necessidade de verificação manual.
