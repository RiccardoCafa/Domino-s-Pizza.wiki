# __Checkwin__

Essa função tem como objetivo verificar qual dos jogadores ganhou retornando -1, 0, 1, 2, 3.
 
* -1 pelo menos um jogador ainda possui peças para jogar
* 0 ninguém ganhou
* 1 jogador um ganhou
* 2 jogador dois ganhou
* 3 houve um empate

# __firstPlay__

Essa função verifica qual dos jogadores ira iniciar a partida vendo qual deles possui a maior ''buxa'' e retornando 1 para se ele conseguiu e 0 caso não tenha conseguido, caso tenha retornado 0 significa que ocorreu algum erro.

# __passTurn__

Essa função faz com que passe o turno do jogador atual.

# __Game_init__

Essa função gera o baralho já embaralhado e distribui para os jogadores retornando 1 quando conseguindo.durante o código foi utilizado o comando do srand para gerar números aleatórios de 0 a 6 através do comando mostrado abaixo:

exemplo

x = rand() % 7;
  
Além disso,os números gerados foram colocados através de um while que tinha como limite o tamanho máximo da pilha que é 28 por ser o numero de peças do domino em um pilha através do comando de push, que é colocar um item dentro da pilha.