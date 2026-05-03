## Referencias

- [Epico 6 - Agendamento de Consulta Medica](Epico-6-Agendamento-de-Consulta-Medica)

## Visao geral

Esta user story valida editar ou reagendar uma consulta com foco em comportamento esperado, protecoes de regra de negocio e consistencia operacional.
O objetivo dos testes e garantir que:

- o fluxo principal funcione conforme o esperado
- cenarios de bloqueio ou rejeicao sejam tratados corretamente quando aplicavel
- a regra de negocio fique clara para leitura funcional e tecnica

## Casos de teste

### CT01 - Editar observacoes de um agendamento SCHEDULED

**Cenario em Gherkin**

- Dado que o solicitante possui perfil ADMIN ou RECEPTIONIST
- Quando edita apenas as observacoes de um agendamento com status SCHEDULED
- Entao o sistema deve persistir a alteracao com rastreabilidade

### CT02 - Reagendar consulta para novo horario sem conflito

**Cenario em Gherkin**

- Dado que o solicitante possui perfil ADMIN ou RECEPTIONIST
- Quando reagenda um agendamento SCHEDULED para novo horario valido e sem conflito
- Entao o sistema deve salvar o novo horario normalizado

### CT03 - Rejeitar reagendamento por conflito de horario

**Cenario em Gherkin**

- Dado que o solicitante possui perfil ADMIN ou RECEPTIONIST
- Quando tenta reagendar um agendamento SCHEDULED para horario ja ocupado pelo mesmo medico
- Entao o sistema deve rejeitar a alteracao por conflito

### CT04 - Rejeitar troca para medico incompativel com a triagem

**Cenario em Gherkin**

- Dado que o solicitante possui perfil ADMIN ou RECEPTIONIST
- Quando altera o medico de um agendamento com triagem vinculada para especialidade divergente
- Entao o sistema deve rejeitar a alteracao

### CT05 - Rejeitar edicao de agendamento cancelado

**Cenario em Gherkin**

- Dado que o agendamento possui status CANCELLED
- Quando o solicitante tenta editar seus dados
- Entao o sistema deve rejeitar a edicao

### CT06 - Rejeitar edicao por falta de permissao

**Cenario em Gherkin**

- Dado que o solicitante nao possui perfil autorizado
- Quando tenta editar um agendamento
- Entao o sistema deve rejeitar a operacao

### CT07 - Retornar nao encontrado ao editar agendamento inexistente

**Cenario em Gherkin**

- Dado que o solicitante possui perfil ADMIN ou RECEPTIONIST
- Quando tenta editar um agendamento inexistente
- Entao o sistema deve retornar nao encontrado
