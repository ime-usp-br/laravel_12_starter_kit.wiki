# Guia de Contribuição

**Versão:** 0.1
**Data:** 2025-04-10

Agradecemos seu interesse em contribuir para o **Laravel 12 USP Starter Kit**! Para garantir um processo de contribuição organizado e eficiente, siga estas diretrizes:

1.  **Issues:**
    *   Antes de iniciar uma nova funcionalidade ou correção de bug significativa, verifique se já existe uma [Issue]([LINK_PARA_ISSUES_DO_REPO]) relacionada.
    *   Se não houver, crie uma nova Issue descrevendo claramente a proposta ou o problema. Discuta a abordagem antes de começar a codificar. **DEVE-SE** detalhar o caso de uso e, se possível, incluir um rascunho do diagrama de sequência ou atividade.

2.  **Fork e Branch:**
    *   Faça um [Fork](https://docs.github.com/pt/get-started/quickstart/fork-a-repo) do repositório principal.
    *   Crie uma nova *branch* descritiva para sua funcionalidade ou correção a partir da branch `main` (ou da branch de desenvolvimento designada):
        ```bash
        git checkout main
        git pull origin main
        git checkout -b feature/sua-funcionalidade
        # ou
        git checkout -b fix/seu-bugfix
        ```

3.  **Desenvolvimento:**
    *   Siga os [Padrões de Código e Boas Práticas](Padroes-Codigo-Boas-Praticas) definidos para o projeto (PSR-12, convenções Laravel/USP). O código **DEVE** estar em conformidade com estes padrões.
    *   Todo texto voltado ao usuário **DEVE** usar a função `__()` para permitir a tradução.
    *   Utilize o [Laravel Pint](https://laravel.com/docs/12.x/pint) para formatar seu código: `./vendor/bin/pint`. **DEVE-SE** rodar o Pint antes de commitar.
    *   Escreva testes automatizados (Feature, Unit) para cobrir suas alterações. **DEVEM** ser adicionados testes relevantes. Certifique-se de que todos os testes existentes continuam passando (`php artisan test`). Testes **DEVEM** seguir as estratégias definidas em [Testes.md](Testes).
    *   Mantenha os *commits* atômicos e com mensagens claras e descritivas, seguindo o padrão [Conventional Commits](https://www.conventionalcommits.org/) se adotado pelo projeto.
    *   Atualize a documentação (arquivos `.md` no Wiki/Docs) se suas alterações introduzirem novas funcionalidades, modificarem fluxos existentes ou alterarem configurações. Diagramas **DEVEM** ser atualizados ou criados conforme necessário.
    *   Se sua alteração modificar texto visível ao usuário, atualize os arquivos de tradução relevantes (ex: `lang/en.json`, `lang/pt_BR.json`).

4.  **Pull Request (PR):**
    *   Após concluir o desenvolvimento e os testes, faça um *rebase* interativo (`git rebase -i origin/main`) da sua branch com a branch principal do repositório original para incorporar as últimas alterações e organizar seus commits. Resolva quaisquer conflitos.
    *   Envie um [Pull Request](https://docs.github.com/pt/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request) da sua *branch* para a *branch* principal (`main`) do repositório original.
    *   Na descrição do PR, detalhe as alterações realizadas, o problema que está sendo resolvido ou a funcionalidade adicionada. **DEVE** fazer referência à Issue correspondente (ex: `Closes #123`). Inclua capturas de tela ou GIFs se relevante para mudanças na UI. Mencione se arquivos de tradução foram adicionados ou atualizados.
    *   Certifique-se de que as actions de Integração Contínua (CI) no GitHub (se configuradas) estejam passando. Corrija quaisquer falhas na CI.

5.  **Revisão de Código:**
    *   Sua contribuição será revisada pela equipe mantenedora. Esteja aberto(a) a feedbacks e pronto(a) para fazer ajustes solicitados.
    *   Participe ativamente da discussão no PR, respondendo a comentários e perguntas.

Agradecemos sua colaboração para tornar este starter kit ainda melhor!
