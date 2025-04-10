# Instalação e Configuração

**Versão:** 0.1
**Data:** 2025-04-10

Este guia detalha os passos necessários para instalar e configurar o **Laravel 12 USP Starter Kit**, incluindo o suporte a múltiplos idiomas.

## Pré-requisitos

Antes de começar, certifique-se de que seu ambiente de desenvolvimento atenda aos seguintes requisitos:

*   **PHP:** Versão >= 8.2 ([Requisitos Laravel 12](filtered_laravel_docs#server-requirements))
*   **Composer:** Gerenciador de dependências PHP ([Instalação](https://getcomposer.org/))
*   **Node.js e NPM (ou Yarn, Bun):** Necessários para compilar os assets frontend com Vite.
    *   Node.js >= 18+ ([Instalação](https://nodejs.org/))
    *   NPM (instalado com Node.js), Yarn ou Bun
*   **Extensões PHP:** Além das extensões padrão do Laravel 12 (Ctype, cURL, DOM, Fileinfo, Filter, Hash, Mbstring, OpenSSL, PCRE, PDO, Session, Tokenizer, XML), você **DEVE** garantir que as extensões para o banco de dados Replicado estejam instaladas e habilitadas:
    *   **Para MSSQL (Recomendado):** `sqlsrv` e `pdo_sqlsrv`.
        *   **Linux (Debian/Ubuntu):**
            ```bash
            # Pré-requisitos (podem variar ligeiramente entre distribuições)
            sudo apt-get update
            sudo apt-get install -y php-dev php-pear build-essential libssl-dev unixodbc-dev
            # Instalar Microsoft ODBC Driver for SQL Server (seguir guia oficial da Microsoft)
            # https://docs.microsoft.com/en-us/sql/connect/odbc/linux-mac/installing-the-microsoft-odbc-driver-for-sql-server?view=sql-server-ver16
            # Instalar extensões PHP
            sudo pecl install sqlsrv pdo_sqlsrv
            # Adicionar 'extension=sqlsrv.so' e 'extension=pdo_sqlsrv.so' ao php.ini correto
            # Ex: /etc/php/8.2/cli/php.ini e /etc/php/8.2/fpm/php.ini
            sudo systemctl restart php8.2-fpm # Se usar FPM
            ```
        *   **Docker:** Adicionar comandos `RUN pecl install...` e configuração do driver ODBC ao Dockerfile.
        *   [Documentação Laravel sobre SQL Server](filtered_laravel_docs#mssql-configuration)
    *   **Para Sybase ASE (Uso avançado/legado - NÃO RECOMENDADO):** `pdo_dblib` (geralmente via `php-sybase` ou `php-pdo-dblib`). A instalação e configuração são complexas e propensas a problemas. Use por sua conta e risco. Veja [Desafios Sybase ASE](#desafios-sybase-ase).
*   **Banco de Dados:** Um servidor de banco de dados compatível com Laravel (MySQL, PostgreSQL, SQLite, SQL Server) para a aplicação principal. O acesso ao Replicado (MSSQL) também deve ser configurado.
*   **Acesso à Senha Única USP:** Você **DEVE** cadastrar sua aplicação para obter as credenciais (`key`, `secret`) e o `callback_id`.
    *   Desenvolvimento: `https://dev.uspdigital.usp.br/adminws/oauthConsumidorAcessar`
    *   Produção: `https://uspdigital.usp.br/adminws/oauthConsumidorAcessar`
    *   A URL de callback a ser registrada **DEVE** corresponder ao valor de `APP_URL` + `SENHAUNICA_CALLBACK_URI` do seu `.env` (ex: `http://localhost:8000/callback/senhaunica`).

## Instalação

1.  **Clonar o Repositório:**
    Clone o repositório do starter kit para sua máquina local:
    ```bash
    git clone [URL_DO_REPOSITORIO] nome-do-seu-projeto
    cd nome-do-seu-projeto
    ```

2.  **Instalar Dependências PHP:**
    Use o Composer para instalar as dependências do backend:
    ```bash
    composer install --ignore-platform-reqs # Use --ignore-platform-reqs apenas se necessário localmente
    ```

3.  **Instalar Dependências Frontend:**
    Use NPM (ou Yarn/Bun) para instalar as dependências do frontend:
    ```bash
    npm install
    # ou: yarn install
    # ou: bun install
    ```

4.  **Compilar Assets Frontend (Inicial):**
    Compile os assets uma vez para garantir que tudo está funcionando:
    ```bash
    npm run build
    # ou: yarn build
    # ou: bun run build
    ```

5.  **Instalar Pacote de Idiomas (`laravel-lang/lang`):**
    Adicione o pacote para traduções do framework:
    ```bash
    composer require laravel-lang/lang --dev
    ```

6.  **Adicionar Arquivos de Idioma:**
    Use o Artisan para adicionar os arquivos de tradução para **TODOS** os idiomas listados em `available-locales-list.md`. Isso garante que as traduções padrão do Laravel (validação, etc.) estejam disponíveis em múltiplos idiomas.
    ```bash
    php artisan lang:add af ar as az be bg bm bn bho bs ca ceb ckb cs cy da de de_CH doi el en en_CA eo es et eu fa fi fil fr fy ga gd gl gu ha haw he hi hr hu hy id ig is it ja ka kk km kn ko ku ky lb lg lo lt lv mai mg mi mk ml mn mni_Mtei mr ms mt my nb ne nl nn oc om or pa pl ps pt pt_BR qu ro ru rw sa sd si sk sl sn so sq sr_Cyrl sr_Latn sr_Latn_ME su sv sw ta te tg th ti tk tl tr tt ug uk ur uz_Cyrl uz_Latn vi xh yi yo zh_CN zh_HK zh_TW zu
    # Alternativamente, se quiser instalar realmente TUDO que o pacote suporta (pode incluir locais não listados):
    # php artisan lang:add *
    ```
    Isso criará arquivos JSON (ex: `lang/en.json`, `lang/es.json`, `lang/pt_BR.json`, ...) contendo as traduções padrão.

## Configuração `.env`

1.  **Copiar Arquivo de Exemplo:**
    Copie o arquivo `.env.example` para `.env`. Este arquivo conterá as variáveis de ambiente específicas da sua instância.
    ```bash
    cp .env.example .env
    ```
    **Importante:** O arquivo `.env` **NÃO DEVE** ser versionado no Git por questões de segurança.

2.  **Gerar Chave da Aplicação:**
    Gere uma chave de aplicação segura:
    ```bash
    php artisan key:generate
    ```

3.  **Configurar Variáveis Essenciais:**
    Edite o arquivo `.env` e ajuste as seguintes variáveis:

    *   **Informações da Aplicação e Idioma:**
        ```env
        APP_NAME="Nome da Sua Aplicação USP"
        APP_ENV=local # Mude para 'production' em produção
        APP_KEY= # Já deve estar preenchida
        APP_DEBUG=true # Mude para 'false' em produção
        APP_URL=http://localhost:8000 # URL base da sua aplicação (IMPORTANTE para links e callbacks)

        APP_LOCALE=pt_BR # Idioma padrão da aplicação
        APP_FALLBACK_LOCALE=en # Idioma a ser usado se a tradução não existir no locale atual
        ```
        *   `APP_LOCALE`: Define o idioma padrão da aplicação. Este será usado se nenhum outro idioma for detectado (via sessão ou navegador) ou se o idioma detectado não estiver instalado.
        *   `APP_FALLBACK_LOCALE`: Define o idioma a ser usado como fallback se uma chave de tradução não for encontrada no `APP_LOCALE` atual.

    *   **Banco de Dados Principal (Aplicação):**
        Configure a conexão para o banco de dados onde as tabelas da aplicação (users, roles, permissions, etc.) serão criadas. Exemplo para MySQL:
        ```env
        DB_CONNECTION=mysql
        DB_HOST=127.0.0.1
        DB_PORT=3306
        DB_DATABASE=sua_base_local
        DB_USERNAME=seu_usuario_local
        DB_PASSWORD=sua_senha_local
        ```

    *   **Banco de Dados Replicado USP (MSSQL Recomendado):**
        Configure a conexão secundária para o Replicado.
        ```env
        DB_REPLICADO_CONNECTION=sqlsrv
        DB_REPLICADO_HOST=servidor-replicado.usp.br # Obtenha o host correto com a STI/Unidade
        DB_REPLICADO_PORT=1433
        DB_REPLICADO_DATABASE=nome_base_replicado # Obtenha o nome correto
        DB_REPLICADO_USERNAME=usuario_leitura_replicado # Obtenha as credenciais corretas
        DB_REPLICADO_PASSWORD=senha_leitura_replicado
        DB_REPLICADO_ENCRYPT=false # Ajuste conforme configuração do servidor SQL Server
        ```
        **Importante:** Verifique se a configuração correspondente existe em `config/database.php` na seção `connections`. Ela **DEVE** ler essas variáveis `DB_REPLICADO_*`.
        ```php
        // config/database.php (exemplo de entrada necessária)
        'connections' => [
            // ... outras conexões
            'replicado_sqlsrv' => [
                'driver' => 'sqlsrv',
                'host' => env('DB_REPLICADO_HOST', 'localhost'),
                'port' => env('DB_REPLICADO_PORT', '1433'),
                'database' => env('DB_REPLICADO_DATABASE', 'database'),
                'username' => env('DB_REPLICADO_USERNAME', 'sa'),
                'password' => env('DB_REPLICADO_PASSWORD', ''),
                'charset' => 'utf8',
                'prefix' => '',
                'prefix_indexes' => true,
                'encrypt' => env('DB_REPLICADO_ENCRYPT', false), // Importante
                // 'trust_server_certificate' => env('DB_REPLICADO_TRUST_SERVER_CERTIFICATE', 'false'),
            ],
            // ...
        ],
        ```

    *   **Senha Única USP (Socialite Customizado):**
        Use as credenciais obtidas no cadastro da aplicação.
        ```env
        SENHAUNICA_KEY=sua_consumer_key_aqui
        SENHAUNICA_SECRET=seu_consumer_secret_aqui
        SENHAUNICA_CALLBACK_ID=seu_callback_id_numerico_aqui
        SENHAUNICA_CALLBACK_URI=/callback/senhaunica # URI relativo à APP_URL (DEVE corresponder ao cadastro USP)
        # SENHAUNICA_DEV="https://dev.uspdigital.usp.br/wsusuario/oauth" # Descomente para usar ambiente DEV da Senha Única
        SENHAUNICA_CODIGO_UNIDADE=8 # Código da sua unidade (ex: 8 para IME) - Usado para diferenciar permissões locais/usp
        SENHAUNICA_PERMISSION_GUARD=web # Guard onde as permissões de vínculo serão sincronizadas (web ou custom)
        SENHAUNICA_SYNC_USER_DATA_ON_LOGIN=true # Atualizar nome/email a cada login SU?
        SENHAUNICA_SYNC_PERMISSIONS_ON_LOGIN=true # Sincronizar permissões de vínculo a cada login SU?
        ```

    *   **Papéis Administrativos Iniciais:**
        Liste os `codpes` dos usuários que devem receber os papéis `admin` e `manager` inicialmente (serão atribuídos por um comando/seeder).
        ```env
        SENHAUNICA_ADMINS=12345,67890
        SENHAUNICA_GERENTES=11111,22222
        ```

    *   **Email:**
        Configure seu driver de email (essencial para verificação de email e reset de senha).
        ```env
        MAIL_MAILER=smtp
        MAIL_HOST=smtp.exemplo.usp.br
        MAIL_PORT=587
        MAIL_USERNAME=seu_email@exemplo.usp.br
        MAIL_PASSWORD=sua_senha_email
        MAIL_ENCRYPTION=tls
        MAIL_FROM_ADDRESS="nao-responda@exemplo.usp.br"
        MAIL_FROM_NAME="${APP_NAME}"
        ```

    *   **Cache e Filas:**
        Padrão usa `database`. Considere `redis` para produção se disponível.
        ```env
        CACHE_STORE=database
        QUEUE_CONNECTION=database # Use 'sync' para debug local, 'database' ou 'redis' para produção/staging
        ```

## Configuração Ambiente de Teste (`.env.testing`)

É **crucial** usar um ambiente isolado para testes automatizados. Crie/edite o arquivo `.env.testing` na raiz do projeto:

```env
# .env.testing
APP_ENV=testing
APP_DEBUG=false
APP_KEY= # Gere uma chave diferente se necessário, mas geralmente reutiliza do .env
APP_URL=http://localhost # Não relevante para testes HTTP diretos
APP_LOCALE=en # Use um locale fixo para testes, ou varie conforme necessário
APP_FALLBACK_LOCALE=en

# Banco de Dados em Memória (Rápido, mas pode não suportar todas features do seu DB principal)
DB_CONNECTION=sqlite
DB_DATABASE=:memory:

# Ou Banco de Dados de Teste Separado (ex: MySQL)
# DB_CONNECTION=mysql
# DB_HOST=127.0.0.1
# DB_PORT=3306
# DB_DATABASE=sua_base_teste # Base de dados separada!
# DB_USERNAME=seu_usuario_teste
# DB_PASSWORD=sua_senha_teste

# Conexão Replicado (Recomendado MOCK/FAKE nos testes, não conectar de verdade)
DB_REPLICADO_CONNECTION=sqlite # Ou outra configuração fake
DB_REPLICADO_HOST=
DB_REPLICADO_PORT=
DB_REPLICADO_DATABASE=:memory:
DB_REPLICADO_USERNAME=
DB_REPLICADO_PASSWORD=

# Senha Única (Valores placeholder, serão mockados nos testes)
SENHAUNICA_KEY=test_key
SENHAUNICA_SECRET=test_secret
SENHAUNICA_CALLBACK_ID=0
SENHAUNICA_CALLBACK_URI=/callback/senhaunica
# SENHAUNICA_DEV=... # Pode ser necessário para mocks

CACHE_STORE=array
QUEUE_CONNECTION=sync # Executa jobs imediatamente
SESSION_DRIVER=array
MAIL_MAILER=array # Não envia emails reais

BCRYPT_ROUNDS=4 # Mais rápido para testes
```

## Registro do Middleware de Locale

Registre o middleware `App\Http\Middleware\SetLocaleMiddleware` (ou o nome/localização que você escolheu) no seu arquivo `bootstrap/app.php`. É recomendado adicioná-lo ao grupo `web` para que seja executado após o início da sessão:

```php
use App\Http\Middleware\SetLocaleMiddleware;
use Illuminate\Foundation\Configuration\Middleware;

->withMiddleware(function (Middleware $middleware) {
    $middleware->group('web', [
        // ... outros middlewares do grupo web
        SetLocaleMiddleware::class, // Adiciona o middleware de locale aqui
    ]);

    // ... outros registros de middleware
})
```

## Comandos Artisan Pós-Configuração

Após configurar o `.env` (e opcionalmente `.env.testing`) e registrar o middleware, execute os seguintes comandos `artisan`:

1.  **Migrações do Banco de Dados:** Cria as tabelas da aplicação (users, password_resets, roles, permissions, jobs, cache, etc.) no banco de dados **principal** (`DB_CONNECTION` do `.env`).
    ```bash
    php artisan migrate
    ```
    *(Nota: As migrations para `spatie/laravel-permission` já estão incluídas e serão executadas).*

2.  **Seeders do Banco de Dados:** Popula o banco com dados iniciais.
    ```bash
    php artisan db:seed
    ```
    Isso executará `DatabaseSeeder`, que **DEVE** chamar:
    *   `RolesAndPermissionsSeeder`: Cria papéis e permissões base.
    *   `UserSeeder`: Cria usuários admin/teste (condicionalmente, não em produção).

3.  **Atribuir Papéis Admin/Manager (Exemplo de Comando):**
    O starter kit **PODERIA** incluir um comando para sincronizar os papéis definidos em `SENHAUNICA_ADMINS` e `SENHAUNICA_GERENTES`. Se não, você precisará criar ou fazer manualmente.
    ```bash
    # Exemplo de comando customizado (se existir)
    # php artisan app:sync-admin-roles
    ```

4.  **Link de Armazenamento:** Cria o link simbólico `public/storage` -> `storage/app/public`.
    ```bash
    php artisan storage:link
    ```

## Servidor Local

Para rodar a aplicação localmente para desenvolvimento:

1.  **Servidor de Desenvolvimento Laravel:**
    Inicia o servidor PHP embutido (geralmente em `http://localhost:8000` ou o configurado em `APP_URL`).
    ```bash
    php artisan serve
    ```

2.  **Vite Development Server (HMR):**
    Inicia o servidor Vite para compilação de assets frontend e Hot Module Replacement. **DEVE** rodar em um terminal separado.
    ```bash
    npm run dev
    # ou: yarn dev
    # ou: bun run dev
    ```

Acesse a aplicação pela URL informada pelo `php artisan serve`. Ambos os comandos precisam estar rodando simultaneamente. Configure seu navegador para enviar o cabeçalho `Accept-Language` desejado para testar a detecção automática de idioma. Use o seletor de idioma na interface para testar a persistência via sessão.

---

### <a name="desafios-sybase-ase"></a>Desafios Sybase ASE (Não Recomendado)

Conectar ao Sybase ASE via `pdo_dblib` no Laravel 12+ é problemático:
*   **Driver:** `pdo_dblib` pode ser instável ou incompatível com PHP 8.2+.
*   **Configuração:** Exige DSN manual e configuração de `freetds.conf`.
*   **Eloquent/Query Builder:** Muitas funcionalidades avançadas do Laravel podem falhar. Consultas `DB::raw()` podem ser necessárias.
*   **Codificação:** Problemas com UTF-8 são frequentes e exigem tratamento manual (`iconv`, `utf8_encode/decode`).
*   **Suporte:** Pouco suporte da comunidade Laravel para Sybase.

**Priorize FORTEMENTE o uso da conexão MSSQL para o Banco de Dados Replicado.**
