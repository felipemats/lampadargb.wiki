# Funcionalidades

Estamos desenvolvendo esse projeto para programar led’s RGB, para que as pessoas usem em um gabinete de computador gamer.

O software vai trocar de cores conforme a programação feita por nós, e escolhida pelo usuário.

O usuário necessita desses led’s para deixar seu gabinete mais bonito.

## Cenário 1: Ligar led

Dado que o led está desligado  
E o computador esteja desligado  
Quando ligo o computador  
Logo, o computador transmite um comando para o led  
Para que o led ligue junto com o computador  

## Cenário 2: Led não desligou

Dado que o led está ligado  
E o computador esteja desligado  
Logo, o computador transmite um comando para o led  
Para que o led atualize sua situação  
E o led desligue  

## Cenário 3: Led não ligou

Dado que o led está desligado  
E o computador esteja ligado  
Logo, o computador transmite um comando para o led  
Para que o led atualize sua situação  
E o led ligue  

## Cenário 4: Troca de cor

Dado que o led está ligado  
E o computador esteja ligado  
Quando executado um comando no computador  
Para que o led mude de cor  
O led deverá mudar sua cor conforme escolha do usuário  