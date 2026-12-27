# Triagem C03: api-pedidos

**Severidade sugerida:** SEV?
**Hipótese principal:** nenhuma
**Confiança:** Evidência insuficiente
**Escalar:** Sim (E2, E5)
**Escalar para:** responsável pela aplicação (E2); DBA, antes de qualquer rollback (E5)
**Decisão humana:** PENDENTE

## Linha do tempo
| Hora (UTC) | Evento | Evidência |
|---|---|---|
| 22:12:40 | Pod da versão 2.15.0 atende GET /pedidos com status 200 | EV12 |
| 22:13:01 | Início do deploy | EV2 |
| 22:13:25 | Migração 0042_remove_coluna_cupom_legado aplicada | EV3 |
| 22:13:29 | Deploy informa que nenhum configmap ou secret foi alterado | EV4 |
| 22:13:35 | Troca de imagem de 2.15.0 para 2.16.0 | EV5 |
| 22:15 | Última amostra antes do erro: 0.3% de 5xx, 4 pods prontos | EV16 |
| 22:15:10 | Primeiro pod atualizado (1 de 4) | EV6 |
| 22:15:12 a 22:15:14 | ped-f1 (2.16.0) inicia e carrega o catálogo; depois disso o log está truncado | EV13, EV14 |
| 22:16 | Início do erro: 7.5% de 5xx, 3 pods prontos (cerca de 1 min após o primeiro pod atualizado e 3 min após o início do deploy) | EV17 |
| 22:16:02 | ped-f1 encerrado com exit code 137 (SIGKILL), reinicios=1 | EV7 |
| 22:17 | Métricas param de chegar | EV18 |
| 22:17:31 | ped-f1 encerrado com exit code 137, reinicios=2 | EV8 |
| 22:18:00 | Alerta disparado | EV11 |
| 22:19:44 | ped-f2 encerrado com exit code 137, reinicios=1 | EV9 |
| 22:23:10 | Prazo do rollout excedido, com 2 de 4 pods atualizados | EV10 |
| 22:23:11 | Deploy termina com status=failed | EV19 |

## Evidências
| ID | Arquivo | Trecho literal | O que mostra |
|---|---|---|---|
| EV1 | alerta.md | `Observação da coleta: app.log veio truncado; o coletor de métricas parou às 22:17Z` | A coleta está incompleta nos dois arquivos que poderiam explicar a falha |
| EV2 | deploy.log | `2026-12-17T22:13:01Z job=deploy-prod ref=main inicio` | Hora de início do deploy |
| EV3 | deploy.log | `2026-12-17T22:13:25Z migracoes: 0042_remove_coluna_cupom_legado aplicada` | Uma migração que remove uma coluna foi aplicada no deploy |
| EV4 | deploy.log | `2026-12-17T22:13:29Z config: nenhum configmap ou secret alterado` | O deploy declara que não mudou configuração nem segredo |
| EV5 | deploy.log | `2026-12-17T22:13:35Z imagem api-pedidos: 2.15.0 -> 2.16.0` | Mudança de versão |
| EV6 | deploy.log | `2026-12-17T22:15:10Z rollout: 1 de 4 pods atualizado` | Hora do primeiro pod atualizado |
| EV7 | deploy.log | `2026-12-17T22:16:02Z evento pod=ped-f1 container encerrado exit code 137 reinicios=1` | Pod da versão nova encerrado por SIGKILL; o log não diz o motivo |
| EV8 | deploy.log | `2026-12-17T22:17:31Z evento pod=ped-f1 container encerrado exit code 137 reinicios=2` | O SIGKILL se repete no mesmo pod |
| EV9 | deploy.log | `2026-12-17T22:19:44Z evento pod=ped-f2 container encerrado exit code 137 reinicios=1` | O SIGKILL também ocorre em um segundo pod atualizado |
| EV10 | deploy.log | `2026-12-17T22:23:10Z ERROR rollout: prazo excedido, 2 de 4 pods atualizados` | O rollout parou em estado misto (2 de 4 pods atualizados) |
| EV11 | alerta.md | `Disparo: 2026-12-17T22:18:00Z` | Hora do alerta |
| EV12 | app.log | `2026-12-17T22:12:40Z INFO versao=2.15.0 pod=ped-e1 GET /pedidos status=200 ms=43` | A versão antiga atende a rota sem erro, mas antes do deploy |
| EV13 | app.log | `2026-12-17T22:15:14Z INFO versao=2.16.0 pod=ped-f1 carregando catalogo` | Último evento legível da versão nova antes do corte |
| EV14 | app.log | `2026-12-17T22:15:5` | Linha truncada: não há registro do que falhou |
| EV15 | alerta.md | `Alerta: pods reiniciando após deploy` | Sintoma relatado no alerta |
| EV16 | metricas.csv | `22:15,35,0.3,122,4` | Linha de base antes do erro |
| EV17 | metricas.csv | `22:16,34,7.5,190,3` | Início do erro e pico da janela coletada: 7.5% de 5xx, p95 de 190 ms, 3 pods prontos |
| EV18 | metricas.csv | `22:17,,,,` | Amostras vazias a partir de 22:17 |
| EV19 | deploy.log | `2026-12-17T22:23:11Z job=deploy-prod status=failed` | O deploy falhou |

## Hipóteses
| Hipótese | Situação | A favor | Contra | Falta verificar |
|---|---|---|---|---|
| H1: regressão na versão | Em aberto | EV6, EV7, EV9, EV17 | nenhuma | Logs completos de ped-f1 e ped-f2 (2.16.0) após 22:15:14; taxa de 5xx por versão depois de 22:16; se a 2.15.0 continua atendendo sem erro depois da migração |
| H2: configuração ou segredo | Enfraquecida | nenhuma | EV4 | Variáveis ou parâmetros de configuração fora de configmap e secret que tenham mudado com a imagem 2.16.0 |
| H3: dependência indisponível (banco ou API externa) | Em aberto | nenhuma | nenhuma | Logs de conexão com o banco e as APIs externas; se alguma versão em execução ainda usa a coluna removida em EV3 |
| H4: recursos ou saturação | Em aberto | nenhuma | nenhuma | Métricas de memória, CPU e pool de conexões dos pods; motivo registrado do SIGKILL (EV7, EV8, EV9) nos eventos do orquestrador, por exemplo limite de memória ou falha de probe |

## Impacto observado
- 7.5% de respostas 5xx às 22:16, com 34 rps e p95 de 190 ms (EV17). É o pico da janela coletada. A linha de base em 22:15 era 0.3% (EV16).
- Pods prontos caíram de 4 para 3 às 22:16 (EV17).
- ped-f1 foi encerrado 2 vezes e ped-f2 1 vez, sempre com exit code 137 (EV7, EV8, EV9).
- O deploy falhou e o serviço ficou com 2 de 4 pods atualizados (EV10, EV19).
- De 22:17 em diante não há dados de impacto (EV18).

## Lacunas
- O app.log está truncado a partir de 22:15:5x (EV14). Não há registro do motivo da falha nem de erros por versão ou rota.
- Faltam métricas de 22:17 a 22:24 (EV18). Há só 1 amostra depois do início do erro, por isso a severidade fica em SEV?.
- O exit code 137 indica SIGKILL, mas nenhum arquivo registra o motivo. Não dá para afirmar falta de memória.
- Não há métrica de CPU, memória ou pool de conexões.
- Não se sabe se a versão 2.15.0 ainda depende da coluna removida pela migração 0042. Isso é crítico para avaliar um rollback.
- Não há registro do estado do serviço depois de 22:23:11.

## Opções para decisão humana
| Opção | Quando faz sentido | Risco |
|---|---|---|
| Consultar o DBA sobre a migração 0042 e, se a 2.15.0 for compatível com o schema atual, reverter para 2.15.0 | Se o DBA confirmar que a 2.15.0 não usa a coluna removida | Sem essa confirmação, o rollback pode gerar erros nos pods antigos; a migração não se desfaz sozinha |
| Manter o estado atual e coletar as evidências que faltam (logs completos de ped-f1 e ped-f2, motivo do SIGKILL nos eventos, métricas de memória e CPU, religar o coletor de métricas) | Se o erro observado for tolerável enquanto se investiga | O erro continua durante a coleta e a severidade real pode ser maior que a observada |
| Tirar os pods 2.16.0 do tráfego, mantendo os 2.15.0, e confirmar com o DBA que a versão antiga funciona com o schema novo | Se for preciso reduzir o impacto logo e a versão antiga estiver saudável após a migração | Menos capacidade com 2 pods; se a 2.15.0 depender da coluna, o erro pode aumentar |
| Preparar uma correção à frente (nova versão) | Se os logs completos mostrarem a causa imediata na 2.16.0 | Leva mais tempo e o serviço fica em estado misto enquanto isso |

## Rascunho do ticket
Resumo: após o deploy de api-pedidos 2.15.0 -> 2.16.0 (C03), os pods atualizados foram encerrados com exit code 137 e os 5xx chegaram a 7.5% às 22:16Z. O deploy falhou com 2 de 4 pods atualizados.
Causa imediata: SIGKILL (exit code 137) em ped-f1 e ped-f2, motivo não registrado. O app.log está truncado. Causa raiz desconhecida.
Impacto: 7.5% de 5xx e 3 de 4 pods prontos às 22:16Z. Não há métricas depois de 22:17Z.
Hipótese principal: nenhuma (evidência insuficiente). H1, H3 e H4 em aberto; H2 enfraquecida.
Escalar para: responsável pela aplicação (E2); DBA antes de qualquer rollback, porque a migração 0042_remove_coluna_cupom_legado foi aplicada (E5).
Próximos passos para uma pessoa: obter os logs completos dos pods 2.16.0, o motivo do SIGKILL, as métricas de memória e CPU e as métricas de 22:17Z em diante; confirmar com o DBA se a 2.15.0 é compatível com o schema atual.
Decisão: PENDENTE.
