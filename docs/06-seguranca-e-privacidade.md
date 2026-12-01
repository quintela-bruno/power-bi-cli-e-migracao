# 06 — Segurança e privacidade

## Autenticação

| Item | Como é |
|---|---|
| Login | SSO da Microsoft por MSAL, no navegador ou por código de dispositivo |
| Aplicativo | client público first-party da Azure CLI, já consentido para Power BI e Fabric: não exige registrar app no Entra ID |
| Escopos | Power BI e Fabric no mesmo login, sem segunda tela |
| Alternativas | reaproveitar a sessão da Azure CLI ou usar um app público registrado pela TI, por variável de ambiente, se o acesso condicional bloquear o padrão |
| Cache de token | fora do repositório, criptografado com DPAPI do Windows: só o usuário do sistema operacional consegue ler |
| Renovação | silenciosa; o login interativo só volta quando o refresh token expira |
| Agente de IA | nunca dispara login interativo: com sessão expirada, a CLI sai com código 3 e o agente pede o login ao dono da conta |

Nenhum token é impresso, registrado em log ou gravado em arquivo do projeto.

## Autorização no próprio código

A conta usada é administradora da maioria dos workspaces. Por isso o controle não pode depender de cuidado: está no
cliente HTTP.

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontFamily": "Segoe UI, Helvetica, Arial, sans-serif", "fontSize": "14px", "primaryColor": "#EEF2FF", "primaryTextColor": "#0F172A", "primaryBorderColor": "#6366F1", "lineColor": "#64748B", "clusterBkg": "#F8FAFC", "clusterBorder": "#CBD5E1", "edgeLabelBackground": "#FFFFFF", "tertiaryColor": "#F1F5F9"}, "flowchart": {"curve": "basis", "wrappingWidth": 150, "nodeSpacing": 28, "rankSpacing": 36, "padding": 10}}}%%
flowchart TB
  R["requisição"] --> M{"método é GET?"}
  M -->|"sim"| OK["envia"]
  M -->|"não"| L{"é um POST de leitura? (getDefinition, executeQueries)"}
  L -->|"sim"| OK
  L -->|"não"| W{"a URL exata foi liberada por este comando?"}
  W -->|"sim"| OK
  W -->|"não"| B["erro: bloqueado, nada sai da máquina"]
  class R canal
  class OK app
  class M,L,W seg
  class B obs
  classDef canal fill:#E0F2FE,stroke:#0284C7,color:#0C4A6E,stroke-width:1.5px
  classDef app fill:#DCFCE7,stroke:#16A34A,color:#14532D,stroke-width:1.5px
  classDef seg fill:#FEE2E2,stroke:#DC2626,color:#7F1D1D,stroke-width:1.5px
  classDef obs fill:#CCFBF1,stroke:#0D9488,color:#134E4A,stroke-width:1.5px
```

- **Lista fechada de POSTs de leitura**, definida por expressão regular sobre a URL completa.
- **Liberação por URL exata:** cada comando de escrita libera, na hora, apenas o endereço que vai chamar (criar este
  workspace, atualizar este modelo).
- **Plano antes de executar:** sem `--yes`, todo comando de escrita mostra o que faria e termina com "nada foi feito".
- **Sem repetição perigosa:** escrita só é repetida em limite de requisições (429); um erro 5xx pode ter criado o item,
  então não se repete.
- **Listas fechadas no código:** quais modelos podem ser atualizados, quais podem ter a posse assumida e quais sufixos
  de nome podem ser apagados.
- **Regras de uso por escrito:** listar é livre; baixar e escrever só sob pedido explícito; cada exceção de escrita
  liberada está registrada com data, motivo e o que foi alterado.

## Dado pessoal (LGPD)

- **`.pbix` carrega dados.** Um relatório com modelo importado contém as linhas das tabelas (alunos, pagamentos,
  leads). Ele fica só na máquina, fora do controle de versão, e não é anexado nem enviado a serviço externo.
- **TMDL não tem linhas**, mas pode ter nomes de servidor e de tabelas internas; tratado como interno.
- **O inventário não guarda campos pessoais** (usuários e assinaturas ficam de fora do JSON).
- **Os painéis migrados não recebem dado pessoal**, salvo duas exceções decididas e versionadas no warehouse (o e-mail do
  aluno de contratos corporativos e o responsável comercial do convênio), cada uma por uma view liberada por objeto.
  Alternativas como mostrar um hash do e-mail foram descartadas: ninguém conseguiria ler no painel, e não seguiriam o
  desenho de identidade do warehouse.
- **As comparações de migração não leem e-mail:** a conferência de listas de alunos foi feita por contrato, parceiro e
  status.

## Governança de acessos durante a migração

| Etapa | O que foi feito |
|---|---|
| Antes | dezenas de contas de parceiros externos (perfil Visualizador) retiradas dos workspaces corporativos, com backup da lista de acessos, para ninguém de fora ver painel em transição |
| Durante | novos workspaces criados com dois administradores do time de dados; acessos do time de negócio acrescentados sem tirar nem rebaixar ninguém |
| Posse | modelos de outros donos assumidos pela conta de serviço, só os da lista de migrados, para a atualização não depender de credencial pessoal |
| Depois | acessos de parceiros devolvidos a partir do backup nos workspaces que continuaram existindo; nos consolidados, os painéis daqueles parceiros passaram a um workspace de legado, por decisão registrada |

## Preservado na migração

A troca de fonte por `updateDefinition` mantém o que a republicação perderia:

- as funções de segurança por linha (RLS), por exemplo por escola ou parceiro;
- o identificador do modelo e do relatório, o link e as assinaturas;
- as automações que atualizam o modelo por API;
- as medidas, as relações e o layout do relatório.

## Ameaças tratadas

| Ameaça | Mitigação |
|---|---|
| Script com conta administrativa apagando ou publicando por engano | trava de escrita no cliente HTTP, liberação por URL exata e listas fechadas |
| Alterar um modelo que alguém mudou depois do planejamento | conferência por hash da definição publicada antes de enviar |
| Mudança sem volta | backup da definição, do `.pbix` com dados ou da lista de acessos antes de cada escrita |
| Vazamento de dado pessoal pelo repositório | `.pbix` fora do git; token criptografado fora do projeto |
| Parceiro externo vendo painel em transição | retirada temporária de acessos com backup e devolução |
| Agente de IA agindo sozinho | leitura livre, escrita só sob pedido explícito e login sempre humano |
