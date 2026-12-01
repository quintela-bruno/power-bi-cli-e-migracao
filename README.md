<!-- portfolio:topo:inicio -->
<div align="center">

<a href="https://github.com/quintela-bruno"><img src="https://img.shields.io/badge/Portfolio-Bruno%20Quintela-4F46E5?style=flat-square&logo=github&logoColor=white" alt="Portfolio of Bruno Quintela"></a>
<img src="https://img.shields.io/badge/Track%202-Data%2C%20BI%20and%20governance-D97706?style=flat-square" alt="Track 2: Data, BI and governance">
<img src="https://img.shields.io/badge/project-7%20of%2018-64748B?style=flat-square" alt="Project 7 of 18">
<a href="https://www.linkedin.com/in/bruno-quintela-ai-automation/"><img src="https://img.shields.io/badge/LinkedIn-Bruno%20Quintela-0A66C2?style=flat-square" alt="LinkedIn of Bruno Quintela"></a>

# 📊 CLI do Power BI

### Python CLI and AI agents that inventory, repair and migrate ~400 Power BI reports

🇧🇷 Inventário, espelho e migração segura de relatórios e painéis

<p>
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@v2.16.0/icons/python/python-original.svg" height="40" alt="Python" title="Python">&nbsp;&nbsp;
  <img src="https://upload.wikimedia.org/wikipedia/commons/c/cf/New_Power_BI_Logo.svg" height="40" alt="Power BI" title="Power BI">&nbsp;&nbsp;
  <img src="https://upload.wikimedia.org/wikipedia/commons/8/8c/Microsoft_Entra_ID_color_icon.svg" height="40" alt="Microsoft Entra ID" title="Microsoft Entra ID">&nbsp;&nbsp;
  <img src="https://cdn.simpleicons.org/snowflake" height="40" alt="Snowflake" title="Snowflake">
</p>

<img src="https://img.shields.io/badge/status-in%20use-16A34A?style=for-the-badge" alt="status: in use">
<img src="https://img.shields.io/badge/my%20role-author-4F46E5?style=for-the-badge" alt="my role: author">
<img src="https://img.shields.io/badge/snapshot-Nov%202026-475569?style=for-the-badge" alt="snapshot: Nov 2026">

**[👀 Quick view](#quick-view--visão-rápida)** &nbsp;·&nbsp; **[🛠️ Technical view](#technical-view--visão-técnica)** &nbsp;·&nbsp; **[📚 Docs](#full-documentation--documentação-completa)** &nbsp;·&nbsp; **[🧭 Other projects](#keep-exploring--continue-navegando)**

</div>

> [!NOTE]
> This repository documents the project: what it does, how it was built and what my role was. The source code is
> proprietary and not published; identifiers, secrets and personal data were removed.
>
> 🇧🇷 Este repositório documenta o projeto: o que ele faz, como foi construído e qual foi o meu papel. O código-fonte
> é proprietário e não é publicado; identificadores, segredos e dados pessoais foram removidos.

<!-- portfolio:topo:fim -->

## Quick view · Visão rápida

### What it is · O que é

Power BI operated by AI agents: a Python CLI I built on top of the Power BI and Fabric REST APIs, driven by me and by
AI agents (Claude Code), that inventories, mirrors, diagnoses, repairs, updates and migrates the analytics estate of
Descomplica, the edtech where I work as Lead AI Engineer. With it I led the migration of 11 dashboards
to the new data platform, with 698 measures reconciled one by one.

🇧🇷 Power BI operado por agentes de IA: uma CLI em Python que construí sobre as APIs REST do Power BI e do Fabric,
operada por mim e por agentes de IA (Claude Code), que faz inventário, espelho versionado, diagnóstico, reparos,
atualizações e migração de fonte dos relatórios da Descomplica, edtech onde atuo como Lead AI Engineer. Com ela, conduzi a migração de 11 painéis para a nova plataforma de dados, com 698 medidas conferidas uma
a uma.

### The problem · Que problema resolve

About 400 reports to maintain, a lean team, and no consolidated answer to basic questions: which reports are used,
where each number comes from, how healthy each refresh schedule is. At the same time the legacy warehouse was being
retired, and the dashboards had to switch to the new source without breaking the link people use, without losing
access rules and with every number proven equal. Doing that by hand in the UI, report by report, would be slow, risky
and hard to roll back.

🇧🇷 Cerca de 400 relatórios para manter, um time enxuto e nenhuma visão consolidada para perguntas básicas: quais
relatórios são usados, de onde vem cada número, qual a saúde de cada agenda de atualização. Ao mesmo tempo, o
warehouse antigo ia ser desligado, e os painéis precisavam trocar de fonte sem quebrar o link que as pessoas usam, sem
perder as regras de acesso e com cada número provado igual. Fazer isso à mão na interface, relatório por relatório,
seria lento, arriscado e difícil de reverter.

### How it works · Como funciona

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontFamily": "Segoe UI, Helvetica, Arial, sans-serif", "fontSize": "14px", "primaryColor": "#EEF2FF", "primaryTextColor": "#0F172A", "primaryBorderColor": "#6366F1", "lineColor": "#64748B", "clusterBkg": "#F8FAFC", "clusterBorder": "#CBD5E1", "edgeLabelBackground": "#FFFFFF", "tertiaryColor": "#F1F5F9"}, "flowchart": {"curve": "basis", "wrappingWidth": 150, "nodeSpacing": 28, "rankSpacing": 36, "padding": 10}}}%%
flowchart LR
  cmd["🤖 Engineer or<br/>AI agent<br/>runs the CLI"] --> inv["📋 Inventory,<br/>versioned mirror,<br/>diagnostics"]
  inv --> ens["🧪 Change<br/>rehearsed<br/>on a copy"]
  ens --> cmp["⚖️ DAX check,<br/>measure by<br/>measure"]
  cmp --> pub["📊 Original<br/>switched: same<br/>link and access"]
  class cmd,pub canal
  class ens app
  class cmp seg
  class inv destaque
  classDef canal fill:#E0F2FE,stroke:#0284C7,color:#0C4A6E,stroke-width:1.5px
  classDef app fill:#DCFCE7,stroke:#16A34A,color:#14532D,stroke-width:1.5px
  classDef seg fill:#FEE2E2,stroke:#DC2626,color:#7F1D1D,stroke-width:1.5px
  classDef destaque fill:#4F46E5,stroke:#312E81,color:#FFFFFF,stroke-width:2px
```

Reads come first: inventory, a versioned mirror of every report and model, and lineage down to the warehouse views.
Every write is rehearsed on a copy, compared against the original with DAX and only then applied, always with a
backup to roll back. The HTTP client is write-locked by design: nothing changes in Power BI unless that exact
operation was explicitly released.

🇧🇷 Primeiro vem a leitura: inventário, espelho versionado de cada relatório e modelo e linhagem até as views do
warehouse. Toda escrita é ensaiada numa cópia, comparada com o original por DAX e só então aplicada, sempre com backup
para voltar. O cliente HTTP é travado para escrita por construção: nada muda no Power BI sem que aquela operação exata
tenha sido liberada de propósito.

### Results · Resultados

- Full inventory of the Power BI estate: 50 workspaces, 400 reports, 391 semantic models and 117 dataflows.<br>🇧🇷 Inventário completo do Power BI: 50 workspaces, 400 relatórios, 391 modelos semânticos e 117 fluxos de dados.
- Versioned mirror: 165 models in TMDL plus reports in RDL, about 4,100 files.<br>🇧🇷 Espelho versionado: 165 modelos em TMDL e relatórios em RDL, cerca de 4.100 arquivos.
- 11 dashboards migrated to the new data platform with the same link, sharing and row-level security.<br>🇧🇷 11 painéis migrados para a nova plataforma de dados com o mesmo link, os mesmos acessos e a mesma segurança por linha (RLS).
- 698 measures reconciled with DAX: 164 in the corporate-solutions (B2B) dashboards and 534 in the monthly management report.<br>🇧🇷 698 medidas conferidas por DAX: 164 nos painéis da área corporativa e 534 no relatório mensal de gestão.
- Refresh health audited across the estate: 13 models with refresh disabled identified and handled.<br>🇧🇷 Saúde das atualizações auditada em todo o ambiente: 13 modelos com refresh desabilitado identificados e tratados.
- Migration delivered in about ten days, with rollback guaranteed at every step.<br>🇧🇷 Migração entregue em cerca de dez dias, com volta garantida em cada passo.

### My role · Meu papel

My project end to end. I designed and built the CLI, defined the write-lock model and the rules the AI agents follow,
and led the migration from lineage analysis to sign-off with the business area. I used Claude Code both as a
development pair and as an operator under written rules. The target data comes from the Dataverse platform, led by
José Gomes; I added to it several of the tables and fixes the dashboards needed (see `dataverse-plataforma-de-dados`
in this portfolio).

🇧🇷 Projeto meu de ponta a ponta. Desenhei e construí a CLI, defini o modelo de trava de escrita e as regras que os
agentes de IA seguem, e conduzi a migração da análise de linhagem até a validação com a área de negócio. Usei o Claude
Code como par de desenvolvimento e como operador sob regras escritas. Os dados de destino vêm da plataforma Dataverse,
liderada por José Gomes; acrescentei lá várias das tabelas e correções de que os painéis precisavam (ver
`dataverse-plataforma-de-dados` neste portfólio).

### Skills · Habilidades demonstradas

- Business Intelligence (Power BI, Microsoft Fabric, DAX, TMDL).<br>🇧🇷 Business Intelligence (Power BI, Microsoft Fabric, DAX, TMDL).
- AI agents for operations (Claude Code).<br>🇧🇷 Agentes de IA na operação (Claude Code).
- Python CLI development.<br>🇧🇷 Desenvolvimento de CLI em Python.
- REST API automation (Power BI and Fabric).<br>🇧🇷 Automação com APIs REST (Power BI e Fabric).
- Data migration with automated reconciliation.<br>🇧🇷 Migração de dados com conferência automatizada.
- Data and access governance.<br>🇧🇷 Governança de dados e de acessos.
- Applied security: least privilege, write-locked client, SSO.<br>🇧🇷 Segurança aplicada: menor privilégio, cliente travado para escrita, SSO.
- Data protection (LGPD).<br>🇧🇷 Proteção de dados (LGPD).

### Status · Status

**In use; migration completed** in November 2026. Snapshot: November 2026.

🇧🇷 **Em uso; migração concluída** em novembro de 2026. Retrato de novembro de 2026.

---

## Technical view · Visão técnica

### Technical summary · Resumo técnico

Single-module Python CLI (`requests` + MSAL) over the Power BI and Fabric REST APIs. It authenticates via SSO with the
Azure CLI public client and keeps the token in a DPAPI-encrypted cache outside the repository. The HTTP client is
read-only by construction: any method other than GET is blocked, except two read POSTs (`getDefinition` and
`executeQueries`) and the exact URLs each write command releases at runtime, after printing the plan and receiving
`--yes`. It builds the inventory, a parallel and resumable local mirror (`.pbix`, `.rdl`, TMDL, JSON) and supports
free GET investigation (admin activity log, dataflow → model links, refresh history). For the migration it imports
Gen1 dataflows (`model.json`), swaps the TMDL definition of published models with SHA-256 base check and backup,
copies reports as PBIR, moves `.pbix` with data, copies schedules and compares measures through DAX.

🇧🇷 CLI em Python (um único módulo, `requests` + MSAL) sobre as APIs REST do Power BI e do Fabric. Autentica por SSO
com o client público da Azure CLI e guarda o token em cache criptografado por DPAPI fora do repositório. O cliente HTTP
é somente leitura por construção: qualquer método diferente de GET é bloqueado, exceto dois POSTs de leitura
(`getDefinition` e `executeQueries`) e as URLs exatas que cada comando de escrita libera em tempo de execução, depois
de mostrar o plano e receber `--yes`. Faz inventário, espelho local (`.pbix`, `.rdl`, TMDL, JSON) em paralelo e com
retomada, e investigação livre por GET (log de atividades do administrador, vínculos fluxo → modelo, histórico de
refresh). Para a migração, importa fluxos Gen1 (`model.json`), troca a definição TMDL de modelos publicados com
conferência por SHA-256 e backup, copia relatórios em PBIR, move `.pbix` com dados, copia agendas e compara medidas
por DAX.

### Architecture · Arquitetura completa

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontFamily": "Segoe UI, Helvetica, Arial, sans-serif", "fontSize": "14px", "primaryColor": "#EEF2FF", "primaryTextColor": "#0F172A", "primaryBorderColor": "#6366F1", "lineColor": "#64748B", "clusterBkg": "#F8FAFC", "clusterBorder": "#CBD5E1", "edgeLabelBackground": "#FFFFFF", "tertiaryColor": "#F1F5F9"}, "flowchart": {"curve": "basis", "wrappingWidth": 150, "nodeSpacing": 28, "rankSpacing": 36, "padding": 10}}}%%
flowchart TB
  subgraph OPS["Operators   "]
    OP["Data engineer"]
    AG["AI agents<br/>Claude Code"]
  end
  subgraph CLI["Python CLI   "]
    RD["Read: inventory, mirror,<br/>lineage, diagnostics"]
    WR["Controlled writes:<br/>update-model, copy and<br/>move report, dataflows,<br/>schedules, access"]
    HC["HTTP client<br/>write lock, backoff,<br/>long-running ops"]
  end
  subgraph SEC["Security   "]
    MSAL["MSAL SSO<br/>Azure CLI public client"]
    DPAPI[("DPAPI token cache")]
    GUARD["Exact-URL release,<br/>--yes, SHA-256 check"]
  end
  subgraph MS["Microsoft cloud   "]
    ENTRA["Entra ID"]
    API["Power BI REST API<br/>incl. admin · Fabric REST API"]
    SM["Semantic models, reports,<br/>Gen1 dataflows"]
  end
  subgraph SF["Snowflake   "]
    NEW[("New account<br/>Dataverse data product")]
    OLD[("Legacy account<br/>retired")]
  end
  subgraph LOC["Local repository   "]
    MIR[("Versioned mirror<br/>TMDL and RDL in Git,<br/>.pbix kept out")]
    BK[("Backups, DAX diffs,<br/>inventory")]
  end
  OPS -->|"commands"| CLI
  RD --> HC
  WR --> HC
  CLI -->|"token and guards"| SEC
  CLI -->|"REST"| MS
  MS -->|"dataflows read"| SF
  CLI -->|"mirror and backups"| LOC
  class OP canal
  class AG ia
  class RD,WR app
  class MSAL,DPAPI,GUARD,ENTRA seg
  class API,SM ext
  class NEW,OLD,MIR,BK dados
  class HC destaque
  style OPS fill:#F0F9FF,stroke:#0284C7,stroke-width:1.5px,color:#0C4A6E
  style CLI fill:#F0FDF4,stroke:#16A34A,stroke-width:1.5px,color:#14532D
  style SEC fill:#FEF2F2,stroke:#DC2626,stroke-width:1.5px,color:#7F1D1D
  style MS fill:#FAFAF9,stroke:#78716C,stroke-width:1.5px,color:#1C1917
  style SF fill:#FFFBEB,stroke:#D97706,stroke-width:1.5px,color:#78350F
  style LOC fill:#FFFBEB,stroke:#D97706,stroke-width:1.5px,color:#78350F
  classDef canal fill:#E0F2FE,stroke:#0284C7,color:#0C4A6E,stroke-width:1.5px
  classDef app fill:#DCFCE7,stroke:#16A34A,color:#14532D,stroke-width:1.5px
  classDef dados fill:#FEF3C7,stroke:#D97706,color:#78350F,stroke-width:1.5px
  classDef ia fill:#F3E8FF,stroke:#9333EA,color:#581C87,stroke-width:1.5px
  classDef seg fill:#FEE2E2,stroke:#DC2626,color:#7F1D1D,stroke-width:1.5px
  classDef ext fill:#F5F5F4,stroke:#78716C,color:#1C1917,stroke-dasharray:4 3
  classDef destaque fill:#4F46E5,stroke:#312E81,color:#FFFFFF,stroke-width:2px
```

### Main pipeline · Pipeline principal

Migrating one dashboard, from discovery to cleanup: everything is rehearsed on a copy and compared measure by measure
before the original is touched, and the original changes without changing its ID. Every stage has a backup to roll
back.

🇧🇷 A migração de cada painel, do levantamento à limpeza: tudo é ensaiado numa cópia e comparado medida a medida antes
de tocar no original, que muda sem trocar o identificador. Cada etapa tem backup para voltar.

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontFamily": "Segoe UI, Helvetica, Arial, sans-serif", "fontSize": "14px", "primaryColor": "#EEF2FF", "primaryTextColor": "#0F172A", "primaryBorderColor": "#6366F1", "lineColor": "#64748B", "clusterBkg": "#F8FAFC", "clusterBorder": "#CBD5E1", "edgeLabelBackground": "#FFFFFF", "tertiaryColor": "#F1F5F9"}, "flowchart": {"curve": "basis", "wrappingWidth": 150, "nodeSpacing": 28, "rankSpacing": 36, "padding": 10}}}%%
flowchart TB
  subgraph F1["1 · Discovery, read-only   "]
    lin["Lineage<br/>models, dataflows, views"]
    uso["Real usage<br/>28-day activity log"]
    sau["Health<br/>stalled refresh"]
  end
  subgraph F2["2 · Rehearsal next to the original   "]
    flx["New Gen1 dataflows in a separate workspace<br/>same columns as the legacy views"]
    cop["Rehearsal copy<br/>PBIR + model pointed at the new dataflows"]
    cmp{"DAX measure by measure<br/>original = copy?"}
    fix["Explain the gap or fix it in the warehouse<br/>PR, dbt build, new dataflow version"]
  end
  subgraph F3["3 · Cutover on the original   "]
    leg["Legacy copy with prior data<br/>and definition backup"]
    upd["update-model on the original<br/>hash check and --yes"]
    ref["Refresh and new comparison<br/>164 and 534 measures equal"]
  end
  subgraph F4["4 · Closure   "]
    val["Business sign-off"]
    lim["Cleanup: copies deleted,<br/>access restored, weekday schedules"]
  end
  lin & uso & sau --> flx
  flx --> cop --> cmp
  cmp -->|"differs"| fix --> flx
  cmp -->|"equal"| leg --> upd --> ref --> val --> lim
  class val canal
  class flx,cop,lim app
  class lin,fix dados
  class leg seg
  class uso,sau,ref obs
  class cmp,upd destaque
  style F1 fill:#F0FDFA,stroke:#0D9488,stroke-width:1.5px,color:#134E4A
  style F2 fill:#F0FDF4,stroke:#16A34A,stroke-width:1.5px,color:#14532D
  style F3 fill:#FEF2F2,stroke:#DC2626,stroke-width:1.5px,color:#7F1D1D
  style F4 fill:#F0F9FF,stroke:#0284C7,stroke-width:1.5px,color:#0C4A6E
  classDef canal fill:#E0F2FE,stroke:#0284C7,color:#0C4A6E,stroke-width:1.5px
  classDef app fill:#DCFCE7,stroke:#16A34A,color:#14532D,stroke-width:1.5px
  classDef dados fill:#FEF3C7,stroke:#D97706,color:#78350F,stroke-width:1.5px
  classDef seg fill:#FEE2E2,stroke:#DC2626,color:#7F1D1D,stroke-width:1.5px
  classDef obs fill:#CCFBF1,stroke:#0D9488,color:#134E4A,stroke-width:1.5px
  classDef destaque fill:#4F46E5,stroke:#312E81,color:#FFFFFF,stroke-width:2px
```

### Stack · Stack

| Layer · Camada | Technologies · Tecnologias | Purpose · Para quê |
|---|---|---|
| Language<br>🇧🇷 Linguagem | Python 3.11, `requests`, `argparse`, `ThreadPoolExecutor` | Single CLI, parallel downloads<br>🇧🇷 uma CLI única, downloads em paralelo |
| Authentication<br>🇧🇷 Autenticação | MSAL, Azure CLI public client, DPAPI | SSO without registering an app; token protected by the OS<br>🇧🇷 SSO sem registrar app; token protegido pelo sistema operacional |
| APIs | Power BI REST (incl. admin), Fabric REST | Inventory, export, definitions, import, schedules, DAX<br>🇧🇷 inventário, export, definições, importação, agendas, DAX |
| Formats<br>🇧🇷 Formatos | TMDL, PBIR, `.pbix`, `.rdl`, `model.json` (Gen1), Power Query M | Models as text, dataflows and reports<br>🇧🇷 modelos em texto, fluxos e relatórios |
| Query<br>🇧🇷 Consulta | DAX via `executeQueries` | Measure comparison between original and copy<br>🇧🇷 comparação de medidas entre original e cópia |
| Target data<br>🇧🇷 Dados de destino | Snowflake (Dataverse data product), BI read role | New source for the dashboards<br>🇧🇷 fonte nova dos painéis |
| AI agents<br>🇧🇷 Agentes de IA | Claude Code | Development pair and operator under written rules<br>🇧🇷 par de desenvolvimento e operador sob regras escritas |

### Engineering highlights · Destaques de engenharia

- **Read-only HTTP client** → the account is admin on almost every workspace → no unreleased write ever leaves the machine.<br>🇧🇷 **Cliente HTTP somente leitura** → a conta é administradora de quase todos os workspaces → nenhuma escrita não liberada sai da máquina.
- **Writes released per exact URL, command by command, with a plan before `--yes`** → each new write capability was a recorded decision → 16 write commands, each with its own guard.<br>🇧🇷 **Escrita liberada por URL exata, comando a comando, com plano antes do `--yes`** → cada nova capacidade de escrita foi uma decisão registrada → 16 comandos de escrita, todos com trava própria.
- **`updateDefinition` with SHA-256 check of the published definition and backup** → republishing from Desktop changes the ID and breaks links, subscriptions and automations → dashboards migrated with the same link and the same RLS.<br>🇧🇷 **`updateDefinition` com conferência por SHA-256 da definição publicada e backup** → republicar pelo Desktop troca o identificador e quebra link, assinatura e automação → painéis migrados com o mesmo link e a mesma RLS.
- **Rehearsal copy and DAX comparison measure by measure** → the benchmark is the number the dashboard used to show → 164 and 534 measures equal before closing.<br>🇧🇷 **Ensaio em cópia e comparação por DAX medida a medida** → a régua é o número que o painel mostrava → 164 e 534 medidas iguais antes de encerrar.
- **New dataflows in a separate workspace, with the same columns as the legacy views** → models and measures need no change → rollback is pointing back to the old dataflow, which was never touched.<br>🇧🇷 **Fluxos novos em workspace separado, com as mesmas colunas das views antigas** → modelos e medidas não precisam mudar → rollback é voltar a apontar para o fluxo antigo, que nunca foi tocado.
- **`move-report` in five steps (export with data, backup, import, check, delete)** → consolidate without risk of losing a report → 15 reports consolidated into a legacy workspace.<br>🇧🇷 **`move-report` em cinco tempos (export com dados, backup, import, conferência, exclusão)** → consolidar sem risco de perder relatório → 15 relatórios consolidados num workspace de legado.
- **Dataflow schedule rebuilt from run history** → the API does not return Gen1 dataflow schedules → new dataflows run at the same time as the old ones.<br>🇧🇷 **Agenda de fluxo reconstruída pelo histórico de execuções** → a API não devolve a agenda de fluxos Gen1 → fluxos novos no mesmo horário dos antigos.
- **Access removed and restored from backup** → external partners could not see a dashboard in transition → access restored at the end from the backup file.<br>🇧🇷 **Retirada e devolução de acessos por backup** → parceiros externos não podiam ver painel em transição → acessos devolvidos ao fim a partir do arquivo de backup.
- **Resilient mirror** → thousands of exports run against service-side limits → per-item log, resume, backoff on 429, disk lock and Windows long paths.<br>🇧🇷 **Espelho resiliente** → milhares de exports rodam contra limites do serviço → log por item, retomada, backoff em 429, trava de disco e caminhos longos no Windows.

### Technical figures · Números técnicos

| Metric · Medida | Value · Valor |
|---|---|
| Inventory (Oct 2026)<br>🇧🇷 Inventário (out/2026) | 50 workspaces, 400 reports, 391 models, 117 dataflows<br>🇧🇷 50 workspaces, 400 relatórios, 391 modelos, 117 fluxos |
| Full mirror<br>🇧🇷 Espelho completo | 47 workspaces, 146 `.pbix`, 11 `.rdl`, 165 models in TMDL (about 4,100 files), 6.6 GB<br>🇧🇷 47 workspaces, 146 `.pbix`, 11 `.rdl`, 165 modelos em TMDL (cerca de 4.100 arquivos), 6,6 GB |
| Commands<br>🇧🇷 Comandos | 8 read and session, 16 controlled write<br>🇧🇷 8 de leitura e sessão, 16 de escrita controlada |
| Scope lineage<br>🇧🇷 Linhagem do escopo | 24 models → 21 dataflows → 128 views<br>🇧🇷 24 modelos → 21 fluxos → 128 views |
| Dashboards migrated<br>🇧🇷 Painéis migrados | 10 corporate-solutions (B2B) dashboards and the monthly management report<br>🇧🇷 10 da área corporativa e o relatório mensal de gestão |
| Reconciliation<br>🇧🇷 Conferência | 698 measures equal: 164 (corporate) and 534 (monthly report)<br>🇧🇷 698 medidas iguais: 164 (corporativo) e 534 (relatório mensal) |
| New dataflows<br>🇧🇷 Fluxos novos | 12 rebuilt in the first wave, others later; definitions versioned v5 to v9<br>🇧🇷 12 recriados na primeira leva e outros depois; definições versionadas de v5 a v9 |
| `getDefinition` | about 20 s per model on shared capacity<br>🇧🇷 cerca de 20 s por modelo, em capacidade compartilhada |

### Challenges solved · Desafios resolvidos

- **Migrating without changing the link.** Republishing would change the model ID. → Swap the TMDL definition of the published model, with base hash and backup. → Same link, subscriptions, automations and RLS roles.<br>🇧🇷 **Migrar sem trocar o link.** Republicar mudaria o identificador do modelo. → Troca da definição TMDL do modelo publicado, com hash da base e backup. → Mesmo link, assinaturas, automações e funções de RLS.
- **Proving the new number is right.** → A copy of each dashboard reading the new source, with DAX evaluating every measure on both sides and every gap explained. → Every gap explained; the ones that called for it became versioned adjustments in the warehouse, delivered before cutover.<br>🇧🇷 **Provar que o número novo está certo.** → Cópia de cada painel lendo a fonte nova e DAX avaliando todas as medidas nos dois lados, com cada diferença explicada. → Todas as diferenças explicadas; as que pediam ajuste viraram mudanças versionadas no warehouse, entregues antes da virada.
- **Power Query privacy isolation between sources.** → Source-combination flag in `model.json` and table reads by navigation, with no native query. → Imported dataflows refreshing without intervention.<br>🇧🇷 **Isolamento de fontes do Power Query entre consultas.** → Sinalizador de combinação de fontes no `model.json` e leitura das tabelas por navegação, sem consulta nativa. → Fluxos importados atualizando sem intervenção.
- **Refresh health across 400 reports.** → Refresh history crossed with the activity log. → 13 models with refresh disabled and automations without readers identified, plus a plan to freeze or retire what was unused.<br>🇧🇷 **Saúde das atualizações em 400 relatórios.** → Cruzamento do histórico de refresh com o log de atividades. → 13 modelos com refresh desabilitado e automações sem leitor identificados, e o plano de congelar ou desligar o que não era usado.

## Full documentation · Documentação completa

| Document · Documento | What the specialist finds · O que o especialista encontra |
|---|---|
| [01 — Overview and scope · Visão geral e escopo](docs/01-visao-geral-e-escopo.md) | Context, problem, goals, scope and non-functional requirements<br>🇧🇷 Contexto, problema, objetivos, escopo e requisitos não funcionais |
| [02 — Architecture · Arquitetura](docs/02-arquitetura.md) | Context, components, local deployment and sequences for mirror, definition swap and report move<br>🇧🇷 Contexto, componentes, implantação local e sequências de espelho, troca de definição e movimentação |
| [03 — Features · Funcionalidades](docs/03-funcionalidades.md) | Catalog of read and write commands, with the guards of each one<br>🇧🇷 Catálogo dos comandos de leitura e de escrita, com as travas de cada um |
| [04 — Data and integrations · Dados e integrações](docs/04-dados-e-integracoes.md) | APIs, formats, lineage, connection to the new warehouse and scale<br>🇧🇷 APIs, formatos, linhagem levantada, conexão com o warehouse novo e escala |
| [06 — Security and privacy · Segurança e privacidade](docs/06-seguranca-e-privacidade.md) | Authentication, write lock, LGPD, access governance and threats<br>🇧🇷 Autenticação, trava de escrita, LGPD, governança de acessos e ameaças |
| [07 — Observability and operations · Observabilidade e operação](docs/07-observabilidade-e-operacao.md) | Logs, resilience, operational findings, schedules and troubleshooting runbook<br>🇧🇷 Registros, resiliência, achados de operação, agendas e runbook de problemas |
| [09 — Decisions and lessons · Decisões e aprendizados](docs/09-decisoes-e-aprendizados.md) | Decisions, trade-offs, problems solved and lessons<br>🇧🇷 Decisões, trade-offs, problemas resolvidos e lições |
| [10 — Dashboard migration · Migração dos painéis](docs/10-migracao-dos-paineis.md) | The migration as a project: discovery, rehearsal, comparison, cutover, rollback and outcome<br>🇧🇷 A migração como projeto: levantamento, ensaio, comparação, virada, rollback e resultado |

<!-- portfolio:rodape:inicio -->

---

<div align="center">

## Keep exploring · Continue navegando

<a href="https://github.com/quintela-bruno/dataverse-plataforma-de-dados">⬅️ 🗄️ <b>Dataverse</b></a> &nbsp;&nbsp;|&nbsp;&nbsp; <a href="https://github.com/quintela-bruno">🏠 <b>Full portfolio · Portfólio completo</b></a> &nbsp;&nbsp;|&nbsp;&nbsp; <a href="https://www.linkedin.com/in/bruno-quintela-ai-automation/">💼 <b>LinkedIn</b></a> &nbsp;&nbsp;|&nbsp;&nbsp; <a href="https://github.com/quintela-bruno/lens-finops-ia"><b>Lens</b> 💸 ➡️</a>

</div>

| 🚀 **Product platforms**<br>🇧🇷 Plataformas de produto | 📊 **Data, BI and governance**<br>🇧🇷 Dados, BI e governança | ⚙️ **Automation and infrastructure**<br>🇧🇷 Automação e infraestrutura | 🤖 **Applied AI and agents**<br>🇧🇷 IA aplicada e agentes |
|:--|:--|:--|:--|
| [💬 DescoFlow](https://github.com/quintela-bruno/descoflow-atendimento-omnichannel-ia) | [🗄️ Dataverse](https://github.com/quintela-bruno/dataverse-plataforma-de-dados) | [☸️ n8n no Amazon EKS](https://github.com/quintela-bruno/n8n-queue-mode-eks) | [📣 HQ Agents](https://github.com/quintela-bruno/agentes-marketing-social) |
| [📈 Desco Business](https://github.com/quintela-bruno/desco-business-plataforma-kpis) | 📍 **📊 CLI do Power BI** | [⚡ Catálogo de automações n8n](https://github.com/quintela-bruno/n8n-automacoes-catalogo) | [🔎 Auditoria SEO, GEO e AEO](https://github.com/quintela-bruno/agentes-auditoria-seo-geo-aeo) |
| [🎯 Zé Spot](https://github.com/quintela-bruno/zespot-crm-e-analytics) | [💸 Lens](https://github.com/quintela-bruno/lens-finops-ia) | [✍️ Blog automático](https://github.com/quintela-bruno/n8n-blog-postagem-automatica) | [🧪 Matrix](https://github.com/quintela-bruno/matrix-simulacao-de-publico) |
| [📝 MeuCurri](https://github.com/quintela-bruno/meucurri-curriculo-com-ia) | [🔐 Automação LGPD](https://github.com/quintela-bruno/n8n-lgpd-anonimizacao) | [📱 Agente da Meta](https://github.com/quintela-bruno/meta-business-agente-operacional) | [🧠 AndreIA Analyst](https://github.com/quintela-bruno/andreia-analyst-extensao-chrome) |
| [🏆 Arena](https://github.com/quintela-bruno/arena-jogo-educacional) |   |   | [🎨 Brand kit para IA](https://github.com/quintela-bruno/brand-kit-design-system-para-ia) |

<p align="center"><sub>Portfolio documentation by Bruno Quintela · proprietary source code, publication authorized by the company · snapshot of Nov 2026<br>🇧🇷 Documentação de portfólio de Bruno Quintela · código-fonte proprietário, publicação autorizada pela empresa · retrato de nov/2026</sub></p>

<!-- portfolio:rodape:fim -->
