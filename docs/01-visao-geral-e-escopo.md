# 01 — Visão geral e escopo

> Retrato de novembro de 2026.

## Contexto

O Power BI da edtech cresceu sem um inventário central: em outubro de 2026, a conta de serviço que administra os
painéis enxergava **50 workspaces, 400 relatórios, 391 modelos semânticos e 117 fluxos de dados (dataflows Gen1)**.
Faltava uma visão consolidada de quais painéis eram usados, de quais views do warehouse cada um dependia e da saúde de
cada agenda de atualização. Tudo isso para um time enxuto manter.

Ao mesmo tempo, a plataforma de dados da empresa estava sendo reconstruída numa conta Snowflake nova (ver
`dataverse-plataforma-de-dados` neste portfólio), e a conta antiga seria desligada para quase todas as unidades de
negócio até o fim de outubro de 2026. Os painéis da área de soluções corporativas (B2B) e o relatório mensal de gestão
precisavam passar a ler a conta nova **sem perder link, acessos, segurança por linha nem agenda de atualização**, e com
os números conferidos contra os de antes.

## O problema

- O Power BI Service não tem um "exportar tudo": baixar relatórios, modelos e definições é trabalho de clique, item a
  item, e não deixa rastro.
- Repontar um painel pela interface (abrir no Desktop, trocar a fonte, republicar) muda o identificador do modelo,
  quebra links, assinaturas e automações, e não deixa como desfazer.
- Comparar o número antigo com o novo exigia abrir os dois painéis lado a lado.
- Mexer em produção com uma conta administrativa por script é arriscado sem travas.

## Objetivos

1. **Ver tudo:** inventariar e espelhar localmente o conteúdo do Power BI e do Fabric, por SSO, sem alterar nada.
2. **Entender dependências:** linhagem view do warehouse → fluxo de dados → modelo → relatório, e o uso real de cada
   relatório.
3. **Migrar com segurança:** repontar os painéis para a conta nova mantendo identificador, link, acessos, RLS e agenda,
   com backup antes de cada mudança e conferência medida a medida depois.
4. **Escrever só o necessário:** cada operação de escrita liberada uma a uma, com plano antes de executar e trava contra
   tocar no que não deve.

## Público

| Quem | Uso |
|---|---|
| Autor da ferramenta (Lead AI Engineer) | inventário, auditoria de uso, migração e operação dos painéis |
| Agente de IA (Claude Code) | roda os comandos de leitura livremente e os de escrita só sob pedido explícito, seguindo as regras do repositório |
| Time de dados | consome o inventário, a linhagem e os relatórios de migração |
| Área de soluções corporativas | valida os painéis migrados contra as cópias "legado" |

## Escopo

### Dentro

- CLI em Python para o Power BI Service e o Fabric: login por SSO, inventário, espelho local, GET livre para
  investigação e um conjunto fechado de operações de escrita para a migração.
- Levantamento de linhagem e de uso (log de atividades do administrador).
- Migração dos painéis B2B e do relatório mensal de gestão para a conta Snowflake nova.
- Governança de acessos durante a migração (retirada e devolução dos acessos de parceiros externos).

### Fora

- Construir os modelos de dados do warehouse (são do projeto Dataverse, liderado por José Gomes; várias das tabelas e
  correções de que os painéis precisavam foram acrescentadas lá pelo Bruno, ver o README).
- Painéis de outras áreas, que seguiram outro plano.
- Painéis da unidade de negócio que permaneceu na conta antiga.
- Qualquer escrita genérica: não há comando de "publicar" ou "apagar" arbitrário.

## Requisitos não funcionais

| Requisito | Como é atendido |
|---|---|
| Somente leitura por padrão | o cliente HTTP bloqueia todo método diferente de GET, salvo dois POSTs de leitura e as URLs exatas liberadas por cada comando de escrita |
| Reversibilidade | toda escrita grava backup antes (definição do modelo, `.pbix` com dados, lista de acessos) e tem o caminho de desfazer documentado |
| Conferência | o modelo publicado é conferido por hash antes de ser alterado; a migração compara medida a medida por DAX |
| Sigilo | token criptografado fora do repositório; `.pbix` (que carrega dados) nunca sai da máquina |
| Resiliência | backoff em limite de requisições e erros 5xx; downloads retomam de onde pararam; trava de disco livre |
