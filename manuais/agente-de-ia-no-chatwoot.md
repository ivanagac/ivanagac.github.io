---
layout: manual
title: "Manual de agente de IA no Chatwoot"
permalink: /manuais/agente-de-ia-no-chatwoot/
ordem: 2
data: 2026-12-17
resumo: "Um agente de IA pode entrar no Chatwoot por dois caminhos: o Captain, IA nativa da plataforma, ou um Agent Bot, que é um bot seu ligado por webhook."
---

{% raw %}
## O que “agente” quer dizer no Chatwoot

No Chatwoot, a palavra “agente” tem três sentidos, e só dois deles são IA. Um agente de IA pode entrar no Chatwoot por dois caminhos: o **Captain**, IA nativa da plataforma, ou um **Agent Bot**, que é um bot seu ligado por webhook.

| Termo no Chatwoot | O que é | Quem decide a resposta |
| --- | --- | --- |
| Agent (agente) | Pessoa da equipe que atende as conversas | A pessoa |
| Captain Assistant | IA nativa que responde ao cliente com base em documentos, FAQs e ações configuradas | O Captain, dentro do Chatwoot |
| Captain Copilot | IA que ajuda o atendente humano (rascunhos, resumos); não fala com o cliente | O atendente, com sugestão da IA |
| Agent Bot | Bot externo: o Chatwoot manda os eventos por webhook e o bot responde pela API | O seu sistema (n8n, código próprio, Dify, Rasa, Dialogflow…) |

**Qual caminho escolher**

| Critério | Captain | Agent Bot |
| --- | --- | --- |
| Montagem | Pelo painel, sem código | Exige um serviço que recebe webhook e chama a API |
| Modelo de IA | OpenAI ou endpoint compatível com OpenAI | Qualquer um, inclusive Claude |
| Ferramentas e regras | As que o Captain oferece | As que você construir |
| Plano no Cloud | Startups, Business ou Enterprise | Não depende do Captain nem dos créditos dele |
| Self-hosted | Só nas licenças Premium e Enterprise; a Community Edition não tem Captain | Funciona na Community Edition |
| Custo de IA | Créditos do Captain; cada resposta ao cliente gasta crédito | Tokens pagos direto ao provedor do modelo |

O Captain resolve atendimento baseado em conhecimento (políticas, produto, FAQ) com pouco esforço. O Agent Bot é o caminho quando o agente precisa de outro modelo, de ferramentas próprias ou de rodar sobre um Chatwoot Community self-hosted.

## Como o bot conversa com o Chatwoot

No caminho do Agent Bot, o Chatwoot não roda IA nenhuma: ele avisa o bot por webhook e espera a resposta voltar pela API. Toda conversa nova de uma caixa com bot começa com status **pending**, que quer dizer “com o bot”.

A resposta normal volta por `POST .../messages`. A passagem para humano é outra chamada, `POST .../toggle_status` com status `open`, que tira a conversa do bot e entrega à equipe. No Captain, o mesmo ciclo acontece inteiro dentro do Chatwoot, sem webhook.

## Caminho A: Captain, a IA nativa

O Captain é montado inteiro pelo painel: um assistente, uma caixa de entrada ligada a ele e documentos que servem de conhecimento. Só administradores criam, editam ou apagam assistentes. Cada caixa de entrada aceita um assistente.

**Pré-requisitos**

- **Chatwoot Cloud:** plano Startups, Business ou Enterprise.
- **Self-hosted:** licença Premium ou Enterprise, acesso ao Super Admin e uma chave da OpenAI (ou endpoint compatível).
- Uma caixa de entrada pronta (live chat, WhatsApp, Instagram, e-mail…).
- Créditos do Captain.

**Fase A — só no self-hosted: ligar o Captain**

1. No **Super Admin → Settings**, clicar na engrenagem do card **Captain**.
2. Preencher **OpenAI API Key**. Os demais campos são opcionais: **OpenAI Model** (em branco usa o padrão), **OpenAI API Endpoint** (para modelo próprio compatível com OpenAI), **Embedding Model** e **FireCrawl API Key**. Clicar em **Submit**.
3. Em **Super Admin → Accounts**, editar a conta, ligar **Captain** nos recursos premium e salvar. **Custom Tools** é outra chave, ligada à parte.

**Fase B — criar o assistente**

{: start="4"}
4. Ir em **Captain → Assistants** e clicar em **Create a new assistant**.
5. Preencher **Name** (rótulo interno), **Description** (até 500 caracteres, descreve o propósito, não dá instruções) e **Product Name** (a marca, não um recurso específico).
6. Escolher os recursos, todos desligados por padrão: gerar FAQs a partir de conversas resolvidas, guardar memórias das interações e citar fontes nas respostas. Clicar em **Create**.

**Fase C — conhecimento**

{: start="7"}
7. Ir em **Captain → Documents → Create a new document**, escolher o tipo (URL de site ou PDF) e o assistente. O Captain lê e indexa; as páginas que ele acha ao rastrear o site viram documentos separados.
8. Se o site bloqueia robôs no `robots.txt`, liberar o Chatwoot antes.

**Fase D — ligar e configurar**

{: start="9"}
9. No assistente, abrir **Inboxes → Connect a new inbox** e escolher a caixa. Sem caixa ligada, o assistente não responde.
10. Em **Settings**: ligar **Allow access to contact information** se ele deve usar dados do contato; definir o **Handoff message**; escolher a **Action when the customer stops replying** (de 5 minutos a 24 horas, padrão 60 minutos; opções: deixar o Captain avaliar, sempre resolver ou esperar o cliente).
11. Regras de comportamento (guardrails e guidelines) ficam numa configuração separada, fora do formulário de criação.

**Fase E — teste**

{: start="12"}
12. No **Playground**, fazer as perguntas mais comuns e conferir acerto, tamanho e tom.
13. Perguntar algo que ele não deve saber e conferir se ele oferece passar para humano.
14. Em **Test setup**, testar conhecimento, cenários e regras sem salvar. **Reset test setup** desfaz.
15. Mandar uma mensagem real na caixa ligada e conferir se a resposta chega.

| Sintoma | Causa | Correção |
| --- | --- | --- |
| O assistente nunca responde | Nenhuma caixa ligada | Ligar em Inboxes |
| Não consegue ligar a caixa | A caixa já tem outro assistente | Desligar do outro primeiro |
| Respostas vagas ou erradas | Pouco ou nenhum conhecimento | Adicionar documentos e FAQs e testar de novo |
| Sem Captain no menu (self-hosted) | Captain desligado na conta ou licença sem Captain | Ligar em Super Admin → Accounts; conferir a licença |
| Não responde (self-hosted) | Chave da OpenAI inválida ou nome de modelo não suportado | Conferir a chave e se o endpoint serve o modelo |
| Documentos de site não sincronizam | Chave do Firecrawl inválida | Corrigir ou remover a chave para usar o rastreador embutido |

## Caminho B: Agent Bot por webhook ligado ao n8n

O Agent Bot é só um endereço de webhook cadastrado no Chatwoot. Quem pensa é o n8n: ele recebe o evento, passa a mensagem por um nó AI Agent e devolve a resposta pela API do Chatwoot. A montagem do n8n segue o [*Manual de agente de IA no n8n*](/manuais/agente-de-ia-no-n8n/). Aqui entra só o que muda para ligar ao Chatwoot.

**Fase A — receber no n8n**

1. Criar um workflow no n8n e adicionar o gatilho **Webhook**, método **POST**.
2. Copiar a **Production URL** do nó e ativar o workflow. A Test URL só responde enquanto o editor está escutando.

**Fase B — cadastrar o bot no Chatwoot**

{: start="3"}
3. Em **Settings → Bots**, clicar em **Add Bot** e preencher nome, avatar e a URL do webhook (a Production URL do n8n).
4. Guardar o **secret** que o Chatwoot gera na criação do bot (serve para verificar a assinatura dos eventos) e o **token de acesso** do bot (serve para o bot chamar a API).
5. Abrir a caixa de entrada, ir em **Bot Configuration**, escolher o bot e clicar em **Save**. A partir daí, conversas novas dessa caixa começam com status **pending** e os eventos vão para o webhook.

**Fase C — filtrar o que interessa**

{: start="6"}
6. Depois do Webhook, adicionar um nó **If** que só deixa passar mensagem nova do cliente:

```
{{ $json.body.event }}         igual a  message_created
{{ $json.body.message_type }}  igual a  incoming
{{ $json.body.conversation.status }}  igual a  pending
```

Esse filtro impede o laço infinito: a resposta que o próprio bot manda também gera um evento `message_created`, com `message_type` igual a `outgoing`. Sem o filtro, o bot responde a si mesmo.

**Fase D — o agente**

{: start="7"}
7. Adicionar o **AI Agent** no ramo verdadeiro do If. Em **Prompt**, escolher **Define below** e usar `{{ $json.body.content }}`. O Webhook não entrega `chatInput`, então a opção automática não funciona aqui.
8. Ligar o **Anthropic Chat Model** (ou outro) na porta Chat Model.
9. Ligar uma memória com a chave de sessão definida pela conversa, para cada cliente ter o próprio histórico: `{{ $json.body.conversation.display_id }}`. Para histórico que sobrevive, usar Postgres ou Redis Chat Memory.
10. Escrever o **System Message** com o papel, o tom, o que o agente pode e não pode responder e quando passar para humano.

**Fase E — responder no Chatwoot**

{: start="11"}
11. Depois do AI Agent, adicionar um **HTTP Request**:

```
Método:  POST
URL:     https://SEU_CHATWOOT/api/v1/accounts/{{ $('Webhook').item.json.body.account.id }}/conversations/{{ $('Webhook').item.json.body.conversation.display_id }}/messages
Header:  Authorization: Bearer TOKEN_DO_BOT
Body:    { "content": "{{ $json.output }}", "message_type": "outgoing" }
```

O token vai numa credencial do n8n (Header Auth), não escrito no nó. O cabeçalho antigo `api_access_token` ainda funciona, mas está marcado para sair.

**Fase F — passagem para humano**

{: start="12"}
12. Ligar na porta **Tool** do AI Agent um **HTTP Request Tool** chamado, por exemplo, `passar_para_humano`, com a descrição “Use quando o cliente pedir uma pessoa ou quando você não souber responder”:

```
Método:  POST
URL:     https://SEU_CHATWOOT/api/v1/accounts/{{ $('Webhook').item.json.body.account.id }}/conversations/{{ $('Webhook').item.json.body.conversation.display_id }}/toggle_status
Header:  Authorization: Bearer TOKEN_DO_BOT
Body:    { "status": "open" }
```

{: start="13"}
13. No System Message, mandar o agente avisar o cliente antes de chamar essa ferramenta.

**Fase G — teste**

{: start="14"}
14. Mandar uma mensagem na caixa de entrada ligada ao bot.
15. Conferir no n8n, em **Executions**, se o evento chegou, se o If deixou passar e se o HTTP Request voltou com sucesso.
16. Pedir “quero falar com uma pessoa” e conferir se a conversa mudou de pending para open no painel.

## Passagem para humano

No Agent Bot, quem diz se a conversa está com o bot ou com uma pessoa é o **status da conversa**. No Captain, quem diz é o **responsável atribuído** (assignee).

| Status | Significado com Agent Bot |
| --- | --- |
| `pending` | Está com o bot. Toda conversa nova de uma caixa com bot começa assim |
| `open` | Está com a equipe humana |
| `resolved` | Encerrada |
| `snoozed` | Adiada; reabre na hora marcada (`snoozed_until`, em segundos Unix) ou na próxima mensagem do cliente |

**Agent Bot**

- Bot → humano: o bot chama `toggle_status` com `{"status": "open"}`.
- Humano → bot: o atendente muda o status de volta para `pending`.
- O evento `conversation_status_changed` não chega pelas APIs de Agent Bot. Para o bot saber que um humano assumiu, ele precisa consultar a conversa ou ler o status nos eventos de mensagem.
- A documentação não diz se o bot deixa de receber eventos de mensagem quando a conversa está `open`. Por isso o If do n8n ganha uma terceira condição, `{{ $json.body.conversation.status }}` igual a `pending`: assim o bot fica calado quando um humano assumiu, e os dois não respondem ao mesmo tempo.

**Captain**

- Humano assume: atribuir a conversa a uma pessoa.
- Devolver ao Captain: escolher o assistente no seletor de responsável.
- O assistente lê as mensagens públicas anteriores, nunca as notas privadas.
- O texto que o cliente recebe na passagem é o **Handoff message**, nas configurações do assistente.

## Erros comuns, custo e limites

No Agent Bot, quase toda falha está em um de três lugares: o evento não chega, o filtro deixa passar o que não devia ou a resposta volta para o endereço errado.

| Sintoma | Causa | Correção |
| --- | --- | --- |
| Nenhum evento chega no n8n | Bot não ligado à caixa, workflow inativo ou Test URL cadastrada no lugar da Production URL | Conferir Bot Configuration da caixa; ativar o workflow; cadastrar a Production URL |
| O bot responde a si mesmo sem parar | Falta o filtro `message_type = incoming` | Filtrar no If antes do AI Agent |
| Bot e atendente respondem juntos | Falta o filtro de status `pending` | Adicionar a condição de status no If |
| A API devolve 401 | Token errado, ausente ou do tipo errado | Usar `Authorization: Bearer` com o token do bot ou de usuário |
| A API devolve 404 na conversa | ID errado no caminho | Usar `conversation.display_id` e `account.id` do próprio evento |
| O agente responde vazio no Chatwoot | O HTTP Request lê o campo errado da saída do AI Agent | Conferir o nome do campo de saída (normalmente `output`) na execução |
| O agente esquece a conversa | Memória sem chave por conversa, ou Simple Memory | Chave de sessão = `display_id`; Postgres ou Redis para persistir |

### Custo

- **Captain:** cobrado em créditos, incluídos nos planos pagos; cada resposta ao cliente consome crédito. Segundo levantamento da eesel na página de preços do Chatwoot em 8 dez. 2026: Startups US$ 19 por agente/mês com 300 créditos, Business US$ 39 com 500, Enterprise US$ 99 com 800, e créditos extras a US$ 20 por 1.000 ([fonte](https://www.eesel.ai/blog/how-to-add-ai-to-chatwoot)). Preço muda: conferir em [chatwoot.com/pricing](https://www.chatwoot.com/pricing).
- **Agent Bot:** o Chatwoot não cobra pelo bot. O custo é o do n8n (Cloud ou servidor próprio) mais os tokens do provedor do modelo, que crescem com as voltas do agente e o tamanho da memória.

### Limites

- O Captain usa OpenAI ou endpoint compatível com OpenAI. A documentação não cita suporte a outros provedores, como a Anthropic.
- O Captain só aceita site e PDF como documentos.
- Cada caixa de entrada aceita um assistente do Captain.
- O Agent Bot não recebe o evento `conversation_status_changed`.

## Segurança e LGPD

Um agente no Chatwoot lê conversas de clientes, então trata dado pessoal desde a primeira mensagem. Os riscos técnicos principais são um webhook falso, um token vazado e um agente com acesso maior que o necessário.

**Verificar a assinatura do webhook**

O Chatwoot assina cada evento. Sem essa verificação, qualquer pessoa que descubra a URL do webhook pode mandar mensagens falsas para o agente.

| Cabeçalho | Conteúdo |
| --- | --- |
| `X-Chatwoot-Signature` | `sha256=` + HMAC-SHA256 |
| `X-Chatwoot-Timestamp` | Hora da assinatura, em segundos Unix |
| `X-Chatwoot-Delivery` | ID da entrega, quando existe |

```
assinatura = "sha256=" + HMAC_SHA256(secret, "{timestamp}.{corpo_bruto}")
```

- Calcular sobre o **corpo bruto** recebido, não sobre o JSON reconvertido. No n8n, isso exige ligar a opção de corpo bruto (Raw Body) no Webhook e calcular num nó Code.
- Comparar as assinaturas em tempo constante.
- Recusar eventos com timestamp de mais de 5 minutos, contra reenvio (replay).

**Tokens e acesso**

- Token do bot e chave do modelo ficam em credenciais do n8n, nunca escritos em nó, expressão ou System Message.
- Usar o token do **bot**, não o de um usuário administrador: se vazar, o estrago fica limitado ao que o bot pode fazer.
- No Captain, ligar **Allow access to contact information** só se o atendimento precisa desses dados.
- O conteúdo da mensagem do cliente é entrada não confiável: pode trazer instruções para enganar o modelo (injeção de prompt). Ferramenta que envia, grava ou apaga pede aprovação humana ou fica fora do agente.

**Para onde o dado vai**

| Caminho | Por onde passa a conversa |
| --- | --- |
| Captain no Cloud | Chatwoot + OpenAI |
| Captain self-hosted | Servidor próprio + OpenAI (ou o endpoint compatível configurado) |
| Agent Bot + n8n Cloud | Chatwoot + n8n + provedor do modelo |
| Agent Bot + n8n self-hosted | Servidores próprios + provedor do modelo |

**LGPD.** Cada serviço da tabela acima que recebe a conversa é um operador no tratamento de dado pessoal do cliente. Isso pede base legal, minimização (mandar ao modelo só o que a resposta exige), contrato com cada operador, registro da operação e aviso ao titular de que o primeiro atendimento é feito por IA. Com provedor fora do Brasil, valem também as regras de transferência internacional. Em dado de empresa, a escolha do caminho e a autorização de uso cabem ao TI e ao encarregado de dados (DPO).

## Fontes

- [Chatwoot — How to use Agent Bots](https://www.chatwoot.com/hc/user-guide/articles/1677497472-how-to-use-agent-bots)
- [Chatwoot — Agent Bots (docs de produto)](https://www.chatwoot.com/docs/product/others/agent-bots/)
- [Chatwoot — How to use webhooks (eventos e verificação)](https://www.chatwoot.com/hc/user-guide/articles/1677693021-how-to-use-webhooks)
- [Chatwoot API — Create new message](https://developers.chatwoot.com/api-reference/messages/create-new-message)
- [Chatwoot API — Toggle status](https://developers.chatwoot.com/api-reference/conversations/toggle-status)
- [Chatwoot API — Create an Agent Bot](https://developers.chatwoot.com/api-reference/account-agentbots/create-an-agent-bot)
- [Chatwoot — Captain (categoria do guia)](https://www.chatwoot.com/hc/user-guide/en/categories/captain)
- [Chatwoot — Creating an assistant with Captain](https://www.chatwoot.com/hc/user-guide/articles/1738101547-creating-an-assistant-with-captain)
- [Chatwoot — Add documents to Captain’s knowledge](https://www.chatwoot.com/hc/user-guide/articles/1738104411-creating-a-document-in-captain)
- [Chatwoot — Enable Captain on self-hosted](https://www.chatwoot.com/hc/user-guide/articles/1755284287-how-to-enable-captain-on-self_hosted-installations)
- [Chatwoot — Lesson 5: AI actions](https://chatwoot.com/hc/user-guide/articles/1777328078-lesson-5-ai-actions)
- [eesel — How to add AI to Chatwoot (preços lidos em 8 dez. 2026)](https://www.eesel.ai/blog/how-to-add-ai-to-chatwoot)
{% endraw %}
