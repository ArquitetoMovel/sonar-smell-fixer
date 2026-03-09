# 🛠️ Sonar Smell Fixer

Conjunto de **agentes do GitHub Copilot para VS Code** que automatizam a detecção e correção de issues do SonarQube em projetos .NET/C#. Os agentes trabalham de forma orquestrada — desde a geração do relatório de issues até a aplicação das correções e verificação do build.

---

## 📑 Índice

- [Visão Geral](#visão-geral)
- [Arquitetura dos Agentes](#arquitetura-dos-agentes)
- [Pré-requisitos](#pré-requisitos)
- [Instalação](#instalação)
- [Agentes Disponíveis](#agentes-disponíveis)
- [Fluxo de Trabalho](#fluxo-de-trabalho)
- [Exemplos de Uso](#exemplos-de-uso)
- [Artefatos Gerados](#artefatos-gerados)
- [Regras Suportadas](#regras-suportadas)
- [Estrutura do Projeto](#estrutura-do-projeto)

---

## Visão Geral

O **Sonar Smell Fixer** é um toolkit de agentes personalizados para o GitHub Copilot (VS Code) que automatiza o ciclo completo de remediação de code smells, vulnerabilidades e bugs reportados pelo SonarQube. Ele segue a metodologia **ReACT (Reasoning and Act)**: para cada issue, o agente lê o contexto, raciocina sobre o impacto, aplica a correção mínima necessária e verifica se o build e os testes continuam passando.

### Principais características

- **Análise automatizada** — Conecta-se ao SonarQube Cloud via MCP Server e extrai todas as issues de um projeto
- **Correções guiadas por regras** — Cada tipo de issue possui uma estratégia de correção documentada e testada
- **Orquestração inteligente** — Dois modos de execução: sequencial (seguro) e paralelo (rápido, com deduplicação de arquivos)
- **Verificação contínua** — Build e testes são executados após cada grupo de correções
- **Relatórios estruturados** — Gera relatórios detalhados em Markdown com métricas, issues e resumo executivo

---

## Arquitetura dos Agentes

```mermaid
graph TB
    subgraph "👤 Usuário"
        U[Prompt File / Chat]
    end

    subgraph "🎯 Orquestradores"
        SF["sonar-smells-fixer<br/><i>Modo Sequencial</i>"]
        SFP["sonar-smells-fixer-parallel<br/><i>Modo Paralelo</i>"]
    end

    subgraph "🔍 Análise"
        SIR["sonar-issues-report<br/><i>Geração de Relatório</i>"]
    end

    subgraph "🔧 Correção"
        SFD["sonar-fix-dotnet<br/><i>Correção .NET/C#</i>"]
    end

    subgraph "☁️ Serviços Externos"
        SQ["SonarQube Cloud<br/><i>MCP Server</i>"]
    end

    subgraph "📂 Artefatos"
        R1["issues-report-*.plan.md"]
        R2["sonar-fix-summary-*.md"]
        R3["orchestration-summary-*.md"]
    end

    U -->|projectKey| SF
    U -->|projectKey| SFP

    SF -->|delega| SIR
    SFP -->|delega| SIR

    SIR -->|consulta| SQ
    SIR -->|gera| R1

    SF -->|delega sequencialmente| SFD
    SFP -->|delega em paralelo| SFD

    SFD -->|lê| R1
    SFD -->|gera| R2

    SF -->|gera| R3
    SFP -->|gera| R3

    style SF fill:#4a90d9,stroke:#333,color:#fff
    style SFP fill:#7b68ee,stroke:#333,color:#fff
    style SIR fill:#f0ad4e,stroke:#333,color:#fff
    style SFD fill:#5cb85c,stroke:#333,color:#fff
    style SQ fill:#e74c3c,stroke:#333,color:#fff
```

### Fluxo Detalhado — Modo Paralelo

```mermaid
sequenceDiagram
    autonumber
    actor User as Usuário
    participant Orch as sonar-smells-fixer-parallel
    participant Report as sonar-issues-report
    participant SQ as SonarQube Cloud
    participant Fix1 as sonar-fix-dotnet (Layer 1)
    participant Fix2 as sonar-fix-dotnet (Layer 2)

    User->>Orch: projectKey
    Orch->>Orch: Gera sessionId (YYYYMMDD-XXXX)

    rect rgb(255, 243, 224)
        Note over Orch,SQ: Fase 1 — Geração do Relatório
        Orch->>Report: Gerar relatório para projectKey
        Report->>SQ: get_project_quality_gate_status
        Report->>SQ: get_component_measures
        Report->>SQ: search_sonar_issues_in_projects
        Report->>SQ: search_security_hotspots
        Report->>SQ: show_rule (para cada regra)
        Report-->>Orch: Relatórios gerados (.plan.md)
    end

    rect rgb(232, 245, 233)
        Note over Orch,Fix2: Fase 2 — Validação e Deduplicação
        Orch->>Orch: Verifica sobreposição de arquivos entre relatórios
        Orch->>Orch: Remove duplicatas (mantém no layer proprietário)
    end

    rect rgb(227, 242, 253)
        Note over Orch,Fix2: Fase 3 — Correção em Paralelo
        par Correção Layer 1
            Orch->>Fix1: Corrigir issues-report-backend-*.plan.md
            Fix1->>Fix1: Para cada issue: Read → Fix → Build → Test
            Fix1-->>Orch: sonar-fix-summary-backend-*.md
        and Correção Layer 2
            Orch->>Fix2: Corrigir issues-report-frontend-*.plan.md
            Fix2->>Fix2: Para cada issue: Read → Fix → Build → Test
            Fix2-->>Orch: sonar-fix-summary-frontend-*.md
        end
    end

    rect rgb(243, 229, 245)
        Note over Orch: Fase 4 — Resumo Final
        Orch->>Orch: Consolida todos os resumos
        Orch-->>User: orchestration-summary-*.md
    end
```

### Fluxo Detalhado — Correção de Issue Individual (ReACT)

```mermaid
flowchart LR
    A["📋 Ler Issue<br/>do Relatório"] --> B["📖 Ler Código<br/>Fonte Afetado"]
    B --> C{"🧠 Raciocinar<br/>sobre Impacto"}
    C --> D["✏️ Aplicar<br/>Correção Mínima"]
    D --> E["🔨 dotnet build"]
    E --> F{"✅ Build OK?"}
    F -->|Sim| G["🧪 dotnet test"]
    F -->|Não| H["🔧 Diagnosticar<br/>e Corrigir"]
    H --> E
    G --> I{"✅ Testes OK?"}
    I -->|Sim| J["➡️ Próxima Issue"]
    I -->|Não| H

    style A fill:#fff3e0,stroke:#e65100
    style C fill:#e3f2fd,stroke:#1565c0
    style D fill:#e8f5e9,stroke:#2e7d32
    style F fill:#fce4ec,stroke:#c62828
    style I fill:#fce4ec,stroke:#c62828
```

---

## Pré-requisitos

| Requisito | Descrição |
|-----------|-----------|
| **VS Code** | Com a extensão [GitHub Copilot](https://marketplace.visualstudio.com/items?itemName=GitHub.copilot) instalada e ativa |
| **GitHub Copilot** | Plano que suporte agentes customizados (Copilot Chat) |
| **SonarQube Cloud** | Projeto configurado com análise ativa. Necessário o MCP Server do SonarQube configurado no VS Code |
| **.NET SDK** | Instalado localmente para build e testes (`dotnet build`, `dotnet test`) |

### Configuração do MCP Server do SonarQube

Adicione a configuração do MCP Server do SonarQube no seu `settings.json` do VS Code ou no arquivo `.vscode/mcp.json` do projeto:

```json
{
  "mcp": {
    "servers": {
      "sonarqube-cloud": {
        "url": "https://sonarcloud.io/api/v2/mcp/sse?organization=<SUA_ORGANIZACAO>",
        "headers": {
          "Authorization": "Bearer <SEU_TOKEN>"
        }
      }
    }
  }
}
```

---

## Instalação

1. Clone este repositório na raiz do seu workspace ou copie as pastas `agents/` e `prompts/` para o seu projeto:

```bash
git clone https://github.com/ArquitetoMovel/sonar-smell-fixer.git
```

2. Copie os arquivos de agentes e prompts para o seu projeto:

```bash
# Na raiz do seu projeto .NET
cp -r sonar-smell-fixer/agents/ .github/agents/
cp -r sonar-smell-fixer/prompts/ .github/prompts/
```

> **Dica:** Os arquivos `.agent.md` e `.prompt.md` são reconhecidos automaticamente pelo GitHub Copilot no VS Code.

---

## Agentes Disponíveis

### 🎯 `sonar-smells-fixer` — Orquestrador Sequencial

Coordena o ciclo completo de detecção e correção de issues de forma **sequencial**. Processa um relatório de cada vez, ideal quando os relatórios podem ter arquivos em comum.

| Propriedade | Valor |
|-------------|-------|
| **Invocação direta** | Não (invocado via prompt ou outro agente) |
| **Sub-agentes** | `sonar-issues-report`, `sonar-fix-dotnet` |
| **Entrada** | `projectKey` do SonarQube |

### 🎯 `sonar-smells-fixer-parallel` — Orquestrador Paralelo

Mesmo fluxo do sequencial, mas executa as correções **em paralelo** após validar que não há sobreposição de arquivos entre os relatórios. Inclui uma etapa de deduplicação antes de lançar os agentes de correção.

| Propriedade | Valor |
|-------------|-------|
| **Invocação direta** | Não (invocado via prompt ou outro agente) |
| **Sub-agentes** | `sonar-issues-report`, `sonar-fix-dotnet` |
| **Entrada** | `projectKey` do SonarQube |

### 🔍 `sonar-issues-report` — Gerador de Relatório

Conecta-se ao SonarQube Cloud e gera um relatório completo e estruturado com todas as issues de um projeto. Agrupa por severidade, inclui exemplos de código conforme/não-conforme e recomendações de correção.

| Propriedade | Valor |
|-------------|-------|
| **Invocação direta** | Não (usado como sub-agente) |
| **Ferramentas** | `sonarqube-cloud/*` (MCP Server) |
| **Saída** | `.github/sonar-smell-fixer/issues-report-{layer}-{projectKey}-{sessionId}.plan.md` |

### 🔧 `sonar-fix-dotnet` — Corretor .NET/C#

Recebe um relatório de issues e aplica correções uma a uma, seguindo a metodologia ReACT. Verifica build e testes após cada grupo de correções.

| Propriedade | Valor |
|-------------|-------|
| **Invocação direta** | Não (usado como sub-agente) |
| **Metodologia** | ReACT (Reason → Act → Verify) |
| **Entrada** | Caminho para o arquivo de relatório `.plan.md` |
| **Saída** | `.github/sonar-smell-fixer/sonar-fix-summary-{projectKey}-{sessionId}.md` |

---

## Fluxo de Trabalho

O fluxo completo segue **4 fases** principais:

| Fase | Descrição | Agente Responsável |
|------|-----------|-------------------|
| **1. Inicialização** | Gera `sessionId` único e cria a lista de tarefas | Orquestrador |
| **2. Relatório** | Consulta o SonarQube e gera relatórios por camada | `sonar-issues-report` |
| **3. Correção** | Aplica correções com verificação de build/testes | `sonar-fix-dotnet` |
| **4. Resumo** | Consolida resultados em relatório final | Orquestrador |

### Ordem de Correção por Severidade

As issues são corrigidas na seguinte ordem de prioridade:

1. 🔴 **BLOCKER** — Vulnerabilidades de segurança, credenciais expostas
2. 🟠 **CRITICAL** — Complexidade excessiva, bugs de concorrência
3. 🟡 **MAJOR** — Code smells, problemas de async, Docker
4. 🔵 **MINOR** — Estilo, nomenclatura, sealed records
5. ⚪ **INFO** — Informações e sugestões

---

## Exemplos de Uso

### Via Prompt File (Recomendado)

O jeito mais simples é usar os prompt files incluídos. No VS Code, abra o Copilot Chat e execute:

**Modo Sequencial:**
```
@workspace /start-sonar-smells-fixer
```

**Modo Paralelo:**
```
@workspace /start-sonar-smells-fixer-parallel
```

O prompt solicitará o `projectKey` do SonarQube e iniciará o workflow completo automaticamente.

### Via Chat Direto

Também é possível invocar os agentes diretamente no Copilot Chat:

```
@sonar-smells-fixer Analyze and fix all SonarQube issues for the project with key `ArquitetoMovel_customer-services`.
```

```
@sonar-smells-fixer-parallel Corrigir todos os apontamentos do SonarQube para o projeto `meu-projeto`.
```

### Gerar Apenas o Relatório (Sem Correções)

```
@sonar-issues-report Gere o relatório de issues para o projeto `ArquitetoMovel_customer-services`.
```

### Corrigir a Partir de um Relatório Existente

Se você já possui um relatório gerado, pode invocar o agente de correção diretamente:

```
@sonar-fix-dotnet Corrija as issues do relatório `.github/sonar-smell-fixer/issues-report-backend-meu-projeto-20260308-a3f1.plan.md`
```

---

## Artefatos Gerados

Todos os artefatos são salvos em `.github/sonar-smell-fixer/`:

```
.github/sonar-smell-fixer/
├── issues-report-{projectKey}.plan.md                          # Índice de relatórios
├── issues-report-backend-{projectKey}-{sessionId}.plan.md      # Relatório do backend
├── issues-report-frontend-{projectKey}-{sessionId}.plan.md     # Relatório do frontend
├── sonar-fix-summary-backend-{projectKey}-{sessionId}.md       # Resumo de correções (backend)
├── sonar-fix-summary-frontend-{projectKey}-{sessionId}.md      # Resumo de correções (frontend)
└── orchestration-summary-{projectKey}-{sessionId}.md           # Resumo consolidado
```

### Formato do `sessionId`

O `sessionId` segue o formato `YYYYMMDD-XXXX` (ex: `20260308-a3f1`), onde:
- `YYYYMMDD` — data da execução
- `XXXX` — sufixo aleatório gerado via `/dev/urandom`

Cada execução gera um novo `sessionId`, garantindo que relatórios de runs diferentes não sejam sobrescritos.

---

## Regras Suportadas

O agente `sonar-fix-dotnet` possui estratégias de correção para as seguintes categorias de regras do SonarQube:

| Categoria | Regras | Estratégia |
|-----------|--------|------------|
| **Credenciais & Secrets** | S2068, S6703 | Migrar para variáveis de ambiente ou cofre de segredos |
| **Testes sem Asserções** | S2699 | Adicionar asserções significativas |
| **Complexidade Cognitiva** | S3776 | Extrair métodos, guard clauses, early returns |
| **Campo Static em Instância** | S2696 | Tornar campo de instância ou adicionar sincronização |
| **Código Comentado** | S125 | Remover (Git preserva o histórico) |
| **IDisposable** | S3881 | Implementar padrão Dispose completo |
| **Exceções Reservadas** | S112 | Substituir por `ArgumentNullException`, etc. |
| **Métodos Awaitable** | S6966 | Usar `await` com versão assíncrona |
| **Log com Interpolação** | S2629 | Converter para structured logging |
| **Docker (WORKDIR, vars)** | S7021, S6570 | Caminhos absolutos, aspas duplas |
| **Acessibilidade CSS** | S7924 | Ajustar contraste WCAG AA |
| **Controller Multi-responsabilidade** | S6960 | Dividir em controllers menores |
| **ArgumentException** | S3928 | Usar `nameof()` e construtores adequados |
| **URIs Hardcoded** | S1075 | Mover para configuração |
| **Strings Duplicadas** | S1192 | Extrair para constantes |
| **Sealed Records** | S3260 | Adicionar `sealed` |
| **Métodos Estáticos** | S2325 | Adicionar `static` |

---

## Estrutura do Projeto

```
sonar-smell-fixer/
├── agents/                                          # Definições dos agentes Copilot
│   ├── sonar-smells-fixer.agent.md                  # Orquestrador sequencial
│   ├── sonar-smells-fixer-parallel.agent.md         # Orquestrador paralelo
│   ├── sonar-issues-report.agent.md                 # Gerador de relatório
│   └── sonar-fix-dotnet.agent.md                    # Corretor .NET/C#
├── prompts/                                         # Prompt files para iniciar os workflows
│   ├── start-sonar-smells-fixer.prompt.md           # Inicia modo sequencial
│   └── start-sonar-smells-fixer-parallel.prompt.md  # Inicia modo paralelo
└── README.md                                        # Este arquivo
```

---

## Licença

Este projeto é distribuído sob a licença MIT. Consulte o arquivo `LICENSE` para mais detalhes.
