# Funcionalidades

## Funcionalidade 1: Requisito 1 - Controle do led  
  
**SENDO** um usuário autenticado e com as permissões necessárias  
**POSSO** enviar comandos para equipamentos  
**PARA** atuar e consultar estado do equipamento  

**Cenário 1: Ligar led**  

**Dado que** o estado do led consta como desligado no sistema  
**Quando** atuo o ligamento do led pelo celular  
**Então** o sistema transmite o comando para o led  
**E** o led liga ao receber os comandos  
**E** envia a confirmação da atuação  
  
**Cenário 2: Trocar de cor**

**Dado que** o estado do led consta como ligado no sistema  
**Quando** atuo a troca de cor do led pelo celular   
**Então** o sistema transmite o comando para o led  
**E** o led troca para a cor desejada ao receber os comandos  
**E** envia a confirmação da atuação  

**Cenário 3: Falha**

**Quando** executo o comando de ligar o led  
**Ou** trocar a cor do led  
**E** o sistema transmite o comando para o led  
**E** o programa falha em ligar o led  
**Ou** o programa falha trocar a cor do led  
**Então** o arduino devolve um relatório de erro ao sistema  
**E** uma mensagem de erro aparece na tela do celular  


## Funcionalidade 2: Requisito 1 - Configuração de temporizador  


**SENDO** um usuário autenticado e com as permissões necessárias  
**POSSO** enviar comandos para equipamentos  
**PARA** atuar e consultar estado do equipamento  
  
**Cenário 1: Ligar temporizador**

**Dado que** o estado do led consta como ligado no sistema  
**Quando** atuo o ligamento do temporizador no sistema  
**Então** o sistema transmite o comando para o led  
**E** o programa liga o temporizador ao receber os comandos  
**E** envia a confirmação da atuação  
  
**Cenário 2: Forçar desligamento**

**Dado que** o estado do led consta como ligado no sistema  
**E** o temporizador esteja ativado  
**Quando** forço o desligamento do temporizador no sistema  
**Então** o sistema transmite o comando para o led  
**E** o programa desliga o temporizador ao receber os comandos  
**E** envia a confirmação da atuação  

**Cenário 3: Falha em ligar o temporizador**

**Dado que** o estado do led consta como ligado no sistema  
**Quando** atuo o ligamento do temporizador no sistema   
**E** o programa falha em ligar o temporizador  
**Então** o arduino devolve um relatório de erro ao sistema  
**E** uma mensagem de erro aparece na tela do celular  

**Cenário 4: Falha em desligar o temporizador**

**Dado que** o estado do led consta como ligado no sistema  
**E** o temporizador esteja ativado  
**Quando** forço o desligamento do temporizador no sistema  
**E** o programa falha em ligar o temporizador  
**Então** o arduino devolve um relatório de erro ao sistema  
**E** uma mensagem de erro aparece na tela do celular  
