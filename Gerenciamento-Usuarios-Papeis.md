# Gerenciamento de Usuários, Papéis e Permissões

**Versão:** 0.1
**Data:** 2025-04-10

Este starter kit utiliza o pacote [spatie/laravel-permission](https://spatie.be/docs/laravel-permission/v6/introduction) como base robusta para controlar o acesso a diferentes partes da aplicação. Ele permite definir Papéis (Roles) e Permissões granulares e associá-los aos usuários. Todo texto visível ao usuário na interface administrativa **DEVE** usar a função `__()` para tradução.

## Conceitos Fundamentais (Spatie Laravel Permission)

*   **Permissions (Permissões):** Ações específicas que um usuário pode ou não realizar (ex: `editar-documentos`, `ver-relatorios-financeiros`). Permissões são strings únicas, geralmente no formato `verbo-recurso`.
*   **Roles (Papéis):** Agrupamentos de permissões que representam funções dentro do sistema (ex: `administrador`, `editor`, `gerente`, `usuario-usp`). Um usuário pode ter um ou mais papéis. Papéis facilitam a atribuição de conjuntos de permissões.
*   **Guards:** Mecanismos de autenticação do Laravel (ex: `web` para sessões web, `api` para APIs). Papéis e permissões são associados a um guard específico. Por padrão, este starter kit utiliza o guard `web`, mas o guard para permissões relacionadas à Senha Única (se necessário separar) pode ser configurado via `.env` (`SENHAUNICA_PERMISSION_GUARD=web`).

## Papéis e Permissões Padrão

O starter kit vem com papéis e permissões pré-definidos, criados pelo `RolesAndPermissionsSeeder`. Os nomes dos papéis e permissões, se exibidos na interface, **DEVEM** ser traduzíveis.

### Papéis Padrão (Guard `web`)

*   **`admin`:** Papel com privilégios máximos sobre a aplicação. Usuários com este papel **DEVEM** ter acesso a todas as funcionalidades administrativas, incluindo gerenciamento de usuários, papéis e permissões. Recebe todas as outras permissões por padrão (via `Gate::before` ou atribuição explícita).
*   **`manager`:** Papel para usuários com responsabilidades administrativas intermediárias. As permissões específicas **DEVEM** ser definidas pela aplicação final, mas o papel existe como estrutura.
*   **`usp_user`:** Papel atribuído automaticamente a usuários que se autenticam via **Senha Única USP**. Representa um membro da comunidade USP. Permissões específicas da aplicação podem ser concedidas a este papel.
*   **`external_user`:** Papel atribuído a usuários que se registram manually (via Email/Senha). Representa um usuário sem vínculo formal com a USP (ou cujo vínculo não foi validado via Senha Única).

### Permissões Padrão

*   **Permissões de Vínculo USP (Guard configurado por `SENHAUNICA_PERMISSION_GUARD`):**
    *   Estas permissões são **geradas dinamicamente** (se `SENHAUNICA_SYNC_PERMISSIONS_ON_LOGIN` for `true`) durante o login via Senha Única customizada (ou na criação via admin com opção), baseadas nos vínculos retornados pela USP (via Socialite ou `ReplicadoService`).
    *   O `RolesAndPermissionsSeeder` cria as permissões *base* para os vínculos mais comuns (ex: `Servidor`, `Docente`, `Estagiario`, `Alunogr`, `Alunopos`, `Outros`).
    *   **Diferenciação Local vs. Externo:** A lógica de mapeamento (ex: em `ReplicadoService::mapearVinculosParaPermissoes`) **DEVE** verificar o `codigoUnidade` configurado (`SENHAUNICA_CODIGO_UNIDADE` no `.env`). Se o vínculo for da unidade local, a permissão é direta (ex: `Docente`). Se for de outra unidade, **PODERIA** ter o sufixo `usp` (ex: `Docenteusp`), se essa distinção for necessária para a aplicação.
    *   **Granularidade:** Permissões mais granulares (ex: `Docente.PSE`, `Alunogr.81003`) **NÃO SÃO** criadas dinamicamente por padrão. Se necessárias, a lógica de mapeamento e o seeder **DEVEM** ser adaptados pela aplicação final.
    *   **Atribuição:** As permissões de vínculo mapeadas são sincronizadas diretamente com o usuário (`$user->syncPermissions(...)`) no guard apropriado durante o login/criação.

*   **Permissões da Aplicação (Guard `web`):**
    *   Estas são as permissões específicas da *sua* aplicação (ex: `criar-relatorio`, `aprovar-solicitacao`, `gerenciar-configuracoes`).
    *   Elas **DEVEM** ser criadas por você através de *migrations* e *seeders* específicos da sua aplicação.
    *   **DEVEM** ser atribuídas aos papéis (`admin`, `manager`, etc.) ou diretamente a usuários conforme a necessidade. O `RolesAndPermissionsSeeder` **NÃO** cria permissões de aplicação por padrão.

### Atribuição Inicial de Papéis (`.env`)

As variáveis `SENHAUNICA_ADMINS` e `SENHAUNICA_GERENTES` no `.env` **DEVEM** ser usadas (ex: em um comando ou seeder pós-deploy) para atribuir os papéis `admin` e `manager`, respectivamente, aos usuários (identificados por `codpes`) listados.

```env
# .env (Exemplo)
SENHAUNICA_ADMINS=12345,67890 # Codpes dos usuários que receberão o papel 'admin'
SENHAUNICA_GERENTES=11111,22222 # Codpes dos usuários que receberão o papel 'manager'
```

### Seeder Padrão (`RolesAndPermissionsSeeder`)

Este seeder, chamado pelo `DatabaseSeeder`, **DEVE**:
1.  Criar os papéis padrão (`admin`, `manager`, `usp_user`, `external_user`) no guard `web`.
2.  Criar as permissões de vínculo *base* (`Servidor`, `Docente`, etc., `Outros`) no guard configurado (`SENHAUNICA_PERMISSION_GUARD`).
3.  *(Opcional, mas recomendado)* Configurar `Gate::before` no `AuthServiceProvider` para que usuários com o papel `admin` passem por todas as verificações de permissão.
    ```php
    // app/Providers/AuthServiceProvider.php
    use Illuminate\Support\Facades\Gate;
    use App\Models\User;

    public function boot(): void
    {
        // ... registerPolicies ...

        // Implicitly grant "Super Admin" role all permissions
        // This works globally for all gates - use with caution!
        Gate::before(function (User $user, string $ability) {
            return $user->hasRole('admin') ? true : null;
        });
    }
    ```

## Área Administrativa (`/admin/users`)

O starter kit fornece uma interface básica (protegida pelo middleware `role:admin`) para gerenciar usuários. Todo o texto visível nesta interface (títulos, labels, botões, mensagens de confirmação/erro) **DEVE** usar a função `__()`.

*   **Listar Usuários:** Exibe uma tabela paginada de usuários registrados no sistema local. Inclui nome, email, número USP (se aplicável) e papéis/permissões (guard `web`). Permite busca/filtragem básica. Cabeçalhos e dados da tabela, se textuais, devem ser traduzíveis.
*   **Criar Usuário USP:**
    1.  Interface inclui campo de busca (`x-senhaunica::select-pessoa` ou similar, com placeholder/label traduzível) que interage com um endpoint backend (ex: `GET /admin/replicado/pessoas`).
    2.  Endpoint usa `ReplicadoService` para buscar pessoas no Replicado.
    3.  Admin seleciona a pessoa (`codpes`).
    4.  Submete `codpes` (e opcionalmente `sync_permissions`) para `POST /admin/users/usp`.
    5.  `AdminUserController::storeUsp` usa `ReplicadoService` para buscar dados e `User::create()` para criar o usuário local com `password = null`, `email_verified_at = now()` e papel `usp_user`. Mensagens de erro/sucesso **DEVEM** usar `__()`.
    6.  Se a opção de sincronizar permissões foi marcada, busca vínculos e permissões via `ReplicadoService` e sincroniza no usuário.
*   **Criar Usuário Manual:** Apresenta um formulário simples (com labels/placeholders traduzíveis) para adicionar usuários externos (`name`, `email`, `password`), atribuindo o papel `external_user`. O fluxo de verificação de email será iniciado.
*   **Edição de Papéis e Permissões (Guard `web`):**
    *   A página de edição de usuário (`/admin/users/{user}/edit`) **DEVE** exibir os papéis e permissões *do guard `web`* atualmente atribuídos ao usuário, com nomes traduzíveis se aplicável.
    *   **DEVE** fornecer uma interface (ex: **checkboxes simples** com labels traduzíveis) para que administradores possam adicionar/remover papéis (`manager`, `usp_user`, `external_user`, e papéis customizados) e permissões diretas *do guard `web`*. O papel `admin` pode ou não ser gerenciável via UI (configurável ou decisão de projeto).
    *   Permissões de vínculo (do guard `senhaunica`, se separado) geralmente não são gerenciadas manualmente aqui, pois são sincronizadas via login/comando.

## Extensibilidade

Desenvolvedores que utilizam este starter kit **PODEM** (e **DEVEM**, conforme a necessidade) criar seus próprios papéis e permissões no guard `web`:

1.  **Criação via Migration/Seeder:** A forma recomendada é criar uma nova migration ou seeder para registrar os papéis/permissões específicos da aplicação:
    ```php
    // Exemplo em um Seeder específico da Aplicação
    use Spatie\Permission\Models\Role;
    use Spatie\Permission\Models\Permission;

    // --- Permissões ---
    Permission::findOrCreate('gerenciar-documentos', 'web');
    Permission::findOrCreate('aprovar-documentos', 'web');
    Permission::findOrCreate('ver-logs-sistema', 'web');

    // --- Papel Gestor ---
    $roleGestor = Role::findOrCreate('gestor-documentos', 'web');
    $roleGestor->givePermissionTo(['gerenciar-documentos', 'aprovar-documentos']);

    // --- Atribuir permissões ao Admin (se não usar Gate::before) ---
    $roleAdmin = Role::findByName('admin', 'web');
    $roleAdmin->givePermissionTo(Permission::where('guard_name', 'web')->get());
    ```

2.  **Atribuição:** Use os métodos do Spatie (`assignRole`, `removeRole`, `syncRoles`, `givePermissionTo`, `revokePermissionTo`, `syncPermissions`) nos seus controllers, services, ou na área administrativa para gerenciar o acesso dos usuários.

3.  **Proteção:** Use os [Middlewares, Gates ou Diretivas Blade](https://spatie.be/docs/laravel-permission/v6/basic-usage/middleware-gates) do Spatie para proteger suas rotas e funcionalidades:
    *   **Middleware (Rotas):** `Route::get('/documentos/aprovar', ...)->middleware('permission:aprovar-documentos');` ou `->middleware('role:gestor-documentos|admin');`
    *   **Gate (Controllers/Policies):** `if (Gate::allows('aprovar-documentos')) { ... }` ou `$this->authorize('aprovar-documentos');`
    *   **Blade (Views):** `@can('gerenciar-documentos') ... @endcan` ou `@hasrole('admin') ... @endhasrole`

Lembre-se que a atribuição inicial dos papéis `admin` e `manager` para usuários específicos deve ser feita via `SENHAUNICA_ADMINS`/`SENHAUNICA_GERENTES` (ex: num comando customizado `php artisan app:sync-admin-roles`). A interface administrativa permite ajustes posteriores.
