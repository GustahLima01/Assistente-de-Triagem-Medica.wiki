# Requisitos Nao Funcionais

## Contexto

Os requisitos nao funcionais definem qualidades esperadas do sistema para garantir operacao segura, confiavel, observavel e evolutiva.

## Lista de Requisitos Nao Funcionais

| ID | Requisito Nao Funcional | Resultado Esperado |
|:--:|---|---|
| RNF01 | Seguranca de autenticacao e autorizacao | Somente usuarios validos e com perfil adequado acessam recursos protegidos |
| RNF02 | Padronizacao de respostas e erros | Contrato de API consistente para consumidores e testes |
| RNF03 | Desempenho para operacao do MVP | Tempo de resposta adequado para uso operacional |
| RNF04 | Disponibilidade e continuidade | API operacional para atendimento de rotina da clinica |
| RNF05 | Observabilidade e rastreabilidade | Logs minimos para auditoria e investigacao de falhas |
| RNF06 | Qualidade de codigo e testes | Base com cobertura minima para regras criticas |
| RNF07 | Documentacao tecnica e funcional | Wiki e OpenAPI atualizadas para onboarding e manutencao |
| RNF08 | Escalabilidade evolutiva | Estrutura pronta para migracao de persistencia e crescimento |

## Detalhamento

- RNF01
  - Tokens JWT devem ser obrigatorios em rotas protegidas.
  - Tokens invalidos, expirados ou de usuario inativo devem ser rejeitados.
  - Permissoes por perfil devem ser aplicadas em cada recurso.
- RNF02
  - Todas as respostas devem seguir um formato padrao de sucesso ou erro.
  - Erros de validacao devem retornar mensagens claras e acionaveis.
- RNF03
  - Endpoints de consulta principais devem responder de forma adequada para uso diario.
  - Operacoes de triagem e agendamento devem manter comportamento consistente sob carga de MVP.
- RNF04
  - A API deve manter endpoint de health check.
  - Falhas devem retornar erro controlado sem expor detalhes sensiveis.
- RNF05
  - Operacoes criticas devem registrar identificador, usuario e acao.
  - Logs devem permitir rastrear autenticacao, triagem e agendamento.
- RNF06
  - Regras de negocio criticas devem possuir testes automatizados.
  - Alteracoes em regras de triagem e agendamento devem exigir validacao por testes.
- RNF07
  - A documentacao OpenAPI deve refletir os endpoints implementados.
  - A wiki deve refletir requisitos, epicos, user stories e criterios de aceite.
- RNF08
  - A arquitetura deve permitir substituir persistencia em memoria por banco externo.
  - A separacao em camadas deve facilitar evolucao sem quebra ampla.
