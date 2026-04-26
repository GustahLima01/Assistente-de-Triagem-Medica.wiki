# Assistente de Triagem Medica

> API REST para apoiar o fluxo inicial de triagem de uma clinica, organizando cadastro, triagem e encaminhamento com mais consistencia operacional.

## Visao Geral

O Assistente de Triagem Medica foi concebido para apoiar o atendimento inicial de uma clinica sem substituir avaliacao medica. O foco do produto e registrar pacientes, consolidar sintomas, sugerir a especialidade mais adequada e permitir o agendamento da consulta com rastreabilidade do processo.

## Jornada Principal

1. Um usuario autenticado acessa o sistema.
2. O paciente e localizado ou cadastrado.
3. Os sintomas informados sao registrados.
4. O sistema calcula a especialidade sugerida e a prioridade da triagem.
5. A consulta e agendada com um medico compativel.

## Portfolio do Produto

| Frente | Objetivo | Valor entregue |
|---|---|---|
| Acesso e seguranca | Controlar autenticacao e permissao por perfil | Garante uso seguro e coerente do sistema |
| Cadastro operacional | Manter usuarios, pacientes, medicos e sintomas | Sustenta o fluxo da triagem com dados confiaveis |
| Triagem assistida | Sugerir especialidade e prioridade com base nos sintomas | Apoia o encaminhamento inicial |
| Agendamento | Conectar triagem e disponibilidade medica | Da continuidade ao atendimento |

## Mapa da Wiki

- [Requisitos](Requisitos)
  - [Requisitos Funcionais](Requisitos-Funcionais)
  - [Requisitos Nao Funcionais](Requisitos-Nao-Funcionais)
- [Epicos e User Stories](Epicos-e-User-Stories)
- [Casos de Teste](Casos-de-Teste)
  - [Epico 1: Base Tecnica da API REST](Casos-de-Teste#epico-1---base-tecnica-da-api-rest)
    - [US01 - Estruturar a API em padrao REST](US01-Casos-de-Teste)
    - [US02 - Armazenar os dados em memoria no MVP](US02-Casos-de-Teste)
    - [US03 - Padronizar respostas e erros da API](US03-Casos-de-Teste)
    - [US04 - Aplicar validacoes de entrada nos endpoints](US04-Casos-de-Teste)
  - [Epico 2: Gerenciamento de Usuarios da Clinica](Casos-de-Teste#epico-2---gerenciamento-de-usuarios-da-clinica)
    - [US05 - Cadastrar um usuario da clinica](US05-Casos-de-Teste)
    - [US06 - Fazer login no sistema](US06-Casos-de-Teste)
    - [US07 - Editar um usuario da clinica](US07-Casos-de-Teste)
    - [US08 - Excluir ou inativar um usuario da clinica](US08-Casos-de-Teste)
  - [Epico 3: Gerenciamento de Pacientes](Casos-de-Teste#epico-3---gerenciamento-de-pacientes)
    - [US09 - Cadastrar um paciente](US09-Casos-de-Teste)
    - [US10 - Listar e consultar pacientes cadastrados](US10-Casos-de-Teste)
    - [US11 - Editar um paciente](US11-Casos-de-Teste)
    - [US12 - Excluir ou inativar um paciente](US12-Casos-de-Teste)
  - [Epico 4: Gerenciamento de Sintomas](Casos-de-Teste#epico-4---gerenciamento-de-sintomas)
    - [US13 - Cadastrar sintomas](US13-Casos-de-Teste)
    - [US14 - Listar e consultar sintomas cadastrados](US14-Casos-de-Teste)
    - [US15 - Editar um sintoma](US15-Casos-de-Teste)
    - [US16 - Excluir ou inativar um sintoma](US16-Casos-de-Teste)
  - [Epico 5: Gerenciamento de Medicos](Casos-de-Teste#epico-5---gerenciamento-de-medicos)
    - [US17 - Cadastrar um medico](US17-Casos-de-Teste)
    - [US18 - Listar e consultar medicos cadastrados](US18-Casos-de-Teste)
    - [US19 - Editar um medico](US19-Casos-de-Teste)
    - [US20 - Excluir ou inativar um medico](US20-Casos-de-Teste)
  - [Epico 6: Triagem e Sugestao de Especialidade](Casos-de-Teste#epico-6---triagem-e-sugestao-de-especialidade)
    - [US21 - Registrar os sintomas informados por um paciente](US21-Casos-de-Teste)
    - [US22 - Consultar a especialidade sugerida](US22-Casos-de-Teste)
    - [US23 - Visualizar a prioridade calculada da triagem](US23-Casos-de-Teste)
    - [US24 - Registrar o resultado consolidado da triagem](US24-Casos-de-Teste)
  - [Epico 7: Agendamento de Consulta Medica](Casos-de-Teste#epico-7---agendamento-de-consulta-medica)
    - [US25 - Agendar uma consulta para o paciente](US25-Casos-de-Teste)
    - [US26 - Selecionar um medico compativel com a especialidade sugerida](US26-Casos-de-Teste)
    - [US27 - Validar conflito de horarios no agendamento](US27-Casos-de-Teste)
    - [US28 - Consultar os agendamentos realizados](US28-Casos-de-Teste)

## Objetivo da Wiki

Organizar a visao do produto, o fluxo principal e o backlog priorizado para a construcao evolutiva do MVP.
