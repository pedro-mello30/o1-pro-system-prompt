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

## Licença

[MIT](LICENSE)
