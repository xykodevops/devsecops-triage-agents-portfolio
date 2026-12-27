# Triagem C01: api-pedidos

**Severidade sugerida:** SEV2
**Hipótese principal:** H1
**Confiança:** Alta
**Escalar:** Não
**Decisão humana:** PENDENTE

## Linha do tempo
| Hora (UTC) | Evento | Evidência |
|---|---|---|
| 14:00 a 14:03 | Taxa de 5xx entre 0,1% e 0,2% | EV10 |
| 14:01:02 | Início do deploy | EV1 |
| 14:01:20 | Nenhuma migração pendente | EV2 |
| 14:01:24 | Nenhum configmap ou secret alterado | EV3 |
| 14:01:31 | Troca de imagem de 2.13.4 para 2.14.0 | EV4 |
| 14:03:40 | Primeiro pod atualizado (1 de 4) | EV5 |
| 14:04 | Início do erro: primeira amostra com 5% ou mais (6,1%) | EV11 |
| 14:04:07 | 2.13.4 responde `POST /checkout` com 200 | EV7 |
| 14:04:09 | 2.14.0 (ped-b1) responde `POST /checkout` com 500 e registra KeyError | EV8, EV9 |
| 14:06:00 | Alerta disparado | EV17 |
| 14:06 | 5xx chega a 18,2% | EV12 |
| 14:06:10 | Todos os pods atualizados (4 de 4) | EV6 |
| 14:07:03 | 2.14.0 (ped-b3) repete o mesmo KeyError | EV13 |
| 14:07 a 14:13 | 5xx estável entre 17,6% e 18,4%, com 4 pods prontos | EV14, EV15 |

## Evidências
| ID | Arquivo | Trecho literal | O que mostra |
|---|---|---|---|
| EV1 | deploy.log | `2026-12-15T14:01:02Z job=deploy-prod ref=main inicio` | Início do deploy |
| EV2 | deploy.log | `migracoes: nenhuma migração pendente` | Nenhuma migração aplicada |
| EV3 | deploy.log | `config: nenhum configmap ou secret alterado` | Configuração e segredos sem mudança |
| EV4 | deploy.log | `imagem api-pedidos: 2.13.4 -> 2.14.0` | Mudança de versão |
| EV5 | deploy.log | `2026-12-15T14:03:40Z rollout: 1 de 4 pods atualizado` | Primeiro pod com a 2.14.0 |
| EV6 | deploy.log | `2026-12-15T14:06:10Z rollout: 4 de 4 pods atualizados` | Rollout completo |
| EV7 | app.log | `2026-12-15T14:04:07Z INFO versao=2.13.4 pod=ped-a2 POST /checkout status=200 ms=121` | A versão antiga atende a mesma rota sem erro, durante o incidente |
| EV8 | app.log | `2026-12-15T14:04:09Z ERROR versao=2.14.0 pod=ped-b1 POST /checkout status=500 ms=34` | A versão nova falha na mesma rota |
| EV9 | app.log | `KeyError: 'desconto' em checkout.py linha 88, funcao calcular_total` | Causa imediata explícita: falta a chave `desconto` em `calcular_total` |
| EV10 | metricas.csv | `14:03,41,0.2,129,4` | Linha de base antes do primeiro pod novo atender |
| EV11 | metricas.csv | `14:04,40,6.1,127,4` | Início do erro (6,1%) |
| EV12 | metricas.csv | `14:06,42,18.2,122,4` | O erro sobe à medida que o rollout avança |
| EV13 | app.log | `2026-12-15T14:07:03Z ERROR versao=2.14.0 pod=ped-b3 KeyError: 'desconto' em checkout.py linha 88, funcao calcular_total` | Mesmo erro em outro pod da 2.14.0 |
| EV14 | metricas.csv | `14:08,41,17.6,123,4` | Pico abaixo de 25%. Todos os pods prontos, latência estável |
| EV15 | metricas.csv | `14:13,42,18.0,123,4` | O erro continua no fim da janela coletada |
| EV16 | app.log | `2026-12-15T14:04:15Z INFO versao=2.14.0 pod=ped-b1 GET /pedidos status=200 ms=41` | A 2.14.0 atende `GET /pedidos` sem erro |
| EV17 | alerta.md | `- Disparo: 2026-12-15T14:06:00Z` | Horário do alerta |

## Hipóteses
| Hipótese | Situação | A favor | Contra | Falta verificar |
|---|---|---|---|---|
| H1: regressão na versão | Sustentada | EV4, EV5, EV8, EV9, EV11, EV12, EV13, EV7 | nenhuma | O que mudou em `calcular_total` (checkout.py linha 88) entre 2.13.4 e 2.14.0, e por que a chave `desconto` não está presente |
| H2: configuração ou segredo | Enfraquecida | nenhuma | EV3, EV7 | Se a 2.14.0 espera alguma configuração nova que não está no deploy |
| H3: dependência indisponível | Enfraquecida | nenhuma | EV7, EV9, EV16 | Se `desconto` vem de alguma dependência externa (não aparece nos logs) |
| H4: recursos ou saturação | Enfraquecida | nenhuma | EV14, EV15, EV10 | Métricas de CPU e memória por pod (não fornecidas) |

## Impacto observado
- A taxa de 5xx do api-pedidos foi de 6,1% às 14:04 e ficou entre 17,6% e 18,4% de 14:06 a 14:13, último minuto coletado. O RPS ficou entre 40 e 42.
- Nos logs, as falhas aparecem só em `POST /checkout` atendido pela versão 2.14.0 (pods ped-b1 e ped-b3).
- `GET /pedidos` na 2.14.0 respondeu 200 nas amostras de log.
- A latência p95 ficou estável (121 a 131 ms) e os 4 pods estiveram prontos a janela toda.

## Lacunas
- O app.log tem poucas linhas e termina às 14:09:48. Não dá para medir a proporção de `POST /checkout` que falham.
- As métricas não são separadas por rota nem por versão.
- O log mostra a causa imediata (KeyError `desconto`), mas não a causa raiz: não há diff, changelog nem payload da requisição.
- Faltam métricas de CPU e memória para avaliar H4 a fundo.
- Os dados terminam às 14:13. Não se sabe se o erro continuou depois disso.

## Opções para decisão humana
| Opção | Quando faz sentido | Risco |
|---|---|---|
| Reverter para 2.13.4 | Se o checkout é crítico e é preciso restaurar o serviço logo. Não há migração nem mudança de config que complique a reversão (EV2, EV3) | A reversão pode falhar por outro motivo. Perdem-se as outras mudanças da 2.14.0 |
| Publicar uma correção na 2.14.x para tratar a ausência de `desconto` | Se a correção é trivial e pode ser validada rápido | O erro de ~18% continua até a correção. O conserto pode ser incompleto, já que a causa raiz não está nos logs |
| Desativar ou contornar o recurso de desconto no checkout, se houver flag | Se existe um mecanismo assim e a reversão não é desejável | Depende de um mecanismo que os arquivos não mostram |
| Manter e investigar antes de agir | Se o impacto em `POST /checkout` for considerado aceitável por pouco tempo | Falhas de checkout continuam durante a investigação |

## Rascunho do ticket
Resumo: api-pedidos com 5xx de ~18% desde 14:04Z em 2026-12-15, depois do deploy 2.13.4 -> 2.14.0 (sem migração, sem mudança de config ou secret).
Causa imediata: `KeyError: 'desconto'` em checkout.py linha 88, `calcular_total`, só nos pods da 2.14.0. A 2.13.4 atende `POST /checkout` com 200.
Impacto: falhas em `POST /checkout` na 2.14.0. Taxa geral de 5xx entre 17,6% e 18,4% de 14:06 a 14:13, com latência e pods estáveis.
Hipótese principal: H1, regressão na versão 2.14.0 (confiança Alta). Causa raiz não determinada.
Próximos passos para uma pessoa: avaliar reversão para 2.13.4 ou correção, revisar a mudança em `calcular_total` e obter métricas por rota e versão.
Decisão: PENDENTE.
