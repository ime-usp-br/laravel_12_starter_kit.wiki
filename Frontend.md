# Frontend com TALL Stack & Tema USP Nativamente

**Versão:** 0.1
**Data:** 2025-04-10

O **Laravel 12 USP Starter Kit** adota o **TALL Stack** para a construção do frontend, proporcionando uma experiência de desenvolvimento moderna, reativa e eficiente, centrada no PHP e Blade. Uma característica chave é a implementação do tema visual USP **sem depender dos assets CSS/JS do pacote `laravel-usp-theme`**. Todo o texto visível ao usuário **DEVE** ser traduzível usando a função `__()`.

## Stack Tecnológico

*   **[Vite](https://vitejs.dev/):** Ferramenta de build moderna e extremamente rápida para compilar os assets frontend (CSS, JS) e oferecer Hot Module Replacement (HMR) durante o desenvolvimento. A configuração padrão está em `vite.config.js`.
*   **[Tailwind CSS](https://tailwindcss.com/):** Framework CSS utility-first para construção rápida de interfaces customizadas diretamente no HTML. A configuração (`tailwind.config.js`) vem **pré-populada com as cores oficiais da USP**.
*   **[Alpine.js](https://alpinejs.dev/):** Framework JavaScript minimalista para adicionar comportamento e interatividade diretamente no HTML (`x-data`, `x-on`, etc.), ideal para menus dropdown, modais, toggles, etc. Inicializado em `resources/js/app.js`.
*   **[Livewire](https://livewire.laravel.com/):** Framework full-stack para Laravel que permite construir interfaces dinâmicas usando componentes PHP/Blade (similar ao React/Vue, mas escrevendo principalmente PHP). Ideal para interações complexas que exigem comunicação com o backend sem recarregar a página (validações em tempo real, buscas dinâmicas, etc.).

## Compilação de Assets

O Vite é responsável por processar e compilar seus arquivos CSS e JavaScript.

*   **Desenvolvimento:** Execute o servidor de desenvolvimento do Vite. Ele observará as alterações nos seus arquivos e atualizará o navegador instantaneamente (HMR).
    ```bash
    npm run dev
    # ou: yarn dev
    # ou: bun run dev
    ```
    **Importante:** Este comando **DEVE** rodar continuamente em um terminal separado enquanto você desenvolve, juntamente com `php artisan serve`.

*   **Produção:** Compile e minifique seus assets para produção. Este comando gera os arquivos otimizados no diretório `public/build`.
    ```bash
    npm run build
    # ou: yarn build
    # ou: bun run build
    ```
    Este comando **DEVE** ser executado como parte do seu processo de deploy.

A diretiva `@vite` no layout principal (`resources/views/layouts/app.blade.php`) é usada para carregar os assets compilados. Ela pode ser configurada para carregar múltiplos pontos de entrada ou assets específicos de página, se necessário.

```html
{{-- Exemplo em resources/views/layouts/app.blade.php --}}
<!DOCTYPE html>
<html lang="{{ str_replace('_', '-', app()->getLocale()) }}"> {{-- Usa o locale atual da aplicação --}}
<head>
    {{-- ... metas ... --}}
    <title>{{ config('app.name', 'Laravel') }}</title>
    @vite(['resources/css/app.css', 'resources/js/app.js']) {{-- Carrega os bundles principais --}}
    @livewireStyles {{-- Necessário para Livewire --}}
</head>
<body class="font-sans antialiased">
    {{-- ... conteúdo do layout (texto DEVE usar __()) ... --}}
    @livewireScripts {{-- Necessário para Livewire --}}
</body>
</html>
```

Para mais detalhes sobre a configuração e uso do Vite com Laravel, consulte a [documentação oficial do Laravel sobre Vite](filtered_laravel_docs#bundling-assets).

## Estrutura de Arquivos Frontend

*   **CSS:** Arquivo principal `resources/css/app.css` importa Tailwind e define estilos base.
*   **JavaScript:** Arquivo principal `resources/js/app.js` importa e inicializa Alpine.js. `bootstrap.js` (se usado) pode configurar Axios ou outras bibliotecas JS.
*   **Views Blade:** Templates HTML ficam em `resources/views/`. Todo texto visível ao usuário **DEVE** usar `__()`.
    *   `layouts/app.blade.php`: Layout principal da aplicação. **NÃO estende** `laravel-usp-theme::master`. Contém a estrutura HTML base, incluindo header, menu, seletor de idioma, conteúdo e footer customizados.
    *   `layouts/guest.blade.php`: Layout para páginas de autenticação.
    *   `components/`: Componentes Blade anônimos ou de classe. **Inclui componentes básicos para o tema USP** (ex: `x-usp.header`, `x-usp.footer`) e um componente para o seletor de idioma (`x-language-switcher`).
    *   `livewire/`: Componentes Livewire. **Inclui componentes funcionais básicos para o tema USP** (ex: `main-menu` com dropdowns interativos via Alpine).

## Tema Visual USP (Implementado Nativamente com TALL)

A identidade visual da USP é recriada usando as ferramentas do TALL Stack, garantindo consistência e modernidade sem dependências externas de CSS/JS legadas.

### Como Funciona?

1.  **Layout Base (`layouts/app.blade.php`):** Este arquivo define a estrutura HTML completa da página, incluindo `<!DOCTYPE>`, `<head>`, `<body>`. Ele **NÃO** usa `@extends('laravel-usp-theme::master')`. Em vez disso, ele inclui diretamente ou através de componentes Blade/Livewire os elementos visuais:
    *   Header USP (com logo, título da aplicação traduzível).
    *   Barra de Login/Usuário (com links/textos traduzíveis).
    *   **Seletor de Idioma:** Um componente (ex: `<x-language-switcher />`) que exibe o idioma atual e permite a seleção de outros idiomas disponíveis.
    *   Menu Principal Navegável (itens traduzíveis).
    *   Área de Conteúdo Principal (`{{ $slot }}`).
    *   Rodapé USP (texto traduzível).

    ```html
    {{-- resources/views/layouts/app.blade.php (Estrutura Conceitual Simplificada) --}}
    <!DOCTYPE html>
    <html lang="{{ str_replace('_', '-', app()->getLocale()) }}">
    <head>
        <meta charset="utf-8">
        <meta name="viewport" content="width=device-width, initial-scale=1">
        <meta name="csrf-token" content="{{ csrf_token() }}">

        <title>{{ $title ?? config('app.name', 'Laravel') }}</title>

        {{-- Fonts --}}
        <link rel="preconnect" href="https://fonts.bunny.net">
        <link href="https://fonts.bunny.net/css?family=figtree:400,500,600&display=swap" rel="stylesheet" />

        {{-- Scripts e Estilos --}}
        @vite(['resources/css/app.css', 'resources/js/app.js'])
        @livewireStyles
        {{-- Adicionar stack para estilos específicos da página, se necessário --}}
        @stack('styles')
    </head>
    <body class="font-sans antialiased bg-gray-100">
        <div class="min-h-screen flex flex-col">

            {{-- Header USP (Componente Blade ou Livewire) --}}
            <livewire:usp-header /> {{-- Ou <x-usp.header /> --}}

            {{-- Seletor de Idioma (Componente Blade) --}}
            <div class="flex justify-end p-4">
                <x-language-switcher />
            </div>

            {{-- Menu Principal (Componente Livewire com Alpine para interatividade) --}}
            <livewire:main-menu />

            {{-- Conteúdo da Página --}}
            <main class="flex-grow container mx-auto px-4 sm:px-6 lg:px-8 py-8">
                {{-- Título da Página (Opcional, pode vir do slot) --}}
                @if (isset($header))
                    <header class="bg-white shadow mb-6">
                        <div class="max-w-7xl mx-auto py-6 px-4 sm:px-6 lg:px-8">
                            {{ $header }}
                        </div>
                    </header>
                @endif

                {{-- Slot principal para o conteúdo --}}
                {{ $slot }}
            </main>

            {{-- Rodapé USP (Componente Blade) --}}
            <x-usp.footer />

        </div>

        @livewireScripts
        {{-- Adicionar stack para scripts específicos da página, se necessário --}}
        @stack('scripts')
    </body>
    </html>
    ```

2.  **Componentes Reutilizáveis:**
    *   **Header (`<x-usp.header />` ou `livewire:usp-header`):** Renderiza a barra superior azul com logo, nome da aplicação (traduzível), etc.
    *   **Menu (`livewire:main-menu`):** Renderiza itens de menu (traduzíveis) recebidos do backend. Usa Alpine.js para interatividade.
    *   **Footer (`<x-usp.footer />`):** Componente Blade para o rodapé (texto traduzível).
    *   **Seletor de Idioma (`<x-language-switcher />`):** Componente Blade (potencialmente usando Alpine.js para dropdown) que:
        *   Exibe o idioma atual (ex: bandeira e/ou nome).
        *   Apresenta um dropdown/lista com os idiomas disponíveis (definidos em config ou detectados).
        *   Cada item da lista é um link ou botão que aponta para a rota de definição de locale (ex: `/set-locale/en`, `/set-locale/pt-BR`).
    *   Outros componentes de UI (botões, cards, modais, tabelas) **DEVEM** usar `__()` para todo texto visível.

3.  **Estilização Tailwind:** Classes utilitárias aplicadas diretamente nos arquivos Blade/Livewire. `tailwind.config.js` **DEVE** conter as cores oficiais da USP.

4.  **Interatividade Alpine.js:** Usado para comportamentos leves como menus mobile, dropdowns (incluindo o seletor de idioma).

5.  **Menu Dinâmico:** A lógica para buscar os itens de menu (baseada em papéis/permissões) reside no backend (`MenuServiceProvider`). Os textos dos itens **DEVEM** usar `__()`.

6.  **Seleção de Idioma:**
    *   O componente `<x-language-switcher />` gera links/botões para uma rota como `/set-locale/{locale}`.
    *   Esta rota (definida em `routes/web.php`) tem um controller ou closure que:
        *   Valida se `{locale}` é um idioma suportado/instalado.
        *   Armazena o locale na sessão (`session(['locale' => $locale])`).
        *   Redireciona o usuário de volta (`redirect()->back()`).
    *   O middleware `SetLocaleMiddleware` (registrado globalmente ou no grupo `web`) **DEVE** ser executado em cada requisição para:
        *   Verificar se existe um locale na sessão (`session('locale')`). Se sim, e se for válido/instalado, definir `App::setLocale()` com ele.
        *   Se não houver locale na sessão, tentar detectar o idioma preferido do navegador via cabeçalho `Accept-Language`. Verificar se o idioma detectado (ou uma variante) está instalado. Se sim, definir `App::setLocale()` com ele.
        *   Se nenhum locale válido for encontrado na sessão ou no navegador, usar o `config('app.fallback_locale')` para definir `App::setLocale()`.

Essa abordagem nativa TALL oferece uma base de código frontend coesa, performática e alinhada com as práticas modernas do Laravel, eliminando a necessidade de gerenciar ou sobrescrever os assets do `laravel-usp-theme` e incorporando suporte completo a múltiplos idiomas. O starter kit fornece os componentes Blade/Livewire/Alpine básicos como ponto de partida.
