# US04 - Aplicar validacoes de entrada nos endpoints

## Referencias

- [Epico 1 - Base Tecnica da API REST](Epico-1-Base-Tecnica-da-API-REST)
- [Casos de Teste](Casos-de-Teste)

## Visao geral

Esta user story valida aplicar validacoes de entrada nos endpoints com foco em comportamento esperado, protecoes de regra de negocio e consistencia operacional.
O objetivo dos testes e garantir que:

- o fluxo principal funcione conforme o esperado
- cenarios de bloqueio ou rejeicao sejam tratados corretamente quando aplicavel
- a regra de negocio fique clara para leitura funcional e tecnica

## Casos de teste

### CT01 - Aceitar payload

**Objetivo**

Validar que o sistema executa corretamente o cenario previsto em ct01 para a US04.

**Cenario resumido**

- Campo permitido: Sim
- Campo obrigatorio: Presente e preenchido

**Resultado esperado**

Aceitar payload.

**Leitura de negocio**

Este caso representa o comportamento esperado do produto quando as regras definidas para a user story sao atendidas.

**Cenario em Gherkin**

- Dado que o payload contem apenas campos permitidos
- Quando todos os campos obrigatorios e formatos esperados sao atendidos
- Entao a API deve aceitar a requisicao

### CT02 - Rejeitar por campo nao permitido

**Objetivo**

Validar que o sistema executa corretamente o cenario previsto em ct02 para a US04.

**Cenario resumido**

- Campo permitido: Nao
- Campo obrigatorio: Presente e preenchido

**Resultado esperado**

Rejeitar por campo nao permitido.

**Leitura de negocio**

Este caso representa o comportamento esperado do produto quando as regras definidas para a user story sao atendidas.

**Cenario em Gherkin**

- Dado que o payload contem campo nao permitido
- Quando a requisicao e enviada
- Entao a API deve rejeitar por validacao

### CT03 - Rejeitar por obrigatoriedade

**Objetivo**

Validar que o sistema executa corretamente o cenario previsto em ct03 para a US04.

**Cenario resumido**

- Campo permitido: Sim
- Campo obrigatorio: Ausente nulo ou vazio

**Resultado esperado**

Rejeitar por obrigatoriedade.

**Leitura de negocio**

Este caso preserva a qualidade cadastral e reduz falhas operacionais causadas por dados incompletos.

**Cenario em Gherkin**

- Dado que um campo obrigatorio esta ausente, nulo ou vazio
- Quando a requisicao e enviada
- Entao a API deve rejeitar por validacao

### CT04 - Rejeitar por enumeracao invalida

**Objetivo**

Validar que o sistema executa corretamente o cenario previsto em ct04 para a US04.

**Cenario resumido**

- Campo permitido: Sim
- Campo obrigatorio: Presente e preenchido
- Campo enumerado: Fora do dominio

**Resultado esperado**

Rejeitar por enumeracao invalida.

**Leitura de negocio**

Este caso reduz inconsistencias de entrada e ajuda a garantir previsibilidade no comportamento da API.

**Cenario em Gherkin**

- Dado que um campo enumerado recebe valor fora do dominio aceito
- Quando a requisicao e enviada
- Entao a API deve rejeitar por validacao

### CT05 - Rejeitar por array invalido

**Objetivo**

Validar que o sistema executa corretamente o cenario previsto em ct05 para a US04.

**Cenario resumido**

- Campo permitido: Sim
- Campo obrigatorio: Presente e preenchido
- Campo array: Vazio ou nao array

**Resultado esperado**

Rejeitar por array invalido.

**Leitura de negocio**

Este caso reduz inconsistencias de entrada e ajuda a garantir previsibilidade no comportamento da API.

**Cenario em Gherkin**

- Dado que um campo que exige array recebe valor vazio ou formato invalido
- Quando a requisicao e enviada
- Entao a API deve rejeitar por validacao

### CT06 - Rejeitar por data invalida

**Objetivo**

Validar que o sistema executa corretamente o cenario previsto em ct06 para a US04.

**Cenario resumido**

- Campo permitido: Sim
- Campo obrigatorio: Presente e preenchido
- Campo data: Data invalida

**Resultado esperado**

Rejeitar por data invalida.

**Leitura de negocio**

Este caso reduz inconsistencias de entrada e ajuda a garantir previsibilidade no comportamento da API.

**Cenario em Gherkin**

- Dado que um campo de data recebe valor invalido
- Quando a requisicao e enviada
- Entao a API deve rejeitar por validacao

## Resumo executivo

Os casos desta user story demonstram, de forma objetiva, como aplicar validacoes de entrada nos endpoints deve se comportar em cenarios de sucesso e de excecao.

- cobertura do fluxo principal da funcionalidade
- validacao das principais regras de negocio
- previsibilidade de comportamento para consumidores da API e avaliadores funcionais

Esse formato facilita a leitura por recrutadores, analistas e liderancas, sem perder a rastreabilidade com o backlog do produto.
