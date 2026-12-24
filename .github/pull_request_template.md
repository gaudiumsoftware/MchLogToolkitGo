<!--
Formato do corpo do PR. Seção que não se aplica fica com Nenhum; não apague a seção.
Valor de segredo nunca entra aqui: cite a chave e o lugar onde obter o valor de produção.
-->
Card: <link do card, quando há>
PRs da tarefa: <link de cada PR de outro repositório da mesma tarefa, quando há>

## O que muda e por quê

<!-- A linha do que a mudança faz, o problema, por que esta solução e o que ficou de fora. Diga também o que não foi testado e a prova que o CI e o card de teste não mostram. -->

## Deploy

<!--
Uma linha por passo: <Momento>: <tipo> <onde>: <o quê>. O bloco exato (SQL, seção do conf, linha do crontab) vai nas linhas seguintes, com recuo.
Pré-deploy: antes do deploy deste repositório (a TAG).
Pós-deploy: depois do deploy deste repositório no ar. O passo que liga algo diz também como desliga.
Reversão: o que desfazer se a TAG voltar, só quando há algo além da TAG anterior.
Tipo: custom, conf (inclui `etc/`, MchLog e Graylog), env, crontab, traefik, mchapigw, redis, sql, script, arquivo, infra.
Grupo beta não entra: a criação é automática.
Chave nova: diga o que vazio ou ausente faz e de onde vem o valor de produção, nunca o valor.
Ordem entre repositórios não entra: o deploy é em qualquer ordem. Só uma linha que liga algo pode esperar outro PR, com a URL dele. A exceção aprovada no plano entra só como: Ordem (decisão <id>): <unidade> antes desta, porque <motivo>.
Migration não entra no PR da aplicação: a esteira de migrations cuida dela.
Sem passo: Nenhum.
-->
