+++
author = 'Tim DevOps'
title = 'DEVX: como um único DevOps dá conta da infra de uma empresa com mais de 200 colaboradores'
date = 2026-12-17T10:00:00-03:00
draft = false
description = "Infra, código, gestão e IA ajudando: a história do painel interno que eu fui construindo ao longo dos meses"
tags = ["devops", "platform-engineering", "developer-experience", "kubernetes", "gitops", "ia", "carreira"]
+++

Salve!

Eu trabalho como consultor DevOps pra alguns clientes. Um deles é uma empresa com mais de 200 colaboradores, operação no Brasil e no Chile e mais de mil empresas clientes, e lá a infra inteira fica comigo, sem outro DevOps do lado.

Durante um bom tempo a mensagem que eu mais recebia no chat era "Renato, consegue ver o log pra mim?". Depois vinha pedido de banco, de bucket, de acesso, de variável nova... e eu ia fazendo um por um, entre uma reunião e outra. Funcionou por um tempo. Depois parou de funcionar.

<!-- PRINT: home do DEVX (tela inicial). Borrar nomes de apps, namespaces e e-mails. -->
![Tela inicial do DEVX](print-devx-home.png)

---

## O cenário

Quando comecei nesse cliente tinha aplicação rodando em mais de uma cloud e uma migração em andamento pra juntar tudo num lugar só. Vários times de produto entregando ao mesmo tempo, cada um com a sua demanda, e todas caindo no mesmo lugar.

Subir uma aplicação nova, por exemplo, era chato pra caramba. Repositório de imagem, banco em dev e em produção, usuário, permissão, senha guardada no cofre de secrets, às vezes bucket e fila, YAML no repositório GitOps, PR, merge, e ficar olhando até sincronizar. Na unha. E sempre escapava alguma coisa: um nome de banco fora do padrão, uma permissão que eu esqueci de dar em produção, um secret que depois ninguém lembrava onde tava.

Contratar mais gente de infra não ia acontecer tão cedo, e sinceramente nem era o que eu queria propor. Eu queria tirar a minha mão da maior parte disso.

---

## Por que construir e não comprar

Eu olhei as plataformas de developer portal que existem por aí, e algumas são muito boas. Mas eu sempre chegava na mesma conta: ia passar semanas adaptando a ferramenta ao jeito que o cliente funciona, aos padrões de nome que eu já tinha definido, às regras de acesso de lá. Se era pra gastar esse tempo, preferi gastar construindo exatamente o que precisava.

Comecei em abril, e o começo foi bem modesto. Uma tela que listava as apps do GitOps e um formulário pra pedir aplicação nova, que fazia aquele roteiro todo sozinho depois que eu aprovava. Era o que mais me tomava tempo, então foi por ali.

Depois foi crescendo meio sem plano. Em maio e junho entraram a administração de banco, o controle de acesso e uma tela pra ver se as integrações estavam de pé. Julho e agosto foram mais pesados: uma API pra outros sistemas pedirem aplicação sem passar pela tela, auditoria de quem mexe em secret, o ambiente de homologação e o visualizador de logs. De setembro a novembro, segurança e custo. Em dezembro eu tive que reorganizar a página da aplicação, que já tava uma bagunça de tanta coisa pendurada, e aproveitei pra colocar descomissionamento de app e o assistente de IA.

São mais de 300 commits até agora. Quase tudo entrou porque alguém pediu, ou porque eu fiz a mesma coisa vezes demais e me irritei.

<!-- PRINT (opcional): gráfico de commits por mês ou lista de PRs mergeados. -->
![Evolução do DEVX ao longo dos meses](print-historico.png)

---

## E a IA nisso tudo

Usei bastante, desde o primeiro commit.

Frontend nunca foi minha praia. Eu consigo fazer, mas demoro, e fico brigando com CSS mais tempo do que devia. Ali a IA fez uma diferença enorme. No backend também ajudou, principalmente em teste e naquele código repetitivo de integração que ninguém tem paciência de escrever.

Só que ela não sabe nada do ambiente. Não sabe que aquele banco de produção não pode ter permissão de escrita pra qualquer um, não sabe qual namespace é de qual time, não sabe o que deu errado da última vez que alguém reiniciou tal serviço. Essa parte vem de anos mexendo com infra, e é ela que define o que vai ser construído.

Então combinei umas regras comigo mesmo. Eu reviso tudo que entra. Senha, chave ou dado sensível não vai pro prompt (escrevi sobre isso [lá em 2023](/post/chatgptnotrampo/) e continuo pensando igual). Todo PR passa por lint, checagem de tipo e teste antes de ir pra main. E arquitetura e regra de acesso eu não delego.

Olhando pra trás, o projeto me pediu um pouco de tudo. Infra pra saber o que automatizar, programação pra construir, e uma parte de gestão que eu não esperava que fosse tão grande: escolher o que vem primeiro, conversar com os times pra entender o que realmente travava eles, segurar pedido que não fazia sentido naquele momento.

---

## O que tem lá dentro

### Criar aplicação

Continua sendo o coração da coisa. O dev entra num wizard e preenche nome, tipo, rota, recursos, e se vai precisar de banco, bucket ou fila. Antes de enviar aparece uma prévia com o nome de tudo que vai ser criado.

O pedido vai pra aprovação. Quando eu aprovo, o DEVX faz o roteiro inteiro: repositório de imagem, banco e usuário em cada ambiente, permissões, secrets no cofre, bucket, fila, YAMLs no GitOps, PR e merge. Dá pra acompanhar cada passo na tela, e se algum falhar no meio é só mandar de novo, ele continua de onde parou sem duplicar nada.

Com o tempo veio o resto do ciclo de vida. Hoje dá pra adicionar um banco ou uma fila numa app que já existe, remover dependência e descomissionar a aplicação. A remoção não apaga nada na hora: bloqueia o acesso, guarda os recursos por um período e só depois, com outra aprovação, apaga de vez.

<!-- PRINT: wizard de Nova App (tela de preenchimento ou a prévia dos nomes). -->
![Wizard de nova aplicação](print-nova-app.png)

<!-- PRINT: tela de Provisionamento com os passos em andamento ou concluídos. -->
![Acompanhando o provisionamento passo a passo](print-provisionamento.png)

### Página da aplicação e debug

Cada app tem uma página com o status em dev, homologação e produção, o histórico de deploys mostrando o que mudou de uma versão pra outra e os PRs do GitOps.

<!-- PRINT: aba de deploy de uma app com o histórico de versões. -->
![Status e histórico de deploys da aplicação](print-app-deploy.png)

Os logs ficam ali também, junto com os eventos e um painel do pod que mostra os containers, o motivo do último término e o log do container anterior. Quando o pod tá em CrashLoop, é esse log anterior que interessa, e era exatamente o que me pediam pra pegar.

Dá pra consultar o banco da aplicação pelo painel, só leitura, uma query por vez, com limite de linhas e timeout. Exportar o resultado em CSV ou SQL fica registrado.

E dá pra editar as variáveis de ambiente. O DEVX grava no cofre, espera o secret sincronizar dentro do cluster e só então reinicia os pods. Antes acontecia de reiniciar rápido demais e o pod subir com a variável antiga, e aí alguém me chamava achando que a alteração não tinha funcionado.

<!-- PRINT: painel do pod aberto (containers, último término, logs). -->
![Debug de pod pelo painel](print-debug-pod.png)

### Monitoramento

A home mostra o que tá precisando de atenção em cada ambiente, tipo app degradada, pod reiniciando, alerta disparado. Tem também logs centralizados, métricas, alertas e uma página de saúde das integrações do próprio DEVX.

<!-- PRINT: home com a lista de "precisa de atenção" ou a tela de métricas. -->
![Monitoramento e alertas](print-monitoramento.png)

### Segurança

O login é com a conta corporativa e o acesso é por namespace, por app e por ambiente. O que não tá liberado fica bloqueado. Um dev pode ter tudo em dev e só leitura em produção, por exemplo.

Alteração de secret e de credencial fica registrada com quem fez. Descomissionar app de produção precisa de admin e de digitar o nome da app pra confirmar.

A parte de imagens mostra as vulnerabilidades dos containers, secrets que ficaram expostos dentro das imagens e violações das políticas do cluster. No começo a lista de secrets expostos era enorme, quase tudo dentro de dependência de terceiro, e ninguém olhava. Hoje esses achados são marcados como provável falso positivo e ficam fora da contagem, e o que sobra é o que precisa mesmo de atenção.

<!-- PRINT: tela de vulnerabilidades ou de secrets expostos. -->
![Vulnerabilidades e secrets expostos](print-seguranca.png)

### Custos

Cada app mostra quanto custa e se os requests e limits estão muito acima do que ela usa. Quando sobra recurso, o DEVX abre um PR no GitOps com os valores sugeridos e o time só revisa.

<!-- PRINT: tela de custos ou de rightsizing com sugestão de recursos. -->
![Custo e sugestão de recursos por aplicação](print-custos.png)

### Assistente de IA

Foi a última coisa grande que entrou. É um chat dentro do DEVX que consulta apps, logs, métricas, alertas, vulnerabilidades e custos, sempre com o mesmo acesso de quem tá perguntando, então se a pessoa não vê produção, ele também não vê.

Ele pode sugerir uma ação, tipo sincronizar a app, reiniciar ou abrir o PR de recursos. Não executa nada sozinho: aparece um card e a pessoa decide se confirma.

Essas mesmas consultas eu expus via MCP, e acabo usando mais pelo editor do que pela tela, pra ser sincero.

<!-- PRINT: conversa com o assistente, de preferência com um card de ação sugerida. -->
![Assistente de IA do DEVX](print-assistente-ia.png)

Fora isso tem busca com Cmd+K, favoritos pra deixar as suas apps na home e a documentação dentro do próprio painel.

---

## O que mudou

Os times pedem o que precisam e não ficam esperando eu ter tempo. Eu aprovo em vez de executar. Toda aplicação nasce no mesmo padrão de nome, de estrutura e de permissão, e o dia a dia não precisa mais de ninguém entrando no console da cloud.

Continuo sendo um DevOps só nesse cliente. Mas agora sobra tempo pra melhorar as coisas, e isso antes não acontecia.

---

## Dica final

Se você tá segurando muita coisa sozinho, ou com um time pequeno, eu começaria pelo que mais te interrompe. No meu caso era criar app e pegar log, e só depois de resolver isso apareceu tempo pro resto.

Trata a ferramenta interna como produto e escuta quem usa. Boa parte do DEVX veio de pedido dos devs, coisas que eu nunca teria pensado sozinho.

E automatiza à vontade, mas deixa uma pessoa aprovando o que pode dar ruim. Criar app é automático depois que eu aprovo. Apagar coisa de produção nunca vai ser.

No [post sobre o DNS do AD](/post/sincronizar-cloudflare-com-ad-sem-dor-de-cabeca/) eu falei que o foco é resolver problema e automatizar sempre que possível. Continua sendo isso, só que dessa vez com uma ajuda que alguns anos atrás eu não tinha.

O DEVX segue em desenvolvimento. Se aparecer coisa boa, eu volto pra contar.

Abraço!
