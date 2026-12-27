# Triagem C02: api-pedidos

**Severidade sugerida:** SEV1
**Hipótese principal:** H3
**Confiança:** Média
**Escalar:** Sim (E1)
**Escalar para:** coordenador do incidente (E1)
**Decisão humana:** PENDENTE

## Linha do tempo
| Hora (UTC) | Evento | Evidência |
|---|---|---|
| 09:38 a 09:40 | Período de referência, com 5xx entre 0,2% e 0,3% | EV1 |
| 09:41:06 | Primeira falha de conexão com db-pedidos na versão 2.14.1, seguida de 500 em GET /pedidos | EV6, EV7 |
| 09:41 | Início do erro: primeira amostra com 5% ou mais de 5xx (31,0%) | EV2 |
| 09:42 | 5xx em 58,2% | EV3 |
| 09:46:30 | Nova falha de conexão com db-pedidos na versão 2.14.1 (pod ped-c3) | EV8 |
| 09:48 | Pico de 5xx da janela coletada: 62,7% | EV4 |
| 09:50:03 | Início do deploy, 9 minutos depois do início do erro | EV10 |
| 09:50:18 | Nenhuma migração pendente | EV11 |
| 09:50:21 | Nenhum configmap ou secret alterado | EV12 |
| 09:50:30 | Imagem trocada de 2.14.1 para 2.14.2 | EV13 |
| 09:52:05 | Primeiro pod atualizado (1 de 4) | EV14 |
| 09:53:17 | A versão 2.14.2 tem a mesma falha de conexão com db-pedidos e devolve 500 em GET /pedidos | EV16, EV17 |
| 09:54:41 a 09:54:43 | 4 de 4 pods atualizados. O job termina com sucesso. O probe /healthz verifica apenas o processo HTTP | EV15, EV19, EV20 |
| 09:57:40 | Falha de conexão com db-pedidos na versão 2.14.2 (pod ped-d4) | EV18 |
| 09:58 | Alerta disparado (a regra estava silenciada até 09:58Z). 5xx em 61,5% | EV21, EV5 |

## Evidências
| ID | Arquivo | Trecho literal | O que mostra |
|---|---|---|---|
| EV1 | metricas.csv | `09:40,38,0.3,121,4` | Antes do erro: 0,3% de 5xx, p95 de 121 ms, 4 pods prontos |
| EV2 | metricas.csv | `09:41,37,31.0,88,4` | Início do erro: 31,0% de 5xx, antes do deploy |
| EV3 | metricas.csv | `09:42,38,58.2,61,4` | 58,2% de 5xx às 09:42 |
| EV4 | metricas.csv | `09:48,38,62.7,58,4` | Pico da janela: 62,7% de 5xx |
| EV5 | metricas.csv | `09:58,38,61.5,58,4` | Última amostra da janela: 61,5% de 5xx |
| EV6 | app.log | `ERROR versao=2.14.1 pod=ped-c1 conexao com db-pedidos.example.internal porta 5432 falhou: Connection refused` | A versão antiga não conecta ao banco às 09:41:06 |
| EV7 | app.log | `ERROR versao=2.14.1 pod=ped-c1 GET /pedidos status=500 ms=12` | A versão antiga devolve 500 na rota /pedidos |
| EV8 | app.log | `ERROR versao=2.14.1 pod=ped-c3 conexao com db-pedidos.example.internal porta 5432 falhou: Connection refused` | A falha de conexão se repete em outro pod da versão antiga |
| EV9 | app.log | `INFO versao=2.14.1 pod=ped-c3 GET /catalogo status=200 ms=9 origem=cache` | /catalogo responde 200 a partir do cache |
| EV10 | deploy.log | `2026-12-16T09:50:03Z job=deploy-prod ref=main inicio` | Hora de início do deploy |
| EV11 | deploy.log | `migracoes: nenhuma migração pendente` | Nenhuma migração no deploy |
| EV12 | deploy.log | `config: nenhum configmap ou secret alterado` | Nenhuma configuração ou segredo alterado no deploy |
| EV13 | deploy.log | `imagem api-pedidos: 2.14.1 -> 2.14.2` | Troca de versão |
| EV14 | deploy.log | `2026-12-16T09:52:05Z rollout: 1 de 4 pods atualizado` | Primeiro pod atualizado às 09:52:05 |
| EV15 | deploy.log | `2026-12-16T09:54:41Z rollout: 4 de 4 pods atualizados` | Rollout completo às 09:54:41 |
| EV16 | app.log | `ERROR versao=2.14.2 pod=ped-d1 conexao com db-pedidos.example.internal porta 5432 falhou: Connection refused` | A versão nova tem a mesma falha de conexão |
| EV17 | app.log | `ERROR versao=2.14.2 pod=ped-d1 GET /pedidos status=500 ms=11` | A versão nova devolve 500 na mesma rota |
| EV18 | app.log | `ERROR versao=2.14.2 pod=ped-d4 conexao com db-pedidos.example.internal porta 5432 falhou: Connection refused` | A falha continua às 09:57:40 |
| EV19 | deploy.log | `INFO probe /healthz verifica apenas o processo HTTP` | Pods prontos não indicam acesso ao banco |
| EV20 | deploy.log | `job=deploy-prod status=success` | O deploy terminou com sucesso |
| EV21 | alerta.md | `- Disparo: 2026-12-16T09:58:00Z (regra atrasada: o alerta ficou silenciado até 09:58Z)` | O alerta disparou 17 minutos depois do início do erro |

## Hipóteses
| Hipótese | Situação | A favor | Contra | Falta verificar |
|---|---|---|---|---|
| H1: regressão na versão | Enfraquecida | nenhuma | EV2, EV6, EV7, EV10, EV14 | Taxa de 5xx separada por versão depois de 09:52 |
| H2: configuração ou segredo | Enfraquecida | nenhuma | EV2, EV12, EV10 | Se houve mudança de configuração, DNS ou rede do banco fora do deploy, antes de 09:41 |
| H3: dependência indisponível (banco ou API externa) | Sustentada | EV6, EV8, EV16, EV18, EV7, EV17 | nenhuma | Estado do db-pedidos.example.internal:5432 desde 09:41 (processo, failover, rede ou firewall). Logs do banco |
| H4: recursos ou saturação | Em aberto | nenhuma | EV3, EV4, EV5 (p95 entre 57 e 61 ms e 4 pods prontos, que não bastam para enfraquecer a H4; veja EV19) | Métricas de CPU, memória e pool de conexões da aplicação e do banco |

## Impacto observado
- Taxa de 5xx do api-pedidos entre 31,0% (09:41) e 62,7% (pico, 09:48, EV4) em todas as amostras de 09:41 a 09:58. O volume ficou entre 37 e 39 rps.
- A rota GET /pedidos devolveu 500 nas versões 2.14.1 e 2.14.2 (EV7, EV17).
- Na última amostra (09:58, EV5) o erro continuava em 61,5%. A janela coletada não mostra se ele terminou.
- O alerta ficou silenciado durante os 17 minutos de erro (EV21).

## Lacunas
- Não há logs nem métricas do db-pedidos. A causa imediata é a conexão recusada na porta 5432. A causa raiz não aparece nos logs.
- Não há métricas de CPU, memória ou pool de conexões.
- As métricas não separam o 5xx por versão nem por rota.
- A janela termina às 09:58Z, então não se sabe o estado depois disso.
- O probe /healthz não verifica dependências (EV19), por isso pods_prontos=4 não indica saúde do serviço.
- Não se sabe por que a regra do alerta estava silenciada até 09:58Z.

## Opções para decisão humana
| Opção | Quando faz sentido | Risco |
|---|---|---|
| Acionar o responsável pelo db-pedidos para verificar disponibilidade, rede e firewall na porta 5432 | Se a falha de conexão ao banco for confirmada como origem dos 5xx | Pouco risco. Se a causa estiver em outro lugar, o tempo de resolução aumenta |
| Manter a versão 2.14.2 sem rollback enquanto o banco é investigado | Se a separação por versão confirmar que as duas versões falham do mesmo jeito | Pouco risco, desde que não apareça uma regressão escondida pela falha do banco |
| Reverter para a versão 2.14.1 | Só se surgir evidência de que a 2.14.2 piora o erro | O erro começou antes do deploy e a 2.14.1 também falha (EV2, EV7). Reverter provavelmente não resolve e mexe no ambiente durante o incidente |
| Revisar o silenciamento da regra de alerta e incluir dependências no /healthz | Depois de estabilizar o serviço | Mudar o probe sem cuidado pode reiniciar pods em cascata quando o banco cair |

## Rascunho do ticket
Resumo: api-pedidos com 31,0% a 62,7% de 5xx de 09:41Z a 09:58Z em 2026-12-16. O erro começou antes do deploy 2.14.1 -> 2.14.2 (09:50:03Z).
Causa imediata: `conexao com db-pedidos.example.internal porta 5432 falhou: Connection refused` nas versões 2.14.1 e 2.14.2. Causa raiz não identificada.
Impacto: GET /pedidos com status 500 nas duas versões. Erro em 61,5% às 09:58Z. Alerta silenciado até 09:58Z.
Hipótese principal: H3 (banco indisponível), confiança Média. H1 e H2 enfraquecidas, H4 em aberto por falta de métricas.
Escalar para: coordenador do incidente (E1, SEV1).
Próximos passos para uma pessoa: verificar o estado do db-pedidos na porta 5432 desde 09:41Z, levantar métricas de CPU, memória e pool, separar o 5xx por versão e entender o silenciamento do alerta.
Decisão: PENDENTE.
