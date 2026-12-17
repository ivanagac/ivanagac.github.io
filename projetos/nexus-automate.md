---
layout: page
title: Nexus Automate
permalink: /projetos/nexus-automate/
---

Sistema operacional de IA para pequenas e médias empresas e para uso individual. Roda na máquina da pessoa, orquestra IAs de vários provedores (locais e por API) e age nos aplicativos que ela já usa, com a pessoa no controle (human in the loop).

Em desenvolvimento. Código fechado: esta página contém só a apresentação.

## Proposta

Humano com IA, não humano contra IA. A IA faz bem coisas que humanos levam horas para fazer, e humanos fazem bem coisas que a IA não faz. Quem teria a tarefa substituída passa a gerir a ferramenta que a executa.

## Como funciona

**Local.** O sistema roda na máquina de cada pessoa. A IA que ele usa é escolha de quem usa: modelo local ou API de provedor.

**Agnóstico em relação à IA.** Funciona de modelos baratos aos de topo de linha. As IAs são classificadas por nível e por tipo de atividade, e as ferramentas disponíveis variam conforme o modelo: modelos menos capazes recebem mais apoio.

**Só executa o que foi autorizado.** Princípio do direito administrativo: se não está autorizado, não pode. Um relatório agendado, por exemplo, trata somente as colunas definidas no agendamento.

**Aprovação humana.** Um ok vale para a cadeia inteira de ações. A execução só volta à pessoa quando algo dá errado, e avisa. Em e-mail e WhatsApp, uma palavra secreta libera a IA a agir.

**Reversão.** Antes de alterar ou excluir um arquivo, o sistema faz backup. O protocolo de reversão vem ligado por padrão. Na configuração, a pessoa define quais pastas a IA acessa, onde fica o backup e o quanto ela pode mexer em arquivos.

**Registro de tudo.** Cada ação vai para o log, inclusive o que não aconteceu. A pessoa tem ciência e assina embaixo das automações.

**Autonomia limitada.** A IA executa sem perguntar de novo apenas o que já foi conversado, gravado e aprovado: uma skill gravada, uma tarefa acertada, um agendamento.

**Sandbox próprio.** A execução de código acontece em ambiente isolado do sistema, sem depender de Docker.

**Botão cafezinho.** Quando a pessoa sai do computador, a IA espera e não faz nada até ela voltar e desmarcar.

**Várias IAs na mesma tarefa.** Troca de modelo no meio da conversa, segunda opinião de outro modelo, mensagem direta entre IAs ativas e recados deixados para si mesma ou para outra IA. Cada fala traz a identificação da IA que a escreveu.

**Skills.** Biblioteca de skills, geradas e promovidas pelas próprias IAs a partir de tarefas que funcionaram.

## Módulos

Cada módulo do Nexus Automate, com o que faz e quais controles tem.

### Atendimento por WhatsApp

Agente que responde texto e áudio, somente para contatos autorizados. Uma palavra secreta libera a IA a agir em nome da pessoa. Repositório de apresentação: [atendimento-whatsapp-ia](https://github.com/ivanagac/atendimento-whatsapp-ia).

### E-mail

Cliente de e-mail com agente que lê, responde e executa tarefas. Envios, exclusões e movimentações passam por aprovação humana, e uma palavra secreta libera a IA a agir. Repositório de apresentação: [email-com-ia](https://github.com/ivanagac/email-com-ia).

### Chat multimodelo

Chat de desktop com vários provedores e modelos locais. Troca de modelo no meio da conversa, segunda opinião de outra IA e mesa de debate em que as IAs respondem em cadeia, na ordem que a pessoa define. Cada fala identifica a IA que a escreveu. Repositório de apresentação: [chat-multimodelo-ia](https://github.com/ivanagac/chat-multimodelo-ia).

### Excel e Word

Suplemento do Office que sugere e aplica fórmulas e formatações, sem alterar o arquivo antes de a pessoa ver. Repositório de apresentação: [assistente-office-ia](https://github.com/ivanagac/assistente-office-ia).

### Power BI

IA que lê o modelo do Power BI (dados, DAX e M), analisa e monta o relatório escrevendo os arquivos do projeto PBIP. Repositório de apresentação: [powerbi-com-ia](https://github.com/ivanagac/powerbi-com-ia).

### Gravação por visão

A pessoa grava a tarefa no próprio computador e a IA transforma em automação, sem ela desenhar fluxo. A IA confirma no chat o que entendeu como intenção e o que descartou como ruído, e então salva a automação como skill. Há dois modos: ativo, em que a pessoa executa uma tarefa e a IA monta a automação, e passivo, em que o sistema acompanha o que a pessoa faz para identificar atividades automatizáveis e sugerir automações. Funciona com qualquer IA acessada por API.

### Extensão do Chrome

Extensão para o navegador que leva o contexto da página aberta para a IA do Nexus, que passa a trabalhar com o que a pessoa está vendo.

### Extensão do VS Code

Extensão para o VS Code, no estilo de assistente de código, em que IAs de provedores diferentes trabalham juntas na mesma tarefa. Calcula em tempo real os tokens consumidos e o custo pago.

### Reuniões

Captura e transcreve a reunião. A IA processa o que foi dito, com contexto preparado, e executa as tarefas tratadas.

### Ferramentas do agente

Ferramentas reais no Windows: arquivos e pastas, planilhas, documentos Word, PDF, PowerPoint, notas fiscais em XML, e-mail, dados com pandas, navegador e execução de Python em sandbox. A IA pode propor uma ferramenta nova e, aprovada pela pessoa, ela passa a existir no sistema.

### Bancada de testes

Mede qual IA serve para qual tarefa e a que custo. É um projeto à parte, descrito em [Nexus AI Tests](/projetos/nexus-ai-tests/).
