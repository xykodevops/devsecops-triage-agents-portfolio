# Triagem C02: api-pedidos

**Severidade sugerida:** SEV1
**Hipótese principal:** H3
**Confiança:** Média
**Escalar:** Sim (E1)
**Decisão humana:** PENDENTE

## Linha do tempo
| Hora (UTC) | Evento | Evidência |
|---|---|---|
| 09:38–09:40 | 5xx entre 0,2% e 0,3%, com 4 pods prontos | EV1 |
| 09:39:12 | Versão 2.14.1 atende GET /pedidos com status 200 | EV2 |
| 09:41 | Início do erro: primeira amostra com 5% ou mais de 5xx (31,0%) | EV3 |
| 09:41:06 | Versão 2.14.1: conexão com db-pedidos porta 5432 recusada, e GET /pedidos responde 500 | EV4, EV5 |
| 09:42–09:58 | 5xx estável entre 58,2% e 62,7%, p95 cai para cerca de 58 ms e os 4 pods seguem prontos | EV6, EV7 |
| 09:46:30 | Versão 2.14.1, pod ped-c3: conexão com o banco recusada | EV8 |
| 09:47:02 | Versão 2.14.1: GET /catalogo responde 200 a partir do cache | EV9 |
| 09:50:03 | Início do deploy, 9 minutos depois do início do erro | EV10 |
| 09:50:18 | Nenhuma migração pendente | EV11 |
| 09:50:21 | Nenhum configmap ou secret alterado | EV12 |
| 09:50:30 | Imagem trocada de 2.14.1 para 2.14.2 | EV13 |
| 09:52:05 | Primeiro pod atualizado (1 de 4) | EV14 |
| 09:53:17 | Versão 2.14.2: mesma conexão recusada, e GET /pedidos responde 500 | EV15, EV16 |
| 09:54:41–09:54:43 | Rollout 4 de 4. A probe /healthz verifica só o processo HTTP. Job termina com status=success | EV17, EV18, EV19 |
| 09:57:40 | Versão 2.14.2, pod ped-d4: conexão com o banco recusada | EV20 |
| 09:58 | Alerta dispara. Estava silenciado até 09:58Z, 17 minutos depois do início do erro | EV21 |

## Evidências
| ID | Arquivo | Trecho literal | O que mostra |
|---|---|---|---|
| EV1 | metricas.csv | `09:40,38,0.3,121,4` | Linha de base sem erro relevante antes de 09:41 |
| EV2 | app.log | `versao=2.14.1 pod=ped-c1 GET /pedidos status=200 ms=44` | A rota funcionava na versão antiga antes do incidente |
| EV3 | metricas.csv | `09:41,37,31.0,88,4` | Início do erro: 31% de 5xx, antes do deploy |
| EV4 | app.log | `ERROR versao=2.14.1 pod=ped-c1 conexao com db-pedidos.example.internal porta 5432 falhou: Connection refused` | A versão antiga já não conseguia conectar ao banco às 09:41 |
| EV5 | app.log | `2026-12-16T09:41:06Z ERROR versao=2.14.1 pod=ped-c1 GET /pedidos status=500 ms=12` | A versão antiga responde 500 em /pedidos |
| EV6 | metricas.csv | `09:45,37,60.8,57,4` | 5xx de 25% ou mais na 5ª amostra seguida desde 09:41 |
| EV7 | metricas.csv | `09:58,38,61.5,58,4` | Erro alto até o fim da janela, latência baixa, 4 pods prontos |
| EV8 | app.log | `ERROR versao=2.14.1 pod=ped-c3 conexao com db-pedidos.example.internal porta 5432 falhou: Connection refused` | Falha de conexão em outro pod da versão antiga |
| EV9 | app.log | `GET /catalogo status=200 ms=9 origem=cache` | /catalogo responde 200 a partir do cache |
| EV10 | deploy.log | `2026-12-16T09:50:03Z job=deploy-prod ref=main inicio` | Início do deploy, depois do início do erro |
| EV11 | deploy.log | `migracoes: nenhuma migração pendente` | Nenhuma migração aplicada |
| EV12 | deploy.log | `config: nenhum configmap ou secret alterado` | Nenhuma alteração de configuração ou segredo |
| EV13 | deploy.log | `imagem api-pedidos: 2.14.1 -> 2.14.2` | Troca de versão |
| EV14 | deploy.log | `2026-12-16T09:52:05Z rollout: 1 de 4 pods atualizado` | Primeiro pod atualizado |
| EV15 | app.log | `ERROR versao=2.14.2 pod=ped-d1 conexao com db-pedidos.example.internal porta 5432 falhou: Connection refused` | A versão nova falha do mesmo jeito que a antiga |
| EV16 | app.log | `2026-12-16T09:53:17Z ERROR versao=2.14.2 pod=ped-d1 GET /pedidos status=500 ms=11` | A versão nova responde 500 em /pedidos |
| EV17 | deploy.log | `2026-12-16T09:54:41Z rollout: 4 de 4 pods atualizados` | Rollout concluído |
| EV18 | deploy.log | `INFO probe /healthz verifica apenas o processo HTTP` | A prontidão dos pods não reflete a conexão com o banco |
| EV19 | deploy.log | `job=deploy-prod status=success` | O deploy foi marcado como sucesso mesmo com o erro em curso |
| EV20 | app.log | `ERROR versao=2.14.2 pod=ped-d4 conexao com db-pedidos.example.internal porta 5432 falhou: Connection refused` | A falha continua na versão nova às 09:57:40 |
| EV21 | alerta.md | `Disparo: 2026-12-16T09:58:00Z (regra atrasada: o alerta ficou silenciado até 09:58Z)` | O alerta disparou 17 minutos depois do início do erro |

## Hipóteses
| Hipótese | Situação | A favor | Contra | Falta verificar |
|---|---|---|---|---|
| H1: regressão na versão | Enfraquecida | nenhuma | EV3, EV4, EV5, EV10, EV15 | Nada essencial. O erro começa antes do deploy e a versão antiga falha do mesmo jeito |
| H2: configuração ou segredo | Enfraquecida | nenhuma | EV3, EV12 | Se houve alguma mudança de rede ou de configuração do banco fora do pipeline de deploy (não consta nos arquivos) |
| H3: dependência indisponível (banco) | Sustentada | EV4, EV8, EV15, EV20 | nenhuma | Estado do db-pedidos.example.internal:5432 desde cerca de 09:41 e o motivo da recusa: banco parado, failover, rede, firewall ou limite de conexões |
| H4: recursos ou saturação | Em aberto | nenhuma | EV7 | Métricas de CPU, memória e pool de conexões do serviço e do banco, que não constam nos arquivos. A latência em queda e os pods prontos não descartam saturação no lado do banco |

## Impacto observado
- Taxa de 5xx entre 58,2% e 62,7% de 09:42 a 09:58, com cerca de 37 a 39 rps, conforme `metricas.csv`. A métrica é do serviço como um todo e não vem separada por rota.
- GET /pedidos responde 500 nas duas versões (EV5, EV16).
- GET /catalogo respondeu 200 a partir do cache em uma amostra (EV9).
- O erro durou pelo menos 17 minutos antes do alerta (09:41 a 09:58) e continuava no fim da janela coletada.
- Causa imediata: conexões ao `db-pedidos.example.internal` na porta 5432 recusadas (`Connection refused`).
- Causa raiz: não aparece nos logs.

## Lacunas
- Não há logs nem métricas do db-pedidos, então não dá para saber por que a conexão foi recusada.
- Não há métricas de recursos (CPU, memória, conexões).
- A métrica de 5xx não está separada por versão nem por rota.
- O `app.log` tem poucas linhas e parece ser uma amostra.
- A janela termina em 09:58. Não se sabe se o erro continua depois.
- Não há informação sobre o motivo do silenciamento do alerta até 09:58Z.
- Não há registro de mudanças de rede ou infraestrutura fora do pipeline de deploy.

## Opções para decisão humana
| Opção | Quando faz sentido | Risco |
|---|---|---|
| Acionar o responsável pelo db-pedidos para verificar disponibilidade, failover e acesso de rede na porta 5432 | Se H3 for confirmada como foco principal (é a mais sustentada) | Demora até a resposta do time do banco enquanto cerca de 60% das requisições falham |
| Manter a versão 2.14.2 e não reverter | Se a falha no banco for confirmada, já que a 2.14.1 falha do mesmo jeito | Pouco, a menos que surja evidência nova contra a 2.14.2 |
| Reverter para 2.14.1 | Só se surgir evidência de problema próprio da 2.14.2 | Pelas evidências, não resolve, porque a 2.14.1 também falha (EV4, EV5). Acrescenta mudança e ruído ao incidente |
| Revisar depois o /healthz e a regra de alerta silenciada | No pós-incidente, para detectar a falha de dependência mais cedo | Mexer na probe sem cuidado pode tirar todos os pods de serviço quando o banco falhar |

## Rascunho do ticket
Resumo: api-pedidos com cerca de 60% de 5xx desde 09:41Z de 2026-12-16, 9 minutos antes do deploy 2.14.1 -> 2.14.2. SEV1 sugerida.
Causa imediata: conexão recusada ao db-pedidos.example.internal:5432 nas versões 2.14.1 e 2.14.2. Causa raiz ainda não identificada.
Impacto: GET /pedidos responde 500 e a taxa de 5xx fica entre 58% e 63% de 09:42 a 09:58. O alerta disparou só às 09:58 (estava silenciado).
Hipótese principal: H3, banco indisponível ou inacessível (confiança média). H1 e H2 enfraquecidas: o erro é anterior ao deploy e não houve mudança de config, segredo ou migração.
Próximos passos para uma pessoa: verificar o estado e o acesso de rede do db-pedidos desde cerca de 09:41, levantar métricas de recursos e conexões, e confirmar se o erro continua depois de 09:58.
Escalonamento: E1 (SEV1).
Decisão: PENDENTE.
