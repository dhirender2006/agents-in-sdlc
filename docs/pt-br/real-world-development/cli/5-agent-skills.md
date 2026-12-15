---
title: "Lição 5 - Personalize e use um skill de verificações de qualidade"
description: "Explore o skill de verificações de qualidade existente, personalize o formato do relatório e use-o para validar a filtragem."
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

Escrever código envolve mais do que apenas escrever código. Já validamos manualmente o funcionamento do código e usamos arquivos de instruções para garantir que ele siga nossos padrões. Mas e os testes? E o lint? E as outras partes da integração contínua (CI)?

Para esses tipos de tarefas, os **agent skills** são a opção ideal. Eles ajudam o Copilot a entender como executar operações desse tipo corretamente.

Nesta lição, você vai:

- explorar o skill `quality-checks` existente;
- personalizar o formato dos resultados;
- recarregar e executar o skill.

## Cenário

A Tailspin Toys usa o skill `quality-checks` para executar testes de unidade, lint e verificações de tipos. A equipe quer aprimorar o relatório para facilitar a leitura dos resultados.

## Instruções, scripts e recursos

Os agent skills agrupam instruções reutilizáveis para tarefas, scripts executáveis e recursos de suporte que o agente carrega quando necessário. Em essência, são pastas com o nome do skill e um arquivo Markdown chamado `SKILL.md`. O Markdown contém frontmatter com o nome e a descrição do skill, uma visão geral de sua finalidade e orientações sobre quando chamá-lo. A pasta também pode conter subpastas com scripts e outros recursos que o skill pode usar.

> [!NOTE]
> Pastas e arquivos adicionais não são obrigatórios para um skill. O skill `quality-checks` da Tailspin Toys contém apenas `SKILL.md`, pois usa os comandos existentes do projeto.

Os skills podem ficar na pasta `.github/skills` do projeto para serem compartilhados e reutilizados pela equipe como um recurso do repositório, ou na pasta de skills do usuário, `~/.copilot/skills`.

## Explore o skill

Vamos explorar o skill que a equipe da Tailspin Toys criou para executar testes de unidade, lint e verificações de tipos: `quality-checks`.

1. Volte ao codespace. No editor do Codespaces, abra `.github/skills/quality-checks/SKILL.md`.
2. Leia o `name` e a `description` no início do arquivo. A descrição ajuda o Copilot a entender quando chamar o skill.
3. Leia as instruções e observe como elas orientam o Copilot no processo de teste e lint.
4. Observe que o skill ainda não tem uma seção **Results output formatting**.

## Execute o skill antes de fazer uma alteração

Os skills podem ser chamados diretamente pelo Copilot CLI ou usando linguagem natural. Vamos pedir ao Copilot para executar as três verificações do skill.

1. Volte à conversa de filtragem no modo Interactive.
2. Use este prompt:

   ```plaintext
   Run the quality-checks skill for unit tests, lint, and type checks.
   ```

3. Observe o relatório ao final.

## Personalize o relatório

Vamos aprimorar o relatório para indicar o que foi executado, se houve sucesso e quais resultados as ferramentas apresentaram. Atualize o skill para gerar esse relatório.

1. Volte a `.github/skills/quality-checks/SKILL.md`.
2. Adicione esta seção ao final do arquivo:

   ```markdown
   ## Results output formatting

   Upon completion, report each command that ran and whether it passed, failed, or was blocked. Include test counts, durations, errors, warnings, and other metrics only when the tool reports them. Identify the next action for any failure or blocker, and never describe a skipped or incomplete check as passed.
   ```

3. O arquivo será salvo automaticamente.

## Execute o skill atualizado

Com a alteração pronta, vamos ver como funciona. O Copilot CLI pode recarregar skills editados sem reiniciar a conversa.

1. Digite:

   ```plaintext
   /skills reload
   ```

2. Use exatamente o mesmo prompt de antes:

   ```plaintext
   Run the quality-checks skill for unit tests, lint, and type checks.
   ```

3. Observe o relatório ao final e compare-o com o primeiro.

## Resumo e próximos passos

Você personalizou e usou um agent skill existente. Nesta lição, você:

- explorou o skill `quality-checks` para testes de unidade, lint e verificações de tipos;
- personalizou o formato dos resultados;
- recarregou e executou o skill.

Essa mudança acompanhará a filtragem no PR do recurso. Em seguida, permita que o Copilot interaja diretamente com o site [por meio do servidor Playwright MCP][next-lesson].

## Mais exemplos de skills

Estes exemplos da comunidade servem como referência, não como tarefas adicionais:

- [Especificação de Agent Skills][skill-spec]
- [Fluxo de contribuição: `make-repo-contribution`][contribution-example]
- [Documentos de requisitos: `prd`][prd-example]
- [Diagramas e script de exportação incluído: `drawio`][drawio-example]
- [Testes no navegador: `webapp-testing`][browser-example]

[previous-lesson]: ../4-custom-instructions/
[next-lesson]: ../6-mcp-playwright/
[skill-spec]: https://agentskills.io/specification
[contribution-example]: https://github.com/github/awesome-copilot/tree/main/skills/make-repo-contribution
[prd-example]: https://github.com/github/awesome-copilot/tree/main/skills/prd
[drawio-example]: https://github.com/github/awesome-copilot/tree/main/skills/drawio
[browser-example]: https://github.com/github/awesome-copilot/tree/main/skills/webapp-testing
