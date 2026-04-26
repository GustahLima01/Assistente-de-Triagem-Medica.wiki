# US01 - Estruturar a API em padrao REST

## Referencias

- [Epico 1 - Base Tecnica da API REST](Epico-1-Base-Tecnica-da-API-REST)
- [Tabela de Decisao das User Stories](Tabela-de-Decisao-US)
- [Casos de Teste](Casos-de-Teste)

## Visao geral

Esta user story valida a fundacao de seguranca e acesso da API.
O foco dos testes e garantir que:

- rotas protegidas exijam autenticacao JWT no formato `Bearer`
- acessos sem token valido sejam bloqueados
- rotas publicas previstas no escopo continuem acessiveis sem autenticacao

## Casos de teste

### US01-CT01 - Permitir acesso a rota protegida com token Bearer valido

**Objetivo**

Comprovar que a API respeita o padrao REST com protecao adequada nas rotas privadas quando o cliente envia autenticacao valida.

**Cenario resumido**

- Tipo de rota: protegida
- Token enviado: `Bearer` valido
- Endpoint de excecao: nao

**Resultado esperado**

O acesso ao recurso protegido deve ser permitido.

**Leitura de negocio**

Este caso demonstra que o consumidor autenticado consegue usar a API dentro do fluxo esperado, sem friccao indevida.

### US01-CT02 - Rejeitar acesso a rota protegida sem token Bearer valido

**Objetivo**

Validar que a API bloqueia tentativas de acesso indevido a recursos protegidos.

**Cenario resumido**

- Tipo de rota: protegida
- Token enviado: ausente ou em formato invalido
- Endpoint de excecao: nao

**Resultado esperado**

O acesso deve ser rejeitado por falha de autenticacao.

**Leitura de negocio**

Este caso reforca a confiabilidade minima esperada para um sistema com dados sensiveis, impedindo acesso sem credenciais validas.

### US01-CT03 - Permitir acesso sem autenticacao nas rotas publicas de excecao

**Objetivo**

Garantir que endpoints publicos definidos no escopo permanecan acessiveis sem exigir token.

**Cenario resumido**

- Tipo de rota: publica
- Token enviado: nao aplicavel
- Endpoint de excecao: sim

**Resultado esperado**

O acesso deve ser permitido sem autenticacao para login, health check e documentacao.

**Leitura de negocio**

Este caso comprova que a API preserva a usabilidade operacional basica, permitindo descoberta, monitoramento e entrada no sistema.

## Resumo executivo

Os tres casos acima cobrem o comportamento essencial da US01:

- acesso autorizado em rotas protegidas
- bloqueio de acesso indevido
- liberacao controlada dos endpoints publicos previstos

Esse conjunto mostra, de forma simples e objetiva, que a base tecnica da API esta alinhada com autenticacao, padronizacao de acesso e publicacao de documentacao.
