---
description: "Inicia o workflow completo de análise e correção de issues do SonarQube para um projeto. Use when: start sonar fix, iniciar correção sonar, rodar pipeline sonar, fix sonar project."
agent: "sonar-smells-fixer-parallel"
---

## Solicita o projectKey do SonarQube para iniciar a orquestração de correção de issues. O projectKey é o identificador do projeto no SonarQube (ex: meu-projeto).

- ${input:projectKey:"Informe o projectKey do SonarQube (ex: meu-projeto)"}

Analyze and fix all SonarQube issues for the project with key `<projectKey>`.

Start the full remediation workflow: generate the issues report, fix all detected issues per layer, and produce the final orchestration summary.
