# US03 - Padronizar respostas e erros da API

## Referencias

- [Epico 1 - Base Tecnica da API REST](Epico-1-Base-Tecnica-da-API-REST)
- [Casos de Teste](Casos-de-Teste)

## Visao geral

Esta user story valida padronizar respostas e erros da api com foco em comportamento esperado, protecoes de regra de negocio e consistencia operacional.
O objetivo dos testes e garantir que:

- o fluxo principal funcione conforme o esperado
- cenarios de bloqueio ou rejeicao sejam tratados corretamente quando aplicavel
- a regra de negocio fique clara para leitura funcional e tecnica

## Casos de teste

### CT01 - Processar requisicao e responder no padrao unico

**Objetivo**

Validar que o sistema executa corretamente o cenario previsto em ct01 para a US03.

**Cenario resumido**

- Token: Valido

**Resultado esperado**

Processar requisicao e responder no padrao unico.

**Leitura de negocio**

Este caso representa o comportamento esperado do produto quando as regras definidas para a user story sao atendidas.

**Cenario em Gherkin**

- Dado que o cliente envia um token valido
- Quando acessa um endpoint protegido
- Entao a API deve processar a requisicao e responder no padrao unico definido

### CT02 - Rejeitar no padrao unico de erro (invalido)

**Objetivo**

Validar que o sistema executa corretamente o cenario previsto em ct02 para a US03.

**Cenario resumido**

- Token: Invalido

**Resultado esperado**

Rejeitar no padrao unico de erro.

**Leitura de negocio**

Este caso representa o comportamento esperado do produto quando as regras definidas para a user story sao atendidas.

**Cenario em Gherkin**

- Dado que o cliente envia um token invalido
- Quando acessa um endpoint protegido
- Entao a API deve rejeitar a requisicao usando o padrao unico de erro

### CT03 - Rejeitar no padrao unico de erro (expirado)

**Objetivo**

Validar que o sistema executa corretamente o cenario previsto em ct03 para a US03.

**Cenario resumido**

- Token: Expirado

**Resultado esperado**

Rejeitar no padrao unico de erro.

**Leitura de negocio**

Este caso representa o comportamento esperado do produto quando as regras definidas para a user story sao atendidas.

**Cenario em Gherkin**

- Dado que o cliente envia um token expirado
- Quando acessa um endpoint protegido
- Entao a API deve rejeitar a requisicao usando o padrao unico de erro

### CT04 - Rejeitar no padrao unico de erro (usuario inexistente ou inativo)

**Objetivo**

Validar que o sistema executa corretamente o cenario previsto em ct04 para a US03.

**Cenario resumido**

- Token: Usuario inexistente ou inativo

**Resultado esperado**

Rejeitar no padrao unico de erro.

**Leitura de negocio**

Este caso representa o comportamento esperado do produto quando as regras definidas para a user story sao atendidas.

**Cenario em Gherkin**

- Dado que o cliente envia um token associado a usuario inexistente ou inativo
- Quando acessa um endpoint protegido
- Entao a API deve rejeitar a requisicao usando o padrao unico de erro

## Resumo executivo

Os casos desta user story demonstram, de forma objetiva, como padronizar respostas e erros da api deve se comportar em cenarios de sucesso e de excecao.

- cobertura do fluxo principal da funcionalidade
- validacao das principais regras de negocio
- previsibilidade de comportamento para consumidores da API e avaliadores funcionais

Esse formato facilita a leitura por recrutadores, analistas e liderancas, sem perder a rastreabilidade com o backlog do produto.
