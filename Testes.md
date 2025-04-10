# Testes Automatizados

**Versão:** 0.1
**Data:** 2025-04-10

Testar sua aplicação é uma parte fundamental do desenvolvimento de software robusto e confiável. O **Laravel 12 USP Starter Kit** vem com uma estrutura de testes pré-configurada usando **Pest** (por padrão, que é uma camada elegante sobre PHPUnit) e inclui **Laravel Dusk** (instalado como dependência de desenvolvimento) para testes de navegador.

**Obrigatoriedade:** Todo novo código (funcionalidades, correções) **DEVE** ser acompanhado por testes automatizados relevantes (Feature ou Unit). A suíte de testes **DEVE** passar antes de qualquer merge para a branch principal.

## Execução dos Testes

Você pode executar seus testes usando vários comandos Artisan:

1.  **Comando `test` (Recomendado):**
    Executa seus testes Pest/PHPUnit com uma saída otimizada e recursos adicionais.
    ```bash
    php artisan test
    ```
    Argumentos comuns:
    ```bash
    # Executar apenas testes de Feature
    php artisan test --group=feature

    # Executar apenas testes de Unit
    php artisan test --group=unit

    # Executar testes em um arquivo específico
    php artisan test tests/Feature/AuthenticationTest.php

    # Executar um teste específico (pelo nome exato ou parcial com --filter)
    php artisan test --filter=test_users_can_authenticate_using_the_login_screen
    php artisan test --filter=AuthenticationTest::test_users_can_authenticate_using_the_login_screen

    # Parar na primeira falha
    php artisan test --stop-on-failure

    # Executar testes de Browser (Dusk)
    php artisan dusk
    ```

2.  **Executor Pest (Direto):**
    ```bash
    ./vendor/bin/pest
    ```

3.  **Executor PHPUnit (Alternativa):**
    ```bash
    ./vendor/bin/phpunit
    ```

### Testes Paralelos

Para acelerar a execução, especialmente em suítes grandes:
```bash
# Instalar se não estiver presente: composer require --dev brianium/paratest
php artisan test --parallel
# Especificar número de processos:
php artisan test --parallel --processes=8
```
O Laravel gerencia bancos de dados de teste separados para cada processo.

### Cobertura de Código

Verifique a porcentagem do seu código coberta por testes:
```bash
# Requer Xdebug ou PCOV instalado e habilitado
php artisan test --coverage
# Definir um mínimo de cobertura para falhar se não atingido
php artisan test --coverage --min=80.0
```

### Profiling (Testes Lentos)

Identifique os testes mais lentos:
```bash
php artisan test --profile
```

## Ambiente de Teste

Ao executar testes (`php artisan test`, `pest`, `phpunit`, `php artisan dusk`), o Laravel automaticamente:

1.  Define `APP_ENV=testing`.
2.  Carrega variáveis do **`.env.testing`**, sobrescrevendo as do `.env`. Certifique-se de definir `APP_LOCALE` e `APP_FALLBACK_LOCALE` aqui também, geralmente para `en` para consistência nos testes.
3.  Configura `cache` e `session` para o driver `array`.
4.  Configura `queue` para `sync` por padrão no `.env.testing`.

**É crucial** configurar o `.env.testing` para usar um banco de dados isolado (SQLite em memória ou uma base de dados dedicada) para não interferir com dados reais. Veja [Instalação e Configuração](Instalacao-Configuracao#configuração-ambiente-de-teste-envtesting).

## Tipos de Testes no Starter Kit

O diretório `tests/` está organizado da seguinte forma:

*   **`Feature/`**: Testa funcionalidades do ponto de vista externo, geralmente fazendo requisições HTTP à aplicação e verificando respostas, redirecionamentos, estado do banco de dados, eventos disparados, etc. Interagem com Rotas, Controllers, Middleware, Models, Views (indiretamente). **Estes são os testes mais comuns e importantes para garantir que a aplicação funciona como esperado.** Usam o trait `RefreshDatabase` para resetar o banco a cada teste.
*   **`Unit/`**: Testa unidades isoladas de código (classes específicas como Services, Actions, Models, Notifications, Jobs) com o mínimo de dependências do framework. São mais rápidos, mas não garantem a integração correta dos componentes. Úteis para testar lógica complexa em uma classe específica.
*   **`Browser/`**: Testes de ponta a ponta usando **Laravel Dusk**. Interagem com a aplicação através de um navegador real (Chrome), simulando cliques, preenchimento de formulários, interações JavaScript. São mais lentos e frágeis, mas úteis para testar UIs complexas com Alpine.js/Livewire ou fluxos de usuário completos, especialmente para verificar a localização correta.

## Criando Novos Testes

Use os comandos `make:` do Artisan ou do Pest:

```bash
# Criar um teste de Feature (Pest)
php artisan make:test UserAuthenticationTest --pest
# Ou (PHPUnit): php artisan make:test UserAuthenticationTest

# Criar um teste de Unit (Pest)
php artisan make:test ReplicadoServiceTest --unit --pest
# Ou (PHPUnit): php artisan make:test ReplicadoServiceTest --unit

# Criar um teste de Browser (Dusk)
php artisan make:dusk LoginFlowTest
```

## Testando Localização

Testar a funcionalidade de múltiplos idiomas é essencial.

### Definindo o Locale para Testes

Você pode definir o locale para uma requisição HTTP específica usando o método `withHeaders`:

```php
// Testando com Português do Brasil
$response = $this->withHeaders(['Accept-Language' => 'pt-BR'])
                 ->get('/profile');

// Testando com Inglês
$response = $this->withHeaders(['Accept-Language' => 'en'])
                 ->get('/profile');
```

Para definir o locale para toda a aplicação durante um teste (útil se não estiver testando a detecção pelo header), use `App::setLocale()`:

```php
use Illuminate\Support\Facades\App;

// Dentro de um teste
App::setLocale('es');
$response = $this->get('/');
// Assertivas com base no espanhol...
```

Se você estiver testando a funcionalidade de persistência do locale na sessão, você pode simular a sessão:

```php
$this->withSession(['locale' => 'fr'])->get('/')->assertSee(__('Bonjour'));
```

### Assertivas de Tradução

Use as [assertivas de resposta HTTP](filtered_laravel_docs#http-tests) padrão, mas utilize a função `__()` para obter o texto traduzido esperado no locale atual do teste:

```php
// Assumindo que App::setLocale('pt_BR') foi chamado ou simulado via header/session
$response = $this->get('/login');

// Verifica se o texto traduzido para 'Login' está presente
$response->assertSee(__('Login'));

// Verifica se o texto traduzido para 'auth.failed' (Credenciais inválidas.) está presente após falha
$response = $this->post('/login', ['email' => 'invalid@user.com', 'password' => 'invalid']);
$response->assertSee(__('auth.failed'));

// Verifica texto específico que não deve estar presente
$response->assertDontSee(__('auth.throttle'));
```

### Testando com Dusk

Testes de navegador com Dusk **DEVEM** também considerar a localização. Use a função `__()` dentro dos seus testes Dusk para garantir que você está procurando pelo texto correto no idioma esperado:

```php
// Exemplo de teste Dusk
use Laravel\Dusk\Browser;

$this->browse(function (Browser $browser) {
    // Define o locale para este teste de navegador (se necessário, pode ser via /set-locale)
    // $browser->visit('/set-locale/pt-BR'); // Exemplo

    $browser->visit('/login')
            ->assertSee(__('Login')) // Verifica o título/texto traduzido
            ->type('email', 'user@example.com')
            ->type('password', 'password')
            ->press(__('Login')) // Clica no botão com texto traduzido
            ->assertPathIs('/dashboard');
});
```

Lembre-se de testar os diferentes fluxos:
*   Exibição padrão no locale default (`APP_LOCALE`).
*   Exibição correta ao detectar o locale via `Accept-Language`.
*   Exibição correta ao definir o locale via seletor de idioma (verificando a sessão e a resposta subsequente).
*   Fallback para `APP_FALLBACK_LOCALE` se um idioma solicitado não existir.
*   Tradução de mensagens de validação.
*   Tradução de notificações por email.

## Estratégias de Teste para Integrações Externas

Testar funcionalidades que dependem de sistemas externos (Senha Única, Banco Replicado, APIs de terceiros) requer estratégias específicas para manter os testes rápidos, confiáveis e isolados:

1.  **Mocks e Fakes (Recomendado):**
    *   **HTTP Client Fake:** Para simular respostas da API da Senha Única ou outras APIs externas. Use `Http::fake([...])`.
        ```php
        // tests/Feature/SenhaUnicaLoginTest.php
        use Illuminate\Support\Facades\Http;
        use Laravel\Socialite\Facades\Socialite;
        use App\Models\User;

        // ... dentro de um teste ...
        $fakeSenhaUnicaUser = new \Laravel\Socialite\Two\User; // Ou mock específico OAuth1
        $fakeSenhaUnicaUser->id = 12345;
        $fakeSenhaUnicaUser->name = 'Fake User';
        $fakeSenhaUnicaUser->email = 'fake@usp.br';
        $fakeSenhaUnicaUser->codpes = 12345;
        $fakeSenhaUnicaUser->vinculo = [['tipvinext' => 'SERVIDOR', 'codund' => 8]]; // Exemplo

        // Mock do driver Socialite
        Socialite::shouldReceive('driver->user')->andReturn($fakeSenhaUnicaUser);

        // Ou Mock HTTP se o provider faz chamadas diretas
        // Http::fake(['dev.uspdigital.usp.br/wsusuario/oauth/usuariousp' => Http::response(...)]);

        $response = $this->get('/callback/senhaunica?code=fakecode&state=fakestate'); // Ajustar para OAuth1 se necessário
        // ... assertivas ...
        $this->assertDatabaseHas('users', ['codpes' => 12345]);
        ```
    *   **Mocking de Serviços:** Use Mockery (integrado ao Laravel/Pest) para criar mocks de seus próprios services que interagem com o externo (ex: `ReplicadoService`).
        ```php
        // tests/Feature/AdminCreateUserTest.php
        use App\Services\ReplicadoService;
        use Mockery\MockInterface;

        // ...
        $this->mock(ReplicadoService::class, function (MockInterface $mock) {
            $mock->shouldReceive('buscarDadosPessoa')
                 ->with(99999) // Codpes esperado
                 ->andReturn((object)['nompes' => 'Replicado Mock User', 'email' => 'mock@usp.br']);
            $mock->shouldReceive('buscarVinculosAtivos')->andReturn([]); // Exemplo
        });

        $response = $this->actingAs($this->adminUser)->post('/admin/users/usp', ['codpes' => 99999]);
        // ... assertivas ...
        ```
    *   **Classes "Fake":** Crie implementações alternativas de suas interfaces de serviço (ex: `FakeReplicadoService implements ReplicadoServiceInterface`) que retornam dados fixos para testes. Use o Service Container para injetar a versão fake durante os testes (`$this->swap(ReplicadoServiceInterface::class, new FakeReplicadoService());`).

2.  **Testes de Integração "Reais" (Opcional/Controlado):**
    *   **PODEM** ser realizados contra ambientes de **teste/desenvolvimento** da Senha Única e do Replicado, **SE** disponíveis e configurados corretamente no `.env.testing` ou `.env.dusk.local`.
    *   **NÃO DEVEM** ser a estratégia principal, pois são mais lentos, dependem da disponibilidade externa e podem consumir recursos desses ambientes.
    *   **NÃO DEVEM** modificar dados nos ambientes externos.
    *   Marque esses testes com um grupo específico (ex: `@group integration`) para poder executá-los separadamente (`php artisan test --group=integration`).

**A estratégia primária para testes automatizados neste starter kit DEVE ser o uso de Mocks e Fakes para isolar a aplicação dos sistemas externos.**

Consulte a documentação oficial do Laravel para mais detalhes sobre as ferramentas de teste:

*   [Testes: Getting Started](filtered_laravel_docs#testing-getting-started)
*   [Testes HTTP](filtered_laravel_docs#http-tests)
*   [Testes de Console](filtered_laravel_docs#console-tests)
*   [Testes de Banco de Dados](filtered_laravel_docs#database-testing)
*   [Mocking](filtered_laravel_docs#mocking)
*   [PestPHP Documentation](https://pestphp.com/docs/installation)
*   [Laravel Dusk (Testes de Navegador)](https://laravel.com/docs/12.x/dusk)
