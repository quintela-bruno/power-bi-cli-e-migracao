# 03 — Funcionalidades

Catálogo dos comandos da CLI. Os de leitura rodam livremente; os de escrita existem só porque a migração precisou
deles, mostram o plano sem `--yes`, liberam apenas as URLs exatas que usam e são executados só sob pedido explícito.

## Sessão

| Comando | O que faz |
|---|---|
| `login` | SSO no navegador (ou por código de dispositivo); depois, o token se renova sozinho |
| `logout` | remove a conta do cache local |
| `whoami` | mostra a conta e o tenant logados |

## Leitura

| Comando | O que faz | Detalhes |
|---|---|---|
| `workspaces` | lista os workspaces que a conta enxerga, inclusive o pessoal | `--roles` mostra o papel em cada um (direto ou via grupo); `--role admin` filtra |
| `list <workspace>` | relatórios, painéis, modelos e fluxos de um workspace | aceita nome, trecho único ou id |
| `inventory` | varre todos os workspaces e grava um inventário em Markdown e JSON | capacidade, contagens por tipo, sem campos pessoais |
| `download <workspace>` | espelha o workspace como aparece na web | `--item`, `--type`, `--all-workspaces`, `--exclude`, `--live-connect`, `--force`, `--workers`, `--min-free-gb` |
| `get <caminho ou URL>` | GET livre na API do Power BI ou numa URL do Fabric | usado para investigar: histórico de atualizações, vínculos fluxo → modelo, log de atividades do administrador |

O que o `download` grava para cada tipo de item:

| Tipo | Arquivo | Origem |
|---|---|---|
| Relatório | `.pbix` com modelo e dados (ou sem dados, em live connect) | export do Power BI |
| Relatório paginado | `.rdl` | export do Power BI |
| Modelo semântico | pasta em TMDL (tabelas, colunas, relações, medidas DAX, consultas M; sem linhas) | `getDefinition` do Fabric |
| Painel | JSON com os tiles | API do Power BI |
| Índice do workspace | JSON com tipo, pasta, id, caminho local e modelo de cada relatório | API do Fabric |
| Log | JSON acumulado, um registro por item (ok ou falha e motivo) | a própria CLI |

## Escrita controlada

| Comando | O que faz | Travas |
|---|---|---|
| `create-workspace` | cria um workspace e dá acesso nele | recusa nome que já existe |
| `add-users` | dá acesso a contas dadas em workspaces dados | só acrescenta; nunca tira nem rebaixa |
| `remove-users` | tira dos workspaces as contas cujo e-mail começa com um prefixo | grava backup antes; `--restore` devolve a partir dele e pula workspace que não existe mais |
| `create-dataflow` | importa um fluxo de dados Gen1 novo (`model.json`) | recusa nome existente; `--replace` só troca fluxo criado pela própria ferramenta (marca na descrição, mesmo dono) e mantém o id |
| `update-model` | troca a definição TMDL de um modelo publicado | recusa se o hash da definição publicada mudou; grava backup; mostra as partes que mudam e as que saem |
| `copy-report` | cria um relatório (PBIR) com um modelo novo, a partir da definição de outro | a mesma conferência de hash; o original não muda |
| `copy-pbix` | copia relatório com modelo e dados no mesmo workspace, com outro nome | export e import do `.pbix`; a origem não muda |
| `move-report` | move relatório e modelo para outro workspace | export com dados → backup → import → conferência → só então apaga na origem |
| `refresh` | atualiza um modelo | só aceita cópias com sufixo de teste e os originais já migrados (lista fechada no código); espera a atualização que começou depois do pedido |
| `copy-schedule` | copia a agenda de atualização de um modelo para outro | `--enable` liga a agenda copiada |
| `weekdays-schedule` | passa a agenda de um modelo para dias úteis, mesmo horário | só para os originais migrados |
| `copy-dataflow-schedule` | copia para um fluxo novo a agenda do fluxo de mesmo nome em outro workspace | a API não lê agenda de fluxo, então ela é reconstruída pelas execuções agendadas do histórico; `--weekdays` |
| `take-over` | assume a posse de um modelo para a conta de serviço | só para os originais da lista de migrados |
| `delete-report` | apaga um relatório e o modelo dele | só cópias com sufixo de teste ou "legado", e só se o modelo não for usado por outro relatório |
| `delete-workspace` | apaga um workspace | só se ele contiver apenas métricas de uso |
| `delete-usage-metrics` | apaga os relatórios e modelos de métricas de uso gerados pelo serviço | nunca apaga modelo que um relatório comum usa |

## Investigação com o `get`

O `get` resolveu boa parte do levantamento sem precisar de comando novo:

- **Uso real:** o log de atividades do administrador do Power BI (guarda só 28 dias) mostrou quem abriu cada relatório,
  por qual meio (workspace, link, celular, exportação, Analisar no Excel), descontando a conta de serviço e as
  atualizações automáticas.
- **Linhagem:** os vínculos fluxo → modelo informados pela API, conferidos com o Power Query M de cada tabela na
  definição atual dos modelos (os dois bateram 100%).
- **Saúde:** o histórico de atualização de cada modelo e de cada fluxo, que identificou modelos com a agenda ligada e
  o refresh desabilitado.

## Comparação de números

A consulta DAX (`executeQueries`) é tratada como leitura pelo cliente HTTP. Com ela, scripts de apoio da migração
avaliaram cada medida de cada modelo nos dois lados (original e cópia, ou antes e depois) e gravaram a comparação em
CSV. O método está em [10 — Migração dos painéis](10-migracao-dos-paineis.md).

## Códigos de saída

| Código | Significado |
|---|---|
| 0 | ok |
| 1 | erro de API ou de uso, ou algum download falhou |
| 3 | sem sessão válida: pedir login a quem é dono da conta (o agente nunca dispara login interativo) |
