# 04 — Dados e integrações

## APIs usadas

| API | Operações | Uso |
|---|---|---|
| Power BI REST | listar workspaces, relatórios, painéis, modelos, fluxos e usuários | inventário e resolução de nomes |
| Power BI REST | exportar relatório (`.pbix` ou `.rdl`) | espelho local e backups |
| Power BI REST | histórico e agenda de atualização de modelos e fluxos | saúde, cópia de agenda |
| Power BI REST | vínculos de um modelo com os fluxos de que depende | linhagem |
| Power BI REST | `executeQueries` (DAX) | comparação de medidas; tratada como leitura |
| Power BI REST | importação de `.pbix` e de `model.json` | cópia e movimentação de relatórios, criação de fluxos |
| Power BI REST (admin) | log de atividades | uso real dos relatórios nos últimos 28 dias |
| Fabric REST | itens e pastas de cada workspace (paginados) | índice fiel à web, com pastas |
| Fabric REST | `getDefinition` de modelos (TMDL) e relatórios (PBIR) | definição em texto, operação longa |
| Fabric REST | `updateDefinition` e criação de itens | repontar modelos e copiar relatórios |
| Microsoft Entra ID | OAuth 2.0 com MSAL | um login com escopos do Power BI e do Fabric |

## Formatos

| Formato | O que é | Tem dados? |
|---|---|---|
| `.pbix` | relatório com modelo importado | **sim**: as linhas das tabelas; por isso nunca vai para o git |
| `.rdl` | relatório paginado | não |
| TMDL | definição do modelo semântico em texto: tabelas, colunas, relações, medidas DAX, consultas Power Query M, funções de RLS | não, mas tem nomes de servidor e de tabelas internas |
| PBIR | definição do relatório em texto | não |
| `model.json` (fluxo Gen1) | entidades do fluxo de dados com o Power Query M de cada uma | não |

## Linhagem levantada

Antes de migrar, a linhagem de cada painel foi montada de ponta a ponta, só com leitura:

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontFamily": "Segoe UI, Helvetica, Arial, sans-serif", "fontSize": "14px", "primaryColor": "#EEF2FF", "primaryTextColor": "#0F172A", "primaryBorderColor": "#6366F1", "lineColor": "#64748B", "clusterBkg": "#F8FAFC", "clusterBorder": "#CBD5E1", "edgeLabelBackground": "#FFFFFF", "tertiaryColor": "#F1F5F9"}, "flowchart": {"curve": "basis", "wrappingWidth": 150, "nodeSpacing": 28, "rankSpacing": 36, "padding": 10}}}%%
flowchart LR
  V[("views do warehouse antigo")] -->|"M de cada entidade"| F["fluxos de dados Gen1"]
  F -->|"M de cada tabela e vínculos da API"| M["modelos semânticos"]
  M --> R["relatórios"]
  R -->|"log de atividades"| U["quem abriu, quando e como"]
  class R canal
  class V,F,M dados
  class U obs
  classDef canal fill:#E0F2FE,stroke:#0284C7,color:#0C4A6E,stroke-width:1.5px
  classDef dados fill:#FEF3C7,stroke:#D97706,color:#78350F,stroke-width:1.5px
  classDef obs fill:#CCFBF1,stroke:#0D9488,color:#134E4A,stroke-width:1.5px
```

- **Modelo → fluxo:** o M de cada tabela na definição atual dos modelos, conferido com os vínculos que a API informa.
- **Fluxo → warehouse:** o M de cada entidade dos fluxos, navegando banco → schema → view.
- **Tabelas derivadas:** tabelas de modelo montadas a partir de outra tabela (mesclagem, referência, dimensão tirada da
  fato) foram marcadas, porque também são afetadas quando a view muda.
- **Fontes fora do warehouse:** planilhas em nuvem lidas por alguns fluxos, listadas à parte.

Resultado para o escopo da migração (17 workspaces da área corporativa e o relatório mensal de gestão): 24 modelos
dependiam de 21 fluxos, que liam 128 views do warehouse antigo; um modelo lia o warehouse direto, sem fluxo.

## Conexão com o warehouse novo

- Os fluxos novos leem o banco do produto na conta Snowflake nova, com o papel de leitura do BI e o warehouse dele.
  Esse papel não lê dado pessoal, salvo duas views liberadas por objeto (o e-mail do aluno de contratos corporativos e
  o responsável comercial do convênio), decididas e versionadas no projeto do warehouse.
- Cada entidade nova devolve **as mesmas colunas da view antiga**, com o mesmo nome, ordem e tipo; coluna sem par na
  fonte nova vem nula. Assim o modelo e as medidas DAX não precisam mudar.
- Onde possível, os fluxos leem as tabelas por navegação, sem consulta nativa, o que dispensa aprovação manual no
  Service.
- A credencial OAuth do Snowflake é configurada pela web uma vez por fonte (servidor e warehouse) e vale para todos os
  itens da conta de serviço com a mesma fonte.

Pipeline de dados dos painéis migrados, da fonte ao relatório:

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontFamily": "Segoe UI, Helvetica, Arial, sans-serif", "fontSize": "14px", "primaryColor": "#EEF2FF", "primaryTextColor": "#0F172A", "primaryBorderColor": "#6366F1", "lineColor": "#64748B", "clusterBkg": "#F8FAFC", "clusterBorder": "#CBD5E1", "edgeLabelBackground": "#FFFFFF", "tertiaryColor": "#F1F5F9"}, "flowchart": {"curve": "basis", "wrappingWidth": 150, "nodeSpacing": 28, "rankSpacing": 36, "padding": 10}}}%%
flowchart LR
  subgraph FON["Fontes   "]
    NEW[("Snowflake, conta nova: produto do Dataverse")]
    OLD[("Snowflake, conta antiga: views legadas")]
  end
  subgraph TRF["Transformação no Power BI   "]
    FLX["Fluxos Gen1 novos, em workspace separado"]
    ANT["Fluxos antigos, intactos para rollback"]
    MOD["Modelos semânticos: tabelas e expressões trocadas por updateDefinition"]
  end
  subgraph DST["Destinos   "]
    REL["Relatórios originais: mesmo link, acessos e RLS"]
    CSV[("Comparações por DAX, em CSV")]
  end
  NEW -->|"papel de leitura do BI, mesmas colunas da view antiga"| FLX
  OLD -.->|"antes"| ANT
  FLX -->|"depois"| MOD
  ANT -.->|"antes"| MOD
  MOD --> REL
  MOD -->|"executeQueries"| CSV
  class REL canal
  class MOD app
  class NEW,OLD dados
  class CSV obs
  class ANT ext
  class FLX destaque
  style FON fill:#FFFBEB,stroke:#D97706,stroke-width:1.5px,color:#78350F
  style TRF fill:#F0FDF4,stroke:#16A34A,stroke-width:1.5px,color:#14532D
  style DST fill:#F0F9FF,stroke:#0284C7,stroke-width:1.5px,color:#0C4A6E
  classDef canal fill:#E0F2FE,stroke:#0284C7,color:#0C4A6E,stroke-width:1.5px
  classDef app fill:#DCFCE7,stroke:#16A34A,color:#14532D,stroke-width:1.5px
  classDef dados fill:#FEF3C7,stroke:#D97706,color:#78350F,stroke-width:1.5px
  classDef obs fill:#CCFBF1,stroke:#0D9488,color:#134E4A,stroke-width:1.5px
  classDef ext fill:#F5F5F4,stroke:#78716C,color:#1C1917,stroke-dasharray:4 3
  classDef destaque fill:#4F46E5,stroke:#312E81,color:#FFFFFF,stroke-width:2px
```

## Escala do espelho e do inventário

| Medida | Valor |
|---|---|
| Inventário (out/2026) | 50 workspaces, 400 relatórios, 2 painéis, 391 modelos, 117 fluxos |
| Espelho completo (out/2026) | 47 workspaces: 146 relatórios `.pbix`, 11 paginados `.rdl` e 165 modelos em TMDL (cerca de 4.100 arquivos `.tmdl`), 6,6 GB |
| Itens que não exportam | 22 relatórios gerados pelo próprio serviço (métricas de uso e monitoramento de administração) |
| Relatórios sem dados no `.pbix` | 4 (modelo em formato grande ou com atualização incremental), baixados em live connect com o modelo em TMDL |
| Fluxos de dados novos | 25 definições versionadas (`model.json`), geradas por scripts e evoluídas em versões |
