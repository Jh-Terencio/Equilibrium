# Como contribuir

O Equilibrium é um projeto pessoal, mas segue o fluxo de um time de verdade. Estas regras valem para o autor também.

## Fluxo de trabalho

1. Toda mudança começa por uma **issue** (use os templates em *New issue*).
2. Crie uma branch a partir da `main` com o prefixo do tipo:
   - `feat/arvore-de-alocacao`
   - `fix/arredondamento-meta`
   - `docs/adr-0007-autenticacao`
   - `chore/pipeline-ci`
3. Abra um **pull request** para a `main`. A `main` é protegida: não recebe push direto.
4. Faça *squash merge*, para que cada PR vire um único commit no histórico.

## Mensagens de commit

Seguimos o padrão [Conventional Commits](https://www.conventionalcommits.org/pt-br/v1.0.0/):

```text
feat(alocacao): calcula o peso ideal pelo caminho da árvore
fix(dados-mercado): trata feriado sem cotação na brapi
docs(adr): registra a decisão de autenticação
test(alocacao): cobre a carteira-alvo de referência
```

Tipos usados: `feat`, `fix`, `docs`, `test`, `refactor`, `chore`, `ci`. O escopo é o módulo afetado.

## Regras de arquitetura

- O **domínio** de cada módulo não referencia Entity Framework, ASP.NET, HTTP nem SDKs externos.
- Um módulo só usa outro pela interface pública dele.
- Toda integração externa fica num **adaptador** atrás de uma porta.
- Decisões técnicas relevantes viram **ADR** em `docs/adr/`.

## Segredos

O repositório é público. Chaves de API, connection strings e dados reais da carteira **nunca** são commitados: use `dotnet user-secrets` no desenvolvimento e secrets do Azure em produção. Se algo vazar, revogue a chave imediatamente; apagar o commit não basta, porque o histórico já foi exposto.
