# Bem-vindo ao Laravel 12 USP Starter Kit!

**Versão:** 0.1
**Data:** 2025-04-10

## Visão Geral

O **Laravel 12 USP Starter Kit** é um projeto base (template) robusto e moderno, construído sobre o **Laravel 12**, projetado para acelerar o desenvolvimento de aplicações web na Universidade de São Paulo (USP).

Seu principal objetivo é fornecer uma fundação sólida, pré-configurada com as necessidades comuns do ambiente USP, permitindo que as equipes de desenvolvimento foquem na construção das funcionalidades específicas de suas aplicações, em vez de reconfigurar tarefas repetitivas.

### Benefícios

*   **Desenvolvimento Acelerado:** Vem com autenticação híbrida (local + gancho para Senha Única), tema visual USP nativo, configurações essenciais, estrutura de permissões e suporte multi-idioma pré-definidos.
*   **Foco no Ecossistema Laravel:** Prioriza o uso de funcionalidades nativas do Laravel 12 e de pacotes consagrados do ecossistema (Spatie Permissions, Livewire, Alpine, Tailwind, Vite, Laravel Lang), minimizando a dependência de pacotes externos específicos da USPDev sempre que prático. Isso promove maior controle, flexibilidade e facilita a manutenção a longo prazo.
*   **Frontend Moderno (TALL Stack):** Utiliza o stack **T**ailwind CSS, **A**lpine.js, **L**ivewire, e **L**aravel (via Breeze), oferecendo uma experiência de desenvolvimento frontend eficiente e reativa usando principalmente PHP/Blade.
*   **Tema USP Nativo (TALL):** Implementa a identidade visual da USP (header) usando componentes Blade/Livewire e Tailwind CSS, **sem depender dos assets (CSS/JS) do pacote `laravel-usp-theme`**.
*   **Suporte Multi-idioma:** Pré-configurado com `laravel-lang/lang` para tradução da interface e mensagens padrão do Laravel. Todo texto voltado ao usuário **DEVE** usar a função `__()`.
*   **Integração USP:**
    *   Autenticação Senha Única via `uspdev/senhaunica-socialite` pré-instalada (requer implementação do fluxo de callback).
    *   Conexão pré-configurada e service base para interação com o Banco de Dados Replicado (via `uspdev/replicado`, requer implementação de serviços).
*   **Melhores Práticas:** Incorpora padrões de código (PSR-12 via Pint), estrutura de diretórios organizada, práticas de localização e boas práticas recomendadas pela comunidade Laravel e adaptadas ao contexto USP.

### Público-Alvo

Este starter kit é direcionado a desenvolvedores(as) e equipes da USP que utilizam o framework Laravel e desejam uma base consistente, moderna e alinhada com as ferramentas atuais para iniciar seus projetos web.

## Funcionalidades Principais

*   **Base Laravel 12:** Estrutura inicial pronta para uso.
*   **Autenticação Dupla (Implementada Parcialmente):**
    *   **Senha Única USP:** Integração com `uspdev/senhaunica-socialite` instalada. Rota `/login` configurada para redirecionar ao provedor. Lógica de *callback* e sincronização de permissões **pendente** (Issue #24).
    *   **Autenticação Local (Implementada):** Sistema completo de Login/Registro/Reset de Senha/Verificação de Email baseado no **Laravel Breeze (Stack Livewire Class API)**.
    *   **Registro Unificado (UI Implementada):** Formulário de registro (`/register`) com campo condicional para Número USP (exibido via Alpine.js se email `@usp.br` ou checkbox "Sou da USP" marcado). Validação backend com Replicado **pendente** (Issue #25).
*   **Integração com Replicado (Base Instalada):**
    *   Biblioteca `uspdev/replicado` instalada.
    *   `ReplicadoService` e seu uso na validação do registro **pendente** (Issue #25).
*   **Gerenciamento de Permissões (Base Instalada):**
    *   Integração com `spatie/laravel-permission`. Migrations e configuração base aplicadas.
    *   Atribuição automática de roles (`usp_user`, `external_user`) **pendente** (Issue #25).
    *   Interface administrativa **pendente**.
    *   Sincronização de permissões de vínculo da Senha Única **pendente** (Issue #24).
*   **Stack Frontend TALL (via Breeze):**
    *   **Livewire 3 (Class API):** Para componentes PHP interativos.
    *   **Alpine.js 3:** Para interatividade leve no frontend.
    *   **Tailwind CSS 4:** Para estilização moderna e utilitária.
    *   **Vite:** Para compilação de assets.
    *   **Suporte a Dark Mode:** Pré-configurado pelo Breeze.
    *   Componente Blade para Cabeçalho USP (`<x-usp.header />`) implementado e integrado aos layouts. Outros componentes visuais são do Breeze ou padrão.
*   **Ferramentas de Qualidade:**
    *   **Laravel Pint:** Configurado para formatação automática de código (PSR-12).
    *   **Larastan (PHPStan):** Configurado (nível 10) para análise estática de código.
    *   **EditorConfig:** Para manter a consistência de estilo entre editores.
*   **Testes Automatizados:**
    *   Estrutura para testes unitários e de feature (**PHPUnit**) e de browser (**Laravel Dusk**) configurada.
    *   Testes implementados para fluxos de autenticação local (Login, Registro UI condicional, Reset Senha, Reenvio Verificação Email) via PHPUnit e Dusk.
    *   Testes de integração com CI via GitHub Actions configurados e passando.
    *   `FakeSenhaunicaSocialiteProvider` disponível para testes de redirecionamento. Fakes para Replicado **pendentes**.
*   **Documentação:** README detalhado e guias de desenvolvimento/padrões no diretório `docs/`. Link para Wiki do Projeto.
*   **Ferramentas de Desenvolvimento:**
    *   Script Python (`scripts/create_issue.py`) para automação de criação/edição de Issues no GitHub a partir de arquivos de plano.
    *   Script Python (`scripts/generate_context.py`) para coletar contexto abrangente do projeto para LLMs.
    *   Script Python (`scripts/llm_interact.py`) para interagir com a API Google Gemini, utilizando o contexto gerado e meta-prompts, para auxiliar em tarefas de desenvolvimento (commits, análise ACs, docs, PRs, etc.).
    *   Script Python (`scripts/generate_manifest.py`) para criar um manifesto JSON detalhado do projeto com metadados de arquivos (incluindo contagem de tokens e resumos via LLM).
*   **Configurações Adicionais:** Filas com driver `database`.

## Stack Tecnológica

*   **Framework:** Laravel 12.8.1
*   **Linguagem:** PHP >= 8.2 (v8.2.28 no ambiente de contexto)
*   **Frontend (Stack TALL via Laravel Breeze):**
    *   **Livewire 3** (v3.6.3) / **Volt** (v1.7.1)
    *   **Alpine.js 3** (via dependências do Breeze/Livewire)
    *   **Tailwind CSS 3** (v3.4.17) (com suporte a Dark Mode)
    *   **Vite** (v6.2.6)
*   **Banco de Dados:** Suporte padrão do Laravel (MySQL configurado no ambiente de contexto)
*   **Integrações USP:**
    *   `uspdev/senhaunica-socialite` (v7.3.19)
    *   `uspdev/replicado` (v1.25.4)
*   **Autenticação Scaffolding:** `laravel/breeze` (v2.3.6)
*   **Permissões:** `spatie/laravel-permission` (v6.17.0)
*   **Testes:** **PHPUnit** (v11.5.17), **Laravel Dusk** (v8.3.2)
*   **Qualidade:** **Laravel Pint** (v1.22.0), **Larastan** (v3.3.1)
*   **Ferramentas Dev:** Python 3.10+, `google-genai`, `python-dotenv`, `tqdm` (para scripts LLM)

## Ferramentas e Qualidade

Este Starter Kit inclui ferramentas e práticas para garantir a qualidade e consistência do código:

*   **Laravel Pint:** Formatador de código automático (PSR-12).
    *   Para formatar: `./vendor/bin/pint`
    *   Para verificar (CI): `./vendor/bin/pint --test`
*   **Larastan (PHPStan):** Ferramenta de análise estática (Nível 10 configurado).
    *   Para analisar: `./vendor/bin/phpstan analyse`
*   **EditorConfig:** Arquivo `.editorconfig` para padronizar configurações básicas do editor.
*   **Testes Automatizados:**
    *   **PHPUnit:** Para testes unitários e de feature (`php artisan test`).
    *   **Laravel Dusk:** Para testes de browser End-to-End (`php artisan dusk`, requer setup manual do servidor e ChromeDriver localmente).
    *   **CI:** Workflow GitHub Actions (`.github/workflows/laravel.yml`) executa Pint, Larastan, build de assets, PHPUnit e Dusk.
*   **Scripts de Automação (Python):**
    *   `scripts/create_issue.py`: Cria/edita Issues GitHub a partir de arquivos de plano.
    *   `scripts/generate_context.py`: Coleta contexto abrangente do projeto para LLMs.
    *   `scripts/llm_interact.py`: Interage com Google Gemini API usando contexto e meta-prompts para auxiliar no desenvolvimento.
    *   `scripts/generate_manifest.py`: Gera manifesto JSON detalhado do projeto.
    *   `scripts/run_tests.sh`: Script auxiliar para rodar suítes de teste localmente (PHPUnit e Dusk com setup).

## Próximos Passos

Recomendamos a leitura dos seguintes documentos para um melhor entendimento:

1.  [Instalação e Configuração](Instalacao-Configuracao) (Suposto link da Wiki, mantido da estrutura original)
2.  [Autenticação](Autenticacao) (Detalhes do fluxo híbrido)
3.  [Gerenciamento de Usuários, Papéis e Permissões](Gerenciamento-Usuarios-Papeis) (Spatie e integração USP)
4.  [Frontend](Frontend) (TALL Stack, Tema USP Nativo)
5.  [Estrutura do Projeto](Estrutura-Projeto)
6.  [Padrões de Código e Boas Práticas](docs/padroes_codigo_boas_praticas.md)
7.  [Testes](Testes)

---

*Nota: Este é um documento base, mas **DEVE** ser revisado, adaptado e expandido pela equipe que utilizará o starter kit para refletir as especificidades de cada aplicação.*

