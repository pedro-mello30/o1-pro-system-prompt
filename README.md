# o1-pro-system-prompt

Uma biblioteca de **prompts encadeados** que leva uma ideia de web app até código implementado e revisado, em cinco etapas numeradas.

Não há código de aplicação aqui — nenhum build, lint ou teste. O repositório é composto por templates de prompt: você preenche as entradas de cada etapa, gera a saída com um modelo de raciocínio e usa essa saída como entrada da etapa seguinte.

## As cinco etapas

| Etapa | Arquivo | Papel do modelo | Produz |
|---|---|---|---|
| 00 | [00_request.md](00_request.md) | parceiro de brainstorm | Project Request |
| 01 | [01_spec.md](01_spec.md) | arquiteto de software | Technical Specification |
| 02 | [02_planner.md](02_planner.md) | planejador de tarefas | Implementation Plan |
| 03 | [03_code_gen.md](03_code_gen.md) | gerador de código | Código de **um** step do plano |
| 04 | [04_review.md](04_review.md) | revisor/otimizador | Optimization Plan |

O ciclo 03 ↔ 04 se repete: o Optimization Plan gerado no 04 volta como `<implementation_plan>` do 03, e o código resultante é revisado de novo.

## Como usar

1. **Escolha a etapa** e abra o arquivo correspondente.
2. **Preencha os placeholders** — `[INSIRA O CONTEÚDO ...]` dentro de cada tag XML e `[REQUEST_IDEA]` no 00. Faça isso numa cópia de trabalho; os arquivos do repositório permanecem como templates limpos.
3. **Envie o prompt inteiro** ao modelo, incluindo as tags.
4. **Itere.** Nenhuma etapa termina na primeira geração: refine sobre a saída anterior até o artefato ficar completo, pedindo o artefato inteiro a cada rodada.
5. **Avance** levando a saída aprovada para a tag correspondente da próxima etapa.

Na etapa 03, implemente **um step `- [ ]` por rodada**, com o conteúdo completo de cada arquivo, e atualize o `<existing_code>` antes do step seguinte.

## O contrato de tags

O encadeamento acontece por tags XML nomeadas, repetidas entre as etapas:

- `<project_request>` — saída do 00; reaparece em 01, 02, 03 e 04
- `<project_rules>` — regras de stack e convenções do seu projeto; em 01, 02, 03 e 04
- `<starter_template>` — file map + conteúdo dos arquivos do template base; em 01 e 02
- `<technical_specification>` — saída do 01; em 02, 03 e 04
- `<implementation_plan>` — saída do 02 (ou do 04); em 03 e 04
- `<existing_code>` — file map + código já implementado; substitui o `<starter_template>` a partir do 03

Cada prompt também exige uma etapa de raciocínio explícita antes da saída final: `<specification_planning>` no 01, `<brainstorming>` no 02 e `<analysis>` no 04.

## Adaptando ao seu stack

Os templates são agnósticos de fornecedor. O 01 marca com chaves os pontos a trocar pelo seu stack — `{Auth Provider}`, `{Payments Provider}`, `{Analytics Provider}`, `{Unit Test Framework}`, `{E2E Test Framework}`. As decisões de tecnologia em si entram via `<project_rules>`, que é o insumo compartilhado por quase todas as etapas.

## Uso com Claude Code

O arquivo [CLAUDE.md](CLAUDE.md) traz as regras de operação do pipeline para agentes: ordem obrigatória das etapas, iteração por rodadas e as convenções dos templates.

## Integrando este workflow a um projeto existente

Este repositório é feito para ser clonado dentro de `.claude/`, `.cursor/` ou `.agents/` de outro projeto, como uma dependência de prompts. Depois de cloná-lo lá, cole o prompt abaixo no seu code agent (Claude Code, Cursor, etc.) para que ele integre o workflow ao projeto atual:

> Encontrei o repositório `o1-pro-system-prompt` clonado dentro deste projeto (em `.claude/`, `.cursor/` ou `.agents/`). Quero que você integre esse workflow de prompts encadeados ao meu processo de desenvolvimento aqui. Para isso:
>
> 1. **Analise a base de código atual** — stack, frameworks, convenções, provedores de auth/pagamento/analytics/testes já em uso (ou a falta deles, se o projeto for novo).
> 2. **Leia os cinco templates** (`00_request.md` a `04_review.md`) e o `CLAUDE.md` do repositório clonado para entender o contrato de tags e as regras de execução.
> 3. **Adapte os templates ao estilo deste projeto** — sem alterar os arquivos originais do repositório clonado (eles são templates limpos e reutilizáveis). Em vez disso, gere versões adaptadas (por exemplo, dentro de `/specs/templates/` ou onde fizer mais sentido no projeto) que substituam as chaves genéricas (`{Auth Provider}`, `{Payments Provider}`, `{Analytics Provider}`, `{Unit Test Framework}`, `{E2E Test Framework}`, etc.) pelo stack real deste projeto — seja um web app, um agente com Claude Agent SDK, um agente com OpenAI SDK, um serviço backend, etc.
> 4. **Defina o workflow no `CLAUDE.md` ou `AGENTS.md`** deste projeto (crie se não existir): registre que as etapas 00→01→02→03→04 devem ser seguidas em ordem lógica obrigatória, que nenhuma etapa avança sem aprovação explícita, que cada etapa pode levar quantas rodadas de refinamento forem necessárias, e que a etapa 03 implementa um step por rodada com o `<existing_code>` atualizado a cada ciclo.
> 5. **Direcione todo o planejamento para um diretório `/specs`** na raiz do projeto — cada rodada de brainstorm, spec, plano de implementação e plano de otimização deve ser salva ali (ex.: `/specs/00_request.md`, `/specs/01_spec.md`, `/specs/02_plan.md`, `/specs/04_optimization.md`), nunca sobrescrevendo os templates originais do repositório clonado.
> 6. **A partir de agora, siga esse workflow** para qualquer nova feature ou projeto que eu pedir: comece pela etapa 00 em `/specs`, avance uma etapa por vez, e só gere código depois que a spec e o plano estiverem aprovados.

## Licença

[MIT](LICENSE)
