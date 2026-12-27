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
| 09:38 | Início da janela coletada, com 0.3% de 5xx | EV1 |
| 09:39:12 | Versão 2.14.1 responde GET /pedidos com 200 | EV2 |
| 09:41 | Início do erro: primeira amostra com 5% ou mais de 5xx (31.0%), 9 minutos antes do deploy | EV3 |
| 09:41:06 | Versão 2.14.1 (ped-c1) tem a conexão recusada pelo db-pedidos na porta 5432 | EV4 |
| 09:41:06 | Versão 2.14.1 (ped-c1) responde GET /pedidos com 500 | EV5 |
| 09:46:30 | Versão 2.14.1 (ped-c3) tem a conexão recusada pelo db-pedidos | EV6 |
| 09:47:02 | Versão 2.14.1 (ped-c3) responde GET /catalogo com 200 a partir do cache | EV7 |
| 09:48 | Pico de 5xx na janela: 62.7% | EV8 |
| 09:50:03 | Início do deploy | EV9 |
| 09:50:18 | Nenhuma migração pendente | EV10 |
| 09:50:21 | Nenhum configmap ou secret alterado | EV11 |
| 09:50:30 | Imagem trocada de 2.14.1 para 2.14.2 | EV12 |
| 09:52:05 | Primeiro pod atualizado (1 de 4) | EV13 |
| 09:53:17 | Versão 2.14.2 (ped-d1) tem a conexão recusada pelo db-pedidos | EV14 |
| 09:53:17 | Versão 2.14.2 (ped-d1) responde GET /pedidos com 500 | EV15 |
| 09:54:41 | 4 de 4 pods atualizados | EV16 |
| 09:54:42 | O deploy registra que a probe /healthz verifica apenas o processo HTTP | EV17 |
| 09:54:43 | Deploy termina com status=success | EV18 |
| 09:57:40 | Versão 2.14.2 (ped-d4) tem a conexão recusada pelo db-pedidos | EV19 |
| 09:58 | Alerta dispara, atrasado (estava silenciado até 09:58Z). Última amostra: 61.5% | EV20, EV21 |

## Evidências
| ID | Arquivo | Trecho literal | O que mostra |
|---|---|---|---|
| EV1 | metricas.csv | `09:38,38,0.3,120,4` | Antes do erro: 0.3% de 5xx e p95 de 120 ms |
| EV2 | app.log | `versao=2.14.1 pod=ped-c1 GET /pedidos status=200 ms=44` | A rota /pedidos funcionava na 2.14.1 às 09:39 |
| EV3 | metricas.csv | `09:41,37,31.0,88,4` | Início do erro (31.0%), antes do deploy |
| EV4 | app.log | `2026-12-16T09:41:06Z ERROR versao=2.14.1 pod=ped-c1 conexao com db-pedidos.example.internal porta 5432 falhou: Connection refused` | Banco recusa a conexão da versão antiga, no mesmo minuto em que o erro começa |
| EV5 | app.log | `2026-12-16T09:41:06Z ERROR versao=2.14.1 pod=ped-c1 GET /pedidos status=500 ms=12` | A versão antiga responde 500 em /pedidos |
| EV6 | app.log | `2026-12-16T09:46:30Z ERROR versao=2.14.1 pod=ped-c3 conexao com db-pedidos.example.internal porta 5432 falhou: Connection refused` | A recusa se repete em outro pod da 2.14.1 |
| EV7 | app.log | `versao=2.14.1 pod=ped-c3 GET /catalogo status=200 ms=9 origem=cache` | /catalogo respondeu 200 a partir do cache |
| EV8 | metricas.csv | `09:48,38,62.7,58,4` | Pico de 5xx na janela coletada (62.7%) |
| EV9 | deploy.log | `2026-12-16T09:50:03Z job=deploy-prod ref=main inicio` | Hora de início do deploy |
| EV10 | deploy.log | `migracoes: nenhuma migração pendente` | Nenhuma migração aplicada |
| EV11 | deploy.log | `config: nenhum configmap ou secret alterado` | Nenhuma configuração ou segredo alterado |
| EV12 | deploy.log | `imagem api-pedidos: 2.14.1 -> 2.14.2` | A única mudança registrada é a imagem |
| EV13 | deploy.log | `2026-12-16T09:52:05Z rollout: 1 de 4 pods atualizado` | Primeiro pod da 2.14.2 |
| EV14 | app.log | `2026-12-16T09:53:17Z ERROR versao=2.14.2 pod=ped-d1 conexao com db-pedidos.example.internal porta 5432 falhou: Connection refused` | A versão nova sofre a mesma recusa |
| EV15 | app.log | `2026-12-16T09:53:17Z ERROR versao=2.14.2 pod=ped-d1 GET /pedidos status=500 ms=11` | A versão nova responde 500 em /pedidos |
| EV16 | deploy.log | `2026-12-16T09:54:41Z rollout: 4 de 4 pods atualizados` | Rollout concluído |
| EV17 | deploy.log | `INFO probe /healthz verifica apenas o processo HTTP` | Os pods prontos não indicam que o banco está acessível |
| EV18 | deploy.log | `2026-12-16T09:54:43Z job=deploy-prod status=success` | O deploy terminou como sucesso apesar do erro |
| EV19 | app.log | `2026-12-16T09:57:40Z ERROR versao=2.14.2 pod=ped-d4 conexao com db-pedidos.example.internal porta 5432 falhou: Connection refused` | A recusa continua às 09:57 |
| EV20 | alerta.md | `- Disparo: 2026-12-16T09:58:00Z (regra atrasada: o alerta ficou silenciado até 09:58Z)` | O alerta disparou 17 minutos depois do início do erro |
| EV21 | metricas.csv | `09:58,38,61.5,58,4` | Última amostra: 61.5% de 5xx, com 4 pods prontos |

## Hipóteses
| Hipótese | Situação | A favor | Contra | Falta verificar |
|---|---|---|---|---|
| H1: regressão na versão | Enfraquecida | nenhuma | EV3, EV4, EV5, EV9, EV13 (o erro começa às 09:41 na 2.14.1, 11 minutos antes do primeiro pod da 2.14.2) | Taxa de 5xx por versão depois de 09:54 |
| H2: configuração ou segredo | Enfraquecida | nenhuma | EV11, EV3 (nada alterado no deploy, e o erro é anterior a ele) | Se houve mudança de configuração, DNS ou rede do db-pedidos fora deste deploy |
| H3: dependência indisponível (banco ou API externa) | Sustentada | EV4, EV6, EV14, EV19, EV5, EV15 (recusa de conexão ao db-pedidos nas duas versões, coincidindo com os 500) | nenhuma | Estado do db-pedidos e da porta 5432 desde 09:41. "Connection refused" pode vir de banco fora do ar, porta errada, rede ou firewall. A causa raiz não aparece nos logs |
| H4: recursos ou saturação | Em aberto | nenhuma | EV21, EV8 (pods prontos e p95 estável, que não bastam para descartar) | Métricas de CPU, memória e pool de conexões da aplicação e do banco |

## Impacto observado
- GET /pedidos respondeu 500 nas versões 2.14.1 e 2.14.2 (EV5, EV15).
- O 5xx passou de 0.3% (09:38) para 31.0% (09:41). Ficou entre 58.2% e 62.7% de 09:42 até 09:58, com pico de 62.7% às 09:48 (EV8), em cerca de 37 a 39 rps no total.
- O erro durou pelo menos 17 minutos, até o fim da janela, e continuava às 09:58 (61.5%, EV21).
- O alerta só disparou às 09:58 porque estava silenciado (EV20).
- /catalogo respondeu 200 a partir do cache às 09:47 (EV7). Não há outros dados sobre outras rotas.

## Lacunas
- Não há logs nem métricas do db-pedidos. Por isso não se sabe por que ele recusa conexões: a causa raiz não aparece.
- Não há métricas de CPU, memória ou pool de conexões. A H4 fica em aberto.
- As métricas são agregadas. Não há separação por rota ou por versão.
- A janela termina às 09:58. Não se sabe se o erro continua depois disso.
- O app.log é esparso e não tem linhas dos pods ped-c2, ped-c4, ped-d2 e ped-d3.
- O motivo do silenciamento do alerta até 09:58Z não está registrado.

## Opções para decisão humana
| Opção | Quando faz sentido | Risco |
|---|---|---|
| Acionar o responsável pelo db-pedidos para verificar disponibilidade, porta 5432, rede e firewall | Se a H3 for a explicação mais provável (recusa nas duas versões desde 09:41) | Baixo. O erro continua até a causa ser encontrada |
| Manter a 2.14.2 sem rollback e concentrar esforço no banco | Se a falha da 2.14.1 antes do deploy for aceita como sinal de que a versão não é a causa | Uma regressão separada poderia passar despercebida até o banco voltar |
| Reverter para 2.14.1 | Só se surgir evidência de regressão própria da 2.14.2 | Provavelmente não resolve, porque a 2.14.1 falhava do mesmo jeito (EV5) e acrescenta uma mudança durante o incidente. O deploy.log indica que não houve migração (EV10) |
| Revisar depois a probe /healthz e o silenciamento do alerta | Na análise pós-incidente | Nenhum efeito imediato no erro |

## Rascunho do ticket
Resumo: api-pedidos com cerca de 60% de 5xx desde 09:41Z. Pico de 62.7% às 09:48Z. Alerta atrasado até 09:58Z.
Causa imediata: o db-pedidos.example.internal:5432 recusa conexões ("Connection refused") nas versões 2.14.1 e 2.14.2. Causa raiz desconhecida.
Impacto: GET /pedidos respondendo 500 por pelo menos 17 minutos, e o erro continuava às 09:58Z.
Hipótese principal: H3 (dependência indisponível), confiança Média. O deploy da 2.14.2 (09:50Z) veio depois do início do erro, sem migração e sem mudança de configuração.
Escalar: coordenador do incidente (E1, SEV1).
Próximos passos: verificar o estado do db-pedidos e da rede até ele, e obter métricas de CPU, memória e pool de conexões.
Decisão humana: PENDENTE.
