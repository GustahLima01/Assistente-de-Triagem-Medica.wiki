**Relacionado ao:** RF06  
**Objetivo:** dar continuidade ao atendimento por meio de um agendamento aderente ao resultado da triagem e a disponibilidade medica.  
**Dependencias para iniciar:** Epicos 1, 2, 4 e 5.

## User Stories

| ID | User Story | Prioridade |
|:--:|---|:--:|
| US21 | Como atendente da clinica, eu quero agendar uma consulta para o paciente para dar continuidade ao atendimento apos a triagem. | Alta |
| US22 | Como atendente da clinica, eu quero selecionar um medico compativel com a especialidade sugerida para garantir aderencia ao encaminhamento. | Alta |
| US23 | Como atendente da clinica, eu quero validar conflito de horarios no agendamento para evitar consultas duplicadas ou sobrepostas. | Alta |
| US24 | Como atendente da clinica, eu quero consultar os agendamentos realizados para acompanhar a agenda de atendimento. | Media |
| US25 | Como atendente da clinica, eu quero editar ou reagendar uma consulta para corrigir dados ou ajustar o atendimento sem perder a rastreabilidade. | Alta |
| US26 | Como atendente da clinica, eu quero cancelar uma consulta para liberar a agenda e manter o historico do atendimento. | Alta |

## User story - US21

- Regras de negocio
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

## User story - US22

- Regras de negocio
  - RN61. O campo `triageId` e opcional no agendamento.
  - RN64. Quando informado, o `triageId` deve pertencer ao mesmo paciente do agendamento.
  - RN65. Quando informado, o `triageId` exige que a especialidade sugerida na triagem seja igual a especialidade do medico.
- Criterios de aceite
  - Dado `triageId` informado, quando criar agendamento, entao a triagem deve pertencer ao mesmo paciente informado.
  - Dado `triageId` informado e especialidade divergente, quando validar agendamento, entao a API deve rejeitar.

## User story - US23

- Regras de negocio
  - RN58. A data e hora do agendamento devem ser normalizadas para formato ISO antes da comparacao de conflito.
  - RN66. Nao e permitido criar dois agendamentos com status `SCHEDULED` para o mesmo medico no mesmo horario.
- Criterios de aceite
  - Dado medico com agendamento `SCHEDULED` no mesmo horario, quando tentar novo agendamento, entao a API deve rejeitar por conflito.
  - Dado novo horario sem conflito, quando validar, entao o agendamento deve ser permitido.

## User story - US24

- Regras de negocio
  - RN55. Apenas usuarios com perfil `ADMIN` ou `RECEPTIONIST` podem acessar agendamentos.
  - RN82. Os status de agendamento devem ser apresentados ao usuario em PT-BR nas consultas e listagens.
  - RN83. A persistencia pode manter valores internos padronizados, desde que a camada de apresentacao traduza os status exibidos.
  - RN84. O mapeamento inicial de exibicao deve considerar `SCHEDULED` como `Agendada` e `CANCELLED` como `Cancelada`.
- Criterios de aceite
  - Dado usuario autorizado, quando consultar agenda, entao a API deve listar agendamentos conforme os filtros aplicados.
  - Dado agendamento inexistente, quando consultar por ID, entao a API deve retornar nao encontrado.
  - Dado agendamento com status conhecido, quando consultar listagem ou detalhe, entao o status exibido ao usuario deve estar traduzido em PT-BR.

## User story - US25

- Regras de negocio
  - RN67. Apenas usuarios com perfil `ADMIN` ou `RECEPTIONIST` podem editar agendamentos.
  - RN68. Somente agendamentos com status `SCHEDULED` podem ser editados.
  - RN69. A edicao pode alterar `doctorId`, `scheduledAt` e `notes`.
  - RN70. O campo `scheduledAt`, quando alterado, deve conter uma data valida e ser normalizado para formato ISO.
  - RN71. Ao alterar medico ou horario, a regra de conflito da agenda deve ser revalidada.
  - RN72. Quando houver `triageId`, a edicao deve preservar a consistencia entre paciente, triagem e especialidade do medico.
  - RN73. A edicao deve registrar `updatedAt` e o usuario responsavel pela alteracao.
  - RN74. Nao e permitido editar agendamento com status `CANCELLED`.
- Criterios de aceite
  - Dado usuario autorizado, quando editar um agendamento `SCHEDULED` com dados validos, entao a alteracao deve ser persistida.
  - Dado novo medico ou horario em conflito ou incompativel com a triagem, quando tentar editar, entao a API deve rejeitar.

## User story - US26

- Regras de negocio
  - RN75. Apenas usuarios com perfil `ADMIN` ou `RECEPTIONIST` podem cancelar agendamentos.
  - RN76. O cancelamento deve ser logico, alterando o status do agendamento para `CANCELLED`.
  - RN77. Apenas agendamentos com status `SCHEDULED` podem ser cancelados.
  - RN78. Agendamentos cancelados devem permanecer disponiveis para consulta e rastreabilidade.
  - RN79. Apos o cancelamento, o horario do medico deixa de bloquear novo agendamento por conflito.
  - RN80. O cancelamento deve registrar `updatedAt` e o usuario responsavel pela acao.
  - RN81. Nao e permitido cancelar um agendamento ja cancelado.
- Criterios de aceite
  - Dado usuario autorizado, quando cancelar um agendamento `SCHEDULED`, entao o status deve ser alterado para `CANCELLED`.
  - Dado agendamento ja cancelado ou inexistente, quando tentar cancelar, entao a API deve rejeitar.
