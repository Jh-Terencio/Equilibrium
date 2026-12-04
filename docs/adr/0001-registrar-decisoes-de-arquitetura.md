# ADR-0001: Registrar decisões de arquitetura em ADRs

- **Status:** Aceito
- **Data:** 2026-12-04

## Contexto

O Equilibrium é um projeto pessoal e também um projeto de estudo de arquitetura de software. Várias decisões já foram tomadas em conversas (estilo arquitetural, stack, hospedagem, modelo da árvore de alocação), e o raciocínio por trás delas se perde se ficar só na memória ou em chats.

## Decisão

Registrar cada decisão de arquitetura relevante como um ADR em `docs/adr/`, numerado em sequência, no formato do [`template.md`](template.md). ADRs aceitos não são editados; uma mudança de decisão gera um novo ADR que substitui o anterior.

## Alternativas consideradas

| Alternativa | Por que não |
| --- | --- |
| Documento único de arquitetura | Vira um texto longo que é reescrito a cada mudança e perde o histórico do porquê |
| Wiki do GitHub | Fica fora do repositório, não passa por pull request e não versiona junto com o código |
| Não documentar | O projeto é justamente para aprender arquitetura; perder o raciocínio desperdiça o aprendizado |

## Consequências

**Positivas**

- O histórico das decisões fica versionado junto com o código e revisado em pull request.
- Quem chega ao repositório entende o porquê das escolhas sem precisar perguntar.

**Negativas ou riscos**

- Exige disciplina para escrever o ADR no momento da decisão, e não depois.
