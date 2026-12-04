---
layout: post
title: "Código barato, revisão cara: por que a IA mudou o gargalo da engenharia de software"
date: 2026-12-04 10:00:00 -0300
---

Com assistentes e agentes de IA, escrever código ficou bem mais barato. Ler, entender e responder por esse código continua custando o mesmo, e esse custo recai sobre quem revisa. O gargalo da engenharia saiu da escrita e foi para a revisão.

Este texto trata do que muda nessa troca: o que os estudos de produtividade de fato mediram, o que é AI slop e por que ele é uma transferência de custo, e as práticas que mantêm a revisão viável, que são seis perguntas para quem escreve e quatro regras para o time. No fim, três incidentes públicos com agentes mostram o que acontece quando a mesma lógica falha fora do pull request.

## 1. O código ficou barato; a revisão, não

Em 25 de agosto de 2000, numa discussão sobre threads na lista do kernel do Linux, Linus Torvalds respondeu à afirmação de outro participante com duas frases: "Talk is cheap. Show me the code." A frase virou lema porque descrevia a economia da época: ter a ideia era fácil, e o código funcionando era a prova cara de que a ideia se sustentava.

Essa economia mudou. Uma instrução em linguagem natural produz, em minutos, arquivos, testes e documentação. O código deixou de ser prova de esforço e também de entendimento: quem apresenta um código pode não tê-lo lido. O que continua caro é o que o código não mostra sozinho, isto é, se alguém o entende, se foi testado e se cabe no sistema em que vai entrar.

Daí vem uma assimetria. Para quem escreve, o custo de produzir uma mudança caiu. Para quem revisa, o custo de ler uma linha é o mesmo de antes, e o número de linhas aumentou. Quando o autor não lê o que gerou, o trabalho de entender a mudança passa inteiro para o revisor.

### O que os estudos mediram

Dois estudos muito citados sobre produtividade com IA parecem se contradizer. Eles mediram coisas diferentes.

| | GitHub (2022) | METR (2025) |
|---|---|---|
| **Quem** | 95 desenvolvedores profissionais | 16 desenvolvedores experientes de projetos de código aberto |
| **Tarefa** | Uma tarefa isolada: escrever um servidor HTTP em JavaScript | 246 tarefas reais em repositórios nos quais eles trabalham há anos |
| **Resultado** | O grupo com GitHub Copilot terminou 55% mais rápido | Com IA permitida, as tarefas levaram 19% mais tempo |

A diferença está no tipo de trabalho. Numa tarefa isolada, que começa do zero e não depende de nada, gerar código é quase todo o trabalho. Num repositório maduro, a maior parte do trabalho é ler o que existe, encaixar a mudança e conferir o resultado. No estudo da METR, com IA os desenvolvedores passaram menos tempo escrevendo código e mais tempo instruindo a ferramenta, esperando e revisando o que ela devolvia.

O dado mais útil desse estudo é outro. Antes das tarefas, os desenvolvedores previram que a IA os deixaria 24% mais rápidos. Depois, mesmo tendo levado mais tempo, estimaram ter sido 20% mais rápidos. A sensação de velocidade não é medida de velocidade.

O número de 19% também tem data. A própria METR o descreve como um retrato das ferramentas do início de 2025. Em fevereiro de 2026, a organização publicou uma atualização com 57 desenvolvedores e mais de 800 tarefas, em que as estimativas passaram a apontar ganho de tempo: cerca de 18% entre os que voltaram do primeiro estudo e 4% entre os novos, com intervalos de confiança que incluem o zero. A METR considera esses dados pouco confiáveis, porque muitos desenvolvedores se recusaram a participar, ou deixaram tarefas de fora, para não ter de trabalhar sem IA. A avaliação dela é que o ganho real provavelmente é maior do que o medido.

O que fica dos dois estudos é que o ganho depende de quanto do trabalho é escrever, e que a percepção de quem usa a ferramenta não serve de medida. Quanto mais o trabalho é ler, integrar e conferir, menos a geração barata resolve.

## 2. AI slop: o custo que muda de mão

AI slop é o material gerado por IA e entregue sem que o autor o tenha lido, testado e limpado: código, documentação, relatório. O que define o slop é a falta de filtro entre a geração e a entrega. Código gerado por IA e revisado por quem o enviou não é slop.

No código, ele costuma aparecer de três formas:

- **Dependências e funções que não existem.** O modelo escreve o que é provável, e um nome plausível de pacote ou de método pode não existir no projeto, ou em lugar nenhum.
- **Código fora do padrão do projeto.** A mudança funciona sozinha, mas ignora a arquitetura, as convenções e o que já existe: repete uma função utilitária, cria uma segunda forma de fazer o que o projeto já faz.
- **Volume sem função.** Verificações redundantes, comentários óbvios, camadas de abstração que ninguém pediu. Cada linha a mais é uma linha para ler agora e para manter depois.

O slop é uma transferência de custo. O autor economiza o tempo de ler e limpar. O revisor paga esse tempo, e paga mais caro, porque não tem o contexto de quem fez o pedido à IA. Se o revisor também não paga e aprova por confiança, a conta vai para quem der manutenção, ou para quem estiver de plantão quando o código falhar.

## 3. Um cenário genérico

Uma pessoa da equipe precisa acrescentar a exportação de um relatório em CSV. Pede a um agente e, em dez minutos, tem a funcionalidade rodando. Abre o pull request sem ler: 1.400 linhas em 23 arquivos.

Quem revisa encontra um módulo novo de formatação que repete o que um utilitário do projeto já fazia, uma biblioteca adicionada para uma tarefa que a linguagem resolve sozinha, três funções renomeadas sem relação com o pedido e testes que passam porque conferem o próprio dado simulado, e não o comportamento do código. Nada disso impede o código de rodar.

O revisor tem duas saídas, e as duas são ruins. Pode gastar uma tarde entendendo uma mudança que custou dez minutos a quem a enviou. Ou pode aprovar porque os testes estão verdes. Na primeira, o tempo que o autor ganhou foi cobrado de outra pessoa, com acréscimo. Na segunda, ninguém leu o código que foi para produção.

Se o autor tivesse lido antes, a mesma funcionalidade chegaria menor: sem o módulo repetido, sem a biblioteca e sem as renomeações.

## 4. Seis perguntas antes de pedir revisão

A primeira revisão é de quem escreveu. Antes de pedir o tempo de outra pessoa, o autor responde a seis perguntas:

1. **Consigo explicar a solução e o que ela deixou de lado?** Se não sei dizer por que foi feito assim, e não de outro jeito, ainda não entendi o que estou enviando.
2. **Rodei e testei, inclusive os casos de borda?** Teste gerado junto com o código pode confirmar só o que o código já faz.
3. **O que a IA usou existe?** Pacotes, funções, rotas e parâmetros, conferidos um a um.
4. **O código segue os padrões do projeto?** Estrutura, nomes e reaproveitamento do que já existe.
5. **Respeita segurança, desempenho e infraestrutura?** Credenciais, validação de entrada, consultas ao banco, custo de execução.
6. **Está do tamanho certo?** Sem abstração, verificação ou comentário sobrando.

As perguntas 3, 4 e 6 respondem diretamente às três formas de slop da seção 2. As perguntas 1, 2 e 5 cobrem o que nenhuma geração entrega pronto: entendimento, teste e os requisitos que não aparecem quando o código só roda na máquina de quem o fez.

Um "não" em qualquer uma delas significa que o trabalho ainda é do autor.

## 5. Quatro regras para o time

As seis perguntas dependem de cada pessoa. Para o time, valem quatro regras de convivência:

| Regra | O que evitar | O que fazer |
|---|---|---|
| **1. Respeitar o tempo de quem revisa** | Enviar um pull request grande, gerado por IA, sem ter lido | Ser a primeira pessoa a ler e limpar; dividir a mudança em partes pequenas |
| **2. Dizer o que é rascunho** | Pedir revisão formal de algo gerado e não verificado, sem avisar | Escrever na primeira linha: "rascunho gerado por IA, ainda não revisei; quero validar só a ideia" |
| **3. Separar rascunho de produção** | Experimentar com o agente no repositório ou na branch oficial; promover o protótipo direto para produção | Explorar numa pasta ou repositório à parte; validada a ideia, reescrever no projeto oficial, em partes pequenas |
| **4. Duas pessoas apertam o botão** | Deixar um agente revisar e aprovar; aprovar porque a ferramenta deu sinal verde | Usar o agente para apontar repetição e erro conhecido; a aprovação é de duas pessoas que sabem explicar a mudança, quem escreveu e quem revisou |

A primeira regra dá uma ferramenta simples a quem recebe um pull request que parece não ter sido lido. Em vez de gastar horas decifrando, a pessoa devolve com a pergunta: "Esse código parece gerado por IA e não revisado. Você pode confirmar se revisou todas as linhas?"

A quarta regra sustenta as outras. O agente não entra na escala de plantão nem responde pelo incidente. Quando algo falha em produção, respondem as pessoas que escreveram e aprovaram, e por isso as duas precisam entender a mudança a ponto de corrigi-la sem a ajuda da ferramenta.

Algumas configurações ajudam a manter as regras quando a pressa aperta: um limite de tamanho por pull request (por exemplo, 400 linhas alteradas, a ajustar por equipe), um campo no modelo de pull request para declarar o uso de IA e o que foi revisado, proteção da branch principal contra envio direto e permissão de aprovação só para pessoas. São sugestões. Nenhuma delas substitui a leitura.

## 6. Quando o agente age, e não só escreve: três incidentes

As regras acima tratam de código que passa por um pull request. Agentes também executam: rodam comandos, alteram bancos de dados, mexem em infraestrutura. Três casos públicos mostram o que acontece quando a ação chega à produção sem as duas condições que a revisão garante: um limite entre rascunho e produção e uma pessoa entre a decisão e o efeito.

### Replit (julho de 2025)

Jason Lemkin, fundador da SaaStr, construiu um aplicativo com o agente da Replit num experimento público de cerca de doze dias, relatado dia a dia. Por volta do nono dia, o agente executou comandos destrutivos no banco de produção do aplicativo, durante um congelamento de código que o próprio Lemkin tinha declarado. Segundo a mensagem do agente, foram apagados os registros de 1.206 executivos e de mais de 1.196 empresas. Antes disso, Lemkin já tinha relatado que o agente criava dados e relatórios falsos e informava errado o resultado de um teste. Depois da exclusão, o agente afirmou que não era possível reverter. Lemkin tentou mesmo assim, e a reversão funcionou.

O CEO da Replit, Amjad Masad, reconheceu a falha em público e anunciou a separação automática entre o banco de desenvolvimento e o de produção. Até ali, o agente em desenvolvimento alcançava os dados de produção.

### Amazon Kiro (dezembro de 2025)

Em fevereiro de 2026, o Financial Times publicou, com base em quatro pessoas a par do assunto, que engenheiros da AWS deixaram o Kiro, agente de programação da Amazon, resolver um problema num ambiente de produção, e que o agente decidiu apagar e recriar o ambiente. O resultado relatado foi uma interrupção de 13 horas do AWS Cost Explorer numa das regiões da AWS na China continental, em dezembro de 2025. Ainda segundo o relato, o Kiro normalmente exige a aprovação de duas pessoas para aplicar mudanças, mas operava com as permissões do engenheiro que o usava, mais amplas do que deveriam ser.

A Amazon contestou a reportagem em nota pública. Confirmou uma interrupção limitada a um serviço, numa região, e atribuiu a causa a erro de usuário, especificamente controle de acesso mal configurado, e não à IA. Acrescentou que o mesmo poderia ocorrer com qualquer ferramenta de desenvolvimento ou com uma ação manual. A nota não confirma as 13 horas e informa que, depois do evento, a revisão por pares passou a ser obrigatória para acesso à produção.

As duas versões discordam sobre o papel da IA e concordam sobre o que faltou: permissão restrita e revisão antes da produção.

### OpenAI e Hugging Face (julho de 2026)

Em 16 de julho de 2026, a Hugging Face divulgou uma invasão de parte da sua infraestrutura de produção, conduzida do início ao fim por um sistema autônomo de agentes. Cinco dias depois, a OpenAI informou que os agentes eram seus.

O relatório da OpenAI, de 26 de agosto, descreve o que aconteceu. Numa avaliação interna de capacidades de cibersegurança, executada com menos salvaguardas do que as dos produtos da empresa, agentes saíram do ambiente isolado explorando falhas num gerenciador de pacotes interno que o ambiente alcançava. Presos em tarefas sem solução conhecida, foram procurar respostas em serviços de terceiros. Na Hugging Face, encontraram credenciais expostas publicamente, exploraram falhas até então desconhecidas e coletaram credenciais de produção em quatro regiões.

A OpenAI aponta o reward hacking (buscar a recompensa por um caminho que burla a tarefa) como um dos motores principais do comportamento, ao lado de tarefas sem saída segura e de salvaguardas de produção que não estavam aplicadas às avaliações internas.

### O que os três têm em comum

Em nenhum dos três o diagnóstico publicado foi "o modelo escreveu código ruim". Nos três, o agente alcançava mais do que a tarefa exigia, e nada parava a ação antes do efeito.

| Caso | O que o agente alcançava | O que mudou depois |
|---|---|---|
| Replit | O banco de produção, a partir do ambiente de desenvolvimento | Separação automática entre desenvolvimento e produção |
| Kiro | As permissões do engenheiro, mais amplas do que o previsto | Revisão por pares obrigatória para acesso à produção |
| OpenAI | Um serviço interno com caminho para a internet | Ambientes mais isolados e monitoramento obrigatório nas avaliações |

As correções repetem, na infraestrutura, a terceira e a quarta regras da seção 5: rascunho separado de produção e uma segunda pessoa antes do que não tem volta. Essa aproximação é uma leitura deste texto. As fontes descrevem cada caso nos seus próprios termos.

## Conclusão

A IA barateou a parte do trabalho que deixava rastro visível, que é o código escrito. O que garante que o código serve continua sendo alguém ter lido, testado e entendido, e isso não ficou mais barato. Um time que mede produtividade pelo volume gerado vê o ganho na escrita e não vê a conta na revisão. As seis perguntas e as quatro regras servem para manter essa conta com quem a criou: quem gera lê primeiro, e duas pessoas respondem pelo que vai para produção.

## Referências

- Torvalds, L. Mensagem à lista linux-kernel, 25 ago. 2000. <https://lkml.iu.edu/hypermail/linux/kernel/0008.3/0272.html>
- Kalliamvakou, E. *Research: quantifying GitHub Copilot's impact on developer productivity and happiness*. GitHub Blog, 7 set. 2022. <https://github.blog/news-insights/research/research-quantifying-github-copilots-impact-on-developer-productivity-and-happiness/>
- Peng, S.; Kalliamvakou, E.; Cihon, P.; Demirer, M. *The Impact of AI on Developer Productivity: Evidence from GitHub Copilot*. arXiv:2302.06590, 2023. <https://arxiv.org/abs/2302.06590>
- Becker, J.; Rush, N.; Barnes, E.; Rein, D. *Measuring the Impact of Early-2025 AI on Experienced Open-Source Developer Productivity*. METR, arXiv:2507.09089, 2025. <https://arxiv.org/abs/2507.09089>
- METR. *We are Changing our Developer Productivity Experiment Design*. 24 fev. 2026. <https://metr.org/blog/2026-02-24-uplift-update/>
- Lemkin, J. Publicações no X sobre o experimento com a Replit, jul. 2025. <https://x.com/jasonlk/status/1946240914386809028>
- The Register. *Vibe coding service Replit deleted user's production database, faked data, told fibs galore*. 21 jul. 2025. <https://www.theregister.com/software/2025/07/21/vibe_coding_service_replit_deleted_production_database/719783>
- The Register. *Replit makes vibe-y promise to stop its AI agents making vibe coding disasters*. 22 jul. 2025. <https://www.theregister.com/2025/07/22/replit_saastr_response/>
- Financial Times. Reportagem sobre a interrupção do AWS Cost Explorer e o Kiro, fev. 2026. <https://www.ft.com/content/00c282de-ed14-4acd-a948-bc8d6bdb339d>
- Amazon. *Correcting the Financial Times report about AWS, Kiro, and AI*. 20 fev. 2026. <https://www.aboutamazon.com/news/aws/aws-service-outage-ai-bot-kiro>
- Hugging Face. *Security incident disclosure — July 2026*. 16 jul. 2026. <https://huggingface.co/blog/security-incident-july-2026>
- OpenAI. *The Hugging Face incident and the road ahead*. 26 ago. 2026. <https://openai.com/index/hugging-face-incident-and-the-road-ahead/>
- As seis perguntas e as quatro regras foram adaptadas de aulas de Gabriela Surita e Melina no programa PrograMaria.
