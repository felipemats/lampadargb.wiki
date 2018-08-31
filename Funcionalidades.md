# Funcionalidades

## Funcionalidade 1: Controle do led  
  
### Requisito 1:  
SENDO um usuário autenticado e com as permissões necessárias  
POSSO enviar comandos para equipamentos  
PARA atuar e consultar estado do equipamento  

**Cenário 1: Ligar led**  
  
Dado que o computador está desligado  
E o estado do led consta como desligado no sistema  
Quando atuo o ligamento do computador  
Então o sistema transmite o comando para o led  
E o led liga ao receber os comandos  
E envia a confirmação da atuação  
  
**Cenário 2: Trocar de cor**
  
Dado que o computador está desligado  
E o estado do led consta como ligado no sistema  
Quando atuo a troca de cor do led no sistema  
Então o sistema transmite o comando para o led  
E o led troca para a cor desejada ao receber os comandos  
E envia a confirmação da atuação  


## Funcionalidade 2: Configuração de temporizador

### Requisito 1:
SENDO um usuário autenticado e com as permissões necessárias  
POSSO enviar comandos para equipamentos  
PARA atuar e consultar estado do equipamento  
  
**Cenário 1: Ligar temporizador**
  
Dado que o computador está ligado  
E o estado do led consta como ligado no sistema  
Quando atuo o temporizador no sistema  
Então o sistema transmite o comando para o led  
E o programa liga o temporizador conforme desejado ao receber os comandos  
E envia a confirmação da atuação  
  
**Cenário 2: Forçar desligamento**

Dado que o computador está ligado  
E o estado do led consta como ligado no sistema  
E o temporizador esteja ativado
Quando atuo o desligamento do temporizador no sistema  
Então o sistema transmite o comando para o led  
E o programa desliga temporizador ao receber os comandos  
E envia a confirmação da atuação  