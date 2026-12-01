# 07 — Observabilidade e operação

## O que fica registrado

| Registro | Conteúdo |
|---|---|
| Índice por workspace (JSON) | todos os itens da web: id, tipo, pasta, caminho local e o modelo de cada relatório |
| Log de downloads (JSON) | um registro por item baixado: ok ou falha, motivo, tamanho, tempo e tipo de download (com dados ou live connect) |
| Inventário (Markdown e JSON) | contagem por workspace e capacidade, gerado pela ferramenta e marcado como "não editar à mão" |
| Backups de escrita | definição anterior de cada modelo alterado, `.pbix` com dados de cada relatório movido, lista de acessos retirados |
| Comparações | CSVs de medida a medida e de tabela a tabela, por modelo e por rodada |
| Regras e histórico | um documento ao lado do código lista cada exceção de escrita liberada: data, pedido, comando, itens afetados e como desfazer |

## Resiliência

| Situação | Comportamento |
|---|---|
| Limite de requisições (HTTP 429) | espera o `Retry-After` e tenta de novo, até seis vezes, com backoff exponencial |
| Erro 5xx em leitura | tenta de novo |
| Erro 5xx em escrita | não repete: o item pode ter sido criado |
| Operação longa do Fabric (HTTP 202) | consulta o estado até concluir, falhar ou passar de 30 minutos |
| Download interrompido | rodar de novo pula o que existe e refaz só o que falhou |
| Disco quase cheio | o download para sozinho abaixo de um limite configurável de GB livres (padrão de 10 GB) |
| Caminhos com mais de 260 caracteres | gravação com prefixo de caminho estendido do Windows e aviso |
| Pasta recém-gravada bloqueada por antivírus ou indexador | nova tentativa e, se não der, cópia |
| Atualização que demora a aparecer no histórico | o `refresh --wait` só aceita a execução que começou depois do pedido |

## Achados do levantamento

O inventário e o log de atividades, cruzados com o histórico de atualização, mostraram:

- dos 24 relatórios de negócio do escopo, 6 tiveram acesso de usuários fora da conta de serviço em 28 dias;
- 13 modelos com a agenda ligada e o refresh desabilitado;
- modelos atualizados diariamente sem leitores no período, parte deles por automações ligadas a contas pessoais;
- um modelo cuja atualização dependia da credencial do dono anterior;
- 24 itens de métricas de uso gerados pelo serviço, candidatos a limpeza.

Esses achados viraram decisões da migração: congelar o que não era usado, mover para um workspace de legado o que
ficaria sem fonte nova, apagar métricas de uso órfãs e passar a posse dos modelos migrados para a conta de serviço.

## Agendas

- **Fluxos novos com a agenda dos pares antigos.** A API não devolve a agenda de um fluxo de dados; a ferramenta a
  reconstrói pelas execuções agendadas do histórico do fluxo antigo de mesmo nome.
- **Modelos com a agenda de um par**, copiada e ligada.
- **Dias úteis.** A pedido da área, os fluxos e os modelos migrados passaram a atualizar de segunda a sexta, no mesmo
  horário de antes.

## Runbook de problemas conhecidos

| Sintoma | Causa | Saída |
|---|---|---|
| Importar fluxo com consulta nativa dá erro 400 | a importação não aceita o sinalizador de consulta nativa | importar sem ele e aprovar a consulta nativa no editor do fluxo, no Service |
| Fluxo que junta duas consultas falha por "privacy settings" | o Power Query isola fontes, mesmo no mesmo Snowflake | ligar o "permitir combinar dados de várias fontes" no `model.json` (a importação aceita esse sinalizador) |
| Modelo diz "a chave não corresponde a nenhuma linha" ao ler um fluxo | o editor salvou uma entidade em erro sem os atributos, e o conector passou a ver o fluxo sem entidades | conferir pela API se toda entidade tem atributos e reimportar o arquivo |
| Configuração de fluxo diferente da importada | o editor web salva a versão carregada na aba aberta | manter a API como fonte da verdade: uma aba por fluxo e reimportação pelo `model.json` versionado |
| Editor do fluxo não abre ("somente 20 itens") | limite de itens abertos na barra lateral | fechar os itens abertos, ou ler as tabelas por navegação em vez de consulta nativa |
| `.pbix` sai sem dados | modelo em formato grande ou com atualização incremental | baixar o relatório em live connect e o modelo em TMDL |
| Relatório de uso não exporta | é gerado pelo serviço | falha esperada, registrada no log |
| Workspace pessoal lista relatórios que não estão lá | a API clássica lista os apps instalados | filtrar pela lista do Fabric |
| Sessão expirada (código 3) | refresh token vencido | o dono da conta faz o login; o agente não tenta |
| Primeiro refresh depois de alterar o modelo dá 429 ou "modelo atualizando" | limite momentâneo ou agenda em andamento | esperar e repetir |
