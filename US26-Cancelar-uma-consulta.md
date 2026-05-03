## Referencias

- [Epico 6 - Agendamento de Consulta Medica](Epico-6-Agendamento-de-Consulta-Medica)

## Visao geral

Esta user story valida cancelar uma consulta com foco em comportamento esperado, protecoes de regra de negocio e consistencia operacional.
O objetivo dos testes e garantir que:

- o fluxo principal funcione conforme o esperado
- cenarios de bloqueio ou rejeicao sejam tratados corretamente quando aplicavel
- a regra de negocio fique clara para leitura funcional e tecnica

## Casos de teste

### CT01 - Cancelar agendamento SCHEDULED com sucesso

**Cenario em Gherkin**

- Dado que o solicitante possui perfil ADMIN ou RECEPTIONIST
- Quando cancela um agendamento com status SCHEDULED
- Entao o sistema deve alterar seu status para CANCELLED e manter o historico consultavel

### CT02 - Rejeitar cancelamento por falta de permissao

**Cenario em Gherkin**

- Dado que o solicitante nao possui perfil autorizado
- Quando tenta cancelar um agendamento
- Entao o sistema deve rejeitar a operacao

### CT03 - Retornar nao encontrado ao cancelar agendamento inexistente

**Cenario em Gherkin**

- Dado que o solicitante possui perfil ADMIN ou RECEPTIONIST
- Quando tenta cancelar um agendamento inexistente
- Entao o sistema deve retornar nao encontrado

### CT04 - Rejeitar cancelamento de agendamento ja cancelado

**Cenario em Gherkin**

- Dado que o agendamento ja possui status CANCELLED
- Quando o solicitante tenta cancela-lo novamente
- Entao o sistema deve rejeitar a operacao

### CT05 - Permitir novo agendamento no mesmo horario apos cancelamento

**Cenario em Gherkin**

- Dado que um agendamento do medico foi cancelado
- Quando um novo agendamento e solicitado para o mesmo medico e horario
- Entao o sistema deve permitir a nova criacao sem conflito

### CT06 - Exibir agendamento cancelado com status traduzido

**Cenario em Gherkin**

- Dado que existe um agendamento cancelado
- Quando ele e consultado na agenda
- Entao o sistema deve permanecer exibindo o registro com status Cancelada em PT-BR
