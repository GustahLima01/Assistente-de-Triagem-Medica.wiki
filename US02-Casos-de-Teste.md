# US02 - Armazenar os dados em memoria no MVP

## Referencias

- [Epico 1 - Base Tecnica da API REST](Epico-1-Base-Tecnica-da-API-REST)
- [Casos de Teste](Casos-de-Teste)

## Visao geral

Esta user story valida armazenar os dados em memoria no mvp com foco em comportamento esperado, protecoes de regra de negocio e consistencia operacional.
O objetivo dos testes e garantir que:

- o fluxo principal funcione conforme o esperado
- cenarios de bloqueio ou rejeicao sejam tratados corretamente quando aplicavel
- a regra de negocio fique clara para leitura funcional e tecnica

## Casos de teste

### CT01 - Gerar proximo identificador sequencial da colecao

**Objetivo**

Validar que o sistema executa corretamente o cenario previsto em ct01 para a US02.

**Cenario resumido**

- Colecao alvo: Mesma colecao
- Estado da colecao: Ja possui registros

**Resultado esperado**

Gerar proximo identificador sequencial da colecao.

**Leitura de negocio**

Este caso representa o comportamento esperado do produto quando as regras definidas para a user story sao atendidas.

**Cenario em Gherkin**

- Dado que uma colecao em memoria ja possui registros
- Quando um novo registro e criado nessa colecao
- Entao o sistema deve gerar o proximo identificador sequencial dessa mesma colecao

### CT02 - Iniciar sequencia da nova colecao de forma independente

**Objetivo**

Validar que o sistema executa corretamente o cenario previsto em ct02 para a US02.

**Cenario resumido**

- Colecao alvo: Colecao diferente
- Estado da colecao: Primeira insercao

**Resultado esperado**

Iniciar sequencia da nova colecao de forma independente.

**Leitura de negocio**

Este caso representa o comportamento esperado do produto quando as regras definidas para a user story sao atendidas.

**Cenario em Gherkin**

- Dado que uma colecao diferente ainda nao possui registros
- Quando o primeiro registro e criado nela
- Entao o sistema deve iniciar a sua propria sequencia de identificadores

## Resumo executivo

Os casos desta user story demonstram, de forma objetiva, como armazenar os dados em memoria no mvp deve se comportar em cenarios de sucesso e de excecao.

- cobertura do fluxo principal da funcionalidade
- validacao das principais regras de negocio
- previsibilidade de comportamento para consumidores da API e avaliadores funcionais

Esse formato facilita a leitura por recrutadores, analistas e liderancas, sem perder a rastreabilidade com o backlog do produto.
