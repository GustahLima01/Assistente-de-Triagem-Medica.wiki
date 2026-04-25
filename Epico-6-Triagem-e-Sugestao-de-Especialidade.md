**Relacionado ao:** RF06  
**Objetivo:** registrar a triagem do paciente e gerar um encaminhamento inicial orientado por sintomas e nivel de prioridade.  
**Dependencias para iniciar:** Epicos 1, 2, 3 e 4.

## User Stories

| ID | User Story | Prioridade |
|:--:|---|:--:|
| US21 | Como atendente da clinica, eu quero registrar os sintomas informados por um paciente para iniciar a triagem. | Alta |
| US22 | Como atendente da clinica, eu quero consultar a especialidade sugerida com base nos sintomas registrados para orientar o encaminhamento inicial. | Alta |
| US23 | Como atendente da clinica, eu quero visualizar a prioridade calculada da triagem para identificar o nivel de urgencia do atendimento. | Alta |
| US24 | Como atendente da clinica, eu quero registrar o resultado consolidado da triagem para manter historico do encaminhamento realizado. | Media |

## User story - US21

- Regras de negocio por user story
  - RN44. Apenas usuarios com perfil `ADMIN` ou `RECEPTIONIST` podem acessar triagens.
  - RN45. O registro de triagem exige `patientId` e `symptomIds`.
  - RN46. IDs de sintomas duplicados devem ser desconsiderados antes do calculo da triagem.
  - RN47. Nao e permitido registrar triagem para paciente inativo.
  - RN48. Nao e permitido usar sintoma inativo em triagem.
- Criterios de aceite
  - Dado usuario autorizado, quando registrar triagem com `patientId` valido e `symptomIds` ativos, entao a triagem deve ser criada.
  - Dado paciente inativo ou sintoma inativo, quando tentar registrar triagem, entao a API deve rejeitar.

## User story - US22

- Regras de negocio por user story
  - RN44. Apenas usuarios com perfil `ADMIN` ou `RECEPTIONIST` podem acessar triagens.
  - RN49. A consulta de especialidade exige o envio de `symptomIds` em array nao vazio.
  - RN50. A especialidade sugerida e calculada pela soma dos pesos de severidade por especialidade.
  - RN51. Os pesos de severidade usados no calculo sao: `LOW=1`, `MEDIUM=2`, `HIGH=3` e `CRITICAL=4`.
  - RN52. Em empate entre especialidades com a mesma pontuacao, o desempate deve ser feito em ordem alfabetica pelo nome da especialidade.
- Criterios de aceite
  - Dado lista valida de sintomas, quando consultar especialidade, entao a API deve retornar especialidade sugerida calculada.
  - Dado empate de pontuacao entre especialidades, quando calcular, entao o desempate deve seguir ordem alfabetica.

## User story - US23

- Regras de negocio por user story
  - RN44. Apenas usuarios com perfil `ADMIN` ou `RECEPTIONIST` podem acessar triagens.
  - RN53. A prioridade da triagem corresponde a maior severidade entre os sintomas informados.
  - RN51. Os pesos de severidade usados no calculo sao: `LOW=1`, `MEDIUM=2`, `HIGH=3` e `CRITICAL=4`.
- Criterios de aceite
  - Dado triagem com sintomas validos, quando calcular prioridade, entao a prioridade deve corresponder a maior severidade encontrada.
  - Dado sintomas com severidades distintas, quando calcular, entao os pesos definidos devem ser respeitados.

## User story - US24

- Regras de negocio por user story
  - RN44. Apenas usuarios com perfil `ADMIN` ou `RECEPTIONIST` podem acessar triagens.
  - RN54. O resultado da triagem deve armazenar a especialidade sugerida, a prioridade, os sintomas considerados e o usuario responsavel pelo registro.
- Criterios de aceite
  - Dado triagem concluida, quando registrar resultado consolidado, entao especialidade, prioridade, sintomas e usuario responsavel devem ser persistidos.
  - Dado tentativa de gravacao sem dados essenciais da triagem, quando processar requisicao, entao a API deve rejeitar.
