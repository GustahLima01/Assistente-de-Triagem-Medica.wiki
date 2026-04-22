# Contexto

## Visao do produto

O Assistente de Triagem Medica e uma aplicacao voltada para apoiar o fluxo inicial de atendimento de uma clinica, ajudando a registrar pacientes, consolidar sintomas informados, sugerir a especialidade medica mais adequada e permitir o agendamento da consulta.

O produto nao tem como objetivo realizar diagnostico medico. Seu papel e apoiar a triagem operacional e o encaminhamento inicial com base em regras de negocio predefinidas.

## Objetivo inicial

Construir uma API REST com armazenamento em banco de dados em memoria para validar o fluxo principal da aplicacao e acelerar o desenvolvimento do MVP.

## Fluxo principal do MVP

1. Um usuario autenticado da clinica acessa o sistema.
2. O usuario cadastra ou localiza um paciente.
3. O usuario registra os sintomas informados.
4. O sistema sugere a especialidade medica com base nos sintomas cadastrados.
5. O usuario agenda uma consulta com um medico compativel com a especialidade sugerida.

## Perfis considerados

- Administrador da clinica
- Atendente ou recepcionista
- Medico

## Escopo funcional inicial

- Cadastro, edicao e exclusao de usuarios da clinica
- Login de usuarios da clinica
- Cadastro, edicao e exclusao de pacientes
- Cadastro, edicao e exclusao de medicos
- Cadastro, edicao e exclusao de sintomas
- Consulta de especialidade medica com base nos sintomas informados
- Agendamento de consulta medica

## Melhorias propostas pelo PO senior

- Separar claramente cadastro administrativo de triagem clinica
- Tratar triagem como jornada principal do produto, e nao apenas como CRUD
- Diferenciar perfis de acesso e permissoes por tipo de usuario
- Estruturar os sintomas com gravidade e especialidades associadas
- Registrar a triagem como uma entidade propria
- Retornar sugestao de especialidade com nivel de prioridade
- Garantir validacao de disponibilidade no agendamento
- Manter historico minimo de triagens e agendamentos

## Premissas tecnicas do MVP

- API em padrao REST
- Persistencia em memoria
- Validacoes de entrada em todos os endpoints
- Padronizacao de respostas e erros
- Sem integracao externa nesta primeira fase

## Riscos e cuidados

- O sistema nao deve ser comunicado como ferramenta de diagnostico
- Exclusao fisica pode comprometer historico e rastreabilidade
- Banco em memoria atende ao MVP, mas nao a um ambiente produtivo
- Dados sensiveis exigem cuidado com autenticacao, autorizacao e auditoria
