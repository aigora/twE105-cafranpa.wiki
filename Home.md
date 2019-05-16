# ¡¡Bienvenidos a la wiki del 'PROCRASTINADOR 3000' by cafranpa!!
Esta es nuestra wiki, en ella explicaremos la consistencia y desarrollo general de nuestro trabajo y de cada una de sus partes, así como la evolución de nuestros objetivos en el. Para ello, nos ayudaremos tanto de imagenes y comentarios de codigo, como de videos de trazas de ejecucion, con el fin de que todos podamos jugar y pasarlo bien.

***

1. ### **¿Qué es "cafranpa"?**

'cafranpa' es el nombre que decidimos poner a nuestro grupo para realizar el trabajo de informática. Denominado de esta manera por ser un anagrama de nuestros nombres. El grupo 'cafranpa' esta compuesto por
  * Francisco Delgado López(fdelgadol)
  * Candela Estévez Romero(cbestevez)
  * Pablo Blázquez Gervas(pabloblazquezgervas)

Somos 3 alumnos de la ETSIDI que han decidido crear este programa que descubrireis a continuacion...
***
2. ### **¿Qué es el _PROCRASTINADOR 3000_?** 

'_Procrastinador 3000_' es el nombre que le hemos puesto a nuestro trabajo. 
Como este indica, se trata de un programa(bot) de multifunciones cuyo objetivo es el de "distraer" o ayudar a que el jugador emplee su tiempo libre en un juego divertido y didáctico.

La idea principal de este programa era hacer un procrastinador similar al que hemos realizado, pero con menos(y diferentes) juegos, pero como ya explicamos en el [README.md](https://github.com/aigora/twE105-cafranpa/blob/master/README.md#el-procrastinador-3000), esta idea que tuvimos en su día iba a ir variando conforme dieramos mas temario en clase..., y así ha ocurrido! _Procrastinador 3000_ se compone actualmente de 7 juegos distintos que tienen como objetivo, entretener, enseñar y divertir.

Aunque lo descubriréis mas adelante, cuando empecéis a jugar, os adelantamos ya que los juegos que lo conforman son los siguientes:

  * Bola del ocho
  * Combate
  * Cuñado
  * Flota
  * Questionary
  * Recetario
  * Búsqueda del tesoro

Podéis comparar el Diagrama de flujo inicial, con el Diagrama de flujo final.

![](https://github.com/aigora/twE105-cafranpa/blob/master/images/diagrama%20de%20flujo(antiguo).wiki.jpg)

Diagrama de flujo inicial.

![](https://github.com/aigora/twE105-cafranpa/blob/master/images/Diagrama%20de%20flujo.wiki.jpg)

Diagrama de flujo actual y definitivo.


Como sabéis, el diagrama de flujo explica gráficamente como funciona el programa, aún así, vamos a haceros una breve guía para que podáis usarlo a la perfección, la encontraréis en el apartado nº.4 de esta wiki.

***

3. ### **Programas que conforman el _PROCRASTINADOR 3000_** 

Como todo programa multifunciones o de juegos variados, el _Procrastinator 3000_ esta formado(como hemos mencionado anteriormente) por 7 atractivos juegos cuyo código de composición describiremos ahora.

Primero de todo, el programa precisa los datos de un usuario(que sera el jugador del juego), para que estos sean almacenados, consta de una estructura(lin. 9-89 [ProcastLyb.c](https://github.com/aigora/twE105-cafranpa/blob/master/procastLyb.c))

```
int ingreso(usuario *iz)
{
	FILE *p; usuario usuario[4];
	int i,j;char aux[20], res;
	p=fopen("usuarios.txt","r");
```
Con ella, el jugador puede sobrescribir un nuevo 'usuario' y poner ahí su nombre(observaréis que hay 3 usuarios ya creados con nuestros nombres y uno completamente nuevo, podéis sobrescribir cualquiera sin ningún problema).

![](https://github.com/aigora/twE105-cafranpa/blob/master/images/pantallaPrincipalCafranpa.PNG)

Una vez realizado este paso, el jugador se encuentra listo para empezar a jugar(encontraréis los pasos a seguir en el juego en el punto nº.4 de la wiki), dado que el jugador escogerá entre uno de los 7 programas disponibles, hablaremos del código empleado en cada uno de estos a continuación.

  * ##### **Bola del ocho**

_Bola del 8cho_ es el nombre que recibe 1 de los 7 juegos del programa, su objetivo es pedir al usuario que este realice una pregunta, a la cual el programa responderá con una frase escogida totalmente al azar de entre todas las que se encuentran en un fichero(encontraréis los ficheros empleados en el programa en el apartado nº.5 de la wiki).

Para más detalle, dejamos la siguiente captura de pantalla de la salida por consola de _Bola del 8cho_.

![](https://github.com/aigora/twE105-cafranpa/blob/master/images/Captura2.PNG)

Para conseguir que las preguntas sean seleccionadas de forma aleatoria, nos hemos servido del código siguiente:

```
i=rand()%20+0;
```

Este código forma parte de una función, por tanto para comprenderlo a la perfección, os recomendamos echar un vistazo al apartado nº.6 de la wiki, donde vienen explicadas con más detenimiento.

  * ##### **Combate**

***
4. ### **Guía para el uso de _PROCRASTINADOR 3000_** 

A pesar de la sencillez del programa, creemos necesaria una guía para que todo usuario jugador pueda disfrutar del juego desde el minuto 0.

El programa comienza preguntando el nombre de usuario con el cual el jugador desee identificarse. A continuación, 




***
5. ### **Ficheros implementados en el programa** 

(bola del ocho, recetario, questionary.)
