# ADR-0006: Coleta de cotações em job agendado, separada da API

- **Status:** Aceito
- **Data:** 2026-12-04

## Contexto

O app precisa de cotações de ações, FIIs e ETFs da B3, de ETFs dos EUA, de cripto, além de câmbio e indexadores (CDI, Selic, IPCA). As fontes gratuitas têm limites apertados, por exemplo 25 requisições por dia na Alpha Vantage, e qualquer fonte externa pode ficar fora do ar ou mudar o formato.

## Decisão

- Um **Container Apps Job** agendado roda uma vez por dia útil, depois do fechamento da B3, busca as cotações e indexadores e grava nas tabelas `Cotacao`, `Cambio` e `IndexadorValor`.
- A **API nunca chama uma fonte externa** durante uma requisição do usuário; ela só lê do banco.
- No módulo Dados de Mercado, cada fonte é um **adaptador** atrás de uma porta (`IFonteDeCotacoes`).
- As chamadas HTTP usam `HttpClientFactory` com `Microsoft.Extensions.Http.Resilience` (nova tentativa com espera crescente, timeout e circuit breaker).
- As gravações são **idempotentes**, com chave (AtivoId, Data): rodar o job duas vezes no mesmo dia atualiza, não duplica.
- As chaves das APIs ficam como **secrets** do job, nunca no repositório.

## Alternativas consideradas

| Alternativa | Por que não |
| --- | --- |
| Buscar a cotação na API a cada tela aberta | Estoura os limites gratuitos e deixa a tela dependente de um sistema externo |
| Cache em memória na API | Perde tudo quando a API escala a zero e não guarda histórico |
| Coleta por scraping de sites | Quebra quando o layout muda e vários sites proíbem nos termos de uso |
| `BackgroundService` dentro da API | Com a API escalando a zero, o processo não está de pé no horário da coleta |

## Consequências

**Positivas**

- Se uma fonte cair, o app continua funcionando com a última cotação salva.
- O consumo das APIs gratuitas fica previsível (por exemplo, cerca de 550 requisições por mês na brapi para 25 ativos).
- Trocar uma fonte não afeta a API nem o domínio.

**Negativas ou riscos**

- As cotações exibidas são de fechamento do dia anterior; a tela deve mostrar a data da cotação.
- Mais uma peça para monitorar: uma falha silenciosa do job deixaria os preços desatualizados.
