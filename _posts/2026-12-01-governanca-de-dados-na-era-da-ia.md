---
layout: post
title: "Dado errado, certeza errada: por que a governança de dados vem antes da IA"
date: 2026-12-01
---

Um modelo de linguagem não corrige a base que recebe. Ele lê o que está lá e devolve com a mesma fluência, esteja o dado certo ou errado. Quando a base tem erro, a resposta carrega o erro, só que mais rápida, mais bem escrita e mais difícil de questionar.

Este texto defende uma ordem de trabalho: primeiro a governança de dados, depois a IA. Não por cautela burocrática, mas porque a IA multiplica o estado da operação em que é colocada, ou seja, ela entrega certeza e convicção a partir de dados errados.

## 1. A IA amplifica o que já existe

A IA não traz organização para uma operação desorganizada. Numa operação organizada, ela acelera a organização; numa desorganizada, acelera o caos:

- **Processo sem dono vira automação sem dono.** Se ninguém responde pelo processo antes, ninguém responde pela automação depois.
- **Regra mal definida vira erro repetido.** A exceção que um humano contornava caso a caso passa a ser aplicada do mesmo jeito errado em todos os casos.
- **Dado errado vira resposta convicta.** O valor incorreto da base sai do outro lado como afirmação pronta.

O terceiro ponto é o mais perigoso, porque muda o custo de perceber o erro. Antes, um número errado aparecia numa tabela, ao lado de outros números, onde alguém podia estranhar a diferença. Com a IA, o mesmo número aparece dentro de uma frase pronta, sem nada em volta para comparar. O erro perde o contexto que o denunciava.

## 2. Por que o modelo erra com convicção

### Dado errado entra como verdade

O modelo não tem como saber se um valor da base está errado. Ele não confere o dado com a realidade; trata a base como fato. Um prazo digitado errado, um código de fornecedor trocado ou um valor lançado na conta errada entram na resposta com a mesma segurança de um dado correto, desde que sejam plausíveis.

Por isso o dado errado é mais perigoso que o dado ausente. A ausência ainda pode levar a um "não encontrei". O dado errado dá ao modelo exatamente o que ele precisa para escrever uma resposta completa.

E há um efeito colateral nos sistemas que citam a fonte: quando a resposta indica de onde veio a informação, o erro ganha um documento de origem e parece ainda mais confiável. A citação mostra de onde o dado veio, não se ele está certo.

### O modelo é treinado para responder, não para duvidar

Kalai et al. (2025) explicam por que os modelos de linguagem afirmam coisas erradas com segurança. Parte do problema nasce no pré-treino, que é estatístico: o modelo aprende a produzir o texto mais provável, não o verdadeiro. A outra parte se mantém nas avaliações. A maioria dos testes dá ponto para a resposta certa e zero tanto para a errada quanto para "não sei". Nesse sistema de notas, responder sempre compensa mais do que se abster.

O resultado é um modelo otimizado para ser bom aluno de prova de múltipla escolha: diante da dúvida, ele marca uma alternativa. Diante de dados em conflito, ele escolhe um lado e escreve como se não houvesse conflito.

### Dado velho também é dado errado

A recuperação de documentos (RAG) foi criada para que o modelo responda com base nos documentos da própria organização. Mas ela entrega ao modelo o que encontra na base, inclusive o que já perdeu a validade. Ouyang et al. (2025) mostraram que a simples presença de informação desatualizada no contexto derruba o desempenho dos principais modelos em pelo menos 20%, mesmo quando a informação atual também está presente.

Um procedimento revogado que continua no repositório não é um dado antigo inofensivo. Para o modelo, ele é tão verdadeiro quanto o procedimento em vigor.

### Dado certo, leitura errada

Há ainda um caminho menos óbvio: o dado está correto, mas o modelo não sabe o que ele significa. Um campo chamado `valor` pode ser bruto ou líquido, em reais ou em dólares, com ou sem imposto. Uma coluna `data` pode ser a data de emissão, de vencimento ou de pagamento. Quem trabalha na área sabe a diferença sem precisar perguntar. O modelo não sabe, e supõe.

Quando a suposição erra, o número certo vira resposta errada. Nada na base está incorreto, e mesmo assim o resultado é o mesmo do dado errado: uma afirmação convicta e falsa.

## 3. O que governança de dados resolve

Se o modelo não sabe distinguir o dado certo do errado, essa distinção precisa estar resolvida antes de o dado chegar até ele. Governança de dados, aqui, é o conjunto de práticas que garante quatro coisas: que o dado está certo, que alguém responde por ele, que é possível saber de onde ele veio para corrigi-lo na origem e que está escrito o que ele significa.

### O dado está certo? As dimensões de qualidade

As seis dimensões mais usadas para avaliar qualidade de dados (DAMA UK, 2013) são, na prática, seis formas diferentes de um dado errado chegar ao modelo:

| Dimensão | O que verifica | Como vira dado errado |
|---|---|---|
| **Acurácia** | O dado corresponde à realidade | É o erro direto: o valor está lá, é plausível e está errado. |
| **Atualidade** | O dado reflete o estado atual | O dado estava certo e deixou de estar, mas continua na base. |
| **Consistência** | Registros e sistemas não se contradizem | Duas versões do mesmo dado; o modelo escolhe uma, sem critério. |
| **Unicidade** | Não há registros duplicados | O cadastro duplicado diverge, e qualquer um dos dois pode ser o lido. |
| **Validade** | O dado respeita formatos e regras de negócio | O valor fora da regra entra como se fosse regra. |
| **Completude** | Não há lacunas nos campos necessários | O campo vazio costuma ser preenchido com valor padrão ou estimativa, e aí deixa de ser vazio para virar errado. |

Das seis, a acurácia é a única que exige comparar o dado com o mundo real. As outras cinco podem ser verificadas olhando a própria base. Por isso a acurácia é a mais difícil de garantir e a que mais depende de pessoas.

### Quem responde pelo dado certo? O dono do dado

A governança começa quando a organização consegue responder, para cada uso relevante de IA, a uma pergunta simples: quem responde por um erro? Se a resposta for "a IA" ou "o fornecedor", a governança ainda não começou.

Dono do dado não é quem quer decidir sobre ele. É um papel atribuído pela organização, com critérios:

- **Responde pelo processo que gera ou altera o dado.** Quem cadastra fornecedores responde pelo cadastro; quem define a política de pagamento responde pela política.
- **Tem como verificar o dado contra a realidade.** Tem acesso à fonte primária, como o contrato, o documento fiscal ou o sistema de origem, e não só à cópia na base.
- **Tem autoridade formal para corrigir.** Pode alterar, retirar ou marcar o dado como inválido, e essa autoridade está registrada, não é autodeclarada.
- **Presta contas pelo erro.** Quando o dado errado causa um problema, é a ele que se pergunta o que aconteceu e o que muda.

Sem esses quatro elementos, "dono do dado" é só um nome numa planilha de responsabilidades.

### De onde veio? Rastreabilidade

Rastreabilidade é a capacidade de reconstruir a origem, o histórico e as alterações de um dado. A norma ISO/IEC 25012 a trata como uma característica de qualidade do próprio dado.

Ela serve para corrigir o erro onde ele nasceu. Sem rastreabilidade, o dado errado é corrigido na resposta, uma vez, e continua errado na base. Com ela, é possível chegar ao registro de origem, ao responsável e ao momento em que o erro entrou.

Nos sistemas com IA, a rastreabilidade aparece como a citação da fonte na resposta: documento, trecho e página. Ela é útil porque permite que uma pessoa confira. Mas, como visto na seção 2, a citação não valida o dado. Ela só aponta para onde olhar.

### O que o dado significa? Dicionário de dados e metadados

O problema do dado certo lido errado não se resolve corrigindo a base, porque a base está certa. Ele se resolve escrevendo o que cada dado significa, de forma que quem lê, pessoa ou modelo, não precise supor.

É esse o papel do dicionário de dados e dos metadados. O dicionário define cada campo: o que ele representa, em que unidade, com que regra de cálculo. Os metadados descrevem o dado em si: de onde veio, quando foi atualizado, quem pode acessá-lo. Para uma pessoa da área, isso costuma ser conhecimento tácito, que ela carrega na cabeça. Para o modelo, só existe o que estiver escrito.

Quando o campo `valor` vem acompanhado de "valor líquido, em reais, após impostos", o modelo deixa de supor. O contexto de negócio, que antes vivia na experiência das pessoas, passa a viajar junto com o dado.

## 4. Um cenário genérico

Uma organização coloca um assistente para responder perguntas sobre prazos de pagamento a fornecedores. A base tem três problemas comuns: o prazo de um fornecedor foi digitado errado no cadastro; o mesmo fornecedor tem um segundo cadastro, com outro prazo; e a política de pagamento foi atualizada, mas a versão antiga continua no repositório.

Um analista pergunta o prazo daquele fornecedor. O assistente encontra o primeiro cadastro, lê a política antiga e responde com uma frase clara, um número e a citação do cadastro de origem. O número está errado. A citação, em vez de alertar, reforça a resposta: o dado está mesmo lá, no cadastro oficial.

Nenhuma das três falhas foi criada pela IA. Todas já existiam. A IA só as transformou numa resposta que ninguém tinha motivo para conferir.

## 5. Diagnóstico: os dados estão prontos para IA?

As perguntas abaixo servem como ponto de partida para avaliar um processo antes de automatizá-lo:

1. **Responsabilidade:** para este uso de IA, está definido quem aprova, quem opera, quem monitora e quem responde por um erro?
2. **Dono do dado:** os dados usados têm um responsável formal, que responde pelo processo que os gera e tem acesso à fonte primária?
3. **Acurácia:** existe alguma conferência periódica do dado contra a realidade, e não só contra a própria base?
4. **Atualidade:** existe uma rotina para retirar ou marcar como inválidos os documentos e registros que deixaram de valer?
5. **Rastreabilidade:** quando um dado errado é encontrado, é possível chegar à origem dele e corrigi-lo lá?
6. **Significado:** os campos usados pelo sistema têm definição escrita (o que representam, em que unidade, com que regra), ou o significado depende de quem conhece a área?

Cada "não" indica onde está o risco e por onde começar. Quanto mais respostas negativas, mais o investimento inicial deve ir para corrigir e estruturar os dados, e menos para novas ferramentas. Ferramenta nova sobre dado errado só faz o erro chegar mais rápido.

## Conclusão

A IA não cria o dado errado, mas o torna convincente. Por isso a governança de dados não é uma etapa que pode esperar o projeto de IA amadurecer: é a condição para que as respostas mereçam confiança. Antes de perguntar o que a IA pode fazer com os dados da organização, vale perguntar se esses dados aguentam ser lidos por alguém que nunca vai desconfiar deles.

## Referências

- DAMA UK Working Group. *The Six Primary Dimensions for Data Quality Assessment*. DAMA UK, 2013.
- ISO/IEC 25012:2008. *Software engineering — Software product Quality Requirements and Evaluation (SQuaRE) — Data quality model*.
- Kalai, A. T.; Nachum, O.; Vempala, S. S.; Zhang, E. *Why Language Models Hallucinate*. arXiv:2509.04664, 2025. <https://arxiv.org/abs/2509.04664>
- Ouyang, J. et al. *HoH: A Dynamic Benchmark for Evaluating the Impact of Outdated Information on Retrieval-Augmented Generation*. ACL 2025. <https://aclanthology.org/2025.acl-long.301>
- As perguntas de diagnóstico foram adaptadas das perguntas apresentadas por Fernanda Capela em programa de Sprint da PrograMaria.
