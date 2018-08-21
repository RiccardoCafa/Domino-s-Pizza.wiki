# __Checkwin__

Essa função tem como objetivo verificar qual dos jogadores ganhou retornando 0, 1, 2, 3.
 
* 0 ninguém ganhou
* 1 jogador um ganhou
* 2 jogador dois ganhou
* 3 houve um empate

E nesse código utiliza funções como a search_Piece(),empty_piece(),player_pecas_soma(), que por causa delas essa função é capaz de verificar se o jogador ainda possui peça para ser coloca, como no exemplo:

`if(search_Piece(p1, jogo->ini->v_L, jogo->ini->v_R) != 0)`

e se a mao dos jogadores esta vazia,

`(empty_piece(p1) == 1)`

e caso nenhum deles possa jogar as peças, são somadas e a que possuir o menor valor ganhar.

`player_pecas_soma(p1) < player_pecas_soma(p2)`

# __firstPlay__

Essa função verifica qual dos jogadores irá iniciar a partida vendo qual deles possui a maior ''buxa'' e retornando 1 se ele conseguiu e 0 caso contrario, significando em erro.

Nesta função foram utilizados um for junto a uma lista auxiliar para percorrer as peças dos jogadores, também foram utilizados as funções de remove_by_value_piece() e insere_lista_no_inicio().

# __passTurn__

Essa função faz com que passe o turno do jogador atual,utilizando a variável turno por referencia para ver em qual turno esta.

# __Game_init__

Essa função gera o baralho já embaralhado e distribui para os jogadores retornando 1 quando conseguindo. Durante o código foi utilizado o comando do srand() para gerar números aleatórios de 0 a 6 através do comando mostrado abaixo:


`x = rand() % 7;`
  
Além disso,os números gerados foram colocados através de um while que tinha como limite o tamanho máximo da pilha que é 28 por ser o número de peças do domino em um pilha através do comando de push(), que é colocar um item dentro da pilha. Após criar o baralho é dado aos jogadores 7 peças através do comando de pop(),retira um item da pilha.