**Relacionado ao:** RF04  
**Objetivo:** manter a base de sintomas necessaria para o calculo de prioridade e sugestao de especialidade.  
**Dependencias para iniciar:** Epicos 1 e 2.

## User Stories

| ID | User Story | Prioridade |
|:--:|---|:--:|
| US13 | Como administrador da clinica, eu quero cadastrar sintomas para alimentar a base de triagem do sistema. | Alta |
| US14 | Como administrador da clinica, eu quero listar e consultar sintomas cadastrados para manter a base de triagem utilizavel e confiavel. | Alta |
| US15 | Como administrador da clinica, eu quero editar um sintoma para ajustar descricao, gravidade ou especialidade associada. | Media |
| US16 | Como administrador da clinica, eu quero excluir ou inativar um sintoma para manter a base consistente. | Baixa |

## User story - US13

- Regras de negocio por user story
  - RN30. Apenas usuarios com perfil `ADMIN` podem acessar o gerenciamento de sintomas.
  - RN31. Para criar sintoma, os campos `name`, `severity` e `specialty` sao obrigatorios.
  - RN32. As severidades permitidas para sintoma sao `LOW`, `MEDIUM`, `HIGH` e `CRITICAL`.
  - RN33. Cada sintoma deve estar associado a uma especialidade medica.
  - RN34. A descricao do sintoma e opcional.
- Criterios de aceite
  - Dado usuario `ADMIN`, quando cadastrar sintoma com severidade valida e especialidade definida, entao o registro deve ser criado.
  - Dado severidade fora do dominio permitido, quando cadastrar, entao a API deve rejeitar.

## User story - US14

- Regras de negocio por user story
  - RN30. Apenas usuarios com perfil `ADMIN` podem acessar o gerenciamento de sintomas.
- Criterios de aceite
  - Dado usuario `ADMIN`, quando listar sintomas, entao a API deve retornar a base disponivel para triagem.
  - Dado sintoma inexistente, quando consultar por ID, entao a API deve retornar nao encontrado.

## User story - US15

- Regras de negocio por user story
  - RN30. Apenas usuarios com perfil `ADMIN` podem acessar o gerenciamento de sintomas.
  - RN32. As severidades permitidas para sintoma sao `LOW`, `MEDIUM`, `HIGH` e `CRITICAL`.
  - RN33. Cada sintoma deve estar associado a uma especialidade medica.
  - RN34. A descricao do sintoma e opcional.
- Criterios de aceite
  - Dado usuario `ADMIN`, quando editar sintoma com dados validos, entao alteracoes devem ser persistidas.
  - Dado tentativa de editar com severidade invalida, quando enviar requisicao, entao deve retornar erro de validacao.

## User story - US16

- Regras de negocio por user story
  - RN30. Apenas usuarios com perfil `ADMIN` podem acessar o gerenciamento de sintomas.
  - RN35. A exclusao de sintoma e logica: o sintoma e marcado como inativo.
  - RN36. Sintoma inativo nao pode ser utilizado em consulta de especialidade nem no registro de triagem.
- Criterios de aceite
  - Dado usuario `ADMIN`, quando excluir sintoma, entao o sintoma deve ser inativado.
  - Dado sintoma inativo, quando tentar usar em triagem/consulta de especialidade, entao a API deve rejeitar.
