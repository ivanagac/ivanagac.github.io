---
layout: post
title: "Governança de IA na prática: do acesso liberado ao processo com dono"
date: 2026-12-04 11:00:00 -0300
---

Distribuir licenças de uma ferramenta de IA é rápido. Saber quem responde pelo que ela faz, o que ela alcança, quanto custa e quanto decide sozinha leva mais tempo, e é isso que este texto chama de governança de IA.

O texto reúne, em ordem de uso, o que uma organização precisa ter resolvido antes de dar autonomia a um agente: os fundamentos do processo, o estágio em que ela está, a responsabilidade, o acesso, o custo e o nível de delegação. No fim, mostra onde essas práticas encostam em normas e leis e propõe um diagnóstico de sete perguntas. É um estudo de referência. Cada organização ajusta os limites ao próprio risco.

## 1. Liberar a ferramenta não é adotar IA

Número de licenças ativas, logins por dia e quantidade de prompts enviados medem acesso. Nenhum deles mostra se o trabalho mudou. Quando a ferramenta é liberada e o processo continua o mesmo, o ganho fica com a pessoa, na tarefa dela, e o fluxo inteiro não anda mais rápido.

Num relato apresentado em aula por Rosi Teixeira, uma instituição financeira distribuiu licenças às equipes de engenharia, o volume de código gerado subiu e o tempo entre o início de uma demanda e a entrega em produção não mudou. O gargalo estava nas dependências entre equipes e nas aprovações manuais. Só depois de rever o fluxo de desenvolvimento a instituição relatou queda de 50% nesse tempo e aumento de 30% na capacidade de entrega. São números de um relato de aula, sem estudo publicado.

O caso mostra o princípio que organiza o resto do texto: a IA acelera o processo que encontra. Se o processo tem dono, regra e dado confiável, ela acelera isso. Se não tem, ela acelera a falta.

## 2. Nove fundamentos: o que precisa funcionar antes

Antes de automatizar um processo, vale conferir nove fundamentos. Para cada um, a tabela mostra o que precisa estar funcionando e o que a IA amplifica quando ele falta.

| Fundamento | O que precisa estar funcionando | O que a IA amplifica quando falta |
|---|---|---|
| **1. Objetivo** | Resultado esperado e prioridades claros | Esforço em escala na direção errada |
| **2. Responsabilidades** | Papéis e alçadas de decisão definidos | Decisão automatizada sem dono e erro sem responsável |
| **3. Dados** | Dados confiáveis, organizados e integráveis | Resposta errada com aparência de certeza |
| **4. Fluxo** | Etapas e passagens de bastão definidas | Gargalo e retrabalho mais rápidos |
| **5. Sistemas** | Integrações funcionando | Decisão automatizada com informação incompleta |
| **6. Exceções** | Desvios mapeados e com tratamento | Falha rara que vira erro repetido |
| **7. Indicadores** | Métricas acompanhadas | Degradação que nenhum painel mostra |
| **8. Governança** | Dono do processo e rotina de melhoria | Regra e trava que envelhecem sem revisão |
| **9. Cultura e pessoas** | Equipe preparada e engajada | Resistência ou, no outro extremo, confiança cega |

Os fundamentos não são específicos de IA. São o que qualquer processo precisa para ser automatizado com segurança. A diferença é a velocidade: um processo manual com um fundamento fraco erra devagar, e alguém percebe. O mesmo processo automatizado erra em todos os casos, de uma vez.

O terceiro fundamento, dados, é assunto do texto [*Dado errado, certeza errada*](/governanca-de-dados-na-era-da-ia/).

## 3. Quatro estágios de maturidade

O uso de IA numa organização passa por estágios, e cada um pede mais controle do que o anterior.

| Estágio | O que a IA faz | Supervisão humana | O que precisa existir |
|---|---|---|---|
| **1. Ferramenta** (*AI as a Tool*) | Apoio individual: rascunho, resumo, trecho de código | Total; a pessoa confere tudo o que usa | Regras de uso e de quais dados podem entrar na ferramenta |
| **2. Parceira de tarefa** (*Task Partner*) | Rotinas e agentes dedicados a tarefas específicas e recorrentes | Validação de cada entrega | Especificação da tarefa e critério de aceite |
| **3. Parceira de função** (*Role Partner*) | Agentes com responsabilidades dentro do fluxo do time | Gestão por objetivo; pessoas definem contexto, arquitetura e qualidade | Responsáveis nomeados, registro de alterações e revisão humana |
| **4. Parceira de processo** (*Lead Partner*) | Processos de ponta a ponta | Auditoria por amostragem e monitoramento das travas | Travas automáticas maduras, limites de alçada e monitoramento contínuo |

O risco cresce com o estágio. No primeiro, um erro fica com a pessoa que usou a ferramenta. No quarto, um erro se repete na velocidade da máquina, sem ninguém entre a decisão e o efeito. Por isso a autonomia concedida precisa acompanhar os controles que já existem. Pular do primeiro estágio para o quarto porque a ferramenta permite é um caminho curto para um incidente.

As seções seguintes tratam dos quatro controles que sustentam essa subida: quem responde, o que o agente alcança, quanto custa e quanto ele decide sozinho.

## 4. Quem responde

A pergunta que inaugura a governança é simples. Para cada uso de IA, quem aprova, quem opera, quem monitora e quem responde por um erro? Se a resposta for "a IA" ou "o fornecedor", a governança ainda não começou.

A ferramenta não responde porque não tem como responder: não é parte em contrato e não presta contas. O fornecedor também não resolve a pergunta. Quando há dado pessoal envolvido, a organização que decide sobre o tratamento continua sendo a controladora, mesmo que um terceiro o execute. Pela LGPD, o operador trata os dados segundo as instruções do controlador, a quem cabe verificar se elas foram seguidas (art. 39), e o controlador ou o operador que cause dano em razão do tratamento é obrigado a repará-lo (art. 42). Contratar a ferramenta não transfere esse dever.

Na prática, responder por um uso de IA exige três coisas:

- **Nomes.** Quatro papéis preenchidos por pessoas: quem aprova o uso, quem opera, quem monitora e quem responde quando dá errado. Uma mesma pessoa pode acumular mais de um, desde que isso esteja escrito.
- **Rastro.** Registro de quem alterou uma instrução de sistema, uma configuração ou uma permissão do agente, quando, o que havia antes, o que ficou e por quê. Sem esse registro, não há como reconstruir a causa de um erro.
- **Regra com dono e data.** Cada limite definido tem um responsável e uma data de revisão. Regra sem dono envelhece, e ninguém percebe quando deixou de fazer sentido.

## 5. O que o agente alcança

Um agente age com as permissões da credencial que recebe. Se roda com o login de uma pessoa, alcança tudo o que essa pessoa alcança, e o registro de auditoria mostra a pessoa, e não o agente. Depois de um incidente, não dá para separar o que cada um fez.

As práticas que limitam esse alcance são conhecidas da segurança da informação e valem do mesmo jeito para agentes:

- **Conta de serviço dedicada.** Automação, pipeline e agente rodam com identidade própria, e não com o login de alguém.
- **Menor privilégio.** A conta acessa só as bases, APIs e repositórios que a tarefa exige.
- **Ambiente de teste separado.** Experimento e protótipo rodam fora da produção, sem credenciais reais.
- **Confirmação humana antes do que não tem volta.** Pagar, apagar registro, alterar permissão, enviar mensagem em massa, publicar.
- **Mudança de comportamento com controle de versão.** Alterar as instruções ou as capacidades de um agente passa por aprovação e fica registrado, como qualquer mudança de código.
- **Dados só em ferramenta contratada.** Dado da organização entra apenas em ferramenta cujo contrato não permite usá-lo para treinar modelos de terceiros.

O OWASP Top 10 para aplicações com LLM (2025) explica por que o alcance importa tanto. O primeiro risco da lista é a injeção de prompt: uma instrução escondida num e-mail, num arquivo ou numa página que o agente lê pode desviar o comportamento dele. Como não há filtro que elimine esse risco por completo, o que limita o dano é o que o agente consegue fazer depois de desviado. A mesma lista trata disso em outro item, a agência excessiva, que é dar ao agente mais funções, permissões ou autonomia do que a tarefa pede.

Os três incidentes descritos em [*Código barato, revisão cara*](/codigo-barato-revisao-cara/) (Replit, Kiro e OpenAI) têm esse ponto em comum: o agente alcançava mais do que a tarefa exigia.

## 6. Quanto custa

Modelos de linguagem são cobrados por token, na entrada e na saída. O custo cresce com o uso e com o tamanho do contexto enviado a cada chamada, e nenhum dos dois aparece no preço de tabela.

Um caso relatado em aula por Fernanda Capela mostra a diferença. Uma equipe trocou o modelo de um agente em produção por uma versão mais nova. Nos testes, a versão nova errava menos e tinha preço por token menor. Em produção, a geração de um relatório ficou mais lenta e o custo diário subiu. A investigação encontrou dois motivos. O modelo novo dividia o mesmo conteúdo em mais tokens. E a aplicação reenviava o histórico inteiro da conversa a cada passo, pagando de novo pelos mesmos tokens.

O preço por token não é o custo por tarefa. O custo por tarefa depende de como o modelo divide o texto, de quanto contexto a aplicação reenvia e de quantos passos o agente dá, e só aparece em uso real.

### Troca de modelo em quatro etapas

Por isso a troca de modelo é tratada como uma mudança em produção, com etapas:

1. **Avaliar qualidade, tempo e custo juntos.** A comparação inclui tempo de resposta e custo por tarefa, e não só a taxa de acerto.
2. **Liberar para um grupo pequeno.** A mudança entra por uma chave que permite desligar sem nova implantação.
3. **Comparar lado a lado em uso real.** O modelo novo roda ao lado do atual, e se compara o consumo de tokens e a experiência de quem usa.
4. **Promover com a reversão testada.** O modelo novo vira padrão depois das etapas anteriores, com o caminho de volta já experimentado.

O Perfil de IA Generativa do NIST vai na mesma direção: entre as ações sugeridas, está considerar a liberação em etapas ao lançar um modelo (ação MG-1.3-001).

Três práticas completam o controle de custo: um painel de gasto por modelo, área e funcionalidade, revisto por quem tem autoridade sobre o orçamento; limites de contexto, de tamanho de resposta e de tempo de execução; e o motivo de cada limite registrado por escrito, para que ele possa ser revisto quando a tecnologia mudar.

## 7. Quanto ele decide sozinho

Falta definir, para cada uso, quanto a IA decide sem uma pessoa. A matriz abaixo é uma proposta da autora deste texto, com três níveis.

| Nível | Quem decide | Quem executa | Onde cabe |
|---|---|---|---|
| **1. A IA sugere** | A pessoa | A pessoa | Rascunho, análise, sugestão de código |
| **2. A IA propõe, a pessoa aprova** | A pessoa, sobre a proposta da IA | A IA, depois da aprovação | Mudança em sistema, envio a cliente, alteração de dados |
| **3. A IA executa dentro de travas** | A IA, dentro de um limite definido antes | A IA, com auditoria posterior por amostragem | Tarefa pontual e reversível, em ambiente isolado, com conta de serviço |

O nível fica registrado para cada uso, junto com quem o definiu. Ação que não tem volta não entra no nível 3.

Para o nível 2, o Protocolo Universal, também proposta da autora, descreve a execução delegada. Quando a pessoa não sabe executar uma operação, a IA se oferece para fazê-la, explica o que vai mudar e como desfazer, e pede aprovação explícita. Aprova-se uma operação por vez. Depois, a IA registra o comando, a saída e a reversão. Operação irreversível que a pessoa não consegue avaliar vai para quem homologa.

A delegação também se revisa. Um nível definido hoje reflete a ferramenta e a equipe de hoje, e precisa de data para ser visto de novo.

## 8. Como medir: adoção não é retorno

Se licença ativa não mede adoção, falta dizer o que mede retorno. Na abertura do Data & Analytics Summit de 2026, analistas do Gartner defenderam que o retorno da IA seja pensado como mais do que uma medida financeira e descreveram três formas de obter valor:

- **Retorno sobre a inteligência** (*return on intelligence*): vem de definir a ambição de IA da organização, em vez de só experimentar ferramentas.
- **Retorno sobre a integridade** (*return on integrity*): vem de fortalecer as fundações, isto é, dados prontos para IA e governança.
- **Retorno sobre as pessoas** (*return on individuals*): vem de preparar as pessoas para a transformação.

As três conversam com o que este texto descreveu. A segunda corresponde aos fundamentos e aos controles das seções 2 a 7. A terceira corresponde ao nono fundamento.

## 9. Onde isso encosta em norma e lei

As práticas acima não dependem de lei para fazer sentido, mas várias delas já aparecem em normas técnicas e em regulação. A tabela separa o que é voluntário, o que é lei em vigor e o que ainda é projeto.

| Instrumento | O que é | Situação | O que conversa com este texto |
|---|---|---|---|
| **NIST AI RMF 1.0** (2023) e **Perfil de IA Generativa** (NIST AI 600-1, 2024) | Referencial de gestão de risco de IA, de uso voluntário | Publicado | Quatro funções: governar, mapear, medir e gerenciar. O perfil sugere, entre outras ações, testes adversariais periódicos (MS-4.2-001), registro dos casos em que a decisão do sistema é contrariada por pessoas ou por outros sistemas (MS-4.2-004) e liberação em etapas (MG-1.3-001) |
| **ISO/IEC 42001:2023** | Norma de sistema de gestão de IA, certificável | Publicada em dezembro de 2023 | Papéis e responsabilidades, avaliação de risco e de impacto, melhoria contínua |
| **LGPD** (Lei nº 13.709/2018) | Lei brasileira de proteção de dados | Em vigor | Vale para todo tratamento de dado pessoal por IA. Direito de pedir revisão de decisão tomada só por tratamento automatizado (art. 20); deveres do operador e do controlador (art. 39); reparação de danos (art. 42) |
| **PL 2338/2023** | Projeto de lei do marco legal da IA no Brasil | Aprovado no Senado em 10 de dezembro de 2024. Na Câmara, no início de novembro de 2026, aguardava parecer do relator na comissão especial. Não é lei | Regulação por grau de risco, com avaliação de impacto algorítmico para sistemas de alto risco |
| **AI Act** (Regulamento (UE) 2024/1689) | Regulamento europeu de IA | Em vigor desde agosto de 2024, com aplicação escalonada. O Regulamento (UE) 2026/1744 adiou para 2 de dezembro de 2027 as obrigações dos sistemas de alto risco do Anexo III | Para alto risco: registro automático de eventos (art. 12), supervisão humana (art. 14) e deveres de quem usa o sistema (art. 26) |

Dos cinco instrumentos, o que já obriga uma organização brasileira é a LGPD. O AI Act alcança quem coloca sistemas no mercado europeu ou tem os resultados deles usados na União Europeia. Os referenciais do NIST e a norma ISO são voluntários e servem como roteiro. As práticas das seções 4 a 7 são um começo compatível com eles.

## 10. Diagnóstico: sete perguntas

As perguntas abaixo servem para avaliar um uso de IA antes de ampliá-lo:

1. **Estratégia:** qual é o papel da IA aqui (produtividade individual, automação de processo ou produto) e onde isso está escrito?
2. **Responsabilidade:** para este uso, quem aprova, quem opera, quem monitora e quem responde por um erro?
3. **Fundamentos:** o processo tem objetivo claro, dono, dados confiáveis, fluxo definido e tratamento de exceções?
4. **Acesso e custo:** quais dados a IA acessa, com qual conta de serviço, e existe acompanhamento do gasto?
5. **Riscos:** onde uma resposta errada, um viés ou um vazamento causaria o maior dano?
6. **Autonomia:** está registrado se a IA sugere, propõe para aprovação ou executa dentro de travas?
7. **Revisão:** quem é o dono das regras de uso e quando é a próxima revisão?

Cada pergunta sem resposta indica por onde começar. A sétima mantém as outras seis vivas: modelos, preços e capacidades mudam em meses, e uma regra escrita para a ferramenta do ano passado pode estar protegendo contra o risco errado.

## Conclusão

Governança de IA, na prática, é um conjunto pequeno de respostas escritas: quem responde, o que o agente alcança, quanto custa e quanto ele decide sozinho. Nenhuma delas depende de tecnologia nova. Todas dependem de alguém ter decidido antes de o agente entrar em produção. A organização que libera a ferramenta primeiro e responde depois descobre as respostas pelo incidente.

## Referências

- Brasil. Lei nº 13.709, de 14 de agosto de 2018. Lei Geral de Proteção de Dados Pessoais (LGPD). <https://www.planalto.gov.br/ccivil_03/_ato2015-2018/2018/lei/l13709.htm>
- Brasil. Projeto de Lei nº 2.338, de 2023. Ficha de tramitação na Câmara dos Deputados. <https://www.camara.leg.br/proposicoesWeb/fichadetramitacao?idProposicao=2487262>
- Cruz, I. *Protocolo Universal*. 2026. <https://github.com/ivanagac/Protocolo_Universal_Desenvolvimento_IA>
- Gartner. *Gartner Data & Analytics Summit 2026 Sydney: Day 1 Highlights*. 16 jun. 2026. <https://www.gartner.com/en/newsroom/press-releases/2026-06-16-gartner-data-and-analytics-summit-2026-sydney-day-1-highlights>
- ISO/IEC 42001:2023. *Information technology — Artificial intelligence — Management system*. <https://www.iso.org/standard/81230.html>
- NIST. *Artificial Intelligence Risk Management Framework (AI RMF 1.0)*. NIST AI 100-1, 2023. <https://www.nist.gov/itl/ai-risk-management-framework>
- NIST. *Artificial Intelligence Risk Management Framework: Generative Artificial Intelligence Profile*. NIST AI 600-1, 2024. <https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.600-1.pdf>
- OWASP. *OWASP Top 10 for LLM Applications 2025*. <https://genai.owasp.org/llm-top-10/>
- União Europeia. Regulamento (UE) 2024/1689 (Regulamento da Inteligência Artificial). <https://eur-lex.europa.eu/eli/reg/2024/1689/oj>
- União Europeia. Regulamento (UE) 2026/1744, que altera o Regulamento (UE) 2024/1689.
- Os nove fundamentos, os quatro estágios, o caso da troca de modelo, as quatro etapas e as sete perguntas foram adaptados de aulas de Fernanda Capela e Rosi Teixeira no programa PrograMaria.
