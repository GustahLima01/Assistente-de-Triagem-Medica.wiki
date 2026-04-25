**Relacionado ao:** RF02  
**Objetivo:** controlar acesso ao sistema e garantir que cada perfil utilize apenas as funcionalidades permitidas.  
**Dependencias para iniciar:** Epico 1.

## User Stories

| ID | User Story | Prioridade |
|:--:|---|:--:|
| US05 | Como administrador da clinica, eu quero cadastrar um usuario da clinica para conceder acesso ao sistema. | Alta |
| US06 | Como usuario da clinica, eu quero fazer login no sistema para acessar as funcionalidades permitidas ao meu perfil. | Alta |
| US07 | Como administrador da clinica, eu quero editar um usuario da clinica para manter seus dados e perfil atualizados. | Media |
| US08 | Como administrador da clinica, eu quero excluir ou inativar um usuario da clinica para remover acessos indevidos. | Media |

## User story - US05

- Regras de negocio por user story
  - RN12. Apenas usuarios com perfil `ADMIN` podem acessar o gerenciamento de usuarios.
  - RN13. Os perfis permitidos para usuario da clinica sao apenas `ADMIN`, `RECEPTIONIST` e `DOCTOR`.
  - RN14. Para criar usuario, os campos `name`, `email`, `password` e `role` sao obrigatorios.
  - RN15. O e-mail do usuario deve ser unico no sistema.
  - RN16. O e-mail deve ser normalizado para minusculas antes da validacao e persistencia.
  - RN17. A senha nao e armazenada em texto puro e deve ser persistida com hash.
- Criterios de aceite
  - Dado usuario autenticado sem perfil `ADMIN`, quando tentar cadastrar usuario, entao a API deve negar acesso.
  - Dado email ja existente, quando tentar cadastrar novo usuario, entao a API deve rejeitar por duplicidade.

## User story - US06

- Regras de negocio por user story
  - RN18. Usuario inativo nao pode autenticar no sistema.
  - RN19. Login exige `email` e `password` validos.
- Criterios de aceite
  - Dado credenciais validas e usuario ativo, quando realizar login, entao um token JWT valido deve ser retornado.
  - Dado usuario inativo, quando realizar login, entao a autenticacao deve ser negada.

## User story - US07

- Regras de negocio por user story
  - RN12. Apenas usuarios com perfil `ADMIN` podem acessar o gerenciamento de usuarios.
  - RN13. Os perfis permitidos para usuario da clinica sao apenas `ADMIN`, `RECEPTIONIST` e `DOCTOR`.
  - RN15. O e-mail do usuario deve ser unico no sistema.
  - RN16. O e-mail deve ser normalizado para minusculas antes da validacao e persistencia.
  - RN17. A senha nao e armazenada em texto puro e deve ser persistida com hash.
- Criterios de aceite
  - Dado usuario `ADMIN`, quando atualizar dados validos de um usuario existente, entao a alteracao deve ser persistida.
  - Dado tentativa de atualizar email para um email ja cadastrado, entao a API deve rejeitar.

## User story - US08

- Regras de negocio por user story
  - RN12. Apenas usuarios com perfil `ADMIN` podem acessar o gerenciamento de usuarios.
  - RN20. A exclusao de usuario e logica: o usuario e marcado como inativo, sem remocao fisica do registro.
- Criterios de aceite
  - Dado usuario `ADMIN`, quando excluir usuario existente, entao o registro deve ser marcado como inativo.
  - Dado usuario inativado, quando tentar autenticar, entao o acesso deve ser negado.
