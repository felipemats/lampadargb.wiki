### **Introdução**
Nesta seção, serão descritos os modelos de códigos usados no projeto, separados entre códigos android e códigos arduino.

### **Código Android**
Para a codificação android, se usará o javadoc, o qual é integrado ao Android Studio.
Mais informações disponíveis em:
* https://docs.oracle.com/javase/8/docs/technotes/tools/windows/javadoc.html 

O modelo irá seguir o seguinte padrão:
* A Activity irá conter um cabeçalho com comentários informando o autor e dando uma descrição da tela e quaisquer frameworks e bibliotecas usadas.
* Todos os métodos devem ser comentados com uma descrição e todos os parâmetros e retornos explicados.
>Exemplo 1
```java
/**
* @author Felipe, Gustavo, Victor, William
*
* Esta activity cria um slider 
* utiliza SeekBar
*
* @see SeekBar
* @link https://developer.android.com/reference/android/widget/SeekBar
*/
```
### **Código arduino**
Para a programação no Arduino, será usada a IDE própria, fazendo uso da linguagem Wiring. Mais informações disponíveis em: 

* https://en.wikipedia.org/wiki/Wiring_(development_platform)

O modelo será padronizado conforme as seguintes regras:

* Toda ação ou criação deverá ter um comentário descrevendo a função do código

>Exemplo 2
```C++
//Declaração das variáveis
const int ledAzul = 8;      //refere-se ao pino digital 8.
const int ledVerde = 9;     //refere-se ao pino digital 9.
const int ledVermelho = 10; //refere-se ao pino digital 10.
 
```



