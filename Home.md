# Bem-vindo Domino-s-Pizza wiki!

## Primeiros passos

O nosso primeiro passo foi levantar algumas funções que poderiam ser úteis para o jogo, criando assim uma biblioteca chamada domino_lib.h.

### Estrutura de dados

Os tipos de estrutura de dado que por enquanto estamos utilizando são:
  1. Lista dinâmica
  2. Lista duplamente encadeada
  3. Pilha estática

## Importância de cada um delas

### Lista Dinâmica 

Irá servir como estrutura para a "mão" do jogador, onde serão realizdas as operações com as peças que o jogador possui. 
Por que dinâmica? Não sabemos quantas peças o jogador poderá ter em suas mãos. Pode ser estimado um máximo de 21 peças, como também pode não passar de 7 peças (que são as iniciais). Por isso a escolha

### Lista duplamente encadeada

Essa estrutura irá servir para o "jogo". Serão as peças que vão estar na mesa para que o jogador possa introduzir as peças seja no final da lista como no começo, para isso a sua grande utilidade.

### Pilha estática

As vezes ter uma estrutura estática pode ser mais interessante. Sabemos que o máximo que o "montinho" pode ter é de 28 peças. Então alocar um espaço estático de 28 peças pode ser mais interessante do que dinamicamente.

## Metodologia

Foram criadas as bibliotecas de acordo com a necessidade do Dominó, ou seja, precisa de dois valores, um será o valor esquerdo da peça e o outro o valor direito da peça. Isto é, tivemos a necessidade de introduzir algumas funções e modificações nas bibliotecas clássicas.

## Conclusão

Este foi o primeiro passo para o projeto do Dominó. Próximo passo é fazer todas as funções funcionarem no console para depois, caso seja possível (tempo), iremos fazer uma .DLL para introduzir uma interface em C# rodando o jogo em C.