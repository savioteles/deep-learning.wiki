# Funções de Ativação

A função de ativação, representada por ϕ(v), define a saída de um neurônio em termos do
campo local induzido v. Há três tipos básicos de função de ativação: função de limiar, função linear por partes e função sigmoide.

### Função de Limiar

A Função de Limiar, descrita na Figura 1, apresenta uma característica do tipo tudo-ou-nada, como pode ser visto abaixo:

* ϕ(v) = 1, se **v** >= 0;
* ϕ(v) = 0, se **v** < 0;

<p align="center"><img src="https://github.com/savioteles/deep-learning/blob/master/doc/figs/limiar_function.png" width="50%" height="50%"></p><p align="center"><em><b>Figura 1</b>: Função de limiar</em></p>

### Função Linear por Partes

Na Função Linear por Partes, descrita na Figura 2, assume-se que o fator de amplificação dentro da região linear de operação é a unidade:

* ϕ(v) = 1, se **v** >= 1/2;
* ϕ(v) = v, se -1/2 < **v** > 1/2;
* ϕ(v) = 0, se -1/2 =< **v**;

<p align="center"><img src="https://github.com/savioteles/deep-learning/blob/master/doc/figs/pieces_function.png" width="50%" height="50%"></p><p align="center"><em><b>Figura 2</b>: Função Linear por Partes</em></p>

### Função Sigmoide

A função sigmóide, cujo gráfico tem a forma de S, é de longe a forma mais comum de função de ativação utilizada na construção de redes neurais artificiais. Ela é definida como uma função estritamente crescente que exibe um balanceamento adequado entre comportamento linear e não-linear. Um exemplo de função com essas características é a função logística, dada por: 

* ϕ(v) = 1 / (1 + exp(-av))

onde a é o parâmetro de inclinação da função sigmóide. Variando-se o parâmetro *a*, obtemos funções sigmoides com inclinações diferentes, como pode ser visto na Figura 3. Uma característica importante para o
desenvolvimento da teoria subjacente às redes neurais é a diferenciabilidade da função de
ativação. Nesse aspecto, funções sigmóides são melhores candidatas que funções de limiar ou
lineares por partes (a necessidade da diferenciabilidade está ligada ao cálculo dos erros, que
guia o processo de aprendizado de uma rede neural). Algumas vezes é desejável que a função de
ativação se extenda de –1 a +1 (as anteriores vão de 0 a +1), ou seja, sejam anti-simétricas em
relação a origem. Para a função sigmóide deste tipo, tem-se a função tangente hiperbólica:

* ϕ(v) = tanh(v) 

De um modo geral, a função logística e a tangente hiperbólica são as mais usadas em aplicações
reais de redes neurais artificiais. 

<p align="center"><img src="https://github.com/savioteles/deep-learning/blob/master/doc/figs/sigmoid_function.png" width="50%" height="50%"></p><p align="center"><em><b>Figura 2</b>: Função Sigmoide</em></p>

## Referências
HAYKIN, Simon. *Redes neurais: princípios e prática*. Bookman Editora, 2001.