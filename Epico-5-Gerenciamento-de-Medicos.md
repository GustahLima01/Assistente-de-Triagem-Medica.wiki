**Relacionado ao:** RF05  
**Objetivo:** disponibilizar medicos aptos para receber encaminhamentos e agendamentos conforme a especialidade necessaria.  
**Dependencias para iniciar:** Epicos 1 e 2.

## User Stories

| ID | User Story | Prioridade |
|:--:|---|:--:|
| US17 | Como administrador da clinica, eu quero cadastrar um medico para disponibiliza-lo para triagem e agendamento. | Alta |
| US18 | Como administrador da clinica, eu quero listar e consultar medicos cadastrados para manter a base de profissionais disponivel para encaminhamento e agenda. | Alta |
| US19 | Como administrador da clinica, eu quero editar um medico para atualizar seus dados e especialidade. | Media |
| US20 | Como administrador da clinica, eu quero excluir ou inativar um medico para retira-lo da disponibilidade da clinica. | Baixa |

## User story - US17

- Regras de negocio por user story
  - RN37. Apenas usuarios com perfil `ADMIN` podem acessar o gerenciamento de medicos.
  - RN38. Para criar medico, os campos `name`, `crm` e `specialty` sao obrigatorios.
  - RN39. O CRM do medico deve ser unico no sistema.
  - RN40. Os campos `phone` e `email` sao opcionais.
- Criterios de aceite
  - Dado usuario `ADMIN`, quando cadastrar medico com `crm` unico, entao o registro deve ser criado.
  - Dado `crm` ja existente, quando cadastrar, entao a API deve rejeitar.

## User story - US18

- Regras de negocio por user story
  - RN37. Apenas usuarios com perfil `ADMIN` podem acessar o gerenciamento de medicos.
- Criterios de aceite
  - Dado usuario `ADMIN`, quando listar medicos, entao a API deve retornar profissionais disponiveis.
  - Dado medico inexistente, quando consultar por ID, entao deve retornar nao encontrado.

## User story - US19

- Regras de negocio por user story
  - RN37. Apenas usuarios com perfil `ADMIN` podem acessar o gerenciamento de medicos.
  - RN39. O CRM do medico deve ser unico no sistema.
  - RN40. Os campos `phone` e `email` sao opcionais.
- Criterios de aceite
  - Dado usuario `ADMIN`, quando editar medico com dados validos, entao as alteracoes devem ser persistidas.
  - Dado tentativa de alterar `crm` para um ja utilizado, quando atualizar, entao deve retornar erro.

## User story - US20

- Regras de negocio por user story
  - RN37. Apenas usuarios com perfil `ADMIN` podem acessar o gerenciamento de medicos.
  - RN41. A exclusao de medico e logica: o medico e marcado como inativo.
  - RN42. Medico inativo nao pode receber novo agendamento.
  - RN43. A especialidade do medico e usada para validar aderencia ao encaminhamento da triagem quando houver `triageId` no agendamento.
- Criterios de aceite
  - Dado usuario `ADMIN`, quando excluir medico, entao o registro deve ser inativado.
  - Dado medico inativo, quando tentar novo agendamento, entao a API deve rejeitar.
