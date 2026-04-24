# Epicos e User Stories

## Contexto

Com base nos requisitos funcionais identificados para o Assistente de Triagem Medica, foram organizados 7 epicos principais. Cada epico foi desdobrado em user stories no formato padrao de Scrum/Agile, priorizadas de acordo com a relevancia para o MVP da API REST com persistencia em memoria.

Os requisitos funcionais considerados nesta etapa sao:

- RF01 - Gerenciamento de usuarios da clinica
- RF02 - Gerenciamento de pacientes
- RF03 - Gerenciamento de medicos
- RF04 - Gerenciamento de sintomas
- RF05 - Triagem e sugestao de especialidade
- RF06 - Agendamento de consulta medica
- RF07 - Base tecnica da API REST

---

## Epico 1 - Gerenciamento de Usuarios da Clinica

**Relacionado ao:** [RF01]

### User Stories

| ID | User Story | Criterio de Prioridade |
|:--:|-----------|:----------------------:|
| **US01** | Como **administrador da clinica**, eu quero **cadastrar um usuario da clinica** para **conceder acesso ao sistema**. | Alta |
| **US02** | Como **administrador da clinica**, eu quero **editar um usuario da clinica** para **manter seus dados e perfil atualizados**. | Media |
| **US03** | Como **administrador da clinica**, eu quero **excluir ou inativar um usuario da clinica** para **remover acessos indevidos**. | Media |
| **US04** | Como **usuario da clinica**, eu quero **fazer login no sistema** para **acessar as funcionalidades permitidas ao meu perfil**. | Alta |

### Regras de negocio por user story

- **US01**
  - RN01. Apenas usuarios com perfil `ADMIN` podem acessar o gerenciamento de usuarios.
  - RN02. Os perfis permitidos para usuario da clinica sao apenas `ADMIN`, `RECEPTIONIST` e `DOCTOR`.
  - RN03. Para criar usuario, os campos `name`, `email`, `password` e `role` sao obrigatorios.
  - RN04. O e-mail do usuario deve ser unico no sistema.
  - RN05. O e-mail deve ser normalizado para minusculas antes da validacao e persistencia.
  - RN06. A senha nao e armazenada em texto puro e deve ser persistida com hash.
- **US02**
  - RN01. Apenas usuarios com perfil `ADMIN` podem acessar o gerenciamento de usuarios.
  - RN02. Os perfis permitidos para usuario da clinica sao apenas `ADMIN`, `RECEPTIONIST` e `DOCTOR`.
  - RN04. O e-mail do usuario deve ser unico no sistema.
  - RN05. O e-mail deve ser normalizado para minusculas antes da validacao e persistencia.
  - RN06. A senha nao e armazenada em texto puro e deve ser persistida com hash.
- **US03**
  - RN01. Apenas usuarios com perfil `ADMIN` podem acessar o gerenciamento de usuarios.
  - RN07. A exclusao de usuario e logica: o usuario e marcado como inativo, sem remocao fisica do registro.
- **US04**
  - RN08. Usuario inativo nao pode autenticar no sistema.
  - RN09. Login exige `email` e `password` validos.

---

## Epico 2 - Gerenciamento de Pacientes

**Relacionado ao:** [RF02]

### User Stories

| ID | User Story | Criterio de Prioridade |
|:--:|-----------|:----------------------:|
| **US05** | Como **atendente da clinica**, eu quero **cadastrar um paciente** para **registrar seus dados no sistema**. | Alta |
| **US06** | Como **atendente da clinica**, eu quero **listar e consultar pacientes cadastrados** para **localizar rapidamente um paciente no momento da triagem**. | Alta |
| **US07** | Como **atendente da clinica**, eu quero **editar um paciente** para **corrigir ou atualizar informacoes cadastrais**. | Media |
| **US08** | Como **atendente da clinica**, eu quero **excluir ou inativar um paciente** para **manter a base organizada**. | Baixa |

### Regras de negocio por user story

- **US05**
  - RN10. Apenas usuarios com perfil `ADMIN` ou `RECEPTIONIST` podem acessar o gerenciamento de pacientes.
  - RN11. Para criar paciente, os campos `name`, `document`, `birthDate` e `phone` sao obrigatorios.
  - RN12. O campo `birthDate` deve conter uma data valida.
  - RN13. O documento do paciente deve ser unico no sistema.
  - RN14. Os campos `email` e `notes` sao opcionais.
  - RN15. Strings vazias em campos opcionais devem ser tratadas como `null`.
- **US06**
  - RN10. Apenas usuarios com perfil `ADMIN` ou `RECEPTIONIST` podem acessar o gerenciamento de pacientes.
- **US07**
  - RN10. Apenas usuarios com perfil `ADMIN` ou `RECEPTIONIST` podem acessar o gerenciamento de pacientes.
  - RN12. O campo `birthDate` deve conter uma data valida.
  - RN13. O documento do paciente deve ser unico no sistema.
  - RN14. Os campos `email` e `notes` sao opcionais.
  - RN15. Strings vazias em campos opcionais devem ser tratadas como `null`.
- **US08**
  - RN10. Apenas usuarios com perfil `ADMIN` ou `RECEPTIONIST` podem acessar o gerenciamento de pacientes.
  - RN16. A exclusao de paciente e logica: o paciente e marcado como inativo.
  - RN17. Paciente inativo nao pode ser usado para registrar nova triagem.
  - RN18. Paciente inativo nao pode receber novo agendamento.

---

## Epico 3 - Gerenciamento de Medicos

**Relacionado ao:** [RF03]

### User Stories

| ID | User Story | Criterio de Prioridade |
|:--:|-----------|:----------------------:|
| **US09** | Como **administrador da clinica**, eu quero **cadastrar um medico** para **disponibiliza-lo para triagem e agendamento**. | Alta |
| **US10** | Como **usuario da clinica**, eu quero **listar e consultar medicos cadastrados** para **selecionar profissionais compativeis com a especialidade necessaria**. | Alta |
| **US11** | Como **administrador da clinica**, eu quero **editar um medico** para **atualizar seus dados e especialidade**. | Media |
| **US12** | Como **administrador da clinica**, eu quero **excluir ou inativar um medico** para **retira-lo da disponibilidade da clinica**. | Baixa |

### Regras de negocio por user story

- **US09**
  - RN19. Apenas usuarios com perfil `ADMIN` podem acessar o gerenciamento de medicos.
  - RN20. Para criar medico, os campos `name`, `crm` e `specialty` sao obrigatorios.
  - RN21. O CRM do medico deve ser unico no sistema.
  - RN22. Os campos `phone` e `email` sao opcionais.
- **US10**
  - RN19. Apenas usuarios com perfil `ADMIN` podem acessar o gerenciamento de medicos.
- **US11**
  - RN19. Apenas usuarios com perfil `ADMIN` podem acessar o gerenciamento de medicos.
  - RN21. O CRM do medico deve ser unico no sistema.
  - RN22. Os campos `phone` e `email` sao opcionais.
- **US12**
  - RN19. Apenas usuarios com perfil `ADMIN` podem acessar o gerenciamento de medicos.
  - RN23. A exclusao de medico e logica: o medico e marcado como inativo.
  - RN24. Medico inativo nao pode receber novo agendamento.
  - RN25. A especialidade do medico e usada para validar aderencia ao encaminhamento da triagem quando houver `triageId` no agendamento.

---

## Epico 4 - Gerenciamento de Sintomas

**Relacionado ao:** [RF04]

### User Stories

| ID | User Story | Criterio de Prioridade |
|:--:|-----------|:----------------------:|
| **US13** | Como **administrador da clinica**, eu quero **cadastrar sintomas** para **alimentar a base de triagem do sistema**. | Alta |
| **US14** | Como **usuario da clinica**, eu quero **listar e consultar sintomas cadastrados** para **selecionar sintomas durante a triagem**. | Alta |
| **US15** | Como **administrador da clinica**, eu quero **editar um sintoma** para **ajustar descricao, gravidade ou especialidade associada**. | Media |
| **US16** | Como **administrador da clinica**, eu quero **excluir ou inativar um sintoma** para **manter a base consistente**. | Baixa |

### Regras de negocio por user story

- **US13**
  - RN26. Apenas usuarios com perfil `ADMIN` podem acessar o gerenciamento de sintomas.
  - RN27. Para criar sintoma, os campos `name`, `severity` e `specialty` sao obrigatorios.
  - RN28. As severidades permitidas para sintoma sao `LOW`, `MEDIUM`, `HIGH` e `CRITICAL`.
  - RN29. Cada sintoma deve estar associado a uma especialidade medica.
  - RN30. A descricao do sintoma e opcional.
- **US14**
  - RN26. Apenas usuarios com perfil `ADMIN` podem acessar o gerenciamento de sintomas.
- **US15**
  - RN26. Apenas usuarios com perfil `ADMIN` podem acessar o gerenciamento de sintomas.
  - RN28. As severidades permitidas para sintoma sao `LOW`, `MEDIUM`, `HIGH` e `CRITICAL`.
  - RN29. Cada sintoma deve estar associado a uma especialidade medica.
  - RN30. A descricao do sintoma e opcional.
- **US16**
  - RN26. Apenas usuarios com perfil `ADMIN` podem acessar o gerenciamento de sintomas.
  - RN31. A exclusao de sintoma e logica: o sintoma e marcado como inativo.
  - RN32. Sintoma inativo nao pode ser utilizado em consulta de especialidade nem no registro de triagem.

---

## Epico 5 - Triagem e Sugestao de Especialidade

**Relacionado ao:** [RF05]

### User Stories

| ID | User Story | Criterio de Prioridade |
|:--:|-----------|:----------------------:|
| **US17** | Como **atendente da clinica**, eu quero **registrar os sintomas informados por um paciente** para **iniciar a triagem**. | Alta |
| **US18** | Como **atendente da clinica**, eu quero **consultar a especialidade sugerida com base nos sintomas** para **orientar o encaminhamento inicial**. | Alta |
| **US19** | Como **atendente da clinica**, eu quero **visualizar a prioridade da triagem** para **identificar o nivel de urgencia do atendimento**. | Alta |
| **US20** | Como **usuario da clinica**, eu quero **registrar o resultado da triagem** para **manter historico do encaminhamento realizado**. | Media |

### Regras de negocio por user story

- **US17**
  - RN33. Apenas usuarios com perfil `ADMIN` ou `RECEPTIONIST` podem acessar triagens.
  - RN35. O registro de triagem exige `patientId` e `symptomIds`.
  - RN36. IDs de sintomas duplicados devem ser desconsiderados antes do calculo da triagem.
  - RN41. Nao e permitido registrar triagem para paciente inativo.
  - RN42. Nao e permitido usar sintoma inativo em triagem.
- **US18**
  - RN33. Apenas usuarios com perfil `ADMIN` ou `RECEPTIONIST` podem acessar triagens.
  - RN34. A consulta de especialidade exige o envio de `symptomIds` em array nao vazio.
  - RN38. A especialidade sugerida e calculada pela soma dos pesos de severidade por especialidade.
  - RN39. Os pesos de severidade usados no calculo sao: `LOW=1`, `MEDIUM=2`, `HIGH=3` e `CRITICAL=4`.
  - RN40. Em empate entre especialidades com a mesma pontuacao, o desempate deve ser feito em ordem alfabetica pelo nome da especialidade.
- **US19**
  - RN33. Apenas usuarios com perfil `ADMIN` ou `RECEPTIONIST` podem acessar triagens.
  - RN37. A prioridade da triagem corresponde a maior severidade entre os sintomas informados.
  - RN39. Os pesos de severidade usados no calculo sao: `LOW=1`, `MEDIUM=2`, `HIGH=3` e `CRITICAL=4`.
- **US20**
  - RN33. Apenas usuarios com perfil `ADMIN` ou `RECEPTIONIST` podem acessar triagens.
  - RN43. O resultado da triagem deve armazenar a especialidade sugerida, a prioridade, os sintomas considerados e o usuario responsavel pelo registro.

---

## Epico 6 - Agendamento de Consulta Medica

**Relacionado ao:** [RF06]

### User Stories

| ID | User Story | Criterio de Prioridade |
|:--:|-----------|:----------------------:|
| **US21** | Como **atendente da clinica**, eu quero **agendar uma consulta para o paciente** para **dar continuidade ao atendimento apos a triagem**. | Alta |
| **US22** | Como **atendente da clinica**, eu quero **selecionar um medico compativel com a especialidade sugerida** para **garantir aderencia ao encaminhamento**. | Alta |
| **US23** | Como **atendente da clinica**, eu quero **validar conflito de horarios no agendamento** para **evitar consultas duplicadas ou sobrepostas**. | Alta |
| **US24** | Como **atendente da clinica**, eu quero **consultar os agendamentos realizados** para **acompanhar a agenda de atendimento**. | Media |

### Regras de negocio por user story

- **US21**
  - RN44. Apenas usuarios com perfil `ADMIN` ou `RECEPTIONIST` podem acessar agendamentos.
  - RN45. Para criar agendamento, os campos `patientId`, `doctorId` e `scheduledAt` sao obrigatorios.
  - RN46. O campo `scheduledAt` deve conter uma data valida.
  - RN47. A data e hora do agendamento devem ser normalizadas para formato ISO antes da comparacao de conflito.
  - RN48. Nao e permitido agendar consulta para paciente inativo.
  - RN49. Nao e permitido agendar consulta com medico inativo.
  - RN50. O campo `triageId` e opcional no agendamento.
  - RN54. Todo novo agendamento deve ser criado com status inicial `SCHEDULED`.
  - RN55. O agendamento deve registrar o usuario responsavel pela criacao.
- **US22**
  - RN50. O campo `triageId` e opcional no agendamento.
  - RN51. Quando informado, o `triageId` deve pertencer ao mesmo paciente do agendamento.
  - RN52. Quando informado, o `triageId` exige que a especialidade sugerida na triagem seja igual a especialidade do medico.
- **US23**
  - RN47. A data e hora do agendamento devem ser normalizadas para formato ISO antes da comparacao de conflito.
  - RN53. Nao e permitido criar dois agendamentos com status `SCHEDULED` para o mesmo medico no mesmo horario.
- **US24**
  - RN44. Apenas usuarios com perfil `ADMIN` ou `RECEPTIONIST` podem acessar agendamentos.

---

## Epico 7 - Base Tecnica da API REST

**Relacionado ao:** [RF07]

### User Stories

| ID | User Story | Criterio de Prioridade |
|:--:|-----------|:----------------------:|
| **US25** | Como **desenvolvedor**, eu quero **estruturar a API em padrao REST** para **garantir consistencia entre recursos e endpoints**. | Alta |
| **US26** | Como **desenvolvedor**, eu quero **armazenar os dados em memoria no MVP** para **acelerar a implementacao inicial**. | Alta |
| **US27** | Como **desenvolvedor**, eu quero **padronizar respostas e erros da API** para **facilitar integracao e testes**. | Alta |
| **US28** | Como **desenvolvedor**, eu quero **aplicar validacoes de entrada nos endpoints** para **proteger a API contra dados inconsistentes**. | Alta |

### Regras de negocio por user story

- **US25**
  - RN56. A API deve expor rotas protegidas por autenticacao JWT, exceto login, health check e documentacao.
  - RN57. Requisicoes autenticadas devem enviar token no formato `Bearer`.
  - RN65. O sistema deve manter documentacao OpenAPI/Swagger publicada junto com a API.
- **US26**
  - RN64. O armazenamento do MVP deve ser em memoria, com geracao sequencial de identificadores por colecao.
- **US27**
  - RN58. Tokens invalidos, expirados ou associados a usuario inexistente ou inativo devem ser rejeitados.
  - RN65. O sistema deve manter documentacao OpenAPI/Swagger publicada junto com a API.
- **US28**
  - RN59. Cada endpoint aceita apenas os campos explicitamente permitidos para a operacao.
  - RN60. Campos obrigatorios ausentes, nulos ou vazios devem gerar erro de validacao.
  - RN61. Campos enumerados fora dos valores aceitos devem gerar erro de validacao.
  - RN62. Campos que exigem array devem receber array nao vazio.
  - RN63. Campos de data devem conter valores validos.
