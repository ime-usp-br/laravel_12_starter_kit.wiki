# Diagramas UML (Mermaid)

**Versão:** 0.1
**Data:** 2025-04-10

A compreensão visual da arquitetura e dos fluxos de um sistema é essencial. Neste projeto, **DEVE** ser utilizada a sintaxe **Mermaid** para a criação de diagramas UML diretamente nos arquivos Markdown do Wiki.

**Mandatório:** A inclusão de diagramas claros, detalhados e atualizados **É OBRIGATÓRIA** para facilitar o entendimento, a manutenção, a comunicação entre a equipe e a integração de novos membros. Diagramas **DEVEM** cobrir não apenas os fluxos principais, mas também casos de erro e alternativas importantes. Todo texto visível ao usuário presente nos diagramas (ex: nomes de botões, mensagens de erro) **DEVE** refletir a natureza traduzível usando a função `__()`, como `__('Confirmar')` ou `__('auth.failed')`.

**Ferramenta:** Utilize blocos de código Mermaid (```mermaid ... ```) para todos os diagramas. Isso garante que eles sejam renderizados corretamente pelo GitHub Wiki (ou outras ferramentas compatíveis), sejam facilmente editáveis e versionados junto com a documentação.

## Tipos de Diagramas e Exemplos

A seguir, exemplos dos principais tipos de diagramas UML que **DEVEM** ser utilizados e expandidos para documentar completamente a aplicação final construída sobre este starter kit. Os exemplos aqui são ilustrativos; os diagramas detalhados para cada caso de uso **DEVEM** ser consultados na seção [Casos de Uso](Casos-de-Uso).

### Diagrama de Sequência

Ideal para visualizar a interação entre diferentes componentes (Ator/Usuário, Browser, Controllers, Requests, Services, Models, Banco de Dados, Sistemas Externos como Senha Única/Replicado, etc.) ao longo do tempo para um caso de uso específico. **DEVE** mostrar claramente a ordem das chamadas, os dados trocados (parâmetros/retornos chave) e os pontos de decisão ou loops.

**Exemplo: Login via Senha Única USP (Primeiro Acesso)**
(Veja diagrama detalhado em [Casos-de-Uso.md](Casos-de-Uso#uc01-login-via-senha-única-usp-primeiro-acesso))

**Exemplo: Login Local (Com Verificação de Senha Nula)**
(Veja diagrama detalhado em [Casos-de-Uso.md](Casos-de-Uso#uc03-login-local))

**Exemplo: Criação de Usuário USP via Admin (com Busca no Replicado)**
(Veja diagrama detalhado em [Casos-de-Uso.md](Casos-de-Uso#uc08-criação-de-usuário-usp-via-admin))

**Instrução:** Crie diagramas de sequência **EXAUSTIVOS** para **TODOS** os fluxos críticos da sua aplicação, incluindo:
*   Todos os fluxos de autenticação e registro (Senha Única, Local, Definição/Reset de Senha, Verificação de Email).
*   Funcionalidades CRUD principais (Criação, Leitura, Atualização, Exclusão de recursos chave).
*   Processos de negócio importantes (submissão de formulários complexos, fluxos de aprovação, etc.).
*   Interações com sistemas externos (APIs, Banco Replicado).
*   Fluxos administrativos (gerenciamento de usuários, configurações, etc.).
*   Cenários de erro relevantes.
*   Fluxos que envolvem troca de idioma.

### Diagrama de Classe

Utilizado para mostrar a estrutura estática do sistema: classes, seus atributos (propriedades), métodos e os relacionamentos entre elas (herança ` --|> `, implementação ` ..|> `, associação ` -- `, agregação ` --o `, composição ` --* `, dependência ` ..> `). **DEVE** focar nas classes principais do domínio, infraestrutura e aplicação.

**Exemplo: Relação User, Role, Permission (Spatie) e Serviços**

```mermaid
classDiagram
    direction LR
    class User {
        +int id
        +string name
        +string email
        +string password$ : nullable
        +int codpes$ : nullable, unique
        +string locale$ : nullable  // Preferência de idioma do usuário
        +datetime email_verified_at$ : nullable
        +remember_token$ : nullable
        +created_at$ : datetime
        +updated_at$ : datetime
        +assignRole(Role|string $role) : User
        +hasRole(Role|string $role) : bool
        +givePermissionTo(Permission|string $permission) : User
        +hasPermissionTo(Permission|string $permission, string $guardName = null) : bool
        +syncRoles(array $roles) : User
        +syncPermissions(array $permissions) : User
        +can(string $ability, mixed $arguments = []) : bool
    }
    User --|> Authenticatable : implements
    User --|> MustVerifyEmail : implements
    User ..> HasRoles : uses (Trait)
    User ..> Notifiable : uses (Trait)

    class Role {
        +int id
        +string name
        +string guard_name
        +givePermissionTo(Permission|string $permission)
        +syncPermissions(array $permissions)
    }
    Role --|> Model (Spatie)

    class Permission {
        +int id
        +string name
        +string guard_name
    }
    Permission --|> Model (Spatie)

    User "many" -- "many" Role : model_has_roles (pivot)
    Role "many" -- "many" Permission : role_has_permissions (pivot)
    User "many" -- "many" Permission : model_has_permissions (pivot)

    class Authenticatable {
      <<Interface>>
      +getAuthIdentifierName() string
      +getAuthIdentifier() mixed
      +getAuthPassword() string
      +getRememberToken() string
      +setRememberToken(string value)
      +getRememberTokenName() string
    }
    class MustVerifyEmail {
        <<Interface>>
        +hasVerifiedEmail() bool
        +markEmailAsVerified() bool
        +sendEmailVerificationNotification() void
        +getEmailForVerification() string
    }
    class HasRoles { <<Trait>> }
    class Notifiable { <<Trait>> }

    class ReplicadoService {
        -Connection $dbRepl
        +buscarEmailPrincipal(int $codpes) : ?string
        +buscarEmailUsp(int $codpes) : ?string
        +buscarQualquerEmail(int $codpes) : ?string
        +buscarNomeSocial(int $codpes) : ?string
        +buscarDadosPessoa(int $codpes) : ?object
        +buscarVinculosAtivos(int $codpes) : array
        +mapearVinculosParaPermissoes(array $vinculos) : array
        +buscarPessoasReplicado(string $searchTerm) : array
    }

    class AdminUserController {
        -ReplicadoService $replicadoService
        +index() View
        +storeUsp(StoreUspUserRequest $request) RedirectResponse
        +edit(User $user) View
        +update(UpdateUserRequest $request, User $user) RedirectResponse
    }
    AdminUserController ..> ReplicadoService : depends on
    AdminUserController ..> User : uses
    AdminUserController ..> StoreUspUserRequest : uses
    AdminUserController ..> UpdateUserRequest : uses

    class StoreUspUserRequest { +authorize() bool; +rules() array }
    StoreUspUserRequest --|> FormRequest
    class UpdateUserRequest { +authorize() bool; +rules() array }
    UpdateUserRequest --|> FormRequest

    class SetLocaleMiddleware {
      +handle(Request $request, Closure $next) Response
    }
    SetLocaleMiddleware ..> Request
    SetLocaleMiddleware ..> Session
    SetLocaleMiddleware ..> App

```

**Instrução:** Crie diagramas de classe para:
*   Os Models Eloquent mais importantes, mostrando atributos chave (incluindo `locale` se aplicável), métodos principais e, crucialmente, os relacionamentos Eloquent (`hasOne`, `hasMany`, `belongsTo`, `belongsToMany`) com outros Models.
*   Principais Services, Repositories ou Actions, mostrando suas dependências e métodos públicos.
*   Estrutura de Controllers e Form Requests para funcionalidades complexas.
*   Hierarquia de classes ou implementações de interfaces importantes.
*   O middleware `SetLocaleMiddleware` e suas principais dependências.

### Diagrama de Atividade

Mostra o fluxo de controle de um processo de negócio ou algoritmo, destacando ações, decisões (losangos), condições, forks/joins (paralelismo, se houver) e estados inicial/final. É útil para processos com múltiplas etapas e condicionais.

**Exemplo: Fluxo de Registro e Verificação de Usuário Externo**
(Veja diagrama combinado em [Casos-de-Uso.md](Casos-de-Uso#uc05-verificação-de-email-usuário-externo))

**Exemplo: Fluxo Completo de Reset de Senha Local**
(Veja diagrama em [Casos-de-Uso.md](Casos-de-Uso#uc06-reset-de-senha-local))

**Exemplo: Fluxo de Definição de Senha Local por Usuário USP**
(Veja diagrama em [Casos-de-Uso.md](Casos-de-Uso#uc09-definição-de-senha-local-por-usuário-usp))

**Instrução:** Utilize diagramas de atividade para:
*   Processos de negócio com múltiplos passos e regras (ex: submissão e aprovação de um formulário).
*   Algoritmos complexos dentro de um Service ou Job.
*   Fluxos de usuário que envolvem várias telas ou decisões importantes.
*   Visualizar o fluxo completo de um caso de uso complexo do início ao fim.
*   Detalhar o fluxo de definição de locale (Middleware `SetLocale`).

**Exaustividade:** Lembre-se, os exemplos acima são apenas ilustrativos e links para a seção de Casos de Uso. Uma boa documentação **DEVE** conter diagramas detalhados e específicos para *todos* os aspectos relevantes da arquitetura e funcionalidade da aplicação construída sobre este starter kit, mantendo-os atualizados conforme o código evolui.
