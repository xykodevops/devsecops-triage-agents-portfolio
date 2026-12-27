# Triagem C03: api-pedidos

**Severidade sugerida:** SEV?
**Hipótese principal:** nenhuma
**Confiança:** Evidência insuficiente
**Escalar:** Sim (E2, E5)
**Escalar para:** responsável pela aplicação (E2); DBA (E5)
**Decisão humana:** PENDENTE

## Linha do tempo
| Hora (UTC) | Evento | Evidência |
|---|---|---|
| 22:12:40 | A versão 2.15.0 (pod ped-e1) responde GET /pedidos com 200, antes do deploy | EV14 |
| 22:13:01 | O deploy começa | EV4 |
| 22:13:22 a 22:13:25 | A migração 0042_remove_coluna_cupom_legado é aplicada | EV5 |
| 22:13:29 | O deploy registra que nenhum configmap ou secret foi alterado | EV6 |
| 22:13:35 | A imagem muda de 2.15.0 para 2.16.0 | EV7 |
| 22:15 | Última amostra normal: 0,3% de 5xx e 4 pods prontos | EV1 |
| 22:15:10 | Primeiro pod atualizado (1 de 4) | EV8 |
| 22:15:12 a 22:15:14 | ped-f1 (2.16.0) inicia e carrega o catálogo. Depois disso o app.log fica truncado | EV15, EV16, EV17 |
| 22:16 | Início do erro: 7,5% de 5xx, p95 de 190 ms e 3 pods prontos. Isso ocorre cerca de 3 min após o início do deploy e cerca de 50 s após o primeiro pod atualizado | EV2 |
| 22:16:02 | ped-f1 é encerrado com exit code 137 (SIGKILL), reinício 1 | EV9 |
| 22:17 | O coletor de métricas para e não há valores daqui em diante | EV3, EV18 |
| 22:17:31 | ped-f1 é encerrado com exit code 137, reinício 2 | EV10 |
| 22:18:00 | O alerta dispara | EV19 |
| 22:19:44 | ped-f2 é encerrado com exit code 137, reinício 1 | EV11 |
| 22:23:10 | O rollout excede o prazo com 2 de 4 pods atualizados | EV12 |
| 22:23:11 | O job de deploy termina com status failed | EV13 |

## Evidências
| ID | Arquivo | Trecho literal | O que mostra |
|---|---|---|---|
| EV1 | metricas.csv | `22:15,35,0.3,122,4` | Última amostra antes do erro: 0,3% de 5xx e 4 pods prontos |
| EV2 | metricas.csv | `22:16,34,7.5,190,3` | Início do erro: 7,5% de 5xx, p95 de 190 ms, 3 pods prontos |
| EV3 | metricas.csv | `22:17,,,,` | A partir de 22:17 não há valores (o mesmo vale até 22:24) |
| EV4 | deploy.log | `2026-12-17T22:13:01Z job=deploy-prod ref=main inicio` | Hora de início do deploy |
| EV5 | deploy.log | `2026-12-17T22:13:25Z migracoes: 0042_remove_coluna_cupom_legado aplicada` | Uma migração que remove coluna foi aplicada neste deploy |
| EV6 | deploy.log | `2026-12-17T22:13:29Z config: nenhum configmap ou secret alterado` | Não houve mudança de configuração nem de segredo |
| EV7 | deploy.log | `2026-12-17T22:13:35Z imagem api-pedidos: 2.15.0 -> 2.16.0` | Troca de versão da imagem |
| EV8 | deploy.log | `2026-12-17T22:15:10Z rollout: 1 de 4 pods atualizado` | Hora do primeiro pod atualizado |
| EV9 | deploy.log | `2026-12-17T22:16:02Z evento pod=ped-f1 container encerrado exit code 137 reinicios=1` | ped-f1 recebeu SIGKILL. O motivo não está registrado |
| EV10 | deploy.log | `2026-12-17T22:17:31Z evento pod=ped-f1 container encerrado exit code 137 reinicios=2` | ped-f1 recebeu SIGKILL de novo |
| EV11 | deploy.log | `2026-12-17T22:19:44Z evento pod=ped-f2 container encerrado exit code 137 reinicios=1` | ped-f2 recebeu SIGKILL. O motivo não está registrado |
| EV12 | deploy.log | `2026-12-17T22:23:10Z ERROR rollout: prazo excedido, 2 de 4 pods atualizados` | O rollout não terminou e ficou com 2 de 4 pods atualizados |
| EV13 | deploy.log | `2026-12-17T22:23:11Z job=deploy-prod status=failed` | O job de deploy falhou |
| EV14 | app.log | `2026-12-17T22:12:40Z INFO versao=2.15.0 pod=ped-e1 GET /pedidos status=200 ms=43` | A versão antiga atende GET /pedidos sem erro antes do deploy |
| EV15 | app.log | `2026-12-17T22:15:12Z INFO versao=2.16.0 pod=ped-f1 processo iniciado` | ped-f1 roda a versão 2.16.0 |
| EV16 | app.log | `2026-12-17T22:15:14Z INFO versao=2.16.0 pod=ped-f1 carregando catalogo` | Última ação registrada de ped-f1 antes do corte do log |
| EV17 | app.log | `2026-12-17T22:15:5` | O log termina truncado no meio de uma linha |
| EV18 | alerta.md | `- Observação da coleta: app.log veio truncado; o coletor de métricas parou às 22:17Z` | A coleta reconhece o log truncado e as métricas interrompidas |
| EV19 | alerta.md | `- Disparo: 2026-12-17T22:18:00Z` | Hora do disparo do alerta |

## Hipóteses
| Hipótese | Situação | A favor | Contra | Falta verificar |
|---|---|---|---|---|
| H1: regressão na versão | Em aberto | EV2, EV8, EV9, EV10, EV15 | nenhuma | Obter o app.log completo de ped-f1 após 22:15:14. Comparar 5xx por versão durante o erro (só há registro da 2.15.0 antes do deploy). Obter o motivo do encerramento dos pods |
| H2: configuração ou segredo | Enfraquecida | nenhuma | EV6 | Confirmar se a 2.16.0 exige variável ou configuração nova que não esteja em configmap ou secret |
| H3: dependência indisponível (banco ou API externa) | Em aberto | nenhuma | nenhuma | Obter logs de conexão com banco e APIs externas na janela. Verificar se a migração EV5 afeta consultas de alguma das versões |
| H4: recursos ou saturação | Em aberto | nenhuma | nenhuma | Obter métricas de CPU, memória e pool de conexões por pod. Obter o motivo registrado pelo orquestrador para os exit code 137 (EV9, EV10, EV11): 137 indica só SIGKILL, não falta de memória |

## Impacto observado
Às 22:16 a api-pedidos teve 7,5% de respostas 5xx, p95 de 190 ms e 3 de 4 pods prontos (EV2). ped-f1 foi encerrado duas vezes por SIGKILL e ped-f2 uma vez (EV9, EV10, EV11). O rollout falhou com 2 de 4 pods atualizados (EV12, EV13). De 22:17 a 22:24 não há métrica, então não dá para saber a duração nem a evolução do erro (EV3). As evidências não mostram quais rotas ou clientes foram afetados.

## Lacunas
- O app.log está truncado após 22:15:5x (EV17, EV18). Não há registro do erro que causou os 5xx nem do que aconteceu após "carregando catalogo".
- Faltam métricas de 22:17 a 22:24 (EV3). Há só 1 amostra após o início do erro, por isso a severidade é SEV?.
- Não há quebra de 5xx por versão nem por rota durante o erro.
- O motivo dos SIGKILL não está registrado: não há evidência de OOM, falha de liveness ou outra causa.
- Não há métricas de CPU, memória nem pool de conexões.
- Não há registro de quando o segundo pod foi atualizado nem da versão de ped-f2.
- Não se sabe se a 2.15.0 é compatível com o esquema após a migração 0042_remove_coluna_cupom_legado. Isso é crítico para um eventual rollback.
- Não há texto com instruções nem segredo exposto nos arquivos lidos.

## Opções para decisão humana
| Opção | Quando faz sentido | Risco |
|---|---|---|
| Consultar o DBA sobre a migração 0042 e depois reverter a imagem para 2.15.0 | Se o DBA confirmar que a 2.15.0 funciona sem a coluna removida | Se a 2.15.0 depender da coluna, o rollback pode gerar novos erros. A reversão da migração pode exigir restaurar dados |
| Manter o rollout parado com 2 de 4 pods atualizados e coletar logs completos, eventos dos pods e métricas antes de decidir | Se o erro observado estiver contido e houver tempo para diagnóstico | Os 5xx e reinícios podem continuar enquanto se coleta |
| Retirar do tráfego os pods 2.16.0 que estão reiniciando, mantendo os pods 2.15.0 | Se os 5xx vierem só dos pods novos e a capacidade restante bastar | Menos pods prontos podem saturar os que sobram, e a compatibilidade da 2.15.0 com o esquema continua desconhecida |

## Rascunho do ticket
Resumo: api-pedidos teve 7,5% de 5xx às 22:16Z, cerca de 50 s após o primeiro pod 2.16.0 ser atualizado. O rollout falhou com 2 de 4 pods atualizados.
Causa imediata: os pods ped-f1 (2x) e ped-f2 (1x) foram encerrados com exit code 137 (SIGKILL), sem motivo registrado. A causa raiz não está nas evidências.
Impacto: 7,5% de 5xx, p95 de 190 ms e 3 de 4 pods prontos às 22:16Z. Não há métricas após 22:17Z.
Hipótese principal: nenhuma (evidência insuficiente). H1, H3 e H4 estão em aberto e H2 está enfraquecida.
Escalar: responsável pela aplicação (E2) e DBA (E5, por causa da migração 0042_remove_coluna_cupom_legado aplicada, antes de qualquer rollback).
Próximos passos para uma pessoa: obter o app.log completo, o motivo dos SIGKILL, as métricas de 22:17Z a 22:24Z, as métricas de CPU, memória e pool, e os 5xx por versão.
Decisão: PENDENTE.
