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
| **US01** | Como **administrador da clinica**, eu quero **cadastrar um usuario da clinica** para **conceder acesso ao sistema**. | 🔴 Alta |
| **US02** | Como **administrador da clinica**, eu quero **editar um usuario da clinica** para **manter seus dados e perfil atualizados**. | 🟡 Media |
| **US03** | Como **administrador da clinica**, eu quero **excluir ou inativar um usuario da clinica** para **remover acessos indevidos**. | 🟡 Media |
| **US04** | Como **usuario da clinica**, eu quero **fazer login no sistema** para **acessar as funcionalidades permitidas ao meu perfil**. | 🔴 Alta |

---

## Epico 2 - Gerenciamento de Pacientes

**Relacionado ao:** [RF02]

### User Stories

| ID | User Story | Criterio de Prioridade |
|:--:|-----------|:----------------------:|
| **US05** | Como **atendente da clinica**, eu quero **cadastrar um paciente** para **registrar seus dados no sistema**. | 🔴 Alta |
| **US06** | Como **atendente da clinica**, eu quero **listar e consultar pacientes cadastrados** para **localizar rapidamente um paciente no momento da triagem**. | 🔴 Alta |
| **US07** | Como **atendente da clinica**, eu quero **editar um paciente** para **corrigir ou atualizar informacoes cadastrais**. | 🟡 Media |
| **US08** | Como **atendente da clinica**, eu quero **excluir ou inativar um paciente** para **manter a base organizada**. | 🟢 Baixa |

---

## Epico 3 - Gerenciamento de Medicos

**Relacionado ao:** [RF03]

### User Stories

| ID | User Story | Criterio de Prioridade |
|:--:|-----------|:----------------------:|
| **US09** | Como **administrador da clinica**, eu quero **cadastrar um medico** para **disponibiliza-lo para triagem e agendamento**. | 🔴 Alta |
| **US10** | Como **usuario da clinica**, eu quero **listar e consultar medicos cadastrados** para **selecionar profissionais compativeis com a especialidade necessaria**. | 🔴 Alta |
| **US11** | Como **administrador da clinica**, eu quero **editar um medico** para **atualizar seus dados e especialidade**. | 🟡 Media |
| **US12** | Como **administrador da clinica**, eu quero **excluir ou inativar um medico** para **retira-lo da disponibilidade da clinica**. | 🟢 Baixa |

---

## Epico 4 - Gerenciamento de Sintomas

**Relacionado ao:** [RF04]

### User Stories

| ID | User Story | Criterio de Prioridade |
|:--:|-----------|:----------------------:|
| **US13** | Como **administrador da clinica**, eu quero **cadastrar sintomas** para **alimentar a base de triagem do sistema**. | 🔴 Alta |
| **US14** | Como **usuario da clinica**, eu quero **listar e consultar sintomas cadastrados** para **selecionar sintomas durante a triagem**. | 🔴 Alta |
| **US15** | Como **administrador da clinica**, eu quero **editar um sintoma** para **ajustar descricao, gravidade ou especialidade associada**. | 🟡 Media |
| **US16** | Como **administrador da clinica**, eu quero **excluir ou inativar um sintoma** para **manter a base consistente**. | 🟢 Baixa |

---

## Epico 5 - Triagem e Sugestao de Especialidade

**Relacionado ao:** [RF05]

### User Stories

| ID | User Story | Criterio de Prioridade |
|:--:|-----------|:----------------------:|
| **US17** | Como **atendente da clinica**, eu quero **registrar os sintomas informados por um paciente** para **iniciar a triagem**. | 🔴 Alta |
| **US18** | Como **atendente da clinica**, eu quero **consultar a especialidade sugerida com base nos sintomas** para **orientar o encaminhamento inicial**. | 🔴 Alta |
| **US19** | Como **atendente da clinica**, eu quero **visualizar a prioridade da triagem** para **identificar o nivel de urgencia do atendimento**. | 🔴 Alta |
| **US20** | Como **usuario da clinica**, eu quero **registrar o resultado da triagem** para **manter historico do encaminhamento realizado**. | 🟡 Media |

---

## Epico 6 - Agendamento de Consulta Medica

**Relacionado ao:** [RF06]

### User Stories

| ID | User Story | Criterio de Prioridade |
|:--:|-----------|:----------------------:|
| **US21** | Como **atendente da clinica**, eu quero **agendar uma consulta para o paciente** para **dar continuidade ao atendimento apos a triagem**. | 🔴 Alta |
| **US22** | Como **atendente da clinica**, eu quero **selecionar um medico compativel com a especialidade sugerida** para **garantir aderencia ao encaminhamento**. | 🔴 Alta |
| **US23** | Como **atendente da clinica**, eu quero **validar conflito de horarios no agendamento** para **evitar consultas duplicadas ou sobrepostas**. | 🔴 Alta |
| **US24** | Como **atendente da clinica**, eu quero **consultar os agendamentos realizados** para **acompanhar a agenda de atendimento**. | 🟡 Media |

---

## Epico 7 - Base Tecnica da API REST

**Relacionado ao:** [RF07]

### User Stories

| ID | User Story | Criterio de Prioridade |
|:--:|-----------|:----------------------:|
| **US25** | Como **desenvolvedor**, eu quero **estruturar a API em padrao REST** para **garantir consistencia entre recursos e endpoints**. | 🔴 Alta |
| **US26** | Como **desenvolvedor**, eu quero **armazenar os dados em memoria no MVP** para **acelerar a implementacao inicial**. | 🔴 Alta |
| **US27** | Como **desenvolvedor**, eu quero **padronizar respostas e erros da API** para **facilitar integracao e testes**. | 🔴 Alta |
| **US28** | Como **desenvolvedor**, eu quero **aplicar validacoes de entrada nos endpoints** para **proteger a API contra dados inconsistentes**. | 🔴 Alta |
