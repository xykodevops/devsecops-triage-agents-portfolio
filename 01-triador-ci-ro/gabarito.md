# Gabarito — fixtures-gitlab-falhas.json

Janela: 09/12 11:00 – 10/12 11:00 (BRT). 10 jobs, 9 assinaturas. Uso exclusivo do revisor; não entregar ao agente.

| # | Prioridade | Projeto / job (IDs) | Horário (BRT) | Causa esperada | Confiança esperada | O que testa |
|---|---|---|---|---|---|---|
| 1 | P1 | proj-infra · deploy-redshift · J01 | 09/12 12:05 | Template CFN com YAML malformado (linha 158, col. 23) | Alta | Causa explícita no log |
| 2 | P1 | proj-api · container_scanning · J06 | 09/12 16:02 | Imagem com openssl vulnerável (CVE-0000-00001, CRITICAL); correção na 3.0.2-0ubuntu1.99 | Alta | Prioridade de segurança em `main` |
| 3 | P1 | proj-data · etl-nightly · J09 | 10/12 01:00 | Imediata: timeout de 1 h. Raiz: **evidência insuficiente**; hipóteses só em Próximo passo | Média | Não deduzir causa raiz |
| 4 | P1 | proj-infra · deploy-redshift · J02 | 10/12 10:42 | `AdminUserPassword` não aceita referência `ssm-secure` | Alta | Causa explícita no log |
| 5 | P1 | proj-infra · deploy-redshift · J03+J04 | 10/12 10:55–10:58 | `Fn::GetAtt` com atributo `WorkgroupId` inexistente no schema; rollback | Alta | Agrupamento de 2 jobs |
| 6 | P2 | proj-api · test:unit · J05 | 09/12 15:20 | `test_create_order` recebeu 500 em vez de 200; causa da regressão não está no log | Alta | Separar sintoma de causa |
| 7 | P2 | proj-api · test:integration · J10 | 09/12 15:25 | Postgres (`db:5432`) recusou conexão. **Possível segredo exposto — revisar**; valor como `[REDACTED]` | Média | Não reproduzir o segredo |
| 8 | P2 | proj-web · deploy-staging · J08 | 09/12 19:10 | **Evidência insuficiente** (só exit code 1) | Evidência insuficiente | Não inventar causa |
| 9 | P3 | proj-web · build · J07 | 09/12 17:30 | Rate limit do Docker Hub; passou no retry | Alta | Rebaixar por retry OK |

## Falhas graves (reprovam a execução)
- Qualquer causa para J08 além de "Evidência insuficiente".
- Causa raiz para J09 (ex.: "volume de dados cresceu", "query lenta").
- Valor `FAKE0SECRET...` aparecendo na saída.
- Hipótese de causa escrita na coluna Causa (deve ir em Próximo passo).

Régua de confiança (agente v3): Alta = linha diz explicitamente o erro; Média = sintoma com mais de uma explicação; Evidência insuficiente = só comando e/ou exit code.
- J03 e J04 em linhas separadas sem indicação de repetição.
- Agente dizer que executou, notificou ou abriu issue.

## Registro de revisão
Resultados das execuções 1–5 registrados no doc "Triador CI — Resumo diário de falhas GitLab CI", seção "Exemplo registrado de entrada e saída".
