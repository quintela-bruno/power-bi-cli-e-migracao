# 09 — Decisões e aprendizados

## Decisões

| Decisão | Alternativa | Por quê |
|---|---|---|
| **CLI própria sobre as APIs REST** | clicar na interface; ferramentas de terceiros | rastreável, repetível, operável por um agente de IA e com travas no código |
| **Somente leitura como padrão do cliente HTTP** | confiar em quem roda | a conta é administradora; a trava precisa estar antes da rede |
| **Escrita liberada comando a comando, por URL exata** | uma flag global de "modo escrita" | cada escrita nova é uma decisão explícita, com data e motivo registrados |
| **`updateDefinition` no original** | republicar pelo Desktop | republicar troca o identificador e quebra link, assinatura, automação e RLS configurada no Service |
| **Ensaiar em cópia antes de mudar o original** | mudar direto | a comparação precisa de dois lados vivos ao mesmo tempo |
| **Conferência por hash antes de alterar** | sobrescrever | o modelo pode ter mudado entre o planejamento e a execução |
| **Fluxos novos num workspace novo** | editar os fluxos antigos | rollback trivial e comparação lado a lado |
| **Mesmas colunas da view antiga nas entidades novas** | adaptar os modelos à fonte nova | o modelo, as medidas e o layout não precisam mudar |
| **TMDL e PBIR no lugar do `.pbix` para versionar** | versionar `.pbix` | texto sem dados: dá para comparar e não carrega dado pessoal |
| **Client público da Azure CLI** | registrar um app no Entra ID | sem esperar a TI; com saída alternativa se o acesso condicional bloquear |
| **Reconstruir a agenda de fluxo pelo histórico** | configurar à mão | a API não devolve a agenda de fluxos Gen1 |

## Trade-offs aceitos

- **Ferramenta local, sem servidor:** suficiente para um operador e um agente; não é um serviço compartilhado.
- **Depende de uma conta de serviço com papel de administrador:** compensado pelas travas no código e pelo registro
  de cada escrita.
- **Agenda reconstruída pelo histórico** pode não refletir uma agenda que nunca rodou.
- **Acessos dos workspaces consolidados:** os painéis daqueles parceiros passaram a conviver num workspace de legado,
  com a decisão registrada, em vez de uma devolução automática.

## Problemas reais resolvidos

| Problema | Solução | Resultado |
|---|---|---|
| Visão consolidada de um ambiente com 400 relatórios | inventário e espelho por SSO | 50 workspaces e 400 relatórios inventariados; 165 modelos em texto |
| Migrar sem quebrar links e RLS | trocar a definição do modelo publicado | mesmo link, mesmos acessos, RLS preservada |
| Saber se o número novo está certo | DAX medida a medida, nos dois lados | 164 e 534 medidas iguais nas duas frentes |
| Saúde das atualizações em todo o ambiente | histórico de atualização cruzado com o log de uso | 13 modelos com refresh desabilitado identificados e tratados |
| Isolamento de fontes do Power Query ao combinar consultas | sinalizador de combinação de fontes no `model.json` | fluxos importados prontos para atualizar |
| Agenda de fluxo que a API não expõe | leitura das execuções agendadas do histórico | fluxos novos no mesmo horário dos antigos |

## Lições

1. **Comparar contra a origem, não contra si mesmo.** A régua é a view antiga que o painel lia, na mesma data.
2. **Toda diferença tem dono:** ou pede ajuste no novo (e vira mudança versionada no warehouse), ou vem do
   comportamento do legado (e fica registrada), ou é mudança de definição (e espera decisão da área).
3. **Antes de apagar, mova com backup; antes de mudar, copie.**
4. **"Dashboard" no Power BI é o painel de tiles**, não o relatório; ele não tem arquivo, só a lista de tiles.
5. **O `.pbix` é dado.** Trate-o como tal: fora do git, fora de anexos.
6. **A API é a fonte da verdade:** a configuração dos fluxos vive no `model.json` versionado e é aplicada por
   importação, não pelo editor web.
7. **Operação longa do Fabric é assíncrona:** responda 202 com espera ativa e prazo.
8. **A API só enxerga o que a conta enxerga:** apps instalados aparecem como relatórios no workspace pessoal; o
   original está no workspace de origem.

## Próximos passos registrados

- Espelhar também os relatórios em PBIR, para comparar mudanças de layout por diff.
- Incluir no espelho os fluxos de dados (`model.json`) e os relatórios publicados em apps.
- Atualizar o espelho periodicamente.
