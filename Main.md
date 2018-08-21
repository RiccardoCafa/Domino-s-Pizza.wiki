Aqui explicaremos as funções implementadas na main e suas ordens respectivas.

## introduction()
Essa é a introdução do Dominó, que inclui três opções: Jogar, Sobre Nós (créditos do jogo) e Sair.
A arte nessa parte foi feita através ASCII Art ( para saber mais , leia a pagina "Interface".

## while(WhoWins == 0) 
Esse while verifica se algum jogador ganhou, se sim ele sai desse while e vai para o switch , se não ele continua no while. Dentro desse while temos outro do mesmo (while(feito == 0)), mas antes disso temos alguns comandos que exibem qual o jogador que está jogando, a mesa e também a mão do jogador.

## while(feito == 0)
Esse while serve para verificar se o jogador ja efetuou sua jogada, pra poder passar pro próximo. Dentro dele existem alguns if's que permitem escolher entre algumas opções, como qual peça jogar, se deseja jogar no inicio ou no final, cavar ou simplesmente passar a vez.  

## TeclaContinuarTurno()
Serve para que o usuário troque de jogador sem que um veja a mão do outro. É um meio termo entre as ações de cada indivíduo. 

## switch(WhoWins)
Esse switch irá analisar qual jogador ganhou, ou se houve um empate, sempre demonstrando a mão dos dois, pra que eles possam verificar que esse foi mesmo o resultado.