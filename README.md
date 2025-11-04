# TPFinal-RedesNeurais-Transformer
Trabalho final da disciplina "Redes Neurais e Aprendizado Profundo (Deep Learning)"
O trabalho consiste em escolher um artigo que aborda sobre a utilização de Transformer para a solução de algum problema e reproduzi-lo.

O artigo escolhido foi "Exploring the Limits of Transfer Learning with a Unified Text-to-Text Transfer Transformer". Basicamente ele propõem um modelo unificado de linguagem natural, denominado T5, capaz de resolver diferentes tarefas de NLP (tradução, sumarização, classificação de texto) por meio de uma única estrutura baseada em Transformers. A proposta do T5 é transformar qualquer tarefa de linguagem em um problema de entrada de texto -> saída de texto.
O artigo aborda sobre o uso do modelo para diversas dessas tarefas de NLP, porém como o tempo é curto para realização, o foco do projeto será reproduzir parte do trabalho original aplicando o modelo T5 à tarefa de classificação de sentimento no mesmo dataset utilizado pelos autores, SST-2(Stanford Sentiment Treebank v2). A tarefa vai consistir em determinar se uma frase expressa um sentimento positivo ou negativo. Sendo mais adequado por exigir baixo poder computacional e possibiliar o treinamento rápido com  modelos menores, como o T5-small.

link para o artigo: <https://arxiv.org/abs/1910.10683>
link para o github com o Codigo base: <https://github.com/google-research/text-to-text-transfer-transformer>
