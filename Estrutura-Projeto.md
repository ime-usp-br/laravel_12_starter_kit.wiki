# Estrutura do Projeto

**Versão:** 0.1
**Data:** 2025-04-10

O **Laravel 12 USP Starter Kit** segue a estrutura de diretórios padrão do Laravel 12, projetada para ser familiar e intuitiva para desenvolvedores Laravel. Compreender essa estrutura é fundamental para localizar arquivos, adicionar novas funcionalidades e manter a organização do código.

## Visão Geral da Estrutura Raiz

```
nome-do-seu-projeto/
├── app/                  # Contém o código principal da sua aplicação (Models, Controllers, Providers, etc.)
│   ├── Console/
│   ├── Exceptions/
│   ├── Helpers/          # Diretório para funções helper customizadas (configurado)
│   ├── Http/
│   │   ├── Controllers/
│   │   │   └── Auth/     # Controllers de autenticação local/híbrida
│   │   ├── Middleware/
│   │   │   └── SetLocaleMiddleware.php # Middleware para definir o idioma
│   │   └── Requests/
│   │       └── Auth/     # Form Requests de autenticação
│   ├── Jobs/
│   ├── Listeners/
│   ├── Mail/
│   ├── Models/           # Eloquent Models (User.php, etc.)
│   ├── Notifications/
│   ├── Policies/
│   ├── Providers/
│   │   ├── Socialite/    # Provedores Socialite customizados
│   │   │   └── SenhaUnicaProvider.php # Implementação OAuth1 Senha Única
│   │   ├── AppServiceProvider.php
│   │   ├── AuthServiceProvider.php
│   │   ├── EventServiceProvider.php
│   │   └── MenuServiceProvider.php # Exemplo de provider para dados do menu
│   ├── Rules/
│   └── Services/         # Classes de serviço (ex: ReplicadoService)
├── bootstrap/            # Arquivos de inicialização e cache do framework
├── config/               # Arquivos de configuração da aplicação (app.php, database.php, services.php, etc.)
├── database/             # Migrations, Factories e Seeders do banco de dados
│   ├── factories/
│   ├── migrations/
│   └── seeders/          # RolesAndPermissionsSeeder.php, UserSeeder.php (condicional), etc.
├── lang/                 # Arquivos de tradução (gerenciados por laravel-lang/lang)
│   ├── en.json           # Traduções em Inglês
│   ├── es.json           # Traduções em Espanhol
│   ├── pt_BR.json        # Traduções em Português (Brasil)
│   └── ...               # Outros arquivos JSON de idiomas instalados
├── public/               # Diretório raiz web (document root), contém index.php e assets compilados
│   ├── build/            # Assets compilados pelo Vite
│   └── storage -> ../storage/app/public # Link simbólico
├── resources/            # Views (Blade), assets brutos (CSS, JS)
│   ├── css/              # CSS bruto (app.css com Tailwind)
│   ├── js/               # JS bruto (app.js com Alpine.js, bootstrap.js)
│   │   ├── Components/   # (Estrutura opcional para JS, se não usar só Blade/Livewire)
│   │   ├── Layouts/      # (Estrutura opcional para JS)
│   │   └── Pages/        # (Estrutura opcional para JS)
│   ├── views/            # Templates Blade (TODO TEXTO DEVE USAR __())
│   │   ├── layouts/      # Layouts base (app.blade.php, guest.blade.php)
│   │   ├── components/   # Componentes Blade (ex: x-usp.header, x-language-switcher)
│   │   ├── livewire/     # Componentes Livewire (ex: usp-menu)
│   │   ├── auth/         # Views para autenticação (login, register, verify-email, define-local-password, etc.)
│   │   ├── errors/       # Views para páginas de erro (403, 404, 500)
│   │   ├── admin/        # Views da área administrativa (users/index, users/edit)
│   │   └── vendor/       # Views publicadas por pacotes (opcional)
├── routes/               # Definições de rotas (web, api, console, channels)
│   ├── web.php           # Rotas Web (inclui auth, Senha Única, set-locale)
│   ├── api.php           # Rotas API (opcional)
│   ├── console.php       # Comandos Artisan & Schedule
│   └── channels.php      # Canais de Broadcasting (opcional)
├── storage/              # Arquivos gerados (cache, logs, sessões, uploads), não versionados
├── tests/                # Testes automatizados (Pest/PHPUnit)
│   ├── Feature/          # Testes de Funcionalidade (HTTP)
│   ├── Unit/             # Testes Unitários
│   ├── Browser/          # Testes de Navegador (Dusk)
│   ├── TestCase.php
│   └── Pest.php          # Configuração/Helpers Pest
├── vendor/               # Dependências do Composer
├── .env                  # Variáveis de ambiente (Não versionar!)
├── .env.example          # Arquivo de exemplo para .env (Versionar)
├── .env.testing          # Variáveis de ambiente para testes (Versionar se seguro)
├── artisan               # Utilitário de linha de comando do Laravel
├── composer.json         # Dependências PHP (Composer) - inclui autoload para app/Helpers e laravel-lang/lang
├── package.json          # Dependências frontend (NPM/Yarn/Bun)
├── phpunit.xml           # Configuração do PHPUnit
├── pint.json             # Configuração do Laravel Pint
├── postcss.config.js     # Configuração do PostCSS (usado pelo Tailwind)
├── tailwind.config.js    # Configuração do Tailwind CSS (com cores USP)
└── vite.config.js        # Configuração do Vite
```

## Explicação dos Diretórios Chave (com Foco nas Adaptações do Starter Kit)

### `app/`

*   **`Helpers/`**: Incluído por padrão com `helpers.php` (vazio) e configurado no `composer.json`. Coloque aqui funções helper globais reutilizáveis.
*   **`Http/Controllers/Auth/`**: Contém controllers modificados para lidar com a autenticação híbrida, incluindo a lógica para redirecionar usuários Senha Única sem senha local para a definição da mesma. Mensagens de erro/sucesso **DEVEM** usar `__()`.
*   **`Http/Middleware/SetLocaleMiddleware.php`**: **Localização sugerida** para o middleware que detecta e define o idioma da aplicação baseado na sessão, cabeçalho `Accept-Language` do navegador e fallback do `.env`. **DEVE** ser registrado globalmente ou no grupo `web` em `bootstrap/app.php`.
*   **`Models/User.php`**: Model `User` pré-configurado:
    *   Implementa `Authenticatable` e `MustVerifyEmail`.
    *   Usa os traits `HasRoles` (Spatie) e `Notifiable`.
    *   Possui os campos `codpes` (nullable, unique) e `password` (nullable).
    *   Pode incluir um campo `locale` (nullable) para preferência de idioma do usuário.
    *   Casts apropriados.
*   **`Providers/Socialite/SenhaUnicaProvider.php`**: **Localização definitiva** da implementação customizada do provedor Socialite OAuth1 para a Senha Única USP.
*   **`Providers/MenuServiceProvider.php`**: Exemplo de Service Provider **recomendado** para registrar View Composers ou lógica para popular os dados do menu principal da aplicação. O texto dos itens de menu **DEVE** usar `__()`.
*   **`Services/`**: Diretório sugerido para classes de serviço que encapsulam lógica de negócio ou interações com sistemas externos.
    *   `ReplicadoService.php`: (Exemplo/Base) Classe para centralizar as interações com o Banco de Dados Replicado USP.

### `config/`

*   **`app.php`**: Contém as configurações `locale` (idioma padrão) e `fallback_locale` (idioma de fallback), lidas das variáveis `APP_LOCALE` e `APP_FALLBACK_LOCALE` do `.env`.
*   **`database.php`**: **NÃO** contém exemplos comentados de conexão com o Replicado. A documentação instrui a adicionar a conexão baseada nas variáveis de ambiente `DB_REPLICADO_*`.
*   **`services.php`**: Contém a configuração para o driver `senhaunica` do Socialite, lendo as variáveis `SENHAUNICA_*` do `.env`. Pode incluir flags de configuração adicionais (`sync_user_data_on_login`, `sync_permissions_on_login`).
*   **`permission.php`**: Configuração do `spatie/laravel-permission`, definindo nomes de tabelas, models, etc.

### `database/`

*   **`seeders/`**:
    *   `RolesAndPermissionsSeeder.php`: Cria os papéis (`admin`, `manager`, `usp_user`, `external_user`) e as permissões base (vínculos como `Docente`, `Servidor`, `Alunogr`, etc.) no guard configurado. **NÃO** inclui exemplos de permissões de aplicação.
    *   `UserSeeder.php`: Cria usuários de teste/admin **apenas** se `APP_ENV` não for `production`. **NÃO DEVE** ser executado em produção.
    *   `DatabaseSeeder.php`: Chama os seeders acima na ordem correta.

### `lang/`

*   Este diretório é gerenciado principalmente pelo pacote `laravel-lang/lang`.
*   Contém arquivos JSON para cada idioma instalado (ex: `en.json`, `es.json`, `pt_BR.json`, ...).
*   Estes arquivos contêm as traduções para as strings padrão do Laravel (validação, autenticação, etc.).
*   Arquivos JSON customizados **PODEM** ser adicionados aqui para traduções específicas da aplicação (ex: `en.json` pode conter `"Hello World": "Hello World"` e `pt_BR.json` conteria `"Hello World": "Olá Mundo"`).

### `resources/`

*   **`js/Components/`, `js/Layouts/`, `js/Pages/`**: Estrutura de diretórios vazia criada por padrão como sugestão para organização de código JavaScript, embora o foco do TALL stack minimize a necessidade de JS complexo fora do Alpine/Livewire.
*   **`views/layouts/app.blade.php`**: Layout principal que **NÃO** estende `laravel-usp-theme::master`. Recria a estrutura HTML base usando componentes Blade/Livewire e Tailwind. Inclui o componente de seleção de idioma. **DEVE** ter o atributo `lang` na tag `<html>` definido dinamicamente (`{{ str_replace('_', '-', app()->getLocale()) }}`).
*   **`views/components/`**: Contém componentes Blade reutilizáveis, incluindo exemplos básicos para elementos do tema USP (ex: `x-usp.header`, `x-usp.footer`) e um componente para o seletor de idioma (ex: `x-language-switcher`). Todo texto visível ao usuário nos componentes **DEVE** usar `__()`.
*   **`views/livewire/`**: Contém componentes Livewire, incluindo exemplos funcionais para elementos interativos do tema USP (ex: `usp-menu` com dropdowns interativos via Alpine). O texto dos itens de menu **DEVE** usar `__()`.
*   **`views/auth/`**: Views de autenticação. Todo texto visível **DEVE** usar `__()`.
*   **`views/auth/define-local-password.blade.php`**: View específica para usuários Senha Única definirem sua senha local. Todo texto visível **DEVE** usar `__()`.
*   **`views/errors/`**: Views de erro. Todo texto visível **DEVE** usar `__()`.
*   **`views/admin/`**: Views administrativas. Todo texto visível **DEVE** usar `__()`.

### `routes/web.php`

Contém as rotas para:
*   Autenticação local (via `auth.php` ou diretamente).
*   Fluxo Socialite Senha Única (`/socialite/login/senhaunica`, `/callback/senhaunica`).
*   Definição/Reset de senha local.
*   Verificação de email.
*   Rota para definir o locale na sessão (ex: `/set-locale/{locale}`).
*   Rotas protegidas por `auth`, `verified`, `role:admin`, etc.

### `tailwind.config.js`

Pré-configurado com a paleta de cores oficial da USP na seção `theme.extend.colors`.

### `tests/`

Estrutura padrão com Feature, Unit e Browser (Dusk). Inclui exemplos de testes para autenticação híbrida, mocks/fakes para serviços externos e testes específicos para localização.

### `.env`, `.env.example`, `.env.testing`

Contêm as variáveis de ambiente necessárias, incluindo `SENHAUNICA_*`, `DB_REPLICADO_*`, `SENHAUNICA_PERMISSION_GUARD`, flags de sincronização, e as novas `APP_LOCALE` e `APP_FALLBACK_LOCALE`. `.env.testing` é configurado para ambiente de teste isolado (SQLite em memória por padrão).
