**Relacionado ao:** RF07  
**Objetivo:** dar continuidade ao atendimento por meio de um agendamento aderente ao resultado da triagem e a disponibilidade medica.  
**Dependencias para iniciar:** Epicos 1, 2, 3, 5 e 6.

## User Stories

| ID | User Story | Prioridade |
|:--:|---|:--:|
| US25 | Como atendente da clinica, eu quero agendar uma consulta para o paciente para dar continuidade ao atendimento apos a triagem. | Alta |
| US26 | Como atendente da clinica, eu quero selecionar um medico compativel com a especialidade sugerida para garantir aderencia ao encaminhamento. | Alta |
| US27 | Como atendente da clinica, eu quero validar conflito de horarios no agendamento para evitar consultas duplicadas ou sobrepostas. | Alta |
| US28 | Como atendente da clinica, eu quero consultar os agendamentos realizados para acompanhar a agenda de atendimento. | Media |

## User story - US25

- Regras de negocio por user story
  - RN55. Apenas usuarios com perfil `ADMIN` ou `RECEPTIONIST` podem acessar agendamentos.
  - RN56. Para criar agendamento, os campos `patientId`, `doctorId` e `scheduledAt` sao obrigatorios.
  - RN57. O campo `scheduledAt` deve conter uma data valida.
  - RN58. A data e hora do agendamento devem ser normalizadas para formato ISO antes da comparacao de conflito.
  - RN59. Nao e permitido agendar consulta para paciente inativo.
  - RN60. Nao e permitido agendar consulta com medico inativo.
  - RN61. O campo `triageId` e opcional no agendamento.
  - RN62. Todo novo agendamento deve ser criado com status inicial `SCHEDULED`.
  - RN63. O agendamento deve registrar o usuario responsavel pela criacao.
- Criterios de aceite
  - Dado usuario autorizado, quando criar agendamento com paciente e medico ativos, entao o status inicial deve ser `SCHEDULED`.
  - Dado paciente ou medico inativo, quando tentar agendar, entao a API deve rejeitar.

## User story - US26

- Regras de negocio por user story
  - RN61. O campo `triageId` e opcional no agendamento.
  - RN64. Quando informado, o `triageId` deve pertencer ao mesmo paciente do agendamento.
  - RN65. Quando informado, o `triageId` exige que a especialidade sugerida na triagem seja igual a especialidade do medico.
- Criterios de aceite
  - Dado `triageId` informado, quando criar agendamento, entao a triagem deve pertencer ao mesmo paciente informado.
  - Dado `triageId` informado e especialidade divergente, quando validar agendamento, entao a API deve rejeitar.

## User story - US27

- Regras de negocio por user story
  - RN58. A data e hora do agendamento devem ser normalizadas para formato ISO antes da comparacao de conflito.
  - RN66. Nao e permitido criar dois agendamentos com status `SCHEDULED` para o mesmo medico no mesmo horario.
- Criterios de aceite
  - Dado medico com agendamento `SCHEDULED` no mesmo horario, quando tentar novo agendamento, entao a API deve rejeitar por conflito.
  - Dado novo horario sem conflito, quando validar, entao o agendamento deve ser permitido.

## User story - US28

- Regras de negocio por user story
  - RN55. Apenas usuarios com perfil `ADMIN` ou `RECEPTIONIST` podem acessar agendamentos.
- Criterios de aceite
  - Dado usuario autorizado, quando consultar agenda, entao a API deve listar agendamentos conforme os filtros aplicados.
  - Dado agendamento inexistente, quando consultar por ID, entao a API deve retornar nao encontrado.
