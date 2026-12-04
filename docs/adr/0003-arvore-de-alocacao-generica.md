# ADR-0003: Árvore de alocação genérica com metas relativas ao pai

- **Status:** Aceito
- **Data:** 2026-12-04

## Contexto

O diferencial do Equilibrium é permitir que o usuário descreva a própria estratégia. A carteira-alvo real que motivou o projeto mostra ramos com profundidades diferentes (Ações com 4 níveis, FIIs Tijolo com 5, FIIs Papel sem setor), nomes repetidos em ramos distintos, nós com meta 0% e ativos sem peso definido.

## Decisão

1. A estrutura de alocação é uma **árvore genérica**, de profundidade livre, com nomes definidos pelo usuário. Categoria, subcategoria e setor são o mesmo conceito: um nó.
2. Cada nó guarda sua meta **em relação ao pai** (`MetaRelativa`). A tela mostra e aceita tanto "% do pai" quanto "% da carteira".
3. O **peso ideal** de um ativo é o produto das metas no caminho da raiz até ele.
4. Cada ativo pertence a **uma única** categoria; o vínculo é a coluna `CategoriaId` no próprio ativo.
5. Cada nó contém **só subcategorias ou só ativos**, nunca os dois.
6. **Setores** são nós do tipo `Setor`, filhos da categoria onde valem, e são configurados numa página própria.
7. Ativo sem peso definido divide igualmente com os irmãos.
8. Metas são guardadas com pelo menos **6 casas decimais** e arredondadas só na exibição.

Exemplo: PETR4 = Renda Variável 65% × Ações 76,92% × Commodities 25% × peso 60% = **7,5% da carteira**.

## Alternativas consideradas

| Alternativa | Por que não |
| --- | --- |
| Níveis fixos (Classe › Subclasse › Setor) | Não representa ramos de profundidades diferentes, que já existem na carteira real |
| Meta guardada em % da carteira | Mudar a meta de um pai exigiria recalcular todos os descendentes à mão |
| Tabela de setores separada | Duplica o cálculo e a validação de 100% para categoria e para setor, e categorias sem setor viram caso especial |
| Tabela de ligação ativo × categoria | Permitiria um ativo em duas categorias, contando o peso duas vezes |

## Consequências

**Positivas**

- Um único algoritmo de cálculo e uma única validação ("irmãos somam 100%") servem para toda a árvore.
- Mudar a meta de um setor recalcula todos os ativos dele, sem editar ativo por ativo.
- A árvore de uma carteira pessoal tem poucas dezenas de nós: dá para carregar tudo e calcular em memória.

**Negativas ou riscos**

- Metas relativas geram dízimas (50 ÷ 65 = 0,769230...); sem a precisão de 6 casas, "50% da carteira" apareceria como 49,99%.
- A tela de setores é um filtro sobre a árvore, então o código precisa distinguir os tipos de nó.

## Em aberto

- Quando os irmãos não somam 100%: bloquear ou avisar e mostrar a diferença como "não alocado".
- Histórico ao mover um ativo de categoria.
