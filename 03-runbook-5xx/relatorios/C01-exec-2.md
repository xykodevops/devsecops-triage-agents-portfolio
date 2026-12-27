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
| 14:00 a 14:03 | Taxa de 5xx entre 0,1% e 0,2% antes do deploy (0,2% às 14:03) | EV8 |
| 14:01:02 | Início do job de deploy | EV2 |
| 14:01:20 | O job registra que nenhuma migração estava pendente | EV3 |
| 14:01:24 | O job registra que nenhum configmap ou secret foi alterado | EV4 |
| 14:01:31 | Imagem trocada de 2.13.4 para 2.14.0 | EV5 |
| 14:03:40 | Primeiro pod atualizado (1 de 4) | EV6 |
| 14:04 | Início do erro: primeira amostra com 5% ou mais de 5xx (6,1%) | EV9 |
| 14:04:09 | Primeiro 500 em POST /checkout no pod ped-b1 (2.14.0), com KeyError | EV10, EV11 |
| 14:05:22 | A versão 2.13.4 atende POST /checkout com 200 | EV12 |
| 14:06:00 | Disparo do alerta | EV1 |
| 14:06:10 | Rollout concluído (4 de 4 pods) | EV7 |
| 14:07:03 | 500 em POST /checkout no pod ped-b3 (2.14.0) | EV13 |
| 14:08 | 17,6% de 5xx, quinta amostra seguida com 5% ou mais | EV17 |
| 14:09 | Pico da janela: 18,4% de 5xx | EV15 |
| 14:13 | Última amostra coletada: 18,0% de 5xx | EV16 |

## Evidências
| ID | Arquivo | Trecho literal | O que mostra |
|---|---|---|---|
| EV1 | alerta.md | `Disparo: 2026-12-15T14:06:00Z` | Hora em que o alerta disparou |
| EV2 | deploy.log | `2026-12-15T14:01:02Z job=deploy-prod ref=main inicio` | Início do deploy |
| EV3 | deploy.log | `2026-12-15T14:01:20Z migracoes: nenhuma migração pendente` | Nenhuma migração aplicada |
| EV4 | deploy.log | `2026-12-15T14:01:24Z config: nenhum configmap ou secret alterado` | Configuração e segredos sem alteração |
| EV5 | deploy.log | `2026-12-15T14:01:31Z imagem api-pedidos: 2.13.4 -> 2.14.0` | Troca de versão |
| EV6 | deploy.log | `2026-12-15T14:03:40Z rollout: 1 de 4 pods atualizado` | Primeiro pod com a versão nova |
| EV7 | deploy.log | `2026-12-15T14:06:10Z rollout: 4 de 4 pods atualizados` | Rollout completo |
| EV8 | metricas.csv | `14:03,41,0.2,129,4` | Taxa de 5xx baixa antes do primeiro pod novo |
| EV9 | metricas.csv | `14:04,40,6.1,127,4` | Início do erro (6,1%) |
| EV10 | app.log | `2026-12-15T14:04:09Z ERROR versao=2.14.0 pod=ped-b1 POST /checkout status=500 ms=34` | A versão 2.14.0 responde 500 em POST /checkout, com resposta rápida (34 ms) |
| EV11 | app.log | `2026-12-15T14:04:09Z ERROR versao=2.14.0 pod=ped-b1 KeyError: 'desconto' em checkout.py linha 88, funcao calcular_total` | Falha explícita no código da 2.14.0 |
| EV12 | app.log | `2026-12-15T14:05:22Z INFO versao=2.13.4 pod=ped-a2 POST /checkout status=200 ms=117` | A versão antiga atende a mesma rota sem erro durante o incidente |
| EV13 | app.log | `2026-12-15T14:07:03Z ERROR versao=2.14.0 pod=ped-b3 POST /checkout status=500 ms=31` | O mesmo erro em outro pod da 2.14.0 |
| EV14 | app.log | `2026-12-15T14:04:15Z INFO versao=2.14.0 pod=ped-b1 GET /pedidos status=200 ms=41` | A 2.14.0 atende GET /pedidos com 200 |
| EV15 | metricas.csv | `14:09,42,18.4,122,4` | Pico de 5xx da janela (18,4%) |
| EV16 | metricas.csv | `14:13,42,18.0,123,4` | O erro continua na última amostra (18,0%) |
| EV17 | metricas.csv | `14:08,41,17.6,123,4` | Quinta amostra seguida com 5% ou mais |

## Hipóteses
| Hipótese | Situação | A favor | Contra | Falta verificar |
|---|---|---|---|---|
| H1: regressão na versão | Sustentada | EV5, EV6, EV9, EV10, EV11, EV12, EV13 | nenhuma | Ver a mudança em checkout.py, função calcular_total, entre 2.13.4 e 2.14.0, e por que a chave 'desconto' falta (causa raiz não aparece no log) |
| H2: configuração ou segredo | Enfraquecida | nenhuma | EV4, EV11 | Confirmar se a chave 'desconto' depende de alguma configuração fora do configmap ou secret |
| H3: dependência indisponível | Enfraquecida | nenhuma | EV11, EV12, EV10 | Ver logs de banco e de APIs externas usadas pelo checkout na janela |
| H4: recursos ou saturação | Em aberto | nenhuma | EV9, EV15 (latência p95 estável e 4 pods prontos durante o erro) | Métricas de CPU, memória e pool de conexões por pod na janela |

## Impacto observado
- POST /checkout atendido pela versão 2.14.0 devolveu 500 com KeyError nos pods ped-b1 (14:04:09) e ped-b3 (14:07:03).
- A taxa de 5xx do serviço foi de 6,1% às 14:04 ao pico de 18,4% às 14:09 e estava em 18,0% às 14:13, última amostra coletada.
- No log, GET /pedidos na 2.14.0 respondeu 200.

## Lacunas
- O app.log tem poucas linhas e parece amostrado; não dá para medir a taxa de erro por rota ou por versão.
- Não há métricas de CPU, memória ou pool de conexões.
- Não há log do quarto pod da versão nova.
- A causa raiz da falta da chave 'desconto' (código, formato do payload ou dado) não aparece nos arquivos.
- Não há dados depois das 14:13 nem sobre ações tomadas.
- O aviso do helm sobre apiVersion obsoleta não tem relação demonstrada com o erro.

## Opções para decisão humana
| Opção | Quando faz sentido | Risco |
|---|---|---|
| Reverter para 2.13.4 | Para estancar o erro logo; não houve migração nem mudança de configuração (EV3, EV4) | Perder outras mudanças da 2.14.0; o rollback precisa ser validado |
| Publicar uma correção na 2.14.x para calcular_total | Se a correção for pequena, clara e puder ser testada logo | O erro continua até a publicação, e a correção pode ser incompleta |
| Manter a 2.14.0 e investigar mais | Só se o impacto no checkout for aceitável por mais tempo | Cerca de 18% de 5xx continua enquanto se investiga |

## Rascunho do ticket
Resumo: api-pedidos com 5xx de até 18,4% (14:09Z) após o deploy da 2.14.0 em 2026-12-15, começando às 14:04Z; SEV2 sugerida.
Causa imediata: `KeyError: 'desconto' em checkout.py linha 88, funcao calcular_total` em POST /checkout na 2.14.0.
Impacto: 500 em POST /checkout nos pods 2.14.0; a 2.13.4 atendia a mesma rota com 200; erro em 18,0% na última amostra (14:13Z).
Hipótese principal: H1, regressão na versão (confiança Alta). H2 e H3 enfraquecidas, H4 em aberto por falta de métricas de recurso.
Escalar: não; nenhum critério vale (sem migração, sem segredo alterado, não é SEV1).
Próximos passos para uma pessoa: avaliar reverter para 2.13.4 ou corrigir calcular_total; revisar o diff de checkout.py; coletar métricas de CPU, memória e pool.
Decisão: PENDENTE.
