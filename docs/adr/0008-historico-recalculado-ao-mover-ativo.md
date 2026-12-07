# ADR-0008: Histórico recalculado com a categoria atual ao mover um ativo

- **Status:** Aceito
- **Data:** 2026-12-06

## Contexto

Cada ativo pertence a uma categoria da árvore de alocação (ADR-0003). Quando o usuário move um ativo de categoria (por exemplo, o BBSE3 sai de "Seguros" e vai para "Crescimento" em março), é preciso decidir como ficam os cálculos do passado: mostram a categoria antiga ou a nova?

## Decisão

O ativo guarda **apenas a categoria atual** (`CategoriaId`). Todo cálculo, inclusive o histórico, usa a categoria atual. Ao mover um ativo, o passado é recalculado como se ele sempre tivesse estado na categoria nova.

## Alternativas consideradas

| Alternativa | Por que não |
| --- | --- |
| Guardar a categoria de cada período (histórico com datas de validade) | Exige tabela de histórico e consultas que descobrem a categoria por data, o que multiplica a complexidade de consultas, testes e telas. Desproporcional para um app pessoal. |
| Versionar a árvore inteira a cada alteração | Ainda mais complexo e com mais armazenamento, sem necessidade no MVP. |

## Consequências

**Positivas**

- Modelo de dados simples: um campo no ativo.
- Consultas e testes diretos.

**Negativas ou riscos**

- Mover um ativo altera retroativamente os gráficos e relatórios por categoria do passado. Perguntas como "quanto eu tinha em Seguros em janeiro?" passam a refletir a classificação atual.
- A rentabilidade do ativo em si (preço e posição) não muda; só o agrupamento por categoria.
