# ADR-0007: Soma dos filhos diferente de 100% é permitida, com aviso

- **Status:** Aceito
- **Data:** 2026-12-06

## Contexto

Na árvore de alocação (ADR-0003) cada nó tem um percentual-alvo relativo ao pai, e os filhos de um mesmo pai deveriam somar 100%. Ao editar metas, o usuário passa por estados intermediários em que a soma ainda não fecha (por exemplo, ao reduzir uma categoria antes de aumentar outra). É preciso decidir o que o sistema faz nesses estados.

## Decisão

O sistema **permite salvar** metas cujos filhos não somam 100% e **avisa** o usuário. O front destaca em vermelho os percentuais do grupo inconsistente e mostra a diferença para 100%.

No domínio, a árvore expõe a consulta `SomaDosFilhos` e a diferença para 100% como informação, em vez de lançar erro. O cálculo do peso ideal usa os percentuais como digitados, sem normalizar, e os resultados de grupos inconsistentes são sinalizados como "inconsistentes".

## Alternativas consideradas

| Alternativa | Por que não |
| --- | --- |
| Rejeitar o salvamento até somar 100% | Trava a edição gradual: o usuário não consegue ajustar metas em etapas. |
| Normalizar automaticamente para 100% | Altera valores que o usuário digitou, escondendo o erro. |
| Tratar a diferença como "não alocado" implícito | Cria um nó que o usuário não definiu e complica o cálculo e a tela. Pode ser reavaliado depois. |

## Consequências

**Positivas**

- Edição fluida, sem bloqueios.
- O estado inconsistente fica visível, não escondido.

**Negativas ou riscos**

- Por um tempo os pesos ideais calculados podem estar errados; por isso o sinal de "inconsistente" precisa ser exibido junto dos resultados.
- Quem consome o domínio deve tratar o sinal de inconsistência.
- Testes de domínio devem cobrir soma menor e maior que 100%.
