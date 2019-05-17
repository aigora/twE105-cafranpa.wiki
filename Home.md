# ¡Bienvenidos a la wiki del 'PROCRASTINADOR 3000' by cafranpa!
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


Como sabéis, el diagrama de flujo explica gráficamente como funciona el programa, aún así, vamos a haceros una breve guía para que podáis usarlo a la perfección, la encontraréis en el apartado [nº.4](https://github.com/aigora/twE105-cafranpa/wiki#gu%C3%ADa-para-el-uso-de-procrastinador-3000) de esta wiki.

***

3. ### **Programas que conforman el _PROCRASTINADOR 3000_** 

_En este apartado pretendemos comentar los códigos que consideramos más complejos de entender y los que podrían desencadenar más problemas a la hora de ser evaluados por alguien externo que los vea por primera vez_

Como todo programa multifunciones o de juegos variados, el _Procrastinador 3000_ está formado(como hemos mencionado anteriormente) por 7 atractivos juegos cuyo código de composición describiremos ahora.(Además el programa cuenta con comentarios en el propio código, para que sirvan de aclaración a la hora de revisar el código programado)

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

Al lado del nombre de cada juego se encuentra un marcador que acumula el número de veces que ese usuario ha jugado al juego en cuestión.

Una vez realizado este paso, el jugador se encuentra listo para empezar a jugar(encontraréis los pasos a seguir en el juego en el apartado [nº.4](https://github.com/aigora/twE105-cafranpa/wiki#gu%C3%ADa-para-el-uso-de-procrastinador-3000) de la wiki), dado que el jugador escogerá entre uno de los 7 programas disponibles, hablaremos del código empleado en cada uno de estos a continuación.

  * ##### **Bola del ocho**

_Bola del 8cho_ es el nombre que recibe 1 de los 7 juegos del programa, su objetivo es pedir al usuario que este realice una pregunta, a la cual el programa responderá con una frase escogida totalmente al azar de entre todas las que se encuentran en un fichero(encontraréis los ficheros empleados en el programa en el apartado [nº.5](https://github.com/aigora/twE105-cafranpa/wiki#ficheros-implementados-en-el-programa).

Para más detalle, dejamos la siguiente captura de pantalla de la salida por consola de _Bola del 8cho_.

![](https://github.com/aigora/twE105-cafranpa/blob/master/images/Captura2.PNG)

Para conseguir que las preguntas sean seleccionadas de forma aleatoria, nos hemos servido del código siguiente:

```
int i;
i=rand()%20+0;
printf("%s\n",res[i].string);
```

Este código forma parte de una función, por tanto para comprenderlo a la perfección, os recomendamos echar un vistazo al apartado [nº.6](https://github.com/aigora/twE105-cafranpa/wiki/Home/_edit#funciones-implementadas-en-el-programa) de la wiki, donde vienen explicadas con más detenimiento.

  * ##### **Combate**

El 2º juego interactivo del procrastinador tiene como objetivo entretener al jugador y hacerlo partícipe de una 'lucha' dos a dos, con la participación del propio ordenador como oponente del jugador, convirtiéndola de esta manera, en una lucha algo más compleja y dinámica.

```
int yo, el, defensayo, defensael;
int danho1, danho2, espada, garras, pocion=3, n, curas, w;
char s;
```
Estas son las variables empleadas en el _combate_, como veréis, los nombres de algunas hacen referencia al jugador(ej: defensayo), y otras al enemigo, el ordenador(ej: defensael). En cambio, otras se refieren a los tipos de 'ataque' que pueden llevar a cabo ambos 'combatientes'.

```
espada=golpe(espada, 8);
garras=golpe(garras, 5);
danho1=danhoyo(danho1, 5);
danho2=danhoel(danho2, 3);
curas=pcn(curas);
defensayo=15;
defensael=18;
```
En estas líneas de código se refleja el valor inicial que se le da a cada variable, es decir el valor de 'daño' que produce cada tipo de 'ataque' al oponente(las funciones de las que se ayudan están explicadas en el apartado [nº.6](https://github.com/aigora/twE105-cafranpa/wiki#funciones-implementadas-en-el-programa).

```
scanf("%i", &n);
```

```
while(n<1||n>4);
switch (n)
{
//Ataque
 case 1:
  if((espada<defensael)&&(espada-8!=20))
  printf("Intentas atacar, pero no le das porque has sacado un %i\n ", espada);
  else if(espada-8==20)
  {
   danho1=danho1*2;
   printf("Golpe critico! Le has quitado %i puntos de vida\n", danho1);
   el-=danho1;
  }
  else
  {
printf("Le has dado con un %i, le has hecho %i puntos de danho\n",espada, danho1);	
el-=danho1;
}
break;
```

Este bloque de código explica brevemente como funciona una parte del programa: nos deja ver como con un 'switch-case', el programa se encargará de evaluar 'n' y se ejecutará una acción u otra(en este caso se observa la variación en los 'puntos de vida' y los 'puntos de daño').

A continuación, visualizaréis el comienzo del programa '_combate_', programa que aprenderéis fácilmente a usar siguiendo la guía de usuario(apartado [nº.4](https://github.com/aigora/twE105-cafranpa/wiki#gu%C3%ADa-para-el-uso-de-procrastinador-3000
)).

![](https://github.com/aigora/twE105-cafranpa/blob/master/images/Captura3.PNG)

  * ##### **Cuñado**

El programa pide al usuario que elija ente adivinanzas o chistes malos.

![](https://github.com/aigora/twE105-cafranpa/blob/master/images/CapturaCu%C3%B1adoPresentacion.PNG)

De elegir chistes, _cuñado_ enseñará al jugador la lista de los chistes posibles para escoger. De elegir adivinanzas, dará una serie de oportunidades para responder correctamente, o perder.

```
printf ("\nBienvenido al programa cunhado. Por favor, escribe lo que prefieras:\n1)Chiste\n2)Adivinanza\n");
scanf ("%i", &f);
while (f!=1&&f!=2)
```

```
pf=fopen("chistes.txt","r");
if(pf==NULL)
```

```
if (f!=2)
 {
   printf("Has escogido los Chistes! Aqui estan todos\n");
   sleep(3);
   pf=fopen("chistes.txt","r");
   if(pf==NULL)
   ...}
```

Con estas líneas de código esperamos que se entienda mejor la ejecución que sigue el programa.

  * ##### **Hunde la Flota**

_Hunde la flota_ es una variación del programa tradicional de papel y boli de hundir los barquitos del oponente, ahora versión ordenador!!

La función del siguiente bloque de código es colocar los 'barcos', representados por letras según el tipo('destructor' o 'submarino').

![](https://github.com/aigora/twE105-cafranpa/blob/master/images/CapturaFlota2.PNG)

```
printf("\n\nPor favor, escoge una coordenada desde la que poner tu barco, y una direccion con las teclas 'wasd'.\n");
printf("\nDime un numero x (1-9):\n");
do
scanf("%i", &x);
while((x<1)||(x>9));
printf("\nAhora dime un numero y (1-9):\n");
do
scanf("%i", &y);
while((y<1)||(y>9));
x=x-1;
y=y-1;
```
Los barcos se colocan en la posición que escoja el usuario(la fila y columna correspondiente al numero introducido por teclado).

![](https://github.com/aigora/twE105-cafranpa/blob/master/images/CapturaFlota3.PNG)

Al igual que pasaba con el programa combate, _hunde la flota_ es un 'combate' dos a dos en el que el usuario juega en contra del ordenador, esto quiere decir, que el ordenador también dispondrá de barcos, pero dado que es una máquina, estos serán generados aleatoriamente. Así lo muestran las líneas de código descritas a continuación:

```
{
x= rand() % 8 + 0;
y= rand() % 8 + 0;
}
```

  * ##### **Questionary**

El _Questionary_ consiste en una modificación de los juegos de mesa de toda la vida(ej. trivial) pero en versión para ordenador, consta de reglas sencillas. El usuario debe escoger entre 4 categorías, de las cuales, cada una posee 10 preguntas que pondrán a prueba el conocimiento del jugador.

![](https://github.com/aigora/twE105-cafranpa/blob/master/images/CapturaQuestionary1.PNG)
Captura de la imagen que aparece al comenzar el juego.

Cada pregunta acertada acumula un punto en la variable 'contador'.

```
int puntos=0;
```
```
int contador;
```

Al finalizar el juego, aparecerá en pantalla la puntuación del usuario junto a una frase descriptiva que el juego le dedica a este, en base a sus nota.

![](https://github.com/aigora/twE105-cafranpa/blob/master/images/CapturaQuestionary2.PNG)

Este programa emplea ficheros para imprimir las preguntas en pantalla, y funciones encargadas de comprobar si las respuestas del usuario son correctas(suma 1 punto), o no(no suma ni resta). Estas respuestas se almacenan en la variable siguiente:

```
char ansUsuario;
```

Código encargado de comprobar si son (o no) correctas las respuestas dadas.
```
if(actualAns == correctAns) //Esto se ejecutara cuando la respuesta otorgada por el usuario sea igual a la respuesta que el programa reconoce como correcta//
	{
		printf("\nRespuesta correcta, ganas 1 punto.\n");
		return 1;
	}
	else
	{
		printf("\nRespuesta incorrecta, la correcta era la %c.\n", correctAns);
		return 0;
	}		
```

  * ##### **Recetario**

Este programa se basa en un 'libro' de recetas(de ahí su nombre), con el detalle de ser exclusivo para celíacos(sus ingredientes son libres de glúten), el programa da la opción de escoger entre una receta dulce o salada:

```
printf("Escoge si prefieres una receta dulce(d) o salada(s)\n"); //A continuacion, el usuario teclea 'd' si desea una receta dulce o 's' si la prefiere salada//
scanf(" %c", &select1); //El usuario elige un menu escribiendo una letra en el teclado//
switch(select1)
```

![](https://github.com/aigora/twE105-cafranpa/blob/master/images/CapturaRecetario1.PNG)

Después deja escoger si se desea un menu para cada momento del dia:

![](https://github.com/aigora/twE105-cafranpa/blob/master/images/CapturaRecetario2.PNG)

Con el siguiente código:

```
printf("Por favor, escoge una de las siguientes recetas, escribiendo la letra que aparezca al lado de la que desees\n");
printf("1.Revoltillo o tortilla(a)\n2.Tostada con crema de cacahuete o almendras y platano(b)\n3.Tortitas saladas caseras de trigo sarraceno o maiz(c)\n");
scanf(" %c", &select3);
```

Y por ultimo el programa deja escoger una receta(la cual está guardada en un fichero) de las ofrecidas y la imprime en pantalla:

![](![](https://github.com/aigora/twE105-cafranpa/blob/master/images/CapturaRecetario3.PNG))

```
switch(select3)
	{
		case 'a':
		  printf("Has escogido: 1.'Revoltillo o tortilla'\n");
 	  	  fc_s_D_a (); 
 	  	break;
		case 'b':
		  printf("Has escogido: 2.'Tostada con crema de cacahuete o almendras y platano'\n");
		  fc_s_D_b (); 
		break;
	 	case 'c':
	  	  printf("Has escogido: 3.'Tortitas saladas caseras de trigo sarraceno o maiz'\n");
   	  	  fc_s_D_c (); 
		break;
		default:
		  printf("Esta opcion no es valida\n"); 
		break;
```

  * ##### **Búsqueda del tesoro**

Este juego se basa en ir escribiendo coordenadas para buscar el tesoro escondido en un tablero 11x11. 

El tesoro se esconde aleatoriamente gracias a este código:

```
posicion *res=tesoro;
srand(time(NULL));
res->x=rand() % 10+0;
```

Estas coordenadas, introducidas por el usuario, serán almacenadas en el programa y se encargarán de 'desplazar' la posición del jugador por el tablero:

```
posicion *t=tesoro,*u=usuario;
u->x=u->y=0;
```

![](https://github.com/aigora/twE105-cafranpa/blob/master/images/CapturaTesoro1.PNG)

***

4. ### **Ficheros implementados en el programa** 

(bola del ocho, recetario, questionary.)




***

5. ### **Funciones implementadas en el programa** 




***

6. ### **Guía para el uso de _PROCRASTINADOR 3000_** 

A pesar de la sencillez del programa, creemos necesaria una guía para que todo usuario jugador pueda disfrutar del juego desde el minuto 0.

El programa comienza preguntando el nombre de usuario con el cual el jugador desee identificarse. A continuación, 




***
