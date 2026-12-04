# ADR-0002: Monólito modular com arquitetura hexagonal

- **Status:** Aceito
- **Data:** 2026-12-04

## Contexto

O sistema terá pouquíssimos usuários (o autor e talvez um familiar), sem picos de carga. Ao mesmo tempo, o projeto existe para estudar arquitetura, então vale uma estrutura mais elaborada do que o mínimo, desde que ela não traga custo operacional sem retorno.

As fontes de dados de mercado ainda estão em aberto e podem mudar (brapi, Banco Central, CoinGecko, Alpha Vantage), e a regra central do produto, o cálculo do peso ideal sobre a árvore de alocação, precisa ser testável sem depender de banco ou de rede.

## Decisão

Uma única aplicação implantável (**monólito**), dividida em **módulos** com fronteiras explícitas:

| Módulo | Responsabilidade |
| --- | --- |
| Alocação | Árvore de categorias e setores, metas, cálculo do peso ideal |
| Carteira | Ativos, lançamentos e posições |
| Dados de Mercado | Cotações, câmbio e indexadores |
| Rentabilidade | Saldo, variação, rentabilidade e renda fixa |

Dentro de cada módulo, **arquitetura hexagonal** (portas e adaptadores):

- O **domínio** contém as regras e não referencia Entity Framework, HTTP nem bibliotecas de infraestrutura.
- O domínio declara **portas** (interfaces), por exemplo `IFonteDeCotacoes`.
- A infraestrutura implementa **adaptadores** para essas portas, por exemplo `BrapiAdapter` e `BancoCentralAdapter`.
- Um módulo só conversa com outro pela interface pública dele, nunca acessando as tabelas ou classes internas do outro.

## Alternativas consideradas

| Alternativa | Por que não |
| --- | --- |
| Microsserviços | Custo de rede, deploy, observabilidade e consistência distribuída sem nenhum ganho para dois usuários |
| Monólito em camadas tradicional (Controller → Service → Repository) | Mais simples, mas costuma deixar o domínio acoplado ao EF e mistura regras de módulos diferentes |
| Clean Architecture com um projeto por camada para o sistema todo | Separa por camada técnica, não por assunto; as fronteiras entre Alocação e Carteira ficariam implícitas |

## Consequências

**Positivas**

- O cálculo do peso ideal é testado em memória, em milissegundos, montando a carteira-alvo como objetos.
- Trocar uma fonte de dados é escrever um novo adaptador, sem tocar no domínio.
- Se um dia fizer sentido extrair um módulo como serviço separado, a fronteira já existe.

**Negativas ou riscos**

- Mais projetos, interfaces e mapeamentos do que um CRUD simples precisaria.
- As fronteiras entre módulos dependem de disciplina; vale reforçá-las com testes de arquitetura (por exemplo, NetArchTest) quando o código existir.
