
La siguiente guía tiene como finalidad proporcionar un estándar a la hora de añadir un juego a la biblioteca del launcher.

1. [Overview](#overview)
1. [El Launcher](#launcher)
2. [Convenciones](#convenciones)
3. [Contribuir](#contribuir)

## OVERVIEW

![image](https://user-images.githubusercontent.com/22467336/178687091-640a91f9-7163-4a7a-ae7d-f825fdcfbfae.png)

El objetivo del launcher es agrupar todos los juegos desarrollados bajo una misma interfaz de fácil manejo y que nos permita configurar los métodos de ejecución de cada uno.

Su uso será exclusivamente para los eventos de la **Play Jam** y lo que queremos lograr con esto es que las personas puedan pasar a jugar los juegos y que estos se ejecuten _en cadena_, uno tras otro, a medida que la partida termina. Buscamos modos de juegos dinámicos, simples de entender, simples de jugar, pero difíciles de dominar. Los juegos de los 80 o los arcade son un excelente ejemplo de a que apuntamos.

## LAUNCHER

Para probar que tu juego funcione correctamente, podés descargar la version **release** del launcher. La primera vez saldrá un error en pantalla indicando que no hay juegos:

![image](https://user-images.githubusercontent.com/22467336/178687251-e403195f-01a5-4674-a3a0-e04a7c1590c8.png)

En ese momento, el subdirectorio **.games** será creado. Ahí mismo se colocan todos los juegos que se desean ejecutar desde el launcher.

![explorer_cX9dLn9Tet](https://user-images.githubusercontent.com/22467336/176120641-8c3c5b81-1f09-4fa5-95b2-08b3241be3f8.png)

Los juegos tienen requerimientos para que funcionen correctamente. Estos están detallados en el apartado [convenciones](#convenciones).

El archivo de configuración **config.cfg** sirve para darle un control fino al launcher, modificando su comportamiento según la necesidad de la situación. No es necesario cambiar ninguna configuración.

## CONVENCIONES

1. Los juegos deben tener la siguiente estructura:

Una carpeta contenedora

![explorer_ujT7Mr8Luh](https://user-images.githubusercontent.com/22467336/176122179-90a6709c-b0da-47bd-a680-cd512922df3f.png)

Y dentro un ejecutable **.exe** y un archivo **cover.png** de 512x512 (mínimo recomendado).

![image](https://user-images.githubusercontent.com/22467336/180123111-37c78946-c61a-4261-82fe-5baa78540c6b.png)

2. El nombre de la carpeta debe ser el nombre del juego y el mismo debe tener solamente caracteres alfanuméricos (sin espacios).

3. Los juegos **NO** deben tener menú. Deben iniciar directamente la partida. **Sí** está permitido crear un SPLASH introductorio de 3 segundos (aproximadamente). El mismo puede contener el nombre del juego, el nombre de los creadores o alguna directiva del gameplay. Buscamos mantener la continuidad de las partidas y la dinámica _(para una referencia, usá los juegos que vienen con el launcher)_.

4. Los juegos deben poder ganarse o perder. No es necesario puntaje (solo si es parte del gameplay), ya que el launcher se encargará de sumar puntos o restar vidas, dependiendo de como termine la partida (el siguiente punto aclara como).

5. La aplicación debe emplear un **exit code** específico para indicar al launcher si el jugador ganó, perdió o si hubo otro motivo para finalizar la partida. Los exit codes son los siguientes:

![image](https://user-images.githubusercontent.com/22467336/179860967-98d9669d-47c7-4a52-8826-30e207ae7b6b.png)

* EXIT CODE 0: es el código de salida por defecto para cualquier situación no contemplada por el resto.
* EXIT CODE 1: indica que el jugador ganó la partida y se le debe de sumar puntos.
* EXIT CODE 2: indica que el jugador perdió la partida y se le debe restar una vida.

6. Los controles deben estar mapeados a Joystick, con los siguientes botones:

![image](https://user-images.githubusercontent.com/22467336/183586189-96984084-eb75-4b50-901b-10f51edeb5ca.png)

Los botones serian:

* Boton X de Dualshock / XBOX A / Nintendo B
* Boton Triángulo de Dualshock / XBOX Y / Nintendo X
* Flechas direccionales (los sticks no, ya que el arcade utiliza un joystick USB con D-pad solamente.)

Sería recomendable mapear también teclas, como alternativa, en caso de algún imprevisto.

7. Los juegos **sugerimos sean en 2D** en lo posible. Deben estar preparados para jugarse con 1 palanca de direcciones y 2 botones solamente:

![image](https://user-images.githubusercontent.com/22467336/179871535-c75bef74-059a-4bc8-b41a-0228f6ab310c.png)

_(modelo real del joystick que usaremos)_
 
8. Los juegos deben finalizar al pulsar la tecla ESC **inmediatamente** con un **EXIT CODE 0**.

9. Los juegos deben apuntar a partidas rápidas. Sugerimos que no duren más de 2 minutos. Hay juegos incluidos con la descarga del launcher a modo de demostración.

10. Los juegos deben estar en ESPAÑOL.

## CONTRIBUIR

Todos los juegos deben ser subidos a la carpeta _.games_ a traves de un _pull request_.

Para probar tus juegos antes de subirlos al repositorio, podes bajarte la version _release_ del launcher.
