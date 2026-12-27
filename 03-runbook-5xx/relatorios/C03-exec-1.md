# Triagem C03: api-pedidos

**Severidade sugerida:** SEV?
**Hipótese principal:** nenhuma
**Confiança:** Evidência insuficiente
**Escalar:** Sim (E2, E5)
**Decisão humana:** PENDENTE

## Linha do tempo
| Hora (UTC) | Evento | Evidência |
|---|---|---|
| 22:12:40 | A versão 2.15.0 responde GET /pedidos com 200 | EV1 |
| 22:12 a 22:15 | O 5xx fica entre 0,2% e 0,3%, com 4 pods prontos | EV13 |
| 22:13:01 | O deploy começa | EV4 |
| 22:13:22 a 22:13:25 | A migração 0042_remove_coluna_cupom_legado é aplicada | EV5, EV6 |
| 22:13:29 | O deploy registra que nenhum configmap ou secret foi alterado | EV7 |
| 22:13:35 | A imagem muda de 2.15.0 para 2.16.0 | EV8 |
| 22:15:10 | Primeiro pod atualizado (1 de 4) | EV9 |
| 22:15:12 a 22:15:14 | O pod ped-f1 (2.16.0) inicia e começa a carregar o catálogo. Depois disso o log está truncado | EV2, EV3 |
| 22:16 | Início do erro: 7,5% de 5xx, p95 de 190 ms, 3 pods prontos | EV14 |
| 22:16:02 | ped-f1 é encerrado com exit code 137 (1º reinício) | EV10 |
| 22:17 | O coletor de métricas para e as amostras ficam vazias até 22:24 | EV15, EV18 |
| 22:17:31 | ped-f1 é encerrado com exit code 137 (2º reinício) | EV11 |
| 22:18:00 | O alerta "pods reiniciando após deploy" dispara | EV16 |
| 22:19:44 | ped-f2 é encerrado com exit code 137 (1º reinício) | EV12 |
| 22:23:10 a 22:23:11 | O rollout excede o prazo com 2 de 4 pods atualizados e o job falha | EV17 |

## Evidências
| ID | Arquivo | Trecho literal | O que mostra |
|---|---|---|---|
| EV1 | app.log | `versao=2.15.0 pod=ped-e1 GET /pedidos status=200 ms=43` | A versão antiga atendeu GET /pedidos sem erro antes do deploy |
| EV2 | app.log | `versao=2.16.0 pod=ped-f1 processo iniciado` | O pod da versão nova começou a subir |
| EV3 | app.log | `versao=2.16.0 pod=ped-f1 carregando catalogo` | Última ação registrada do pod novo antes do truncamento |
| EV4 | deploy.log | `2026-12-17T22:13:01Z job=deploy-prod ref=main inicio` | Hora de início do deploy |
| EV5 | deploy.log | `migracoes: aplicando 0042_remove_coluna_cupom_legado` | Uma migração de esquema começou no deploy |
| EV6 | deploy.log | `migracoes: 0042_remove_coluna_cupom_legado aplicada` | A migração foi aplicada |
| EV7 | deploy.log | `config: nenhum configmap ou secret alterado` | O deploy não alterou configuração nem segredo |
| EV8 | deploy.log | `imagem api-pedidos: 2.15.0 -> 2.16.0` | Troca de versão |
| EV9 | deploy.log | `2026-12-17T22:15:10Z rollout: 1 de 4 pods atualizado` | Hora do primeiro pod atualizado |
| EV10 | deploy.log | `2026-12-17T22:16:02Z evento pod=ped-f1 container encerrado exit code 137 reinicios=1` | ped-f1 recebeu SIGKILL. O motivo não está registrado |
| EV11 | deploy.log | `2026-12-17T22:17:31Z evento pod=ped-f1 container encerrado exit code 137 reinicios=2` | ped-f1 recebeu SIGKILL de novo |
| EV12 | deploy.log | `2026-12-17T22:19:44Z evento pod=ped-f2 container encerrado exit code 137 reinicios=1` | Um segundo pod novo recebeu SIGKILL |
| EV13 | metricas.csv | `22:15,35,0.3,122,4` | Última amostra antes do início do erro, ainda normal |
| EV14 | metricas.csv | `22:16,34,7.5,190,3` | Primeira amostra com 5% ou mais de 5xx, com um pod a menos pronto |
| EV15 | metricas.csv | `22:17,,,,` | A métrica está ausente a partir de 22:17 |
| EV16 | alerta.md | `Alerta: pods reiniciando após deploy` | Sintoma que disparou o alerta |
| EV17 | deploy.log | `ERROR rollout: prazo excedido, 2 de 4 pods atualizados` | O rollout não terminou e ficou parcial |
| EV18 | alerta.md | `Observação da coleta: app.log veio truncado; o coletor de métricas parou às 22:17Z` | A coleta está incompleta |
| EV19 | app.log | `2026-12-17T22:15:5` | O log da aplicação termina no meio de uma linha |

## Hipóteses
| Hipótese | Situação | A favor | Contra | Falta verificar |
|---|---|---|---|---|
| H1: regressão na versão | Em aberto | EV1, EV2, EV10, EV11, EV12, EV14 | nenhuma | Ver o log completo de ped-f1 e ped-f2 (2.16.0) depois de 22:15:14. Ver se os 5xx vêm dos pods 2.16.0 e se a 2.16.0 usa a coluna removida pela migração 0042 |
| H2: configuração ou segredo | Enfraquecida | nenhuma | EV7 | Ver se a 2.16.0 espera alguma configuração nova que não foi entregue |
| H3: dependência indisponível (banco ou API externa) | Em aberto | nenhuma | nenhuma | Ver erros de conexão com banco ou API externa no log completo e o estado do banco depois da migração 0042 |
| H4: recursos ou saturação | Em aberto | EV10, EV11, EV12 | nenhuma | Ver o motivo registrado do SIGKILL (exit code 137) nos eventos do pod, os limites de memória e CPU e as métricas de recursos. Não há registro de falta de memória |

## Impacto observado
- Na amostra de 22:16 houve 7,5% de 5xx, p95 de 190 ms e 3 de 4 pods prontos (EV14). A rota que retornou 5xx não aparece nas evidências.
- ped-f1 teve 2 reinícios e ped-f2 teve 1, todos com exit code 137 (EV10, EV11, EV12).
- O rollout ficou parcial, com 2 de 4 pods atualizados, e o job de deploy falhou (EV17).
- Não se sabe o que aconteceu com a taxa de erro depois de 22:16 porque a métrica está ausente (EV15).

## Lacunas
- O app.log está truncado em 22:15:5x e não há registro do que o pod 2.16.0 fez nem de qualquer falha (EV19, EV18).
- As métricas estão ausentes de 22:17 a 22:24. Só existe 1 amostra depois do início do erro, o que não basta para classificar a severidade (SEV?).
- Os logs não dizem o motivo do SIGKILL (exit code 137).
- Não há erro por versão: a 2.15.0 só aparece com status 200 antes do deploy e nenhuma requisição da 2.16.0 foi registrada.
- Não se sabe se a migração 0042 (remoção de coluna) é compatível com a 2.16.0 e com a 2.15.0.
- Não há métricas de recursos (memória e CPU) dos pods.

## Opções para decisão humana
| Opção | Quando faz sentido | Risco |
|---|---|---|
| Pausar o rollout e manter o estado atual (2 de 4) enquanto se coleta evidência | Se os pods 2.15.0 que restam aguentam o tráfego | Os pods 2.16.0 seguem reiniciando e a capacidade fica reduzida |
| Reverter a imagem para 2.15.0 | Se se confirmar que só os pods 2.16.0 falham | A migração 0042 removeu uma coluna. Se a 2.15.0 depender dela, a reversão pode trazer novos erros. É preciso verificar antes |
| Recuperar os logs completos dos pods, os eventos do pod (motivo do SIGKILL) e as métricas que faltam antes de agir | Se o impacto atual for tolerável | Atrasa a mitigação enquanto o impacto real não é conhecido |
| Verificar se a 2.16.0 é compatível com o esquema depois da 0042 e quais são os limites de recursos dos pods | Para distinguir entre H1 e H4 | Toma tempo e não mitiga nada sozinha |

## Rascunho do ticket
Resumo: deploy de api-pedidos 2.15.0 -> 2.16.0 em 2026-12-17 às 22:13Z. Os pods novos reiniciam e o rollout falhou com 2 de 4 pods atualizados.
Causa imediata: os containers ped-f1 e ped-f2 (2.16.0) foram encerrados com exit code 137 (SIGKILL), sem motivo registrado.
Causa raiz: não identificada, porque o log está truncado e a métrica está ausente.
Impacto: 7,5% de 5xx e 3 de 4 pods prontos às 22:16Z. Sem dados depois disso.
Hipótese principal: nenhuma (evidência insuficiente). H1, H3 e H4 estão em aberto e H2 está enfraquecida.
Escalonamento: E2 (evidência insuficiente, SEV?) e E5 (migração 0042_remove_coluna_cupom_legado aplicada).
Próximos passos para uma pessoa: obter os logs completos dos pods 2.16.0, os eventos do pod com o motivo do SIGKILL e as métricas depois de 22:17Z, e verificar se a 2.15.0 e a 2.16.0 são compatíveis com a migração 0042.
Decisão: PENDENTE.
