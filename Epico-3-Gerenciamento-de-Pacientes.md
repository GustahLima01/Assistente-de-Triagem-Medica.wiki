**Relacionado ao:** RF03  
**Objetivo:** garantir o cadastro e a consulta de pacientes necessarios para iniciar a triagem e o agendamento.  
**Dependencias para iniciar:** Epicos 1 e 2.

## User Stories

| ID | User Story | Prioridade |
|:--:|---|:--:|
| US09 | Como atendente da clinica, eu quero cadastrar um paciente para registrar seus dados no sistema. | Alta |
| US10 | Como atendente da clinica, eu quero listar e consultar pacientes cadastrados para localizar rapidamente um paciente no momento da triagem. | Alta |
| US11 | Como atendente da clinica, eu quero editar um paciente para corrigir ou atualizar informacoes cadastrais. | Media |
| US12 | Como atendente da clinica, eu quero excluir ou inativar um paciente para manter a base organizada. | Baixa |

## User story - US09

- Regras de negocio por user story
  - RN21. Apenas usuarios com perfil `ADMIN` ou `RECEPTIONIST` podem acessar o gerenciamento de pacientes.
  - RN22. Para criar paciente, os campos `name`, `document`, `birthDate` e `phone` sao obrigatorios.
  - RN23. O campo `birthDate` deve conter uma data valida.
  - RN24. O documento do paciente deve ser unico no sistema.
  - RN25. Os campos `email` e `notes` sao opcionais.
  - RN26. Strings vazias em campos opcionais devem ser tratadas como `null`.
- Criterios de aceite
  - Dado usuario autorizado, quando cadastrar paciente com campos obrigatorios validos, entao o registro deve ser criado.
  - Dado documento ja cadastrado, quando tentar novo cadastro, entao a API deve rejeitar por duplicidade.

## User story - US10

- Regras de negocio por user story
  - RN21. Apenas usuarios com perfil `ADMIN` ou `RECEPTIONIST` podem acessar o gerenciamento de pacientes.
- Criterios de aceite
  - Dado usuario autorizado, quando consultar pacientes, entao a lista deve retornar os registros conforme filtro aplicado.
  - Dado paciente inexistente, quando consultar por identificador, entao a API deve retornar nao encontrado.

## User story - US11

- Regras de negocio por user story
  - RN21. Apenas usuarios com perfil `ADMIN` ou `RECEPTIONIST` podem acessar o gerenciamento de pacientes.
  - RN23. O campo `birthDate` deve conter uma data valida.
  - RN24. O documento do paciente deve ser unico no sistema.
  - RN25. Os campos `email` e `notes` sao opcionais.
  - RN26. Strings vazias em campos opcionais devem ser tratadas como `null`.
- Criterios de aceite
  - Dado usuario autorizado, quando atualizar paciente com dados validos, entao as alteracoes devem ser persistidas.
  - Dado data de nascimento invalida, quando atualizar, entao a API deve retornar erro de validacao.

## User story - US12

- Regras de negocio por user story
  - RN21. Apenas usuarios com perfil `ADMIN` ou `RECEPTIONIST` podem acessar o gerenciamento de pacientes.
  - RN27. A exclusao de paciente e logica: o paciente e marcado como inativo.
  - RN28. Paciente inativo nao pode ser usado para registrar nova triagem.
  - RN29. Paciente inativo nao pode receber novo agendamento.
- Criterios de aceite
  - Dado usuario autorizado, quando excluir paciente, entao o registro deve ser inativado.
  - Dado paciente inativo, quando tentar usar em triagem ou agendamento, entao a API deve rejeitar.
