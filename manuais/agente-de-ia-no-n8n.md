---
layout: manual
title: "Manual de agente de IA no n8n"
permalink: /manuais/agente-de-ia-no-n8n/
ordem: 1
data: 2026-12-17
resumo: "Um agente é um modelo de linguagem rodando num laço com ferramentas: a cada volta o modelo decide se chama uma ferramenta ou se responde, e o laço só termina quando ele responde sem pedir ferramenta."
---

{% raw %}
## O que é um agente

Um agente é um modelo de linguagem rodando num laço com ferramentas: a cada volta o modelo decide se chama uma ferramenta ou se responde, e o laço só termina quando ele responde sem pedir ferramenta. O nome técnico desse mecanismo é **tool use** (chamada de ferramentas); o padrão teórico é o **ReAct** (raciocinar e agir em alternância), de Yao et al., 2022.

O modelo nunca executa nada. Ele só pede, com nome da ferramenta e parâmetros. Quem executa é o sistema em volta dele (no n8n, o próprio nó AI Agent), que devolve o resultado ao modelo para a próxima volta.

| Peça | Papel | No código (API da Anthropic) |
| --- | --- | --- |
| Modelo | Decide o próximo passo | `model=...` em `messages.create` |
| Ferramentas | Funções que o modelo pode pedir, descritas em JSON Schema | `tools=[...]` com `input_schema` |
| Laço | Executa o pedido, devolve o resultado, repete | `while stop_reason == "tool_use"` + bloco `tool_result` |
| Memória | Histórico que volta ao modelo a cada chamada | a lista `messages` crescendo |

**Workflow ou agente.** A Anthropic separa os dois. Num workflow, o caminho é fixo no código e o modelo só preenche etapas. Num agente, o modelo escolhe o caminho. A recomendação dela é começar pela solução mais simples e só subir a complexidade quando necessário; às vezes a resposta certa é não usar agente nenhum. No n8n, a mesma regra vale: um fluxo com nós comuns e um passo de LLM no meio é workflow; um nó AI Agent com ferramentas ligadas é agente.

## As peças do agente no n8n

O n8n monta o agente como um nó raiz, o **AI Agent**, com sub-nós ligados por baixo. Cada sub-nó entra por uma porta própria, diferente da linha comum entre nós; só a porta do modelo é obrigatória.

O laço que, em código, seria um `while` fica dentro do AI Agent. Os sub-nós não executam sozinhos: o AI Agent chama cada um quando o modelo pede.

| Na API (código) | No n8n |
| --- | --- |
| A pergunta em `messages` | Chat Trigger |
| O laço `while stop_reason == "tool_use"` | AI Agent |
| `model=...` | Chat Model |
| `tools=[...]` + a função que executa | Tool |
| A lista `messages` crescendo | Memory |

## Montagem de um agente básico

Um agente mínimo no n8n tem cinco nós: Chat Trigger, AI Agent, um chat model, uma memória e uma ferramenta. Com o n8n já instalado, a montagem leva cerca de 25 minutos.

**Fase A — ambiente**

1. Escolher onde o n8n roda: n8n Cloud (nada a instalar) ou self-hosted (instalação descrita em [docs.n8n.io/hosting](https://docs.n8n.io/hosting/)). Para dados de empresa, ver a seção Segurança e LGPD antes de escolher.
2. Em **Workflows**, criar um workflow novo.

**Fase B — esqueleto**

{: start="3"}
3. Clicar em **+** e adicionar o gatilho **Chat Trigger** (aparece no canvas como “When chat message received”).
4. Clicar no **+** à direita do gatilho e adicionar o nó **AI Agent**.
5. No campo **Prompt** do AI Agent, manter “Take from previous node automatically”. Essa opção lê o campo `chatInput` que o Chat Trigger entrega.
6. Na porta **Chat Model**, embaixo do AI Agent, adicionar **Anthropic Chat Model**. Criar a credencial com a API key do Console da Anthropic e escolher o modelo.

**Fase C — memória e ferramenta**

{: start="7"}
7. Na porta **Memory**, adicionar **Simple Memory** com a configuração padrão.
8. Na porta **Tool**, adicionar **Calculator**. Ela não pede configuração, o que permite testar o laço sem outra variável no caminho.
9. Em **Options → System Message** do AI Agent, escrever as regras de comportamento. Exemplo: `Responda em português. Para qualquer conta, use a ferramenta Calculator.`

**Fase D — teste**

{: start="10"}
10. Clicar em **Open chat** e mandar uma pergunta que exige conta, por exemplo `quanto é 32,90 + 5,49 com 10% de desconto?`
11. Abrir o log de execução do AI Agent. Cada volta aparece ali: o modelo pede a Calculator, recebe o número e responde. É o mesmo ciclo pedido → resultado → resposta descrito na seção anterior.

O template oficial [Build your first AI agent](https://n8n.io/workflows/6270-build-your-first-ai-agent/) tem essa mesma estrutura montada e serve de gabarito para comparar.

## Ferramentas

Qualquer nó ligado na porta **Tool** do AI Agent vira uma ferramenta que o modelo pode chamar. O modelo escolhe qual usar a partir do **nome** e da **descrição** de cada uma. Essa descrição faz o papel do `description` e do `input_schema` da API: se estiver vaga, o modelo escolhe a ferramenta errada ou preenche errado os parâmetros.

| Tipo | Para que serve |
| --- | --- |
| Nós de aplicativo (Google Sheets, Gmail, Slack…) | Ler ou gravar num sistema que o n8n já integra |
| HTTP Request Tool | Chamar qualquer API ou buscar uma página |
| Code Tool | Rodar um código próprio como ferramenta |
| Call n8n Workflow Tool | Usar outro workflow inteiro do n8n como uma ferramenta |
| AI Agent Tool | Pôr um agente especializado como ferramenta de um agente principal |
| MCP | Ligar servidores MCP como ferramentas |
| Calculator | Fazer contas sem configurar nada |

### Parâmetros preenchidos pelo modelo: `$fromAI()`

Num nó de ferramenta, um campo pode ser preenchido pelo modelo em vez de ter valor fixo. Há duas formas:

1. **Botão de estrela** no fim do campo (“Let the model define this parameter”). Clicar nele passa o campo ao modelo e apaga o valor manual que estava ali. O “X” desfaz.
2. **Expressão**, com controle de nome, descrição, tipo e valor padrão:

```
{{ $fromAI('produto', 'Nome do produto sem acento', 'string') }}
{{ $fromAI('quantidade', 'Quantidade em estoque', 'number', 0) }}
Gerado por IA: {{ $fromAI('assunto') }}
```

| Argumento | Obrigatório | Regra |
| --- | --- | --- |
| `key` | sim | 1 a 64 caracteres: letras, números, `_` e `-` |
| `description` | não | Texto que explica ao modelo o que pôr no campo |
| `type` | não | `string`, `number`, `boolean` ou `json`; padrão `string` |
| `defaultValue` | não | Valor usado quando o modelo não preenche |

Limites do `$fromAI()`:

- Só funciona em ferramentas ligadas ao AI Agent. Não funciona dentro do Code Tool.
- `key` e `description` são dicas para o modelo, não ponteiros para dados. O modelo procura o valor na conversa, em outras ferramentas ou na entrada.
- Em chat, se o modelo não achar o valor (um e-mail, por exemplo), ele pode perguntar ao usuário.

### Aprovação humana

O AI Agent permite exigir aprovação antes de executar ferramentas marcadas. Use em toda ferramenta que grava, envia ou apaga.

## Memória

A memória é o histórico da conversa que o n8n devolve ao modelo a cada chamada. Sem ela, cada mensagem do chat chega ao modelo como se fosse a primeira. Ela é opcional e só existe no AI Agent: as chains de LLM não aceitam memória.

| Memória | Onde guarda | Quando usar |
| --- | --- | --- |
| Simple Memory | Na execução do n8n, com tamanho de histórico configurável | Testes e conversas curtas |
| Postgres Chat Memory | Banco Postgres | Produção, quando a conversa precisa sobreviver |
| Redis Chat Memory | Redis | Produção com muito acesso simultâneo |
| Motorhead, Xata, Zep | Serviços externos de memória | Quando já se usa um deles |

A memória do AI Agent não persiste entre sessões: fechou o chat, o agente esquece. Para guardar de verdade, use uma memória com banco (Postgres ou Redis).

O tamanho da janela de histórico custa dinheiro. Cada mensagem guardada é reenviada ao modelo em toda volta do laço, então uma janela grande multiplica os tokens de cada execução.

Para manipular a memória fora do fluxo normal (ler, limpar ou injetar mensagens), o n8n tem o nó **Chat Memory Manager**.

## Opções do nó AI Agent

Desde a versão 1.82.0 o AI Agent não tem mais seletor de tipo de agente: todo nó funciona como Tools Agent. Tutorial que manda escolher “Conversational Agent” ou “OpenAI Functions Agent” está desatualizado.

**Parâmetros**

| Parâmetro | O que faz |
| --- | --- |
| Prompt → Take from previous node automatically | Usa o campo `chatInput` do nó anterior (o Chat Trigger entrega esse campo) |
| Prompt → Define below | Texto fixo ou expressão no campo Prompt (User Message); serve para gatilhos que não são chat |
| Require Specific Output Format | Exige um output parser: Structured, Item List ou Auto-fixing Output Parser |

**Opções**

| Opção | Padrão | O que faz |
| --- | --- | --- |
| System Message | — | Instruções enviadas antes da conversa; definem papel, regras e quando usar cada ferramenta |
| Max Iterations | 10 | Limite de voltas do laço. É o freio contra o agente que pede ferramenta sem parar |
| Return Intermediate Steps | — | Inclui na saída os passos intermediários (quais ferramentas foram chamadas e com o quê) |
| Automatically Passthrough Binary Images | — | Envia imagens binárias da entrada ao modelo como imagem |
| Enable Streaming | ligado | Mostra a resposta enquanto é gerada; exige Chat Trigger ou Webhook com Response Mode em Streaming |
| Tracing Metadata | — | Pares chave-valor para ferramentas de rastreio como LangSmith |

**Saída estruturada.** Quando o resultado do agente vai alimentar outro nó (gravar numa planilha, decidir um desvio), ligue Require Specific Output Format e um Structured Output Parser com o JSON esperado. Sem isso, a saída é texto livre e o nó seguinte precisa interpretar.

## Erros comuns, custo e limites

A maior parte das falhas de um agente no n8n vem de quatro pontos: entrada no formato errado, ferramenta mal descrita, laço sem freio e memória que não persiste.

| Sintoma | Causa | Correção |
| --- | --- | --- |
| O agente não recebe a pergunta quando o gatilho é Webhook, Form ou Schedule | “Take from previous node automatically” procura o campo `chatInput`, que só o Chat Trigger entrega | Usar Prompt → Define below e montar a pergunta com expressão |
| O agente responde sem usar a ferramenta, ou usa a errada | Nome ou descrição da ferramenta vagos | Descrever o que a ferramenta faz, quando usar e o formato dos parâmetros; reforçar no System Message |
| A execução para no meio de uma tarefa longa | Bateu no Max Iterations (padrão 10) | Ligar Return Intermediate Steps para ver onde travou; só depois subir o limite |
| O agente esquece a conversa | Simple Memory não persiste entre sessões | Trocar por Postgres ou Redis Chat Memory |
| O nó seguinte não consegue ler a resposta | A saída é texto livre | Ligar Require Specific Output Format + Structured Output Parser |
| Tutorial manda escolher o tipo de agente e a opção não existe | Seletor removido na versão 1.82.0 | Ignorar a etapa: todo AI Agent já é Tools Agent |

### Custo

O custo cresce com o número de voltas. Em cada volta, o n8n reenvia ao modelo o System Message, o histórico da memória, a descrição de todas as ferramentas ligadas e os resultados das ferramentas já chamadas. Um teste publicado pela Activepieces mediu cerca de 66 mil tokens para uma pesquisa com 12 ferramentas ([fonte](https://www.activepieces.com/blog/n8n-ai-agent-node-explained-tools-memory-cost)).

O que reduz o custo:

- Ligar só as ferramentas que o agente precisa naquela tarefa.
- Limitar o tamanho da janela de memória.
- Manter o Max Iterations baixo.
- Trocar o agente por workflow quando o caminho é sempre o mesmo: um workflow faz uma chamada ao modelo, o agente faz várias.

## Segurança e LGPD

Um agente no n8n tira os dados do lugar em até dois pontos: o servidor do n8n e o provedor do modelo. Rodar o n8n self-hosted elimina só o primeiro, porque a chamada ao modelo continua saindo para a API do provedor (Anthropic, OpenAI etc.).

| Onde o dado passa | n8n Cloud | n8n self-hosted |
| --- | --- | --- |
| Workflow, execuções e credenciais | Servidor da n8n | Servidor próprio |
| Prompt, memória e resultados de ferramentas | API do provedor do modelo | API do provedor do modelo |

**Regras de operação**

- **Credenciais só no cofre do n8n.** API keys ficam em Credentials, nunca escritas num nó, numa expressão ou no System Message.
- **Menor privilégio.** A credencial de cada ferramenta só alcança o que a tarefa exige: uma planilha, não o Drive inteiro; leitura, quando gravar não é necessário.
- **Aprovação humana em ação irreversível.** Ferramentas que enviam, gravam, pagam ou apagam passam pela aprovação do AI Agent.
- **Injeção de prompt.** Texto que chega por ferramenta (página da web, e-mail, documento) pode conter instruções escritas para enganar o modelo. Agente que lê conteúdo de fora não deve ter, no mesmo fluxo, ferramenta que envia dados para fora sem aprovação.
- **Limite de voltas.** Max Iterations baixo limita custo e dano de um laço descontrolado.

**LGPD.** Dado pessoal enviado ao agente é tratamento de dado e passa por compartilhamento com operador (a n8n, no Cloud, e o provedor do modelo). Isso exige base legal, minimização (mandar só os campos necessários), contrato com o operador e registro da operação. Quando o provedor fica fora do Brasil, entram também as regras de transferência internacional. Em dado de empresa, a escolha entre Cloud e self-hosted e a autorização de uso cabem ao TI e ao encarregado de dados (DPO).

## Fontes

- [n8n Docs — AI Agent node](https://docs.n8n.io/integrations/builtin/cluster-nodes/root-nodes/n8n-nodes-langchain.agent)
- [n8n Docs — Tools Agent: parâmetros e opções](https://docs.n8n.io/integrations/builtin/cluster-nodes/root-nodes/n8n-nodes-langchain.agent/tools-agent)
- [n8n Docs — Let AI specify tool parameters with $fromAI()](https://docs.n8n.io/build/integrate-ai/ai-examples/use-ai-for-parameters)
- [n8n Docs — How memory works](https://docs.n8n.io/build/integrate-ai/understand-ai-components/how-memory-works)
- [n8n Docs — How tools work](https://docs.n8n.io/build/integrate-ai/understand-ai-components/how-tools-work)
- [n8n Docs — AI Agent Tool](https://docs.n8n.io/integrations/builtin/cluster-nodes/sub-nodes/n8n-nodes-langchain.toolaiagent)
- [n8n Docs — Understand AI components](https://docs.n8n.io/build/integrate-ai/understand-ai-components)
- [n8n Template — Build your first AI agent](https://n8n.io/workflows/6270-build-your-first-ai-agent/)
- [Anthropic — Building effective agents](https://www.anthropic.com/engineering/building-effective-agents)
- [Anthropic Docs — Stop reasons e tool use](https://platform.claude.com/docs/en/build-with-claude/handling-stop-reasons)
- [Activepieces — n8n AI Agent Node Explained: Tools, Memory, Cost](https://www.activepieces.com/blog/n8n-ai-agent-node-explained-tools-memory-cost)
- [Yao et al., 2022 — ReAct: Synergizing Reasoning and Acting in Language Models](https://arxiv.org/abs/2210.03629)
{% endraw %}
