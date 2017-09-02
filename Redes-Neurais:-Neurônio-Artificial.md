# Neurônio Artificial

O trabalho em redes neurais artificiais, usualmente denominadas "redes neurais" ou "RNA", tem sido motivado desde o começo pelo reconhecimento de que o cérebro humano processa informações de uma forma inteiramente diferente do computador digital convencional. O cérebro é um computador (sistema de processamento de informação) altamente complexo, não-linear e paralelo. Ele tem a capacidade de organizar seus constituintes estruturais, conhecidos por neurônios, de forma a realizar diversos processamentos, como reconhecimento de padrões. O cérebro realiza rotineiramente tarefas de reconhecimento perceptivo, por exemplo, reconhecimento de um rosto familiar inserido em uma cena não familiar, em aproximadamente 200ms. (HAYKIN, 2001).

A rede neural artificial é um processador maciçamente paralelamente distribuído constituído de unidades de processamento simples. Ela se assemelha ao cérebro em dois aspectos: i) o conhecimento é adquirido pela rede a partir de seu ambiente através de um processo de aprendizagem e ii) as forças de conexão entre neurônios, conhecidas como pesos sinápticos, são utilizadas para armazenar o conhecimento adquirido (HAYKIN, 2001). 

Os elementos básicos de um neurônio podem ser vistos na Figura 1, apresentando a transformação dos estímulos em uma informação, através do recebimento dos sinais de entrada, da respectiva ponderação pelas sinapses (pesos), da adição ocorrida dentro do elemento principal (bias) e da restrição na amplitude de saída de acordo com a função de ativação do mesmo.

<p align="center"><img src="http://www.gsigma.ufsc.br/~popov/aulas/rna/neuronio_artificial/neuronio_artificial.jpg" height="250" width="450"></p><p align="center"><em><b>Figura 1</b> - Modelo de Neurônio Artificial</em></p>

O modelo de um neurônio artificial consiste de:
1. Um conjunto de sinapses, cada uma delas caracterizada por um peso característico que pode assumir valores positivos e negativos. Um sinal x<sub>j</sub> na entrada da sinapse j conectada ao neurônio k é multiplicado pelo peso sináptico w<sub>kj</sub>. 
2. Um combinador linear para somar os sinais de entrada, ponderados pela respectiva sinapse do neurônio.
3. Uma função de ativação para limitar a amplitude permitida do sinal de saída a algum valor finito.

O modelo neuronal apresentado na Figura 1 inclui também um bias, representado por b<sub>k</sub>, que tem o efeito de aumentar ou diminuir a entrada líquida da função de ativação. Em termos matemáticos, um neurônio k pode ser descrito da seguinte forma:

(1)      u<sub>k</sub> = w<sub>k1</sub> * x<sub>1</sub> + ... + w<sub>km</sub> * x<sub>m</sub>

(2)      ϕ(u<sub>k</sub> + b<sub>k</sub>)

onde:
- x<sub>1</sub>, ..., x<sub>m</sub> são os sinais de entrada; 
- w<sub>k1</sub>, ..., w<sub>km</sub> são os pesos sinápticos do neurônio k;
- u<sub>k</sub> é a saída do combinador linear devida aos sinais de entrada;
- b<sub>k</sub> é a polarização ou bias;
- ϕ (.) é a função de ativação e
- y<sub>k</sub> é o sinal de saída do neurônio

O uso da polarização ou bias tem o efeito de aplicar uma transformação à saída u<sub>k</sub> do combinador linear conforme: v<sub>k</sub> = u<sub>k</sub> + b<sub>k</sub>. Dependendo se o valor do bias b<sub>k</sub> for positivo ou negativo, a relação entre o potencial de ativação v<sub>k</sub> do neurônio k e a saída do combinador linear u<sub>k</sub> é modificado, conforme pode ser visto na Figura 2. Como resultado desta transformação, o gráfico de v<sub>k</sub> em função de u<sub>k</sub> não passa mais pela origem. 

<p align="center"><img src="https://github.com/savioteles/deep-learning/blob/master/doc/figs/bias.png" width="50%" height="50%"></p><p align="center"><em><b>Figura 2</b>: Transformação afim produzida pela presença de um bias</em></p>

Podemos reformular o neurônio k, como pode ser visto na Figura 3, onde o efeito do bias é levado em conta de duas maneiras: 1) adicionando um novo sinal fixo em +1 e 2) adicionando um novo peso sináptico igual ao bias b<sub>k</sub>. Embora os modelos da Figura 1 e Figura 3 sejam diferentes na aparência, eles são matematicamente equivalentes.

<p align="center"><img src="https://github.com/savioteles/deep-learning/blob/master/doc/figs/neuronio_bias.png" width="60%" height="60%"></p><p align="center"><em><b>Figura 3</b> - Modelo não-linear de um neurônio</em></p>

## Referências
HAYKIN, Simon. *Redes neurais: princípios e prática*. Bookman Editora, 2001.