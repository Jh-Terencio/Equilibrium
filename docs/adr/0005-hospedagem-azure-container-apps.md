# ADR-0005: Hospedagem no Azure Container Apps e Static Web Apps

- **Status:** Aceito
- **Data:** 2026-12-04

## Contexto

No trabalho, a infraestrutura Azure fica com o time de DevOps. Neste projeto, o autor quer configurar tudo por conta própria para aprender, com custo próximo de zero e tráfego mínimo (dois usuários).

## Decisão

| Recurso | Uso |
| --- | --- |
| Resource Group `rg-carteira-prod` | Agrupa todos os recursos numa única região |
| **Azure Container Apps** (plano Consumption) | API, escalando de 0 a 1 réplica |
| **Container Apps Job** agendado | Coleta diária de cotações (ver [ADR-0006](0006-coleta-de-cotacoes-em-job-agendado.md)) |
| **Azure Static Web Apps** (plano Free) | Front-end React, servido como arquivos estáticos |
| **Azure Container Registry** | Imagens Docker da API e do job |
| **Azure SQL Database** | Banco (ver [ADR-0004](0004-stack-dotnet-react-azure-sql.md)) |

A API e o job acessam o banco e o registry com **Managed Identity**, sem senha em connection string. Os recursos são criados primeiro pelo portal, para entender cada configuração, e depois reescritos em **Bicep**.

## Alternativas consideradas

| Alternativa | Por que não |
| --- | --- |
| Azure App Service | Bom para .NET, mas o plano gratuito tem limitações e não escala a zero; container ensina mais sobre empacotamento |
| Azure Kubernetes Service | Complexidade e custo fixo muito acima do necessário |
| API Gateway (como Layer7 ou Azure API Management) | Com um único back-end e dois usuários, não protege nada que o ASP.NET não resolva |
| Front-end dentro de um container | Manteria um processo ligado só para entregar arquivos estáticos |

## Consequências

**Positivas**

- Custo próximo de zero: Container Apps, Azure SQL e Static Web Apps têm cotas gratuitas mensais suficientes.
- Nenhuma senha de banco ou registry armazenada.
- Experiência prática com containers, identidades gerenciadas e infraestrutura como código.

**Negativas ou riscos**

- Partida a frio: com zero réplicas, o primeiro acesso depois de um tempo parado leva alguns segundos.
- O Container Registry é gratuito só no primeiro ano da conta; depois, a alternativa é pagar o plano Basic ou migrar para o GitHub Container Registry.
- A API fica exposta na internet: a autenticação precisa estar pronta antes de qualquer dado real.
