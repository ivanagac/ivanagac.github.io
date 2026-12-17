---
layout: page
title: Nexus AI Tests
permalink: /projetos/nexus-ai-tests/
---

Bancada de testes de IAs. Mede como cada IA se comporta quando a única ferramenta que ela tem é executar Python.

A pergunta não é qual IA é a melhor, e sim qual faz cada tarefa pelo menor custo. Os testes cobrem de modelos que custam centavos aos mais caros, locais e por API, para que pequenos empreendedores, que não sabem fazer uma chamada de API, possam escolher entre melhor custo-benefício e melhor desempenho.

Em desenvolvimento. Código fechado: esta página contém só a apresentação.

## O teste

Todas as IAs recebem a mesma pergunta, a mesma ferramenta e uma pasta que nenhuma delas viu antes. Exemplo: quantos arquivos tem aqui dentro?

Não há lista de ferramentas no prompt. A IA recebe um ambiente Python livre, com instalação de pacotes, e decide como resolver.

Cada teste tem prompt, gabarito, código de referência e a forma de conferir. A mesma questão é escrita também como prova de ensino básico: quem questionar a metodologia pode resolver a questão.

## Isolamento

A ferramenta usada na bancada é uma cópia isolada da ferramenta do produto. Ela não escreve na memória do Nexus Automate e cada execução começa numa pasta de trabalho nova e vazia. Sem isso, o teste contaminaria o produto que ele mede, e a IA enxergaria arquivos de outras tarefas ao listar a pasta, errando sem ter feito nada de errado.

A bancada roda de forma independente do Nexus Automate, sem o repositório dele ao lado.

## Apelidos sorteados

As IAs aparecem na bancada com apelidos sorteados, para a análise não carregar a fama do modelo. O nome real de cada IA fica apenas nos registros brutos.

## O que é registrado

- A resposta de cada IA e o que ela executou.
- O raciocínio e as dúvidas que a IA expõe durante a tarefa, captados por chamada direta à API.
- Cada execução é classificada em FEZ (entregou resultado), VAZIO (o código rodou e não produziu saída) ou FALHOU (terminou com erro).
- O que a IA disse que fez, conferido contra o que o registro mostra que ela fez.

## Transmissão ao vivo

Uma página mostra a execução enquanto ela acontece: o palco (o que a IA está fazendo agora), a conversa, o log cru com todos os eventos e um contador no rodapé. O contador fica vermelho quando a tela deixou de desenhar algum evento.

Uma execução por vez. Se algo muda no meio de uma rodada, a rodada recomeça do zero.

## Relação com o Nexus Automate

A bancada nasceu do Nexus Automate. A descrição do sistema está em [Nexus Automate](/projetos/nexus-automate/).
