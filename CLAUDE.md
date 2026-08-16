# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## O que é este repositório

Não há código de aplicação, build, lint ou testes aqui. Este repositório é uma **biblioteca de prompts encadeados** (estilo o1-pro): cinco templates numerados que levam uma ideia de web app até código implementado e revisado. O produto de trabalho é o texto gerado em cada etapa, não os arquivos do repositório.

## Arquitetura do pipeline

Cada arquivo é uma etapa; a saída de uma etapa é a entrada da próxima, sempre colada dentro de uma tag XML nomeada:

| Etapa | Arquivo | Papel do modelo | Produz |
|---|---|---|---|
| 00 | [00_request.md](00_request.md) | parceiro de brainstorm | Project Request |
| 01 | [01_spec.md](01_spec.md) | arquiteto de software | Technical Specification |
| 02 | [02_planner.md](02_planner.md) | planejador de tarefas | Implementation Plan |
| 03 | [03_code_gen.md](03_code_gen.md) | gerador de código | Código de **um** step do plano |
| 04 | [04_review.md](04_review.md) | revisor/otimizador | Optimization Plan (formato igual ao 02) |

Fluxo das tags (o contrato que amarra tudo):

- `<project_request>` ← saída da etapa 00, repetida em 01, 02, 03 e 04
- `<project_rules>` ← regras do stack/convenções do projeto, repetidas em 01, 02, 03 e 04
- `<starter_template>` ← file map + conteúdo dos arquivos (01 e 02)
- `<technical_specification>` ← saída da etapa 01, usada em 02, 03 e 04
- `<implementation_plan>` ← saída da etapa 02, usada em 03 e 04
- `<existing_code>` ← file map + conteúdo do código já implementado (03 e 04); substitui `<starter_template>` a partir da geração de código
- O Optimization Plan da etapa 04 volta para `<implementation_plan>` da etapa 03 e o ciclo 03↔04 se repete

Cada prompt também define uma tag de raciocínio obrigatória antes da saída final: `<specification_planning>` (01), `<brainstorming>` (02), `<analysis>` (04).

## Regras de execução

**Ordem é obrigatória.** Siga as etapas 00 → 01 → 02 → 03 → 04, uma de cada vez. Nunca pule uma etapa nem antecipe a seguinte: não escreva spec durante o request, não planeje durante a spec, não gere código durante o plano. Se um insumo de etapa anterior não existir, produza-o primeiro.

**Siga as instruções do prompt ao pé da letra.** Ao executar uma etapa, o arquivo daquela etapa é a instrução operante: use o papel, as tags de raciocínio, o formato de saída em markdown e as guidelines exatamente como escritos, sem reformatar nem resumir.

**Cada etapa pode ter várias rodadas.** Uma etapa não termina na primeira geração — ela termina quando o usuário indica que o resultado está completo. Entre rodadas, refine sobre a saída anterior (não recomece do zero), reapresente o artefato **inteiro** no formato da etapa e pergunte o que ainda falta. A etapa 00 é explicitamente iterativa por design; as demais seguem a mesma regra. Só avance para a próxima etapa com aprovação explícita.

**A etapa 03 é um step por rodada.** Implemente exatamente um step `- [ ]` do Implementation Plan por vez, com o conteúdo COMPLETO de cada arquivo tocado (nunca `...` nem trechos), e encerre com `STEP X COMPLETE` + `USER INSTRUCTIONS`. Depois de cada rodada, atualize o `<existing_code>` da próxima antes de seguir para o step seguinte.

## Convenções dos templates

- Os arquivos `NN_*.md` são **templates limpos** — mantenha-os assim. Preencha os placeholders numa cópia de trabalho ou na conversa, nunca gravando o conteúdo de um projeto real de volta no template.
- Placeholders: `[INSIRA O CONTEÚDO ...]` dentro das tags e `[REQUEST_IDEA]` no 00.
- As tags XML, seus nomes e o corpo das instruções em inglês são o contrato do pipeline. Ao editar um template, altere só o que foi pedido e preserve o restante literalmente.
- Chaves como `{Auth Provider}`, `{Payments Provider}`, `{Analytics Provider}` e `{Unit Test Framework}` no 01 marcam pontos a trocar pelo stack do projeto (originalmente Clerk, Stripe, PostHog, Jest/Playwright).
