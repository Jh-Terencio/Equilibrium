# Registros de decisão de arquitetura (ADRs)

Um ADR registra **uma** decisão importante: o contexto em que foi tomada, o que foi decidido, as alternativas que ficaram de fora e as consequências. O objetivo é que, daqui a um ano, dê para entender *por que* o sistema é como é, e não só *como* ele é.

## Como escrever um ADR

1. Copie [`template.md`](template.md) para `NNNN-titulo-em-kebab-case.md`, com o próximo número livre.
2. Preencha com o status **Proposto** e abra um pull request.
3. Ao aprovar, mude o status para **Aceito**.
4. Um ADR aceito não é editado depois. Se a decisão mudar, escreva um ADR novo e marque o antigo como **Substituído por ADR-NNNN**.

## Índice

| ADR | Título | Status |
| --- | --- | --- |
| [0001](0001-registrar-decisoes-de-arquitetura.md) | Registrar decisões de arquitetura em ADRs | Aceito |
| [0002](0002-monolito-modular-com-arquitetura-hexagonal.md) | Monólito modular com arquitetura hexagonal | Aceito |
| [0003](0003-arvore-de-alocacao-generica.md) | Árvore de alocação genérica com metas relativas ao pai | Aceito |
| [0004](0004-stack-dotnet-react-azure-sql.md) | Stack: .NET 10, React com TypeScript e Azure SQL | Aceito |
| [0005](0005-hospedagem-azure-container-apps.md) | Hospedagem no Azure Container Apps e Static Web Apps | Aceito |
| [0006](0006-coleta-de-cotacoes-em-job-agendado.md) | Coleta de cotações em job agendado, separada da API | Aceito |
| [0007](0007-soma-dos-filhos-diferente-de-100.md) | Soma dos filhos diferente de 100% é permitida, com aviso | Aceito |
| [0008](0008-historico-recalculado-ao-mover-ativo.md) | Histórico recalculado com a categoria atual ao mover um ativo | Aceito |

Formato inspirado no texto original de Michael Nygard, [Documenting Architecture Decisions](https://cognitect.com/blog/2011/11/15/documenting-architecture-decisions).
