# ADR-0004: Stack — .NET 10, React com TypeScript e Azure SQL

- **Status:** Aceito
- **Data:** 2026-12-04

## Contexto

O autor trabalha diariamente com C#/.NET, Entity Framework, React e SQL Server. O objetivo do projeto é aprender arquitetura e infraestrutura, não uma linguagem nova; aprender stack e arquitetura ao mesmo tempo dividiria a atenção.

## Decisão

| Camada | Escolha |
| --- | --- |
| Back-end | ASP.NET Core em **.NET 10**, Entity Framework Core |
| Front-end | **React** com **TypeScript** e **Vite** |
| Banco | **Azure SQL Database**, na oferta gratuita (serverless) |

## Alternativas consideradas

| Alternativa | Por que não |
| --- | --- |
| PostgreSQL | Excelente e gratuito em vários provedores, mas tiraria o foco do que já é usado no trabalho, sem ganho para o domínio |
| Next.js no front | Renderização no servidor não traz benefício para um app logado de poucos usuários e aumenta a infraestrutura |
| Node.js ou Python no back | Trocaria o foco do estudo de arquitetura para uma linguagem nova |

## Consequências

**Positivas**

- Produtividade alta desde o início; a energia vai para arquitetura e infraestrutura.
- O aprendizado se aplica diretamente no trabalho.
- A oferta gratuita do Azure SQL cobre o volume de dois usuários.

**Negativas ou riscos**

- O banco serverless pausa quando fica ocioso; o primeiro acesso após a pausa demora alguns segundos. O código usa a política de nova tentativa do Entity Framework (`EnableRetryOnFailure`) para isso.
- A oferta gratuita tem cota mensal de computação; ao estourar, o banco pausa até o mês seguinte (configuração escolhida para nunca gerar cobrança).
