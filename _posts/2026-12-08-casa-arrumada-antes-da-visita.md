---
layout: post
title: "Casa arrumada antes da visita: privacidade e viés na base que alimenta a IA"
date: 2026-12-08 10:00:00 -0300
---

Contratar um fornecedor para pôr IA em cima de uma base desorganizada é como convidar visitas para uma casa bagunçada. A visita não arruma a casa. Ela vê a bagunça, e quem mora ali continua responsável por ela depois que a visita vai embora.

Este texto defende que dois trabalhos venham antes de qualquer modelo: proteger os dados pessoais da base e medir quem está mal representado nela. Os dois costumam ser tratados como detalhe técnico do fornecedor. Não são. A responsabilidade pelos dois fica com quem contrata.

## 1. A responsabilidade não vai junto com o contrato

Na LGPD, quem decide o que se faz com os dados é o controlador, e quem trata os dados em nome dele é o operador. O operador trabalha segundo as instruções do controlador (art. 39). Se o tratamento causa dano, o controlador responde, e o operador responde junto quando descumpre a lei ou as instruções (art. 42). Contratar o fornecedor muda quem executa o trabalho, mas o controlador continua respondendo.

Há também um custo que se repete. Quando a base chega desorganizada, o fornecedor limpa, padroniza e trata os dados durante o projeto, cobrando como serviço especializado. Se o problema não é resolvido na origem, a limpeza volta a cada entrega, e a organização paga por ela de novo, sem que a base fique melhor.

O caso da Vastaamo, na Finlândia, mostra até onde vai a conta. Em 2018 e 2019, a base de prontuários desse centro de psicoterapia foi invadida. Em 2020, os registros de cerca de 33 mil pacientes foram usados para chantagear a empresa e, depois, cada paciente. O autor do ataque foi condenado à prisão. O ex-diretor-executivo também foi condenado, pelas falhas de proteção dos dados. A segurança dos dados não era tarefa só de quem fez o ataque.

## 2. Privacidade: cinco técnicas e o que cada uma não protege

As cinco técnicas abaixo são as mais citadas para preparar uma base antes de entregá-la a um modelo ou a uma equipe de análise. Cada uma resolve um problema e deixa outro aberto. Em quase todos os casos, o risco não vem de escolher a técnica errada, mas de supor que ela protege mais do que protege.

### Pseudonimização

Troca o identificador direto (nome, CPF, e-mail) por outro valor, como um código único por pessoa. A LGPD define a pseudonimização no art. 13, §4º, no contexto de estudos em saúde pública: é o tratamento pelo qual o dado perde a possibilidade de associação direta a um indivíduo, a não ser pelo uso de informação adicional mantida separadamente pelo controlador.

**O que não protege:** a pessoa continua individualizada na base. Idade, gênero, renda, escolaridade e estado civil, juntos, costumam bastar para apontar alguém, mesmo sem o nome. Por isso o dado pseudonimizado continua sendo dado pessoal.

**Um cuidado prático:** trocar o CPF pelo hash do próprio CPF (por exemplo, SHA-256 sem mais nada) não esconde o CPF. Existem cerca de um bilhão de combinações para os nove primeiros dígitos, porque os dois últimos são calculados a partir deles. Um computador comum calcula o hash de todas elas e reverte a troca. Se a troca for por hash, ela precisa de uma chave secreta (HMAC, por exemplo), guardada longe da base. A chave é a "informação adicional mantida separadamente" de que a lei fala.

### Agregação

Substitui o valor individual por uma faixa: em vez de "34 anos", "entre 30 e 40". Para criar as faixas, os quantis costumam funcionar melhor do que intervalos de tamanho igual. Em dados concentrados, intervalos iguais criam faixas com uma ou duas pessoas e outras com quase todo mundo. Com quantis, cada faixa fica com o mesmo número de registros.

**O que não protege:** o grupo pequeno. Se uma faixa cruzada com outra variável (mulheres de 60 a 70 anos de um bairro) tem três pessoas, a faixa identifica as três. A agregação também não impede inferências sobre o grupo como um todo.

### Perturbação

Soma um ruído aleatório a cada valor, em geral com média zero. A média da coluna quase não muda, e o valor de cada pessoa deixa de ser o real.

**O que não protege:** as tendências e a distribuição continuam visíveis, e é para isso que a técnica serve. O cuidado está nos valores impossíveis. Com ruído normal, uma idade de 22 anos pode virar uma idade negativa. Corrigir isso tirando o sinal (o valor absoluto) parece inofensivo, mas desloca a média para cima, porque todo valor negativo vira positivo. A correção que não enviesa é sortear o ruído de novo para os valores fora da faixa possível, ou usar uma distribuição de ruído que respeite os limites da variável. Ruído grande demais destrói a utilidade da base, e ruído pequeno demais não protege.

### Dados sintéticos

Substituem os registros reais por registros gerados a partir das propriedades estatísticas da base. O jeito mais simples é gerar cada coluna separadamente, com a média e o desvio padrão da coluna real.

**O que não protege, e o que se perde:** gerada coluna a coluna, a base sintética preserva a média de cada variável e perde a relação entre elas. A idade continua com a média certa, a renda também, mas a ligação entre idade e renda some. Uma análise que dependa dessa ligação vai dar errado sem nenhum aviso. Geradores mais sofisticados aprendem as relações entre variáveis, mas podem memorizar e reproduzir registros reais. Uma base sintética só deixa de ser dado pessoal depois de verificado que ela não copia ninguém.

**Não confundir com *data augmentation*.** *Data augmentation* é aumentar ou diversificar os dados de treino para melhorar o desempenho do modelo, por exemplo gerando mais exemplos de um grupo pouco representado. O objetivo é desempenho, não privacidade. As duas técnicas podem usar o mesmo gerador, mas respondem a perguntas diferentes.

### Privacidade diferencial

É uma garantia matemática sobre o resultado de uma consulta: incluir ou excluir uma pessoa da base muda pouco a resposta. Para isso, a consulta (uma média, uma contagem) recebe um ruído calibrado pela sensibilidade, isto é, por quanto um único registro consegue mudar o resultado.

O grau de proteção é dado por um parâmetro, o épsilon (ε). Quanto menor o ε, mais ruído, mais proteção e menos precisão. Numa contagem, em que uma pessoa muda o resultado em no máximo 1, o erro médio do mecanismo de Laplace é de 1/ε: com ε = 0,5, a contagem erra em média 2 unidades, seja a base de mil ou de um milhão de registros. Não existe um ε certo para todo caso. O valor é uma decisão entre proteção e precisão, tomada para cada uso, e o 0,5 dos exemplos de aula é só um exemplo.

**O que não protege:** a base em si. A privacidade diferencial protege o que sai da consulta, não os dados guardados. A base original continua precisando das outras proteções, e quem tem acesso a ela tem acesso aos dados reais. Outro limite: cada consulta gasta parte do orçamento de privacidade, e muitas consultas sobre os mesmos dados somam.

### Resumo

| Técnica | O que protege | O que não protege |
|---|---|---|
| **Pseudonimização** | O identificador direto | A pessoa individualizada pelas outras colunas. Sem chave secreta, a troca pode ser revertida. |
| **Agregação** | O valor individual, em grupos grandes | O grupo pequeno, que identifica quem está nele |
| **Perturbação** | O valor exato de cada pessoa | A tendência do conjunto. Correções malfeitas enviesam a média. |
| **Dados sintéticos** | O registro real, se não houver cópia | As relações entre variáveis, quando geradas coluna a coluna |
| **Privacidade diferencial** | A presença de uma pessoa no resultado de uma consulta | A base guardada. O orçamento se gasta a cada consulta. |

### O que a lei pergunta

A LGPD não escolhe a técnica. Ela pergunta se o resultado ainda leva a alguém. Dado anonimizado é o que não permite identificar o titular por meios técnicos razoáveis e disponíveis (art. 5º, III), e ele só deixa de ser dado pessoal se a anonimização não puder ser revertida com esforço razoável (art. 12). A lei também prevê que a ANPD defina padrões e técnicas para esse fim (art. 12, §3º).

Na prática, isso significa que nenhuma das cinco técnicas, sozinha, transforma automaticamente a base em dado não pessoal. A resposta depende do que sobra depois de aplicá-la e de quem mais tem dados para cruzar.

## 3. Viés: a base também carrega quem ficou de fora

Um modelo aprende com a base que recebe. Se um grupo aparece pouco, aparece mal ou aparece com rótulos que já carregam uma decisão injusta, o modelo aprende isso também e passa a repetir em escala. Três estudos mostram o tamanho do problema.

### Gender Shades: o grupo que o teste não via

Buolamwini e Gebru (2018) avaliaram três classificadores comerciais de gênero em imagens de rosto (IBM, Microsoft e Face++) com uma base equilibrada por gênero e tom de pele. Os três erravam menos com homens e com pessoas de pele clara. O pior grupo, nos três, foi o de mulheres de pele escura, com taxa de erro de até 34,7%. Para homens de pele clara, o erro máximo foi de 0,8%.

A diferença não aparecia nas medidas gerais de acurácia, porque as bases de teste mais usadas tinham poucas mulheres de pele escura. O modelo parecia bom porque o teste repetia o desequilíbrio do treino.

### COMPAS: o mesmo acerto, erros diferentes

O COMPAS dá a réus uma pontuação de risco de reincidência, usada por tribunais nos Estados Unidos. A análise da ProPublica (Angwin et al., 2016) encontrou acurácia geral de 61%. O que mudava entre os grupos era o jeito de errar:

| Erro | Réus negros | Réus brancos |
|---|---|---|
| Classificados como alto risco, mas não reincidiram | 44,9% | 23,5% |
| Classificados como baixo risco, mas reincidiram | 28,0% | 47,7% |

Réus negros foram rotulados por engano como de alto risco quase duas vezes mais. Réus brancos foram rotulados por engano como de baixo risco com frequência bem maior. Uma única medida de acurácia escondia os dois erros.

### WEIRD: de quem é a "média humana"

Henrich, Heine e Norenzayan (2010) mostraram que boa parte da psicologia foi construída com amostras de sociedades ocidentais, escolarizadas, industrializadas, ricas e democráticas (*Western, Educated, Industrialized, Rich, Democratic*, ou WEIRD), que estão entre as menos representativas da população humana. Atari et al. (2023), no estudo *Which Humans?*, compararam respostas de modelos de linguagem com dados de pesquisas em dezenas de países. As respostas dos modelos ficaram mais próximas das populações WEIRD e se afastaram à medida que as culturas se distanciavam delas. Um modelo treinado em texto da internet aprende a média de quem mais escreve na internet.

### O que dá para fazer na base

O primeiro passo é medir: listar as variáveis pessoais que podem carregar discriminação (gênero, raça, idade, estado civil, região) e conferir o tamanho de cada grupo e dos grupos cruzados. Numa base de crédito usada como exemplo em aula, havia cerca de 45 mil homens e 6 mil mulheres. Cruzando gênero e estado civil, o grupo de mulheres solteiras ficava tão pequeno que não dava para confiar na decisão do modelo para elas.

Depois, equilibrar: gerar mais exemplos do grupo sub-representado (*oversampling*) ou reduzir o grupo super-representado (*undersampling*). Aqui há uma confusão comum. Ferramentas de balanceamento como o pacote ROSE, do R, equilibram a variável binária indicada a elas. Se a variável indicada é o desfecho (pagou ou não pagou), o desfecho fica equilibrado e o número de mulheres continua o mesmo. Para mexer no grupo, é o grupo que precisa ser indicado, e os grupos cruzados continuam pequenos se ninguém olhar para eles.

Por fim, nenhum balanceamento conserta um rótulo enviesado. Se o histórico registra decisões injustas, como quem foi preso, quem teve crédito negado ou quem foi promovido, uma base perfeitamente equilibrada ensina o modelo a repeti-las com mais eficiência.

## 4. Um cenário genérico

Uma organização contrata um fornecedor para construir um assistente de análise de crédito sobre a base de clientes. O contrato diz que o fornecedor vai "anonimizar os dados e garantir um modelo sem viés".

O fornecedor troca o CPF pelo SHA-256 do CPF, sem chave. Perturba a idade e, para eliminar as idades negativas, aplica o valor absoluto. Gera uma base sintética coluna a coluna para os testes. Publica um painel com a inadimplência por faixa de renda e bairro. Para o viés, equilibra a base entre clientes que pagaram e que não pagaram.

Cada passo parece proteção, e cada um falha de um jeito. O CPF pode ser recuperado calculando o hash de todos os CPFs possíveis. A média de idade da base perturbada sobe. A base de teste não tem relação entre renda e idade, e os testes passam sobre um mundo que não existe. Algumas células do painel têm três clientes. A proporção de mulheres continua a mesma da base original, e mulheres solteiras continuam quase ausentes.

Quando o problema aparece, o contrato diz que o fornecedor se comprometeu a anonimizar. A LGPD diz que quem responde perante os titulares é o controlador.

## 5. Diagnóstico: a base está pronta para a visita?

As perguntas abaixo servem para avaliar uma base antes de entregá-la a um modelo ou a um fornecedor:

1. **Responsabilidade:** está escrito quem é o controlador, quem é o operador e quais instruções o operador recebeu sobre os dados?
2. **Identificadores:** os identificadores diretos foram trocados? Se por hash, com chave secreta guardada fora da base?
3. **Reidentificação:** alguém testou se as colunas que sobraram, combinadas, apontam para uma pessoa? Algum grupo agregado tem poucos registros?
4. **Técnica e limite:** para cada técnica aplicada, está escrito o que ela protege e o que deixa aberto?
5. **Privacidade diferencial:** se usada, está escrito qual ε foi escolhido, por quê, e quantas consultas a base já recebeu?
6. **Representação:** os grupos protegidos e os grupos cruzados têm tamanho suficiente para o modelo decidir sobre eles?
7. **Balanceamento:** se houve, foi feito no desfecho ou no grupo? Alguém conferiu o resultado nos grupos cruzados?
8. **Rótulos:** o histórico usado como verdade carrega decisões que a organização não quer repetir?

Cada "não sei" é um ponto em que a base ainda não está pronta.

## Conclusão

A IA não cria o vazamento nem o viés da base. Ela os repete com velocidade e com uma aparência de neutralidade que dificulta a contestação. As técnicas de proteção e de balanceamento funcionam, desde que se saiba o que cada uma deixa de fora. E nenhuma delas transfere a responsabilidade. Antes de abrir a base para a visita, alguém da casa precisa ter olhado o que está nela.

## Referências

- Brasil. Lei nº 13.709, de 14 de agosto de 2018 (Lei Geral de Proteção de Dados Pessoais), arts. 5º, 12, 13, 39 e 42. <https://www.planalto.gov.br/ccivil_03/_ato2015-2018/2018/lei/l13709.htm>
- Dwork, C.; Roth, A. *The Algorithmic Foundations of Differential Privacy*. Foundations and Trends in Theoretical Computer Science, v. 9, n. 3–4, 2014.
- Rubinstein, B. I. P.; Aldà, F. *Pain-Free Random Differential Privacy with Sensitivity Sampling*. ICML 2017. Pacote `diffpriv` para R.
- Lunardon, N.; Menardi, G.; Torelli, N. *ROSE: a Package for Binary Imbalanced Learning*. The R Journal, v. 6, n. 1, 2014.
- Buolamwini, J.; Gebru, T. *Gender Shades: Intersectional Accuracy Disparities in Commercial Gender Classification*. Proceedings of Machine Learning Research, v. 81, 2018. <https://proceedings.mlr.press/v81/buolamwini18a.html>
- Angwin, J.; Larson, J.; Mattu, S.; Kirchner, L. *Machine Bias*. ProPublica, 23 maio 2016. <https://www.propublica.org/article/machine-bias-risk-assessments-in-criminal-sentencing>
- Larson, J.; Mattu, S.; Kirchner, L.; Angwin, J. *How We Analyzed the COMPAS Recidivism Algorithm*. ProPublica, 2016. <https://www.propublica.org/article/how-we-analyzed-the-compas-recidivism-algorithm>
- Henrich, J.; Heine, S. J.; Norenzayan, A. *The weirdest people in the world?* Behavioral and Brain Sciences, v. 33, n. 2–3, 2010.
- Atari, M.; Xue, M. J.; Park, P. S.; Blasi, D. E.; Henrich, J. *Which Humans?* PsyArXiv, 2023. <https://doi.org/10.31234/osf.io/5b26t>
- Sophos. *Ex-CEO of breached psychotherapy clinic gets prison sentence for bad data security*. 2023. <https://www.sophos.com/en-us/blog/ex-ceo-of-breached-pyschotherapy-clinic-gets-prison-sentence-for-bad-data-security>
- The Register. *Finnish psychotherapy center crook sentenced*. 30 abr. 2024. <https://www.theregister.com/2024/04/30/finnish_psychotherapy_center_crook_sentenced>
- As técnicas de proteção e o exemplo da base de crédito foram adaptados da aula "Base de dados com integridade ética", do Sprint de dados e IA do programa PrograMaria.
