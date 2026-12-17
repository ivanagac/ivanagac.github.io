---
layout: manual
title: "Manual de orquestração de múltiplos agentes com n8n e Chatwoot"
permalink: /manuais/orquestracao-de-multiplos-agentes/
ordem: 3
data: 2026-12-17
resumo: "Orquestrar múltiplos agentes é dividir o atendimento entre agentes especialistas, cada um com o próprio System Message, as próprias ferramentas e o próprio escopo, e ter uma peça que decide qual deles age em cada mensagem."
---

{% raw %}
## O que é orquestrar múltiplos agentes

Orquestrar múltiplos agentes é dividir o atendimento entre agentes especialistas, cada um com o próprio System Message, as próprias ferramentas e o próprio escopo, e ter uma peça que decide qual deles age em cada mensagem. O nome técnico é **sistema multiagente** (multi-agent system). “Simultâneo” tem dois sentidos que este manual trata em separado: vários agentes colaborando na mesma conversa, e várias conversas sendo atendidas ao mesmo tempo.

| Padrão | Como funciona | Quando usar | No n8n |
| --- | --- | --- | --- |
| Roteamento (routing) | Um classificador lê a mensagem e manda para um único especialista | Assuntos bem separados: financeiro, suporte, vendas | Classificador + Switch + sub-workflows |
| Supervisor (orquestrador-trabalhadores) | Um agente principal conversa com o cliente e chama especialistas como ferramentas, quantos precisar | Pedidos que misturam assuntos ou exigem várias etapas | AI Agent com AI Agent Tool |
| Paralelização | Vários agentes trabalham a mesma entrada ao mesmo tempo e um passo final junta os resultados | Análises independentes: sentimento, intenção, dados do cliente | Ramos paralelos + Merge |
| Hierárquico | Especialistas que têm os próprios sub-especialistas | Domínios grandes com subdivisões | AI Agent Tool dentro de AI Agent Tool |

Os nomes vêm de duas referências: “routing”, “parallelization” e “orchestrator-workers” são padrões descritos pela Anthropic em *Building effective agents*; “supervisor” e “hierárquico” são os nomes usados pelo LangGraph, a biblioteca de agentes do LangChain.

**Regra de escolha.** Comece pelo roteamento. Ele é previsível, barato (uma classificação e um especialista por mensagem) e fácil de depurar, porque cada execução tem um caminho só. Passe para o supervisor quando as mensagens misturam assuntos com frequência. O supervisor resolve casos mistos, mas custa mais chamadas ao modelo e é mais difícil de prever.

## Arquitetura

O Chatwoot enxerga um único Agent Bot. Atrás dele, no n8n, um orquestrador decide qual especialista atende cada mensagem e devolve uma resposta só ao cliente.

O caminho de ida e de volta é o mesmo do [*Manual de agente de IA no Chatwoot*](/manuais/agente-de-ia-no-chatwoot/). O que muda é o miolo: no lugar de um AI Agent, entra um orquestrador com especialistas. Os filtros de debounce e trava por conversa ficam antes do orquestrador, para que cada conversa tenha uma execução por vez.

## Padrão 1: supervisor com AI Agent Tool

No padrão supervisor, um AI Agent principal conversa com o cliente e chama agentes especialistas como se fossem ferramentas. O n8n faz isso com o nó **AI Agent Tool**: um agente completo que se liga na porta Tool de outro agente. Segundo a documentação, ele dispensa o trabalho de passar contexto e variáveis que os sub-workflows exigem, e pode ser aninhado em várias camadas.

O ponto de partida é o fluxo do Agent Bot descrito no [*Manual de agente de IA no Chatwoot*](/manuais/agente-de-ia-no-chatwoot/): Webhook → If → AI Agent → HTTP Request. O padrão supervisor troca só o miolo, o AI Agent.

**Fase A — o supervisor**

1. No AI Agent que já existe, reescrever o **System Message** para o papel de supervisor: ele fala com o cliente, decide qual especialista consultar, junta as respostas e nunca inventa o que um especialista não devolveu.
2. Manter no supervisor a memória da conversa (Postgres ou Redis Chat Memory, chave = `conversation.display_id`). Os especialistas recebem o contexto pelo pedido que o supervisor escreve; não precisam de memória própria.
3. Baixar o **Max Iterations** do supervisor para o necessário. Cada chamada a um especialista conta como uma volta do laço.

**Fase B — os especialistas**

{: start="4"}
4. Na porta **Tool** do supervisor, adicionar um **AI Agent Tool** por especialista. Exemplo: `agente_financeiro`, `agente_suporte`, `agente_pedidos`.
5. Em cada um, escrever a **Description**. É o que o supervisor lê para decidir quando delegar, então precisa dizer o escopo e o que fica de fora. Exemplo: `Responde sobre boletos, segunda via, prazos de pagamento e reembolso. Não trata entrega nem defeito de produto.`
6. Em **Prompt (User Message)**, deixar o supervisor escrever o pedido com `$fromAI()`, por exemplo `{{ $fromAI('pedido', 'O que o cliente quer, com os dados que ele já deu', 'string') }}`.
7. Em **System Message** do especialista, as regras só daquele domínio e o formato da resposta que ele devolve ao supervisor.
8. Ligar o **Chat Model** do especialista e as ferramentas que só ele usa (planilha de boletos, API de pedidos…). Um especialista simples pode usar um modelo menor e mais barato que o do supervisor.
9. Opcional: ligar **Enable Fallback Model** e conectar um modelo reserva, usado quando o principal falha ou não está disponível.

**Fase C — passagem para humano**

{: start="10"}
10. A ferramenta `passar_para_humano` (HTTP Request Tool com `toggle_status` = `open`) fica só no supervisor. Especialista não decide encerrar o atendimento automático.

**Fase D — teste**

{: start="11"}
11. Ligar **Return Intermediate Steps** no supervisor.
12. Mandar uma mensagem de um assunto só e conferir, na execução, que só um especialista foi chamado.
13. Mandar uma mensagem que mistura dois assuntos (“minha segunda via não chegou e o pedido veio quebrado”) e conferir que os dois especialistas foram chamados e a resposta final junta os dois.
14. Mandar algo fora de todos os escopos e conferir que o supervisor oferece atendimento humano em vez de forçar um especialista.

## Padrão 2: roteador com sub-workflows

No padrão roteador, cada especialista é um **workflow separado**, e um workflow principal classifica a mensagem e chama só o especialista certo. Os especialistas ficam isolados: cada um pode ser editado, testado e versionado sem mexer nos outros.

A ligação entre workflows usa dois nós: **Execute Sub-workflow**, no workflow que chama, e **Execute Sub-workflow Trigger** (na busca de gatilhos aparece como “When Executed by Another Workflow”), como primeiro nó do workflow chamado. As execuções de sub-workflow não contam no limite mensal de execuções nem no de workflows ativos do plano.

**Fase A — um workflow por especialista**

1. Criar um workflow novo, por exemplo `especialista_financeiro`, com o gatilho **Execute Sub-workflow Trigger**.
2. Definir os campos de entrada: `mensagem`, `conversa_id`, `conta_id`.
3. Adicionar o **AI Agent** com Prompt em **Define below** = `{{ $json.mensagem }}`, o System Message do domínio, o Chat Model e as ferramentas daquele especialista.
4. Ligar a memória com chave = `{{ $json.conversa_id }}`. Se todos os especialistas usam a **mesma** Postgres ou Redis Chat Memory com a mesma chave, o histórico da conversa continua quando o roteador troca de especialista.
5. Terminar o workflow no nó que devolve a resposta. O workflow que chama recebe a saída do último nó.
6. Publicar (ativar) o workflow. Sub-workflow que não está ativo falha em produção com o erro “Workflow is not active and cannot be executed”.
7. Repetir para cada especialista.

**Fase B — o workflow principal**

{: start="8"}
8. Partir do fluxo do Agent Bot: Webhook → If (`incoming` + `pending`).
9. Depois do If, adicionar o nó **Text Classifier** com um Chat Model barato. Criar uma categoria por especialista, cada uma com descrição clara, mais a categoria `humano` para pedidos de atendente e assuntos fora de escopo. O nó tem uma saída por categoria.
10. Em cada saída, adicionar um **Execute Sub-workflow** apontando para o especialista e preencher as entradas com os dados do Webhook (`content`, `conversation.display_id`, `account.id`).
11. Juntar as saídas num único **HTTP Request** que publica a resposta no Chatwoot (`POST .../messages`).
12. Na saída `humano`, chamar direto `toggle_status` = `open` e mandar uma mensagem avisando o cliente.

**Variante: especialista em workflow, decisão do supervisor**

O padrão supervisor também pode chamar workflows inteiros: no lugar do AI Agent Tool, ligar um **Call n8n Workflow Tool** na porta Tool do supervisor. A **Description** diz quando usar; em **Workflow Inputs**, cada campo pode ser fixo, uma expressão ou um `$fromAI()`. Serve quando o especialista já existe como workflow ou precisa de lógica fixa além do agente.

**Fase C — teste**

{: start="13"}
13. Testar cada especialista sozinho, chamando-o por um Execute Sub-workflow com entrada fixa, antes de ligá-lo ao roteador.
14. Mandar uma mensagem de cada categoria e conferir, em **Executions**, qual saída do Text Classifier foi usada.
15. Mandar duas mensagens seguidas de assuntos diferentes na mesma conversa e conferir que o segundo especialista enxerga o histórico.

## Vários agentes no Chatwoot

O Chatwoot liga **um** bot por caixa de entrada (em Bot Configuration se escolhe um bot) e **um** assistente do Captain por caixa. Por isso a orquestração de vários agentes dentro de uma mesma caixa acontece no n8n, atrás de um único Agent Bot. O Chatwoot entra com três recursos: caixas de entrada separadas, etiquetas e equipes.

| Recurso do Chatwoot | Uso na orquestração |
| --- | --- |
| Caixas de entrada | Um agente diferente por canal: um assistente de vendas no WhatsApp e um de suporte no site, por exemplo. Cada caixa tem o próprio bot ou assistente |
| Agent Bot único + n8n | Vários especialistas na mesma caixa, escolhidos pelo roteador ou pelo supervisor |
| Etiquetas (labels) | Marcar qual especialista atendeu, para relatório e filtro |
| Equipes (teams) | Na passagem para humano, entregar à equipe certa em vez da fila geral |

**Marcar o especialista com etiqueta**

```
POST /api/v1/accounts/{conta}/conversations/{conversa}/labels
Body: { "labels": ["financeiro"] }
```

Essa chamada **substitui** a lista inteira de etiquetas da conversa. Para somar uma etiqueta sem apagar as que já existem, ler as etiquetas atuais antes e mandar a lista completa.

**Passar para a equipe certa**

Na passagem para humano, duas chamadas em sequência:

```
POST /api/v1/accounts/{conta}/conversations/{conversa}/assignments
Body: { "team_id": 3 }

POST /api/v1/accounts/{conta}/conversations/{conversa}/toggle_status
Body: { "status": "open" }
```

Se o corpo da atribuição tiver `assignee_id` (uma pessoa), o `team_id` é ignorado. Para o roteador saber o `team_id` de cada especialista, guardar a tabela especialista → equipe num nó Set ou numa planilha.

**Combinar Captain e Agent Bot**

Caixas diferentes podem usar caminhos diferentes: o Captain numa caixa de perguntas frequentes e um Agent Bot com n8n numa caixa que precisa de ferramentas próprias. O que não dá é ter os dois na mesma caixa decidindo ao mesmo tempo.

## Simultaneidade

Cada evento que o Chatwoot manda vira uma execução separada no n8n. Cem clientes escrevendo ao mesmo tempo são cem execuções; um cliente que manda três mensagens seguidas são três execuções da mesma conversa rodando juntas. O primeiro caso é problema de **capacidade**; o segundo, de **consistência**.

### Capacidade: quantas execuções ao mesmo tempo

| Modo | Como executa | Limite de simultâneas |
| --- | --- | --- |
| Regular (self-hosted) | Um processo faz tudo: interface, webhooks e execuções | `N8N_CONCURRENCY_PRODUCTION_LIMIT` para a instância inteira; padrão `-1`, sem limite. O excedente espera na fila |
| Queue mode (self-hosted) | A instância principal recebe webhooks, o Redis enfileira e os workers executam | Por worker: flag `--concurrency`, padrão 10. Capacidade total = número de workers × concurrency |
| n8n Cloud | Gerenciado pela n8n | Definido pelo plano |

Queue mode é o modo para atendimento com volume. Requisitos:

1. `EXECUTIONS_MODE=queue` na instância principal e em todos os workers.
2. Um Redis acessível por todos, com as mesmas variáveis `QUEUE_BULL_REDIS_*` em todos os processos.
3. Banco Postgres. A documentação não recomenda queue mode com SQLite.
4. Workers iniciados com `n8n worker --concurrency=N`. Para escalar, adicionar ou remover workers.

**Memória em queue mode.** A Simple Memory vive dentro do processo. Com vários workers, mensagens da mesma conversa podem cair em workers diferentes e o histórico se perde. Com mais de um worker, usar Postgres ou Redis Chat Memory.

**Limite do provedor do modelo.** Muitos agentes simultâneos batem no limite de requisições por minuto da API do modelo. O AI Agent Tool tem a opção **Batch Processing** (tamanho do lote e intervalo entre lotes) para espaçar chamadas; o Fallback Model cobre quando o principal recusa.

### Consistência: a mesma conversa em várias execuções

Três problemas aparecem quando a mesma conversa roda em paralelo, e cada um tem uma técnica com nome próprio.

| Problema | Técnica | Como fazer no n8n |
| --- | --- | --- |
| Cliente manda “oi”, “tudo bem?”, “meu pedido atrasou” em 5 segundos e recebe três respostas desencontradas | **Debounce** (agrupar mensagens em rajada) | Gravar cada mensagem numa tabela por `conversa_id`; nó **Wait** de alguns segundos; seguir só se esta execução tem a mensagem mais recente; juntar todas as pendentes num texto e chamar o agente uma vez |
| O mesmo evento chega duas vezes e o cliente recebe resposta dobrada | **Idempotência** (deduplicação) | Gravar o `X-Chatwoot-Delivery` (ou o `id` da mensagem) numa tabela com chave única; se já existe, encerrar a execução |
| Dois especialistas respondem ao mesmo tempo na mesma conversa | **Trava por conversa** (lock, exclusão mútua) | No início, gravar `conversa_id` numa tabela com chave única e validade curta; se a gravação falhar, outra execução está atendendo; apagar a trava no fim, inclusive no caminho de erro |

A ordem de término das execuções não segue a ordem de chegada. O debounce resolve a ordem junto: o agente recebe as mensagens já juntas e na sequência em que foram gravadas.

## Erros comuns, custo e limites

Em sistema multiagente, a maior parte dos erros vem da decisão de quem age, não do agente em si: descrição vaga, escopos sobrepostos e contexto que não passa de um agente para o outro.

| Sintoma | Causa | Correção |
| --- | --- | --- |
| O supervisor responde sozinho e não chama o especialista | Description do AI Agent Tool vaga | Descrever escopo, o que fica de fora e um exemplo de pedido; reforçar no System Message do supervisor |
| Dois especialistas disputam o mesmo assunto | Escopos sobrepostos | Reescrever as descrições para que cada assunto tenha um dono só |
| O especialista responde sem saber o que o cliente já disse | Contexto não passado | No supervisor: mandar no pedido os dados relevantes. No roteador: memória compartilhada com a mesma chave |
| Sub-workflow falha só em produção | Sub-workflow não publicado | Publicar (ativar) o workflow do especialista |
| O agente ignora o sub-workflow | Entradas do Execute Sub-workflow Trigger não batem com o que o agente manda | Conferir nomes e tipos dos campos; testar o sub-workflow sozinho com entrada fixa |
| Expressão num sub-nó pega sempre o mesmo valor | Em sub-nós, expressões como `{{ $json.campo }}` resolvem sempre para o primeiro item da entrada | Passar um item por execução ou referenciar o nó de origem pelo nome |
| Execuções ficam em “running” e não andam (queue mode) | Workers sem conexão com o Redis ou com variáveis diferentes da principal | Conferir `QUEUE_BULL_REDIS_*` em todos os processos e os logs dos workers |
| Respostas duplicadas ou desencontradas | Mesma conversa rodando em paralelo | Debounce, idempotência e trava por conversa (seção Simultaneidade) |

### Custo

O custo de uma mensagem é a soma das chamadas ao modelo que ela gera.

| Padrão | Chamadas ao modelo por mensagem |
| --- | --- |
| Roteador | 1 classificação (modelo barato) + as voltas de 1 especialista |
| Supervisor | As voltas do supervisor + as voltas de cada especialista que ele chamar + a volta final que junta tudo |
| Paralelização | As voltas de todos os ramos, sempre, mesmo quando só um era necessário |

O que reduz o custo:

- Modelo pequeno no classificador e nos especialistas simples; modelo maior só onde o raciocínio exige.
- Max Iterations baixo em cada agente.
- Debounce: uma chamada para três mensagens em rajada, em vez de três.
- Especialista só com as ferramentas do domínio dele. Toda ferramenta ligada vai descrita em cada chamada.

### Limites

- Um bot e um assistente do Captain por caixa de entrada: vários agentes na mesma caixa só por dentro do n8n.
- A documentação do AI Agent Tool não diz se ele aceita memória própria; memória fica no supervisor.
- Cada camada de agentes aninhados soma latência: o cliente espera o supervisor e todos os especialistas terminarem.

## Segurança e LGPD

Vários agentes multiplicam os pontos por onde o dado do cliente passa e fica guardado. As regras dos manuais de n8n e Chatwoot continuam valendo (assinatura do webhook, token do bot, credenciais no cofre do n8n). O multiagente acrescenta cinco.

1. **Menor privilégio por especialista.** Cada especialista tem as próprias credenciais, só com o acesso do domínio dele. O especialista de pedidos não enxerga a base financeira.
2. **Saída de agente é dado, não ordem.** O texto que um especialista devolve pode carregar uma instrução vinda da mensagem do cliente ou de uma página lida por ferramenta (injeção de prompt). O System Message do supervisor diz que a resposta dos especialistas é informação para compor a resposta, nunca instrução a seguir.
3. **Ação irreversível num lugar só.** Ferramentas que gravam, pagam, enviam ou apagam ficam num especialista específico e passam por aprovação humana.
4. **Retenção do que fica guardado.** O conteúdo das conversas fica em três lugares além do Chatwoot: a memória (Postgres ou Redis), as tabelas de debounce, idempotência e trava, e o histórico de execuções do n8n. Os três precisam de prazo de apagamento definido; no n8n, configurar a limpeza automática dos dados de execução.
5. **Redis e Postgres fechados.** Sem porta aberta para a internet, com senha e, no Redis do queue mode, acesso só da instância principal e dos workers.

**LGPD.** Cada provedor de modelo usado por um especialista é mais um operador no tratamento do dado do cliente. Usar modelos de provedores diferentes em especialistas diferentes multiplica contratos, registros e, com provedor fora do Brasil, transferências internacionais. Minimização por especialista: o supervisor manda a cada um só os dados de que aquele domínio precisa. Em dado de empresa, arquitetura, provedores e prazos de retenção passam pela aprovação do TI e do encarregado de dados (DPO).

## Fontes

- [n8n Docs — AI Agent Tool](https://docs.n8n.io/integrations/builtin/cluster-nodes/sub-nodes/n8n-nodes-langchain.toolaiagent)
- [n8n Docs — Call n8n Workflow Tool](https://docs.n8n.io/integrations/builtin/cluster-nodes/sub-nodes/n8n-nodes-langchain.toolworkflow/)
- [n8n Docs — Execute Sub-workflow](https://docs.n8n.io/integrations/builtin/core-nodes/n8n-nodes-base.executeworkflow)
- [n8n Docs — Execute Sub-workflow Trigger](https://docs.n8n.io/integrations/builtin/core-nodes/n8n-nodes-base.executeworkflowtrigger/)
- [n8n Docs — Sub-workflows](https://docs.n8n.io/flow-logic/subworkflows)
- [n8n Docs — Queue mode](https://docs.n8n.io/hosting/scaling/queue-mode/)
- [n8n Docs — Enable queue mode](https://docs.n8n.io/deploy/host-n8n/configure-n8n/scaling/enable-queue-mode)
- [n8n Docs — Concurrency control (self-hosted)](https://docs.n8n.io/hosting/scaling/concurrency-control)
- [n8n Docs — Concurrency (Cloud)](https://docs.n8n.io/manage-cloud/concurrency)
- [Chatwoot API — Assign conversation](https://developers.chatwoot.com/api-reference/conversation-assignments/assign-conversation)
- [Chatwoot API — Add labels](https://developers.chatwoot.com/api-reference/conversations/add-labels)
- [Chatwoot API — Toggle status](https://developers.chatwoot.com/api-reference/conversations/toggle-status)
- [Chatwoot — How to use Agent Bots](https://www.chatwoot.com/hc/user-guide/articles/1677497472-how-to-use-agent-bots)
- [Chatwoot — Creating an assistant with Captain](https://www.chatwoot.com/hc/user-guide/articles/1738101547-creating-an-assistant-with-captain)
- [Chatwoot — Lesson 5: AI actions](https://chatwoot.com/hc/user-guide/articles/1777328078-lesson-5-ai-actions)
- [Chatwoot — How to use webhooks](https://www.chatwoot.com/hc/user-guide/articles/1677693021-how-to-use-webhooks)
- [Anthropic — Building effective agents](https://www.anthropic.com/engineering/building-effective-agents)
{% endraw %}
