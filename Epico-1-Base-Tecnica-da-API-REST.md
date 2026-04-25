**Relacionado ao:** RF01  
**Objetivo:** estabelecer a fundacao tecnica necessaria para a evolucao segura e consistente dos demais epicos.  
**Dependencias para iniciar:** nenhuma.

## User Stories

| ID | User Story | Prioridade |
|:--:|---|:--:|
| US01 | Como time de desenvolvimento, eu quero estruturar a API em padrao REST para garantir consistencia entre recursos e endpoints. | Alta |
| US02 | Como time de desenvolvimento, eu quero armazenar os dados em memoria no MVP para acelerar a implementacao inicial. | Alta |
| US03 | Como time de desenvolvimento, eu quero padronizar respostas e erros da API para facilitar integracao e testes. | Alta |
| US04 | Como time de desenvolvimento, eu quero aplicar validacoes de entrada nos endpoints para proteger a API contra dados inconsistentes. | Alta |

## User story - US01

- Regras de negocio por user story
  - RN01. A API deve expor rotas protegidas por autenticacao JWT, exceto login, health check e documentacao.
  - RN02. Requisicoes autenticadas devem enviar token no formato `Bearer`.
  - RN03. O sistema deve manter documentacao OpenAPI/Swagger publicada junto com a API.
- Criterios de aceite
  - Dado um endpoint protegido, quando a requisicao nao envia `Bearer token`, entao o acesso e negado.
  - Dado o projeto em execucao, quando acessar `/api/docs`, entao a documentacao OpenAPI deve estar disponivel.

## User story - US02

- Regras de negocio por user story
  - RN04. O armazenamento do MVP deve ser em memoria, com geracao sequencial de identificadores por colecao.
- Criterios de aceite
  - Dado o ambiente do MVP, quando um recurso e criado, entao um ID sequencial valido e atribuido.
  - Dado reinicio da aplicacao, quando a API sobe novamente, entao o armazenamento em memoria e reinicializado.

## User story - US03

- Regras de negocio por user story
  - RN05. Tokens invalidos, expirados ou associados a usuario inexistente ou inativo devem ser rejeitados.
  - RN06. Respostas de sucesso e erro devem seguir padrao unico em toda a API.
- Criterios de aceite
  - Dado uma operacao com sucesso, quando a resposta e retornada, entao o formato padrao de sucesso e respeitado.
  - Dado uma falha de validacao ou autorizacao, quando a API responde, entao o formato padrao de erro e respeitado.

## User story - US04

- Regras de negocio por user story
  - RN07. Cada endpoint aceita apenas os campos explicitamente permitidos para a operacao.
  - RN08. Campos obrigatorios ausentes, nulos ou vazios devem gerar erro de validacao.
  - RN09. Campos enumerados fora dos valores aceitos devem gerar erro de validacao.
  - RN10. Campos que exigem array devem receber array nao vazio.
  - RN11. Campos de data devem conter valores validos.
- Criterios de aceite
  - Dado payload com campo obrigatorio ausente, quando enviar requisicao, entao a API retorna erro de validacao.
  - Dado payload com campo nao permitido ou fora de enum, quando enviar requisicao, entao a API rejeita a entrada.
