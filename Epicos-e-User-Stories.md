# Epicos e User Stories

## Contexto

Com base nos requisitos funcionais identificados para o Assistente de Triagem Medica, os epicos abaixo foram reorganizados em um fluxo recomendado de desenvolvimento. A sequencia considera dependencia funcional, reducao de risco e entrega incremental de valor para o MVP.

## Sequencia recomendada de desenvolvimento

1. Base tecnica da API REST
2. Gerenciamento de usuarios da clinica e autenticacao
3. Gerenciamento de pacientes
4. Gerenciamento de sintomas
5. Gerenciamento de medicos
6. Triagem e sugestao de especialidade
7. Agendamento de consulta medica

## Requisitos funcionais considerados

- RF01 - Gerenciamento de usuarios da clinica
- RF02 - Gerenciamento de pacientes
- RF03 - Gerenciamento de medicos
- RF04 - Gerenciamento de sintomas
- RF05 - Triagem e sugestao de especialidade
- RF06 - Agendamento de consulta medica
- RF07 - Base tecnica da API REST

---

## Epico 1 - Base Tecnica da API REST

**Relacionado ao:** RF07

**Objetivo:** estabelecer a fundacao tecnica necessaria para a evolucao segura e consistente dos demais epicos.

**Dependencias para iniciar:** nenhuma.

### User Stories

| ID | User Story | Criterio de Prioridade |
|:--:|-----------|:----------------------:|
| **US01** | Como **time de desenvolvimento**, eu quero **estruturar a API em padrao REST** para **garantir consistencia entre recursos e endpoints**. | Alta |
| **US02** | Como **time de desenvolvimento**, eu quero **armazenar os dados em memoria no MVP** para **acelerar a implementacao inicial**. | Alta |
| **US03** | Como **time de desenvolvimento**, eu quero **padronizar respostas e erros da API** para **facilitar integracao e testes**. | Alta |
| **US04** | Como **time de desenvolvimento**, eu quero **aplicar validacoes de entrada nos endpoints** para **proteger a API contra dados inconsistentes**. | Alta |

### Regras de negocio por user story

- **US01**
  - RN01. A API deve expor rotas protegidas por autenticacao JWT, exceto login, health check e documentacao.
  - RN02. Requisicoes autenticadas devem enviar token no formato `Bearer`.
  - RN03. O sistema deve manter documentacao OpenAPI/Swagger publicada junto com a API.
- **US02**
  - RN04. O armazenamento do MVP deve ser em memoria, com geracao sequencial de identificadores por colecao.
- **US03**
  - RN05. Tokens invalidos, expirados ou associados a usuario inexistente ou inativo devem ser rejeitados.
  - RN06. Respostas de sucesso e erro devem seguir padrao unico em toda a API.
- **US04**
  - RN07. Cada endpoint aceita apenas os campos explicitamente permitidos para a operacao.
  - RN08. Campos obrigatorios ausentes, nulos ou vazios devem gerar erro de validacao.
  - RN09. Campos enumerados fora dos valores aceitos devem gerar erro de validacao.
  - RN10. Campos que exigem array devem receber array nao vazio.
  - RN11. Campos de data devem conter valores validos.

---

## Epico 2 - Gerenciamento de Usuarios da Clinica

**Relacionado ao:** RF01

**Objetivo:** controlar acesso ao sistema e garantir que cada perfil utilize apenas as funcionalidades permitidas.

**Dependencias para iniciar:** Epico 1.

### User Stories

| ID | User Story | Criterio de Prioridade |
|:--:|-----------|:----------------------:|
| **US05** | Como **administrador da clinica**, eu quero **cadastrar um usuario da clinica** para **conceder acesso ao sistema**. | Alta |
| **US06** | Como **usuario da clinica**, eu quero **fazer login no sistema** para **acessar as funcionalidades permitidas ao meu perfil**. | Alta |
| **US07** | Como **administrador da clinica**, eu quero **editar um usuario da clinica** para **manter seus dados e perfil atualizados**. | Media |
| **US08** | Como **administrador da clinica**, eu quero **excluir ou inativar um usuario da clinica** para **remover acessos indevidos**. | Media |

### Regras de negocio por user story

- **US05**
  - RN12. Apenas usuarios com perfil `ADMIN` podem acessar o gerenciamento de usuarios.
  - RN13. Os perfis permitidos para usuario da clinica sao apenas `ADMIN`, `RECEPTIONIST` e `DOCTOR`.
  - RN14. Para criar usuario, os campos `name`, `email`, `password` e `role` sao obrigatorios.
  - RN15. O e-mail do usuario deve ser unico no sistema.
  - RN16. O e-mail deve ser normalizado para minusculas antes da validacao e persistencia.
  - RN17. A senha nao e armazenada em texto puro e deve ser persistida com hash.
- **US06**
  - RN18. Usuario inativo nao pode autenticar no sistema.
  - RN19. Login exige `email` e `password` validos.
- **US07**
  - RN12. Apenas usuarios com perfil `ADMIN` podem acessar o gerenciamento de usuarios.
  - RN13. Os perfis permitidos para usuario da clinica sao apenas `ADMIN`, `RECEPTIONIST` e `DOCTOR`.
  - RN15. O e-mail do usuario deve ser unico no sistema.
  - RN16. O e-mail deve ser normalizado para minusculas antes da validacao e persistencia.
  - RN17. A senha nao e armazenada em texto puro e deve ser persistida com hash.
- **US08**
  - RN12. Apenas usuarios com perfil `ADMIN` podem acessar o gerenciamento de usuarios.
  - RN20. A exclusao de usuario e logica: o usuario e marcado como inativo, sem remocao fisica do registro.

---

## Epico 3 - Gerenciamento de Pacientes

**Relacionado ao:** RF02

**Objetivo:** garantir o cadastro e a consulta de pacientes necessarios para iniciar a triagem e o agendamento.

**Dependencias para iniciar:** Epicos 1 e 2.

### User Stories

| ID | User Story | Criterio de Prioridade |
|:--:|-----------|:----------------------:|
| **US09** | Como **atendente da clinica**, eu quero **cadastrar um paciente** para **registrar seus dados no sistema**. | Alta |
| **US10** | Como **atendente da clinica**, eu quero **listar e consultar pacientes cadastrados** para **localizar rapidamente um paciente no momento da triagem**. | Alta |
| **US11** | Como **atendente da clinica**, eu quero **editar um paciente** para **corrigir ou atualizar informacoes cadastrais**. | Media |
| **US12** | Como **atendente da clinica**, eu quero **excluir ou inativar um paciente** para **manter a base organizada**. | Baixa |

### Regras de negocio por user story

- **US09**
  - RN21. Apenas usuarios com perfil `ADMIN` ou `RECEPTIONIST` podem acessar o gerenciamento de pacientes.
  - RN22. Para criar paciente, os campos `name`, `document`, `birthDate` e `phone` sao obrigatorios.
  - RN23. O campo `birthDate` deve conter uma data valida.
  - RN24. O documento do paciente deve ser unico no sistema.
  - RN25. Os campos `email` e `notes` sao opcionais.
  - RN26. Strings vazias em campos opcionais devem ser tratadas como `null`.
- **US10**
  - RN21. Apenas usuarios com perfil `ADMIN` ou `RECEPTIONIST` podem acessar o gerenciamento de pacientes.
- **US11**
  - RN21. Apenas usuarios com perfil `ADMIN` ou `RECEPTIONIST` podem acessar o gerenciamento de pacientes.
  - RN23. O campo `birthDate` deve conter uma data valida.
  - RN24. O documento do paciente deve ser unico no sistema.
  - RN25. Os campos `email` e `notes` sao opcionais.
  - RN26. Strings vazias em campos opcionais devem ser tratadas como `null`.
- **US12**
  - RN21. Apenas usuarios com perfil `ADMIN` ou `RECEPTIONIST` podem acessar o gerenciamento de pacientes.
  - RN27. A exclusao de paciente e logica: o paciente e marcado como inativo.
  - RN28. Paciente inativo nao pode ser usado para registrar nova triagem.
  - RN29. Paciente inativo nao pode receber novo agendamento.

---

## Epico 4 - Gerenciamento de Sintomas

**Relacionado ao:** RF04

**Objetivo:** manter a base de sintomas necessaria para o calculo de prioridade e sugestao de especialidade.

**Dependencias para iniciar:** Epicos 1 e 2.

### User Stories

| ID | User Story | Criterio de Prioridade |
|:--:|-----------|:----------------------:|
| **US13** | Como **administrador da clinica**, eu quero **cadastrar sintomas** para **alimentar a base de triagem do sistema**. | Alta |
| **US14** | Como **administrador da clinica**, eu quero **listar e consultar sintomas cadastrados** para **manter a base de triagem utilizavel e confiavel**. | Alta |
| **US15** | Como **administrador da clinica**, eu quero **editar um sintoma** para **ajustar descricao, gravidade ou especialidade associada**. | Media |
| **US16** | Como **administrador da clinica**, eu quero **excluir ou inativar um sintoma** para **manter a base consistente**. | Baixa |

### Regras de negocio por user story

- **US13**
  - RN30. Apenas usuarios com perfil `ADMIN` podem acessar o gerenciamento de sintomas.
  - RN31. Para criar sintoma, os campos `name`, `severity` e `specialty` sao obrigatorios.
  - RN32. As severidades permitidas para sintoma sao `LOW`, `MEDIUM`, `HIGH` e `CRITICAL`.
  - RN33. Cada sintoma deve estar associado a uma especialidade medica.
  - RN34. A descricao do sintoma e opcional.
- **US14**
  - RN30. Apenas usuarios com perfil `ADMIN` podem acessar o gerenciamento de sintomas.
- **US15**
  - RN30. Apenas usuarios com perfil `ADMIN` podem acessar o gerenciamento de sintomas.
  - RN32. As severidades permitidas para sintoma sao `LOW`, `MEDIUM`, `HIGH` e `CRITICAL`.
  - RN33. Cada sintoma deve estar associado a uma especialidade medica.
  - RN34. A descricao do sintoma e opcional.
- **US16**
  - RN30. Apenas usuarios com perfil `ADMIN` podem acessar o gerenciamento de sintomas.
  - RN35. A exclusao de sintoma e logica: o sintoma e marcado como inativo.
  - RN36. Sintoma inativo nao pode ser utilizado em consulta de especialidade nem no registro de triagem.

---

## Epico 5 - Gerenciamento de Medicos

**Relacionado ao:** RF03

**Objetivo:** disponibilizar medicos aptos para receber encaminhamentos e agendamentos conforme a especialidade necessaria.

**Dependencias para iniciar:** Epicos 1 e 2.

### User Stories

| ID | User Story | Criterio de Prioridade |
|:--:|-----------|:----------------------:|
| **US17** | Como **administrador da clinica**, eu quero **cadastrar um medico** para **disponibiliza-lo para triagem e agendamento**. | Alta |
| **US18** | Como **administrador da clinica**, eu quero **listar e consultar medicos cadastrados** para **manter a base de profissionais disponivel para encaminhamento e agenda**. | Alta |
| **US19** | Como **administrador da clinica**, eu quero **editar um medico** para **atualizar seus dados e especialidade**. | Media |
| **US20** | Como **administrador da clinica**, eu quero **excluir ou inativar um medico** para **retira-lo da disponibilidade da clinica**. | Baixa |

### Regras de negocio por user story

- **US17**
  - RN37. Apenas usuarios com perfil `ADMIN` podem acessar o gerenciamento de medicos.
  - RN38. Para criar medico, os campos `name`, `crm` e `specialty` sao obrigatorios.
  - RN39. O CRM do medico deve ser unico no sistema.
  - RN40. Os campos `phone` e `email` sao opcionais.
- **US18**
  - RN37. Apenas usuarios com perfil `ADMIN` podem acessar o gerenciamento de medicos.
- **US19**
  - RN37. Apenas usuarios com perfil `ADMIN` podem acessar o gerenciamento de medicos.
  - RN39. O CRM do medico deve ser unico no sistema.
  - RN40. Os campos `phone` e `email` sao opcionais.
- **US20**
  - RN37. Apenas usuarios com perfil `ADMIN` podem acessar o gerenciamento de medicos.
  - RN41. A exclusao de medico e logica: o medico e marcado como inativo.
  - RN42. Medico inativo nao pode receber novo agendamento.
  - RN43. A especialidade do medico e usada para validar aderencia ao encaminhamento da triagem quando houver `triageId` no agendamento.

---

## Epico 6 - Triagem e Sugestao de Especialidade

**Relacionado ao:** RF05

**Objetivo:** registrar a triagem do paciente e gerar um encaminhamento inicial orientado por sintomas e nivel de prioridade.

**Dependencias para iniciar:** Epicos 1, 2, 3 e 4.

### User Stories

| ID | User Story | Criterio de Prioridade |
|:--:|-----------|:----------------------:|
| **US21** | Como **atendente da clinica**, eu quero **registrar os sintomas informados por um paciente** para **iniciar a triagem**. | Alta |
| **US22** | Como **atendente da clinica**, eu quero **consultar a especialidade sugerida com base nos sintomas registrados** para **orientar o encaminhamento inicial**. | Alta |
| **US23** | Como **atendente da clinica**, eu quero **visualizar a prioridade calculada da triagem** para **identificar o nivel de urgencia do atendimento**. | Alta |
| **US24** | Como **atendente da clinica**, eu quero **registrar o resultado consolidado da triagem** para **manter historico do encaminhamento realizado**. | Media |

### Regras de negocio por user story

- **US21**
  - RN44. Apenas usuarios com perfil `ADMIN` ou `RECEPTIONIST` podem acessar triagens.
  - RN45. O registro de triagem exige `patientId` e `symptomIds`.
  - RN46. IDs de sintomas duplicados devem ser desconsiderados antes do calculo da triagem.
  - RN47. Nao e permitido registrar triagem para paciente inativo.
  - RN48. Nao e permitido usar sintoma inativo em triagem.
- **US22**
  - RN44. Apenas usuarios com perfil `ADMIN` ou `RECEPTIONIST` podem acessar triagens.
  - RN49. A consulta de especialidade exige o envio de `symptomIds` em array nao vazio.
  - RN50. A especialidade sugerida e calculada pela soma dos pesos de severidade por especialidade.
  - RN51. Os pesos de severidade usados no calculo sao: `LOW=1`, `MEDIUM=2`, `HIGH=3` e `CRITICAL=4`.
  - RN52. Em empate entre especialidades com a mesma pontuacao, o desempate deve ser feito em ordem alfabetica pelo nome da especialidade.
- **US23**
  - RN44. Apenas usuarios com perfil `ADMIN` ou `RECEPTIONIST` podem acessar triagens.
  - RN53. A prioridade da triagem corresponde a maior severidade entre os sintomas informados.
  - RN51. Os pesos de severidade usados no calculo sao: `LOW=1`, `MEDIUM=2`, `HIGH=3` e `CRITICAL=4`.
- **US24**
  - RN44. Apenas usuarios com perfil `ADMIN` ou `RECEPTIONIST` podem acessar triagens.
  - RN54. O resultado da triagem deve armazenar a especialidade sugerida, a prioridade, os sintomas considerados e o usuario responsavel pelo registro.

---

## Epico 7 - Agendamento de Consulta Medica

**Relacionado ao:** RF06

**Objetivo:** dar continuidade ao atendimento por meio de um agendamento aderente ao resultado da triagem e a disponibilidade medica.

**Dependencias para iniciar:** Epicos 1, 2, 3, 5 e 6.

### User Stories

| ID | User Story | Criterio de Prioridade |
|:--:|-----------|:----------------------:|
| **US25** | Como **atendente da clinica**, eu quero **agendar uma consulta para o paciente** para **dar continuidade ao atendimento apos a triagem**. | Alta |
| **US26** | Como **atendente da clinica**, eu quero **selecionar um medico compativel com a especialidade sugerida** para **garantir aderencia ao encaminhamento**. | Alta |
| **US27** | Como **atendente da clinica**, eu quero **validar conflito de horarios no agendamento** para **evitar consultas duplicadas ou sobrepostas**. | Alta |
| **US28** | Como **atendente da clinica**, eu quero **consultar os agendamentos realizados** para **acompanhar a agenda de atendimento**. | Media |

### Regras de negocio por user story

- **US25**
  - RN55. Apenas usuarios com perfil `ADMIN` ou `RECEPTIONIST` podem acessar agendamentos.
  - RN56. Para criar agendamento, os campos `patientId`, `doctorId` e `scheduledAt` sao obrigatorios.
  - RN57. O campo `scheduledAt` deve conter uma data valida.
  - RN58. A data e hora do agendamento devem ser normalizadas para formato ISO antes da comparacao de conflito.
  - RN59. Nao e permitido agendar consulta para paciente inativo.
  - RN60. Nao e permitido agendar consulta com medico inativo.
  - RN61. O campo `triageId` e opcional no agendamento.
  - RN62. Todo novo agendamento deve ser criado com status inicial `SCHEDULED`.
  - RN63. O agendamento deve registrar o usuario responsavel pela criacao.
- **US26**
  - RN61. O campo `triageId` e opcional no agendamento.
  - RN64. Quando informado, o `triageId` deve pertencer ao mesmo paciente do agendamento.
  - RN65. Quando informado, o `triageId` exige que a especialidade sugerida na triagem seja igual a especialidade do medico.
- **US27**
  - RN58. A data e hora do agendamento devem ser normalizadas para formato ISO antes da comparacao de conflito.
  - RN66. Nao e permitido criar dois agendamentos com status `SCHEDULED` para o mesmo medico no mesmo horario.
- **US28**
  - RN55. Apenas usuarios com perfil `ADMIN` ou `RECEPTIONIST` podem acessar agendamentos.
