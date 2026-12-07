<h1 align="center">Equilibrium</h1>

<p align="center">
  <strong>Gestão de carteira de investimentos com árvore de alocação livre.</strong><br>
  Você define a estratégia; o Equilibrium calcula quanto cada ativo deveria pesar e mostra onde a carteira saiu do equilíbrio.
</p>

<p align="center">
  <img alt=".NET 10" src="https://img.shields.io/badge/.NET-10-512BD4?logo=dotnet&logoColor=white">
  <img alt="React" src="https://img.shields.io/badge/React-TypeScript-3178C6?logo=react&logoColor=white">
  <img alt="Azure" src="https://img.shields.io/badge/Azure-Container%20Apps%20%7C%20SQL-0078D4?logo=microsoftazure&logoColor=white">
  <img alt="Licença MIT" src="https://img.shields.io/badge/licen%C3%A7a-MIT-green">
  <img alt="Status" src="https://img.shields.io/badge/status-em%20planejamento-orange">
</p>

---

## O problema

As plataformas de acompanhamento de carteira mais usadas no Brasil deixam definir metas só por **tipo de ativo**, numa lista fixa e de um nível só (Ações 50%, FIIs 15%, ETFs 10%...). Na prática, isso gera três limitações:

- **Não dá para agrupar do seu jeito.** "Renda variável exterior 15%", juntando stocks, ETFs internacionais e cripto, vira uma soma feita na mão.
- **O ideal de cada ativo é só uma divisão igual.** Com 50% em ações e 12 ações, cada uma fica com 4,17%, seja a PETR4 ou a SAPR11.
- **Setores são fixos e sem meta.** Não há onde dizer que "Commodities" vale 25% das suas ações.

## A ideia

No Equilibrium, a carteira inteira é uma **árvore**. A raiz é o patrimônio (100%), os nós são categorias que você cria com o nome e a profundidade que quiser, e os ativos ficam nas folhas. Cada nó guarda a sua meta em relação ao pai.

O **peso ideal** de um ativo é o produto das metas no caminho da raiz até ele:

```text
Carteira 100%
└── Renda Variável (Brasil)        65%
    └── Ações                      76,92%   (= 50% da carteira)
        └── Commodities [setor]    25%
            ├── PETR4              60%   →  65% × 76,92% × 25% × 60% = 7,5% da carteira
            └── VALE3              40%   →  5% da carteira
```

Com o ideal de cada ativo em mãos, o app compara **atual × ideal** e mostra o que está acima ou abaixo da sua estratégia.

## Funcionalidades planejadas

| Funcionalidade | Fase |
| --- | --- |
| Árvore de alocação com profundidade livre e setores configuráveis | MVP |
| Peso ideal por ativo e comparação atual × ideal | MVP |
| Posições: quantidade, preço médio, preço atual, variação e saldo | MVP |
| Lançamentos manuais (renda variável, cripto, renda fixa, Tesouro) | MVP |
| Cotações e indexadores (CDI, Selic, IPCA) atualizados uma vez por dia | MVP |
| Calculadora de aporte: distribui o aporte do mês entre os ativos abaixo do ideal | Em avaliação |
| Proventos, rentabilidade contra CDI e metas de patrimônio | Depois do MVP |

## Arquitetura

**Monólito modular** com **arquitetura hexagonal** (portas e adaptadores) dentro de cada módulo. O motivo das escolhas está registrado nos [ADRs](docs/adr/).

```mermaid
flowchart LR
    U([Navegador]) --> SWA[Static Web App<br/>React + TypeScript]
    U --> API

    subgraph CAE[Azure Container Apps Environment]
        API[API ASP.NET Core<br/>monólito modular]
        JOB[Job diário<br/>coleta de cotações]
    end

    API -->|Managed Identity| DB[(Azure SQL Database<br/>serverless)]
    JOB -->|Managed Identity| DB
    JOB --> EXT[[brapi · Banco Central<br/>CoinGecko · Alpha Vantage]]
```

| Módulo | Responsabilidade |
| --- | --- |
| **Alocação** | Árvore de categorias e setores, metas, cálculo do peso ideal |
| **Carteira** | Ativos, lançamentos e posições |
| **Dados de Mercado** | Cotações, câmbio e indexadores, por trás de uma porta com um adaptador por fonte |
| **Rentabilidade** | Saldo, variação, rentabilidade e renda fixa calculada pelos indexadores |

Dois princípios guiam o código:

- **O domínio não conhece infraestrutura.** O cálculo do peso ideal é matemática pura sobre a árvore; ele não depende do Entity Framework, do banco nem de API externa, e é testado em memória.
- **A tela nunca chama uma fonte externa.** Um job agendado busca as cotações uma vez por dia e grava no banco; a API só lê. Se uma fonte cair, o app segue funcionando com a última cotação salva.

## Stack

| Camada | Tecnologia |
| --- | --- |
| Back-end | ASP.NET Core (.NET 10), Entity Framework Core |
| Front-end | React, TypeScript, Vite |
| Banco | Azure SQL Database (oferta gratuita, serverless) |
| Hospedagem | Azure Container Apps (API e job), Azure Static Web Apps (front) |
| Imagens | Azure Container Registry |
| Infraestrutura como código | Bicep (planejado) |
| CI/CD | GitHub Actions (planejado) |

## Como rodar localmente

> O código ainda não começou. Esta seção será preenchida junto com o primeiro módulo.

Pré-requisitos previstos: .NET 10 SDK, Node.js LTS, Docker e SQL Server local (ou um container do SQL Server).

## Estrutura do repositório

```text
Equilibrium/
├── docs/
│   └── adr/          # Registros de decisão de arquitetura
├── .github/          # Templates de issue e pull request
└── (src/ e tests/ chegam com o primeiro módulo)
```

## Decisões de arquitetura

As decisões importantes ficam registradas como **ADRs** (Architecture Decision Records) em [`docs/adr`](docs/adr/). Cada ADR explica o contexto, a decisão, as alternativas consideradas e as consequências.

| ADR | Decisão |
| --- | --- |
| [0001](docs/adr/0001-registrar-decisoes-de-arquitetura.md) | Registrar decisões de arquitetura em ADRs |
| [0002](docs/adr/0002-monolito-modular-com-arquitetura-hexagonal.md) | Monólito modular com arquitetura hexagonal |
| [0003](docs/adr/0003-arvore-de-alocacao-generica.md) | Árvore de alocação genérica com metas relativas ao pai |
| [0004](docs/adr/0004-stack-dotnet-react-azure-sql.md) | Stack: .NET 10, React com TypeScript e Azure SQL |
| [0005](docs/adr/0005-hospedagem-azure-container-apps.md) | Hospedagem no Azure Container Apps e Static Web Apps |
| [0006](docs/adr/0006-coleta-de-cotacoes-em-job-agendado.md) | Coleta de cotações em job agendado, separada da API |
| [0007](docs/adr/0007-soma-dos-filhos-diferente-de-100.md) | Soma dos filhos diferente de 100% é permitida, com aviso |
| [0008](docs/adr/0008-historico-recalculado-ao-mover-ativo.md) | Histórico recalculado com a categoria atual ao mover um ativo |

## Aviso

O Equilibrium é um projeto pessoal e de estudo de arquitetura de software. Ele **não é recomendação de investimento**: os pesos ideais são calculados a partir da estratégia que o próprio usuário define.

## Licença

Distribuído sob a licença MIT. Veja [`LICENSE`](LICENSE).
