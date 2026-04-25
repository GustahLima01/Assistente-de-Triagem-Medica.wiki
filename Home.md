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

## Objetivo da Wiki

Organizar a visao do produto, o fluxo principal e o backlog priorizado para a construcao evolutiva do MVP.
