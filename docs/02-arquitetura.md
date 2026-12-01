# 02 — Arquitetura

## Visão de contexto

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontFamily": "Segoe UI, Helvetica, Arial, sans-serif", "fontSize": "14px", "primaryColor": "#EEF2FF", "primaryTextColor": "#0F172A", "primaryBorderColor": "#6366F1", "lineColor": "#64748B", "clusterBkg": "#F8FAFC", "clusterBorder": "#CBD5E1", "edgeLabelBackground": "#FFFFFF", "tertiaryColor": "#F1F5F9"}, "flowchart": {"curve": "basis", "wrappingWidth": 150, "nodeSpacing": 28, "rankSpacing": 36, "padding": 10}}}%%
flowchart LR
  U["Operador ou agente de IA"] --> CLI["CLI pbi.py (Python)"]
  CLI -->|"SSO e token"| ENTRA["Microsoft Entra ID"]
  CLI -->|"REST: GET, getDefinition, executeQueries"| PBI["Power BI Service"]
  CLI -->|"REST: itens, pastas, definições"| FAB["Microsoft Fabric"]
  CLI --> LOC[("Pasta local: espelho, inventário, backups")]
  PBI --> DF["Fluxos de dados Gen1"]
  DF -->|"Power Query M"| SNEW[("Snowflake: conta nova")]
  DF -.->|"antes da migração"| SOLD[("Snowflake: conta antiga")]
  class U canal
  class LOC,DF,SNEW,SOLD dados
  class ENTRA seg
  class PBI,FAB ext
  class CLI destaque
  classDef canal fill:#E0F2FE,stroke:#0284C7,color:#0C4A6E,stroke-width:1.5px
  classDef dados fill:#FEF3C7,stroke:#D97706,color:#78350F,stroke-width:1.5px
  classDef seg fill:#FEE2E2,stroke:#DC2626,color:#7F1D1D,stroke-width:1.5px
  classDef ext fill:#F5F5F4,stroke:#78716C,color:#1C1917,stroke-dasharray:4 3
  classDef destaque fill:#4F46E5,stroke:#312E81,color:#FFFFFF,stroke-width:2px
```

## Componentes

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontFamily": "Segoe UI, Helvetica, Arial, sans-serif", "fontSize": "14px", "primaryColor": "#EEF2FF", "primaryTextColor": "#0F172A", "primaryBorderColor": "#6366F1", "lineColor": "#64748B", "clusterBkg": "#F8FAFC", "clusterBorder": "#CBD5E1", "edgeLabelBackground": "#FFFFFF", "tertiaryColor": "#F1F5F9"}, "flowchart": {"curve": "basis", "wrappingWidth": 150, "nodeSpacing": 28, "rankSpacing": 36, "padding": 10}}}%%
flowchart LR
  subgraph CLI["pbi.py   "]
    AUTH["autenticação: MSAL ou<br/>Azure CLI, cache DPAPI"]
    API["cliente HTTP: trava de<br/>escrita, backoff<br/>429/5xx, operações<br/>longas"]
    subgraph Leitura
      INV["workspaces, list,<br/>inventory"]
      DL["download: espelho em<br/>paralelo"]
      GET["get: GET livre"]
    end
    subgraph Escrita["Escrita controlada (só sob pedido, com --yes)   "]
      WS["create-workspace,<br/>add-users, remove-users"]
      FLX["create-dataflow<br/>(--replace só nos<br/>próprios)"]
      MOD["update-model,<br/>copy-report, copy-pbix,<br/>move-report"]
      AGD["copy-schedule,<br/>weekdays-schedule,<br/>copy-dataflow-schedule,<br/>refresh"]
      DEL["take-over,<br/>delete-report,<br/>delete-workspace,<br/>delete-usage-metrics"]
    end
  end
  subgraph Local["Disco local   "]
    ESP[("workspaces/: .pbix,<br/>.rdl, TMDL, JSON")]
    INVF[("inventario/: Markdown e<br/>JSON")]
    BKP[("migração: definições,<br/>backups, comparações")]
  end
  AUTH --> API
  INV & DL & GET --> API
  WS & FLX & MOD & AGD & DEL --> API
  DL --> ESP
  INV --> INVF
  MOD --> BKP
  WS --> BKP
  class INV,DL,GET,WS,FLX,MOD,AGD,DEL app
  class ESP,INVF,BKP dados
  class AUTH seg
  class API destaque
  style CLI fill:#F0FDF4,stroke:#16A34A,stroke-width:1.5px,color:#14532D
  style Leitura fill:#FFFFFF,stroke:#94A3B8,color:#0F172A
  style Escrita fill:#FEF2F2,stroke:#DC2626,stroke-width:1.5px,color:#7F1D1D
  style Local fill:#FFFBEB,stroke:#D97706,stroke-width:1.5px,color:#78350F
  classDef app fill:#DCFCE7,stroke:#16A34A,color:#14532D,stroke-width:1.5px
  classDef dados fill:#FEF3C7,stroke:#D97706,color:#78350F,stroke-width:1.5px
  classDef seg fill:#FEE2E2,stroke:#DC2626,color:#7F1D1D,stroke-width:1.5px
  classDef destaque fill:#4F46E5,stroke:#312E81,color:#FFFFFF,stroke-width:2px
```

| Componente | Responsabilidade |
|---|---|
| Autenticação | MSAL com o client público da Azure CLI (já consentido para Power BI e Fabric), escopos das duas APIs no mesmo login; alternativa por sessão da Azure CLI ou por um app próprio via variável de ambiente |
| Cliente HTTP | uma sessão por thread; bloqueia escrita não liberada; repete em 429 respeitando `Retry-After` e em 5xx só para leitura; espera operações longas do Fabric (resposta 202) com prazo de 30 minutos |
| Resolução de nomes | workspace e item aceitam nome exato, trecho único ou id; ambiguidade lista os candidatos e para |
| Espelho | grava cada workspace com as mesmas pastas da web, nomes saneados para o Windows e caminhos longos com prefixo de caminho estendido |
| Inventário | varre todos os workspaces e gera um Markdown legível e um JSON bruto |
| Comandos de escrita | cada um libera só as URLs exatas de que precisa e só depois de mostrar o plano |

## Implantação

A ferramenta não tem servidor: roda na estação de trabalho, num virtualenv Python, chamada pelo terminal ou pelo
agente de IA.

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontFamily": "Segoe UI, Helvetica, Arial, sans-serif", "fontSize": "14px", "primaryColor": "#EEF2FF", "primaryTextColor": "#0F172A", "primaryBorderColor": "#6366F1", "lineColor": "#64748B", "clusterBkg": "#F8FAFC", "clusterBorder": "#CBD5E1", "edgeLabelBackground": "#FFFFFF", "tertiaryColor": "#F1F5F9"}, "flowchart": {"curve": "basis", "wrappingWidth": 150, "nodeSpacing": 28, "rankSpacing": 36, "padding": 10}}}%%
flowchart LR
  subgraph PC["Estação Windows   "]
    VENV["virtualenv Python + requests + MSAL"]
    CACHE[("cache de token criptografado (DPAPI), fora do repositório")]
    REPO[("pasta do projeto: código, regras, inventário")]
    PBIX[("espelho local: .pbix fora do git")]
  end
  subgraph MS["Nuvem Microsoft   "]
    ENTRA["Entra ID"]
    PBIAPI["API REST do Power BI"]
    FABAPI["API REST do Fabric"]
  end
  VENV --> CACHE
  VENV --> REPO
  VENV --> PBIX
  VENV -->|"HTTPS"| ENTRA & PBIAPI & FABAPI
  class VENV app
  class REPO,PBIX dados
  class CACHE,ENTRA seg
  class PBIAPI,FABAPI ext
  style PC fill:#F1F5F9,stroke:#475569,stroke-width:1.5px,color:#0F172A
  style MS fill:#FAFAF9,stroke:#78716C,stroke-width:1.5px,color:#1C1917
  classDef app fill:#DCFCE7,stroke:#16A34A,color:#14532D,stroke-width:1.5px
  classDef dados fill:#FEF3C7,stroke:#D97706,color:#78350F,stroke-width:1.5px
  classDef seg fill:#FEE2E2,stroke:#DC2626,color:#7F1D1D,stroke-width:1.5px
  classDef ext fill:#F5F5F4,stroke:#78716C,color:#1C1917,stroke-dasharray:4 3
```

## Fluxos principais

### Espelhar um workspace

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontFamily": "Segoe UI, Helvetica, Arial, sans-serif", "fontSize": "14px", "primaryColor": "#EEF2FF", "primaryTextColor": "#0F172A", "primaryBorderColor": "#6366F1", "lineColor": "#64748B", "clusterBkg": "#F8FAFC", "clusterBorder": "#CBD5E1", "edgeLabelBackground": "#FFFFFF", "tertiaryColor": "#F1F5F9"}, "flowchart": {"curve": "basis", "wrappingWidth": 150, "nodeSpacing": 28, "rankSpacing": 36, "padding": 10}}}%%
sequenceDiagram
  autonumber
  box rgb(220,252,231) CLI
    participant C as pbi.py
  end
  box rgb(245,245,244) Nuvem Microsoft
    participant F as Fabric
    participant P as Power BI
  end
  box rgb(254,243,199) Estação local
    participant D as Disco local
  end
  C->>F: lista itens e pastas do workspace
  C->>D: grava o índice do workspace (tipo, pasta, id, caminho local)
  par até 4 downloads em paralelo
    C->>P: exporta o relatório como .pbix (com modelo e dados)
    P-->>C: arquivo
    C->>F: getDefinition do modelo em TMDL (operação longa)
    F-->>C: partes da definição
  end
  C->>D: grava os arquivos e o log de cada item (ok ou falha com motivo)
  Note over C,D: o que já existe é pulado, e rodar de novo refaz só o que falhou
```

### Trocar a fonte de um modelo publicado sem mudar o identificador

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontFamily": "Segoe UI, Helvetica, Arial, sans-serif", "fontSize": "14px", "primaryColor": "#EEF2FF", "primaryTextColor": "#0F172A", "primaryBorderColor": "#6366F1", "lineColor": "#64748B", "clusterBkg": "#F8FAFC", "clusterBorder": "#CBD5E1", "edgeLabelBackground": "#FFFFFF", "tertiaryColor": "#F1F5F9"}, "flowchart": {"curve": "basis", "wrappingWidth": 150, "nodeSpacing": 28, "rankSpacing": 36, "padding": 10}}}%%
sequenceDiagram
  autonumber
  box rgb(224,242,254) Operação
    participant O as Operador
  end
  box rgb(220,252,231) CLI
    participant C as pbi.py update-model
  end
  box rgb(245,245,244) Nuvem Microsoft
    participant F as Fabric
  end
  box rgb(254,243,199) Estação local
    participant D as Disco local
  end
  O->>C: definição nova montada sobre a atual (com o hash da base)
  C->>F: getDefinition atual em TMDL
  C->>C: hash da definição atual igual ao da base?
  alt o modelo mudou desde a montagem
    C-->>O: recusa, nada é enviado
  else igual
    C-->>O: plano: partes que mudam e partes que saem
    O->>C: confirma com --yes
    C->>D: backup da definição atual
    C->>F: updateDefinition (URL liberada só para esta chamada)
    C-->>O: pede atualização (refresh) para carregar a fonte nova
  end
```

### Mover um relatório para outro workspace com os dados

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontFamily": "Segoe UI, Helvetica, Arial, sans-serif", "fontSize": "14px", "primaryColor": "#EEF2FF", "primaryTextColor": "#0F172A", "primaryBorderColor": "#6366F1", "lineColor": "#64748B", "clusterBkg": "#F8FAFC", "clusterBorder": "#CBD5E1", "edgeLabelBackground": "#FFFFFF", "tertiaryColor": "#F1F5F9"}, "flowchart": {"curve": "basis", "wrappingWidth": 150, "nodeSpacing": 28, "rankSpacing": 36, "padding": 10}}}%%
sequenceDiagram
  autonumber
  box rgb(220,252,231) CLI
    participant C as pbi.py move-report
  end
  box rgb(245,245,244) Nuvem Microsoft
    participant P as Power BI
  end
  box rgb(254,243,199) Estação local
    participant D as Disco local
  end
  C->>P: exporta o .pbix com os dados
  C->>D: guarda o backup
  C->>P: importa no workspace de destino
  C->>P: confere que relatório e modelo existem no destino
  C->>P: só então apaga relatório e modelo na origem
  Note over C,D: desfazer é importar o backup
```

## Decisões estruturais

| Decisão | Por quê |
|---|---|
| **Uma ferramenta só, um arquivo Python** | menos superfície; regras e histórico de uso ficam num documento ao lado |
| **Somente leitura no cliente HTTP, não na boa vontade** | a trava está no código: escrita não liberada levanta erro antes de sair da máquina |
| **TMDL via `getDefinition` do Fabric** | é texto, sem linhas de dados, no mesmo formato do PBIP e do Git do Fabric: dá para ler, comparar e alterar |
| **Alterar o modelo publicado em vez de republicar** | `updateDefinition` mantém o identificador, o link, as assinaturas e as automações que atualizam o modelo por API |
| **Cópias com sufixo para testar** | a mudança é ensaiada numa cópia "- Dataverse", comparada com o original, e só depois aplicada no original |
| **Fluxos de dados novos num workspace novo** | os fluxos antigos continuam intactos para comparação e rollback |
| **Client público da Azure CLI** | dispensa registrar aplicativo no Entra ID; se o acesso condicional bloquear, há duas alternativas por variável de ambiente |
