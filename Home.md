# Bem-vindo ao Laravel 12 USP Starter Kit!

**Versão:** 0.1
**Data:** 2025-04-10

## Visão Geral

O **Laravel 12 USP Starter Kit** é um projeto base (template) robusto e moderno, construído sobre o **Laravel 12**, projetado para acelerar o desenvolvimento de aplicações web na Universidade de São Paulo (USP).

Seu principal objetivo é fornecer uma fundação sólida, pré-configurada com as necessidades comuns do ambiente USP, permitindo que as equipes de desenvolvimento foquem na construção das funcionalidades específicas de suas aplicações, em vez de reconfigurar tarefas repetitivas.

### Benefícios

*   **Desenvolvimento Acelerado:** Vem com autenticação híbrida, tema visual USP nativo, configurações essenciais, estrutura de permissões e suporte multi-idioma pré-definidos.
*   **Foco no Ecossistema Laravel:** Prioriza o uso de funcionalidades nativas do Laravel 12 e de pacotes consagrados do ecossistema (Spatie Permissions, Livewire, Alpine, Tailwind, Vite, Laravel Lang), minimizando a dependência de pacotes externos específicos da USPDev sempre que prático. Isso promove maior controle, flexibilidade e facilita a manutenção a longo prazo.
*   **Frontend Moderno (TALL Stack):** Utiliza o stack **T**ailwind CSS, **A**lpine.js, **L**ivewire, e **L**aravel, oferecendo uma experiência de desenvolvimento frontend eficiente e reativa usando principalmente PHP/Blade.
*   **Tema USP Nativo:** Implementa a identidade visual da USP (header, menu, footer) usando componentes Blade/Livewire e Tailwind CSS, **sem depender dos assets (CSS/JS) do pacote `laravel-usp-theme`**.
*   **Suporte Multi-idioma:** Pré-configurado com `laravel-lang/lang` para tradução da interface e mensagens padrão do Laravel, com detecção de idioma e seletor de idioma. Todo texto voltado ao usuário **DEVE** usar a função `__()`.
*   **Integração USP Otimizada:**
    *   Autenticação Senha Única via provedor Socialite customizado (OAuth1).
    *   Conexão pré-configurada e service base para interação com o Banco de Dados Replicado (MSSQL recomendado).
*   **Melhores Práticas:** Incorpora padrões de código (PSR-12 via Pint), estrutura de diretórios organizada, práticas de localização e boas práticas recomendadas pela comunidade Laravel e adaptadas ao contexto USP.

### Público-Alvo

Este starter kit é direcionado a desenvolvedores(as) e equipes da USP que utilizam o framework Laravel e desejam uma base consistente, moderna e alinhada com as ferramentas atuais para iniciar seus projetos web.

## Funcionalidades Principais

*   **Autenticação Híbrida:**
    *   **Senha Única USP:** Integração via **provedor Socialite customizado** (OAuth1), permitindo login com credenciais USP. Cria/atualiza usuário local, considera email verificado, define senha local como `null`.
    *   **Autenticação Local:** Suporte para registro e login via Email/Senha (com hash bcrypt) para usuários externos ou USP (após definir senha local). Inclui fluxo de verificação de email para externos e reset de senha local.
*   **Interação com Banco de Dados Replicado:**
    *   Configuração para conexão secundária com o Banco de Dados Replicado da USP (prioritariamente **MSSQL**).
    *   `ReplicadoService` base para encapsular consultas comuns (buscar dados pessoa, emails, vínculos). Utiliza Facade `DB` ou Eloquent (se aplicável).
*   **Frontend com TALL Stack:**
    *   **Vite** para compilação de assets rápida e HMR.
    *   **Tailwind CSS** para estilização utilitária (com cores USP pré-definidas).
    *   **Alpine.js** para interatividade leve no frontend (menus, modais).
    *   **Livewire** para componentes dinâmicos e reativos (menu principal, formulários interativos).
*   **Tema Visual USP (Nativo TALL):**
    *   Layout base (`app.blade.php`) recriado sem estender pacotes externos.
    *   Componentes **Blade/Livewire** reutilizáveis para header, footer e menu USP (com interatividade Alpine).
    *   Estilização completa via **Tailwind CSS**.
*   **Localização (Multi-idioma):**
    *   Integrado com `laravel-lang/lang` para traduções padrão do framework.
    *   Estrutura de arquivos de idioma baseada em JSON (`lang/en.json`, `lang/pt_BR.json`, etc.).
    *   Middleware (`SetLocaleMiddleware`) para definir o idioma via sessão ou `Accept-Language` do navegador.
    *   Componente de UI para seleção de idioma.
    *   **Mandatório:** Uso da função `__()` para todo texto voltado ao usuário.
*   **Autorização com `spatie/laravel-permission`:**
    *   Gerenciamento flexível de Papéis (Roles) e Permissões (guard `web` padrão).
    *   Papéis padrão pré-definidos: `admin`, `manager`, `usp_user`, `external_user`.
    *   Estrutura para permissões de vínculo USP (sincronizadas via login/admin, guard configurável).
    *   Área administrativa básica (traduzível) para gerenciamento de usuários, papéis e permissões.
*   **Configurações Essenciais Pré-Definidas:**
    *   Estrutura clara de variáveis de ambiente (`.env`, `.env.example`, `.env.testing`), incluindo `APP_LOCALE` e `APP_FALLBACK_LOCALE`.
    *   Configuração base para envio de emails, cache (database), filas (database), logs.
*   **Qualidade de Código e Testes:**
    *   Formatação de código garantida por Laravel Pint (PSR-12).
    *   Estrutura para testes automatizados (Feature, Unit com Pest/PHPUnit; Browser com Dusk), incluindo diretrizes para testar localização.
    *   Foco em boas práticas (Controllers Finos, Form Requests, Services, Localização via `__()`, etc.).

## Próximos Passos

Recomendamos a leitura das seguintes seções para um melhor entendimento:

1.  [Instalação e Configuração](Instalacao-Configuracao)
2.  [Autenticação](Autenticacao) (Detalhes do fluxo híbrido)
3.  [Gerenciamento de Usuários, Papéis e Permissões](Gerenciamento-Usuarios-Papeis) (Spatie e integração USP)
4.  [Frontend](Frontend) (TALL Stack, Tema USP Nativo e Seletor de Idioma)
5.  [Estrutura do Projeto](Estrutura-Projeto) (Incluindo middleware e arquivos de idioma)
6.  [Casos de Uso](Casos-de-Uso) (Fluxos detalhados com diagramas e texto traduzível)
7.  [Padrões de Código e Boas Práticas](Padroes-Codigo-Boas-Praticas) (Incluindo práticas de localização)
8.  [Testes](Testes) (Incluindo testes de localização)

---

*Nota: Este é um documento base robusto, mas **DEVE** ser revisado, adaptado e expandido pela equipe que utilizará o starter kit para refletir as especificidades de cada aplicação.*

