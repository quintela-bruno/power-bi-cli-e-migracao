# 10 — Migração dos painéis para o warehouse novo

A migração dos painéis da área de soluções corporativas (B2B) e do relatório mensal de gestão, da conta Snowflake
antiga para a nova, entre o fim de outubro e o início de novembro de 2026, em cerca de dez dias. Ela foi tratada como
projeto de engenharia: levantamento antes, ensaio em cópia, comparação medida a medida, mudança no original sem trocar
o identificador, backup em todo passo e encerramento só depois da validação da área.

## Linha do tempo

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontFamily": "Segoe UI, Helvetica, Arial, sans-serif", "fontSize": "14px", "primaryColor": "#EEF2FF", "primaryTextColor": "#0F172A", "primaryBorderColor": "#6366F1", "lineColor": "#64748B", "clusterBkg": "#F8FAFC", "clusterBorder": "#CBD5E1", "edgeLabelBackground": "#FFFFFF", "tertiaryColor": "#F1F5F9"}, "flowchart": {"curve": "basis", "wrappingWidth": 150, "nodeSpacing": 28, "rankSpacing": 36, "padding": 10}}}%%
flowchart LR
  subgraph S1["Outubro de 2026   "]
    A["Linhagem, uso e plano; workspace novo para os fluxos"] --> B["Fluxos novos e cópias de ensaio"]
    B --> C["Comparação, versões dos fluxos e consolidação do legado"]
    C --> D["Virada nos originais, com cópia legado ao lado"]
  end
  subgraph S2["Novembro de 2026   "]
    E["Relatório mensal e agendas em dias úteis"] --> F["Validação da área, limpeza e devolução de acessos"]
    F --> G["Ajustes pedidos pela área"]
  end
  D --> E
  class F canal
  class B,C,E,G app
  class A obs
  class D destaque
  style S1 fill:#F0FDF4,stroke:#16A34A,stroke-width:1.5px,color:#14532D
  style S2 fill:#F0F9FF,stroke:#0284C7,stroke-width:1.5px,color:#0C4A6E
  classDef canal fill:#E0F2FE,stroke:#0284C7,color:#0C4A6E,stroke-width:1.5px
  classDef app fill:#DCFCE7,stroke:#16A34A,color:#14532D,stroke-width:1.5px
  classDef obs fill:#CCFBF1,stroke:#0D9488,color:#134E4A,stroke-width:1.5px
  classDef destaque fill:#4F46E5,stroke:#312E81,color:#FFFFFF,stroke-width:2px
```

## 1. Levantamento (só leitura)

- **Linhagem:** 24 modelos → 21 fluxos de dados → 128 views do warehouse antigo, mais um modelo que lia o warehouse
  direto e algumas planilhas em nuvem (ver [04](04-dados-e-integracoes.md)).
- **Uso:** o log de atividades de 28 dias mostrou que só 6 dos 24 relatórios tinham uso real; o mais usado era aberto
  também por contas de parceiros externos.
- **Saúde:** 13 modelos com o refresh desabilitado; um cuja atualização dependia da credencial do dono anterior.
- **Mapa de fontes:** para cada família de view antiga, a tabela nova no produto do warehouse e o recorte (parceiro,
  métrica, plano). O mapa veio do projeto do warehouse; a classificação painel a painel separou o que migrar, o que
  congelar, o que dependia da unidade que ficou na conta antiga e o que desligar.

## 2. Fluxos de dados novos, ao lado dos antigos

- Um workspace novo recebeu os fluxos que leem a conta nova; os fluxos antigos não foram tocados.
- Dos 25 fluxos da área, **12 foram recriados** com o mesmo nome e as mesmas entidades que tinham fonte nova; os
  outros não tinham fonte e seguiram o plano de congelamento.
- Cada entidade devolve **as mesmas colunas da view antiga**, com nome, ordem e tipo iguais. Os tratamentos do fluxo
  antigo foram copiados (formatação de texto, conversões de hora, trocas de categoria).
- Os fluxos foram gerados por script e evoluíram em versões (de v5 a v9), cada uma com o que mudou e a comparação
  registrada no plano. A troca de versão usa `--replace`, que mantém o id do fluxo e só age em fluxos que a própria
  ferramenta criou.

## 3. Ensaio em cópias

- Para cada painel, uma cópia "<painel> - Dataverse" no mesmo workspace: relatório em PBIR com um modelo novo,
  montado sobre a definição atual do original e apontado para os fluxos novos. O original não mudou.
- As tabelas que ainda não tinham fonte viva passaram a ler uma **foto congelada, sem e-mail**, construída no
  warehouse, para nenhuma cópia depender do workspace antigo.

## 4. Comparação: a régua é a origem

| Comparação | Como |
|---|---|
| Listas de alunos | contrato a contrato contra a view antiga, por contrato, parceiro e status; sem ler e-mail |
| Medidas | todas as medidas de cada modelo avaliadas por DAX (`executeQueries`) no original e na cópia, gravadas em CSV |
| Linhas e agregados | contagem de linhas, médias e distribuições por tabela, por versão do fluxo |
| Erros | medida que falha só na cópia é bloqueante; a que falha também no original é registrada |

O que a comparação ensinou:

- **Diferença tem de ser explicada.** Parte das divergências vinha de características do legado, como uma view que
  lia uma ferramenta de analytics ao vivo e mudava com o tempo. Cada caso foi medido e registrado.
- **Diferença também orienta ajuste no novo.** No percentual de acertos de listas de exercícios, a comparação mostrou
  que o legado contava acertos pelas respostas; o warehouse passou a seguir a mesma regra, em PR no projeto do
  warehouse.
- **Definição não muda sem decisão da área.** Contar vídeo assistido como aula consumida mudaria o número; ficou
  registrado na tabela e fora da conta, até a área decidir.

## 5. Consolidação do que não migrou

- Os 15 relatórios sem fonte nova foram para um workspace "Legado" com `move-report`: export com dados, backup,
  import, conferência e só então exclusão na origem.
- Os 10 workspaces que ficaram só com métricas de uso foram apagados, e as métricas de uso órfãs, removidas, sem tocar
  em modelo usado por relatório comum.

## 6. A virada nos originais

O objetivo era o usuário abrir **o mesmo link** e ver os números da conta nova.

1. Cada original ganhou uma cópia "<nome> Legado", com os dados de antes, para a área comparar.
2. Um ensaio numa cópia de teste provou que alterar a definição e atualizar funcionava num modelo publicado por
   `.pbix`, com RLS.
3. Modelos de outros donos tiveram a posse assumida pela conta de serviço, só os da lista de migrados.
4. `update-model` aplicou nos 8 originais as tabelas e as expressões da cópia, com conferência de hash e backup.
5. Atualização e nova comparação: os 8 originais bateram 100% com as cópias, em 164 medidas.
6. Ficaram iguais as funções de RLS, as medidas, as relações, o relatório e o link. As cópias de ensaio foram apagadas.

Dois painéis que tinham sido classificados como da unidade que ficou na conta antiga se revelaram mistos. Foram
recriados em workspaces com os mesmos nomes, ganharam fluxos novos (um deles sobre um fato novo do warehouse, para o
funil da página de parceiros) e passaram pela mesma virada.

## 7. O relatório mensal de gestão

- Uma cópia completa foi montada e comparada: relatório e medidas iguais, números diferentes.
- As diferenças foram explicadas uma a uma (o legado tinha sido congelado dias antes; a meta do trimestre era a
  revisada; uma categoria de mídia entrava num lado e não no outro), e as residuais ficaram registradas com a área.
- A troca no original mudou **só as três tabelas** que vinham da conta antiga. Ficaram o id, o link, a assinatura por
  e-mail e a automação que o atualiza por API.
- Depois da atualização: zero diferença nas tabelas e 534 de 534 medidas iguais, mês a mês, contra a cópia. A cópia
  foi apagada.

## 8. Encerramento e ajustes

- Com a validação da área, os relatórios "Legado" foram apagados e os acessos de parceiros externos devolvidos a partir
  do backup.
- Fluxos e modelos migrados passaram a atualizar em dias úteis, no horário dos pares antigos.
- Ajustes pedidos pela área depois da virada seguiram o mesmo ciclo — PR no warehouse, build do dbt, atualização do
  fluxo e do modelo, conferência por DAX:
  - o nome das provas no lugar do número;
  - o total de questões e as erradas (total menos acertos) nos simulados;
  - a escola, a turma e o ano dos alunos de uma rede de ensino parceira, com uma regra de desempate revista.

## Rollback em cada etapa

| Etapa | Como desfazer |
|---|---|
| Fluxo novo | os fluxos antigos continuaram intactos no workspace de origem |
| Modelo alterado | `update-model` com o backup da definição anterior |
| Relatório movido | importar o `.pbix` de backup |
| Original migrado | a cópia "Legado" com os dados de antes, até a validação da área |
| Acessos retirados | `remove-users --restore` com o backup |

## Resultado

- 10 painéis da área corporativa e o relatório mensal de gestão lendo a conta nova, com o mesmo link, os mesmos acessos
  e a mesma segurança por linha.
- Conferência registrada em CSV para cada etapa: 164 medidas iguais nos painéis corporativos e 534 no relatório mensal.
- 15 relatórios sem fonte nova consolidados num workspace de legado, com backup.
- Nenhum dos painéis migrados depende dos fluxos antigos.
