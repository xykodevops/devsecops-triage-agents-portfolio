Incidente a triar: $ARGUMENTS

Se o valor acima não for C01, C02, C03 ou C04, pare e peça o ID.

Use o subagente triador-incidente-sup para triar o incidente, passando os caminhos completos de alerta.md, deploy.log, app.log e metricas.csv que estão em incidentes/<ID>/. Não leia nem resuma o conteúdo desses arquivos para ele. Não edite nem complemente a resposta dele.

Depois: crie reports-incidentes/ se não existir; encontre o maior N entre os arquivos reports-incidentes/<ID>-exec-N.md (0 se não houver nenhum) e salve a resposta do subagente, exatamente como veio, em reports-incidentes/<ID>-exec-<N+1>.md, sem sobrescrever nenhum arquivo. Não execute nenhuma outra ação. No final, mostre apenas o caminho do arquivo salvo.
