# Features e USs

## Feature 1 - Autenticacao e gestao de usuarios da clinica

### Objetivo

Permitir que usuarios autorizados da clinica acessem a plataforma e tenham seus cadastros administrados.

### User Stories

- Como administrador da clinica, quero cadastrar um usuario da clinica para conceder acesso ao sistema.
- Como administrador da clinica, quero editar os dados de um usuario da clinica para manter o cadastro atualizado.
- Como administrador da clinica, quero excluir ou inativar um usuario da clinica para remover acessos indevidos.
- Como usuario da clinica, quero realizar login com minhas credenciais para acessar as funcionalidades permitidas ao meu perfil.

### Criterios de aceite de alto nivel

- O sistema deve permitir cadastrar usuario com dados obrigatorios validados.
- O sistema deve impedir login com credenciais invalidas.
- O sistema deve retornar sucesso ou erro com mensagens padronizadas.

## Feature 2 - Gestao de pacientes

### Objetivo

Permitir o cadastro e a manutencao dos dados basicos dos pacientes atendidos pela clinica.

### User Stories

- Como atendente da clinica, quero cadastrar um paciente para registrar seus dados no sistema.
- Como atendente da clinica, quero editar os dados de um paciente para corrigir ou atualizar informacoes cadastrais.
- Como atendente da clinica, quero excluir ou inativar um paciente para manter a base organizada.

### Criterios de aceite de alto nivel

- O sistema deve permitir cadastrar paciente com os campos obrigatorios.
- O sistema deve permitir atualizar apenas registros existentes.
- O sistema deve sinalizar quando o paciente informado nao for encontrado.

## Feature 3 - Gestao de medicos

### Objetivo

Permitir o cadastro e a manutencao dos medicos disponiveis para atendimento.

### User Stories

- Como administrador da clinica, quero cadastrar um medico para disponibiliza-lo para encaminhamento e agendamento.
- Como administrador da clinica, quero editar os dados de um medico para manter especialidade e informacoes atualizadas.
- Como administrador da clinica, quero excluir ou inativar um medico para retirar sua disponibilidade do sistema.

### Criterios de aceite de alto nivel

- O sistema deve permitir registrar medico com dados obrigatorios e especialidade associada.
- O sistema deve permitir alterar os dados de medicos ja cadastrados.
- O sistema deve impedir operacoes sobre medico inexistente.

## Feature 4 - Catalogo de sintomas

### Objetivo

Permitir o cadastro e a manutencao dos sintomas que servirao de base para a triagem e sugestao de especialidade.

### User Stories

- Como administrador da clinica, quero cadastrar sintomas para alimentar a base de triagem do sistema.
- Como administrador da clinica, quero editar um sintoma para ajustar sua descricao, gravidade ou especialidade associada.
- Como administrador da clinica, quero excluir ou inativar um sintoma para manter a base consistente.

### Criterios de aceite de alto nivel

- O sistema deve permitir registrar sintomas com nome e informacoes obrigatorias.
- O sistema deve permitir vincular sintomas a uma ou mais especialidades.
- O sistema deve informar erro ao editar ou excluir sintoma inexistente.

## Feature 5 - Triagem e sugestao de especialidade

### Objetivo

Permitir registrar sintomas de um paciente e obter uma sugestao de especialidade medica para encaminhamento.

### User Stories

- Como atendente da clinica, quero registrar os sintomas informados por um paciente para iniciar a triagem.
- Como atendente da clinica, quero consultar a especialidade medica sugerida com base nos sintomas registrados para orientar o encaminhamento.
- Como atendente da clinica, quero visualizar o nivel de prioridade da triagem para decidir a urgencia do atendimento.

### Criterios de aceite de alto nivel

- O sistema deve receber uma lista de sintomas validos para um paciente existente.
- O sistema deve retornar ao menos uma especialidade sugerida com base nas regras cadastradas.
- O sistema deve retornar uma classificacao de prioridade quando aplicavel.

## Feature 6 - Agendamento de consulta medica

### Objetivo

Permitir agendar uma consulta para o paciente com base na especialidade sugerida e na disponibilidade do medico.

### User Stories

- Como atendente da clinica, quero agendar uma consulta medica para um paciente apos a triagem.
- Como atendente da clinica, quero selecionar um medico compativel com a especialidade sugerida para garantir aderencia ao encaminhamento.
- Como atendente da clinica, quero impedir conflitos de horario para nao gerar agendamentos duplicados.

### Criterios de aceite de alto nivel

- O sistema deve permitir criar agendamento para paciente e medico existentes.
- O sistema deve validar indisponibilidade e conflito de horario antes de confirmar o agendamento.
- O sistema deve retornar os dados do agendamento criado com identificador unico.

## Feature 7 - Base tecnica da API REST

### Objetivo

Garantir uma base tecnica consistente para o MVP, com padronizacao dos endpoints e armazenamento em memoria.

### User Stories

- Como desenvolvedor, quero estruturar endpoints REST padronizados para facilitar manutencao e consumo da API.
- Como desenvolvedor, quero armazenar os dados em memoria no MVP para acelerar a implementacao inicial.
- Como desenvolvedor, quero respostas e erros padronizados para simplificar integracao e testes.

### Criterios de aceite de alto nivel

- A API deve expor rotas REST coerentes com os recursos do dominio.
- O sistema deve manter dados em memoria durante a execucao da aplicacao.
- A API deve responder com codigos HTTP adequados e payloads consistentes.
