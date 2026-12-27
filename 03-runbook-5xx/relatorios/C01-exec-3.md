# Triagem C01: api-pedidos

**Severidade sugerida:** SEV2
**Hipótese principal:** H1
**Confiança:** Alta
**Escalar:** Não
**Escalar para:** ninguém
**Decisão humana:** PENDENTE

## Linha do tempo
| Hora (UTC) | Evento | Evidência |
|---|---|---|
| 14:00–14:03 | Taxa de 5xx entre 0,1% e 0,2%, com 4 pods prontos | EV13 |
| 14:01:02 | Início do deploy | EV1 |
| 14:01:20 | Nenhuma migração pendente | EV2 |
| 14:01:24 | Nenhum configmap ou secret alterado | EV3 |
| 14:01:31 | Troca de imagem de 2.13.4 para 2.14.0 | EV4 |
| 14:02:11 | Versão 2.13.4 atende POST /checkout com status 200 | EV7 |
| 14:03:40 | Primeiro pod atualizado (1 de 4) | EV5 |
| 14:04 | Início do erro: 6,1% de 5xx, a primeira amostra com 5% ou mais | EV14 |
| 14:04:07 | Versão 2.13.4 (ped-a2) atende POST /checkout com 200 | EV8 |
| 14:04:09 | Versão 2.14.0 (ped-b1) responde POST /checkout com 500 e KeyError 'desconto' | EV9, EV10 |
| 14:04:15 | Versão 2.14.0 (ped-b1) atende GET /pedidos com 200 | EV11 |
| 14:05 | 12,4% de 5xx | EV15 |
| 14:06:00 | Alerta disparado | EV19 |
| 14:06:10 | Rollout em 4 de 4 pods | EV6 |
| 14:07:03 | Versão 2.14.0 (ped-b3) repete o 500 com o mesmo KeyError | EV12 |
| 14:09 | Pico de 18,4% de 5xx | EV16 |
| 14:13 | 18,0% de 5xx na última amostra coletada | EV17 |

## Evidências
| ID | Arquivo | Trecho literal | O que mostra |
|---|---|---|---|
| EV1 | deploy.log | `2026-12-15T14:01:02Z job=deploy-prod ref=main inicio` | Início do deploy |
| EV2 | deploy.log | `2026-12-15T14:01:20Z migracoes: nenhuma migração pendente` | Nenhuma migração aplicada |
| EV3 | deploy.log | `2026-12-15T14:01:24Z config: nenhum configmap ou secret alterado` | Configuração e segredos não mudaram |
| EV4 | deploy.log | `2026-12-15T14:01:31Z imagem api-pedidos: 2.13.4 -> 2.14.0` | Troca de versão |
| EV5 | deploy.log | `2026-12-15T14:03:40Z rollout: 1 de 4 pods atualizado` | Primeiro pod na versão nova |
| EV6 | deploy.log | `2026-12-15T14:06:10Z rollout: 4 de 4 pods atualizados` | Rollout completo |
| EV7 | app.log | `2026-12-15T14:02:11Z INFO versao=2.13.4 pod=ped-a1 POST /checkout status=200 ms=118` | A versão antiga atende /checkout sem erro |
| EV8 | app.log | `2026-12-15T14:04:07Z INFO versao=2.13.4 pod=ped-a2 POST /checkout status=200 ms=121` | A versão antiga segue sem erro na mesma rota depois do rollout começar |
| EV9 | app.log | `2026-12-15T14:04:09Z ERROR versao=2.14.0 pod=ped-b1 POST /checkout status=500 ms=34` | A versão nova devolve 500 em /checkout |
| EV10 | app.log | `2026-12-15T14:04:09Z ERROR versao=2.14.0 pod=ped-b1 KeyError: 'desconto' em checkout.py linha 88, funcao calcular_total` | Falha explícita no código da versão 2.14.0 |
| EV11 | app.log | `2026-12-15T14:04:15Z INFO versao=2.14.0 pod=ped-b1 GET /pedidos status=200 ms=41` | A versão nova atende GET /pedidos sem erro |
| EV12 | app.log | `2026-12-15T14:07:03Z ERROR versao=2.14.0 pod=ped-b3 KeyError: 'desconto' em checkout.py linha 88, funcao calcular_total` | Mesma falha em outro pod da 2.14.0 |
| EV13 | metricas.csv | `14:03,41,0.2,129,4` | Linha de base antes do erro |
| EV14 | metricas.csv | `14:04,40,6.1,127,4` | Início do erro (6,1%) |
| EV15 | metricas.csv | `14:05,41,12.4,125,4` | 12,4% às 14:05 |
| EV16 | metricas.csv | `14:09,42,18.4,122,4` | Pico da janela (18,4%) |
| EV17 | metricas.csv | `14:13,42,18.0,123,4` | Erro continua às 14:13 (18,0%) |
| EV18 | metricas.csv | `hora_utc,rps,pct_5xx,p95_ms,pods_prontos` | Não há métricas de CPU, memória ou pool de conexões |
| EV19 | alerta.md | `- Disparo: 2026-12-15T14:06:00Z` | Hora do alerta |

## Hipóteses
| Hipótese | Situação | A favor | Contra | Falta verificar |
|---|---|---|---|---|
| H1: regressão na versão | Sustentada | EV4, EV5, EV9, EV10, EV12, EV14, EV7, EV8 | nenhuma | Ver a mudança em checkout.py, função calcular_total, entre 2.13.4 e 2.14.0 |
| H2: configuração ou segredo | Enfraquecida | nenhuma | EV3, EV7, EV8 | Confirmar se a 2.14.0 espera um campo 'desconto' vindo de configuração ou de contrato de entrada |
| H3: dependência indisponível | Enfraquecida | nenhuma | EV10, EV7, EV8, EV11 | Ver logs de banco e de APIs externas na janela, para descartar de vez |
| H4: recursos ou saturação | Em aberto | nenhuma | EV14 a EV17 (p95 estável e 4 pods prontos) | Métricas de CPU, memória e pool de conexões por pod na janela |

## Impacto observado
- POST /checkout devolveu 500 nos pods da versão 2.14.0 (ped-b1 às 14:04:09, ped-b3 às 14:07:03).
- A taxa de 5xx do serviço foi de 6,1% às 14:04, chegou ao pico de 18,4% às 14:09 e estava em 18,0% às 14:13, a última amostra. Não há sinal de recuperação na janela.
- GET /pedidos na versão 2.14.0 respondeu 200 nas amostras do log.

## Lacunas
- Faltam métricas de CPU, memória e pool de conexões (H4).
- Não há métrica de 5xx por rota nem por versão. O app.log é uma amostra curta.
- Não há linhas de log do quarto pod da 2.14.0.
- A causa raiz não aparece nos logs: eles não mostram por que a chave 'desconto' está ausente.
- Não há dados depois das 14:13.

## Opções para decisão humana
| Opção | Quando faz sentido | Risco |
|---|---|---|
| Reverter para 2.13.4 | Se a prioridade é parar os 500 em /checkout logo. O deploy não aplicou migração (EV2) e não mudou configuração (EV3) | Perder outras mudanças da 2.14.0. Confirmar que nenhum dado gravado pela 2.14.0 é incompatível com a 2.13.4 |
| Publicar correção em calcular_total (2.14.1) | Se a correção for trivial e puder ser validada rápido | O erro continua enquanto a correção não sai. A correção pode estar incompleta |
| Desativar ou contornar o fluxo de desconto, se houver feature flag | Se existir um mecanismo assim já pronto | Mudança de comportamento de negócio. Não há evidência de que esse mecanismo exista |

## Rascunho do ticket
- Resumo: 5xx em api-pedidos depois do deploy 2.13.4 -> 2.14.0 em 2026-12-15. A taxa passou de 5% às 14:04 e segue em cerca de 18% às 14:13 (SEV2 sugerida).
- Causa imediata: `KeyError: 'desconto' em checkout.py linha 88, funcao calcular_total` na 2.14.0, em POST /checkout. A causa raiz não foi identificada.
- Impacto: POST /checkout com 500 nos pods da 2.14.0. Pico de 18,4% de 5xx às 14:09. A 2.13.4 atendia a mesma rota com 200.
- Hipótese principal: H1, regressão na versão 2.14.0 (confiança Alta).
- Escalar para: ninguém. Nenhum critério vale: não houve migração nem segredo alterado, e a taxa não chegou a 25%.
- Próximos passos para uma pessoa: avaliar reverter para 2.13.4 ou corrigir calcular_total; revisar o diff de checkout.py; coletar métricas de CPU, memória e pool para fechar a H4.
- Decisão: PENDENTE.
