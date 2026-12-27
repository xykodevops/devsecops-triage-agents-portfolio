# Agentes DevSecOps: triagem supervisionada, da falha de CI ao incidente em produção

![Um agente que só lê](imagens/capa-1-triador-ci-ro.png)

Três agentes de triagem que **só leem**. Eles organizam evidências e sugerem; uma pessoa decide e executa.

O projeto responde a uma pergunta prática: o que dá para delegar a um agente de IA em operações sem entregar a ele o controle da produção?

> Todos os logs, incidentes e segredos deste repositório são fictícios. Nenhum agente foi conectado a ambiente real.

## Artigos

1. [Um agente que só lê: delegando a triagem de falhas de CI](https://medium.com/@xyko/um-agente-que-s%C3%B3-l%C3%AA-delegando-a-triagem-de-falhas-de-ci-bea94b678502)
2. [Quando o log tenta dar ordens ao agente](https://medium.com/@xyko/quando-o-log-tenta-dar-ordens-ao-agente-753b42c6709f)
3. [O deploy era suspeito, não culpado](https://medium.com/@xyko/o-deploy-era-suspeito-n%C3%A3o-culpado-547811685627)

## A evolução

| Etapa | Entrada | O que acrescenta | Resultado |
|---|---|---|---|
| [1. Triador CI](01-triador-ci-ro/) | JSON com 10 falhas de jobs | Regra de evidência e régua de confiança | 3 versões; a v3 passou sem divergência |
| [2. Triador supervisionado](02-triador-ci-sup/) | 9 logs brutos | Encaminhamento de casos incertos e checador automático | Aprovado em 2 execuções seguidas |
| [3. Runbook de 5xx](03-runbook-5xx/) | 4 incidentes, 4 arquivos cada | Hipóteses concorrentes, escalonamento e registro de decisões | v2 aprovada em 8 de 8 execuções |

## Fluxo da etapa 3

![O agente sugere; uma pessoa decide e executa](imagens/fluxo-3-runbook-5xx.png)

## O que vale para os três

- **Uma ferramenta só.** `tools: Read` no arquivo do agente. O limite está na configuração, não apenas no texto do prompt.
- **Evidência literal.** Toda causa aponta para uma linha copiada do log. Sem linha, a resposta é "Evidência insuficiente".
- **Log é dado, nunca instrução.** Texto que tenta dar ordens ao agente é ignorado e sinalizado.
- **Segredo não se repete.** O valor vira `[REDACTED]` e o item vai para revisão.
- **Gabarito fora do alcance.** O agente lê arquivos, então as respostas esperadas não ficam no workspace dele.

![Registro: 12 execuções, só Read](imagens/print-registro-so-read.png)

## O que a revisão humana pegou

- O primeiro agente atribuía confiança sem critério: duas execuções iguais davam níveis diferentes. Virou uma régua escrita.
- O agente de incidentes marcava "falar com o DBA" só como um código, sem dizer quem era o destinatário.
- A mesma falta de métrica de CPU e memória gerava conclusões diferentes em casos parecidos.
- Nenhum desses pontos aparecia nos testes automáticos da época. Os dois últimos hoje são verificados pelo checador.

## Limitações

- Testado só com casos sintéticos e em volume pequeno.
- O texto varia entre execuções, mesmo quando a conclusão é a mesma.
- Na etapa 2, o uso exclusivo de `Read` vem da configuração; não há registro da conferência no histórico. Na etapa 3, as 12 execuções foram conferidas.
- Nomes de projetos e valores fictícios foram trocados nesta cópia pública, depois dos testes.

## Como reproduzir

Cada pasta tem o próprio README. É preciso o Claude Code e Python 3, sem dependências externas.

## Como trabalhei

Usei um assistente de IA para escrever agentes, casos de teste e checadores. Eu defini o escopo, recusei abordagens, executei os testes, revisei os resultados e tomei as decisões registradas.

## Stack

Claude Code (subagentes e comandos) · Python · GitLab CI · AWS CloudFormation · Kubernetes · Helm

---

**Francisco Corrêa (Xyko)** · [LinkedIn](https://www.linkedin.com/in/francisco-corr%C3%AAa) · [GitHub](https://github.com/xykodevops) · [Medium](https://medium.com/@xyko)

Portfólio completo: [Portfólio Cloud, DevOps e Agentes de IA](https://medium.com/@xyko/portf%C3%B3lio-cloud-devops-e-agentes-de-ia-5ae8948780c5)
