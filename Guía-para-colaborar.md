**Recomendamos familiarizarte con el [funcionamiento del launcher](https://github.com/PlayJamDevs/PlayJamLauncher/wiki/Funcionamiento-del-launcher) antes de continuar.**

**Recomendamos también que [utilices los proyectos pre-armados para tu engine](https://github.com/PlayJamDevs/playjamgames/releases), para así ahorrarte trabajo extra en el setup inicial**.

## Aclaraciones sobre Git

Si no estás familiarizado con **git** o la plataforma de **github**, podés subir tu juego a otra plataforma (itch.io, Gdrive) y compartir el link en nuestro [Discord](https://discord.gg/6Jf5Wp8sVE).

El **main branch esta protegido**. Esto quiere decir que para poder subir tu juego al repositorio, primero tenés que crear una branch propia y hacer un PR *(pull request)* para solicitar agregarlo.

_Si te mandaste alguna macana con el repo (puede pasar!), podés borrarlo completamente y clonarlo de vuelta, agregando los cambios que quieras hacer otra vez y repitiendo el proceso de crear branch, solicitar PR, etc._

## Subir tu juego es muy sencillo 

Lo único que tenés que tener en cuenta para que tu juego sea reconocido, es respetar la siguiente jerarquía de carpetas y archivos:

![explorer_cjWnqn7kjN](https://user-images.githubusercontent.com/111393321/186834706-68d63153-f8d9-479f-a93d-5e4f707058f5.png)

* La carpeta raiz con el nombre del juego.
* El ejecutable **nombre_del_juego.exe**.
* Una imagen llamada **cover.png** que servirá de thumbnail dentro del launcher (dimensiones recomendadas: 512x512).

Eso es todo! Ya con esa estructura tu juego debería ser reconocido por el launcher sin problemas 😬

## Qué juegos puedo hacer

En resumen, estamos buscando **minijuegos hipercasuales**, con partidas rápidas y dinámicas, gameplay sencillo y claro, y con dificultad incremental.

* Las partidas deberían durar no más de 2 minutos (1 minuto sería ideal).
* Los controles son 8 direcciones y 2 botones.
* No es necesario que los juegos tengan puntos o vidas, a menos que sea parte del gameplay (en los requerimientos técnicos explicamos por qué).
* Los juegos pueden ser en 2D y 3D, pero hacemos énfasis en 2D cuando sea posible.
* El gameplay debe iniciar directamente y lo más rápido posible. **No utilizar menús** o pantallas de opciones.
* Mantener los juegos con lenguaje apropiado y ateniéndose a las buenas costumbres.

## Requerimientos técnicos de los juegos

1. Los controles son 8 direcciones de movimiento y 2 botones. Debe estar preparado para utilizar el siguiente joystick:

![image](https://user-images.githubusercontent.com/111393321/186843761-47d8cbc3-9b49-4310-ae55-21673836f972.png)

El mapeo de los controles es el siguiente:

![image](https://user-images.githubusercontent.com/111393321/186837548-82eb23bb-e34f-42a4-8542-abb8038f71ba.png)

![image](https://user-images.githubusercontent.com/111393321/186843596-46558037-b878-4660-9b66-cb4043306032.png)

_Recomendamos mapear teclas adicionales como alternativas al joystick_.

2. El launcher utiliza los [EXIT_CODES](https://www.computerhope.com/jargon/e/exit-status.htm#:~:text=An%20exit%20status%20is%20the,exit%20status%20is%20an%20integer.)** del juego para obtener información de la partida. Es **crítico** que comprendas esta parte, ya que es lo que permite que el launcher funcione como lo hace.

![image](https://user-images.githubusercontent.com/111393321/186844107-88a82cbb-4047-42da-a003-54c6918528ab.png)

* EXIT_CODE 0: Indica que la partida terminó abruptamente por alguna razón (error, el usuario cerró la aplicación, etc.).
* EXIT_CODE 1: Indica que el jugador ganó la partida.
* EXIT_CODE 2: Indica que el jugador perdió la partida.

Ejemplo: 

* El jugador ganó la partida. En el código de salida del juego, pondremos el _int_ 1. En Unity sería [Application.Quit(1)](https://docs.unity3d.com/ScriptReference/Application.Quit.html) y en Godot [get_tree().quit(1)](https://docs.godotengine.org/en/stable/tutorials/inputs/handling_quit_requests.html).

* El jugador pierde la partida. En el código de salida del juego, pondremos el _int_ 2. En Unity sería [Application.Quit(2)](https://docs.unity3d.com/ScriptReference/Application.Quit.html) y en Godot [get_tree().quit(2)](https://docs.godotengine.org/en/stable/tutorials/inputs/handling_quit_requests.html).

* La aplicación es forzada a cerrarse o la misma termina de forma inesperada. En el código de salida del juego, pondremos el _int_ 0. En Unity sería [Application.Quit(0)](https://docs.unity3d.com/ScriptReference/Application.Quit.html) y en Godot [get_tree().quit(0)](https://docs.godotengine.org/en/stable/tutorials/inputs/handling_quit_requests.html).

3. Los juegos deben estar en el lenguage español como predeterminado.

4. La aplicación debe ejecutarse **FULLSCREEN**. Podés optar por la resolución que quieras para diseñar tu juego.

5. Los juegos deben cerrarse inmediatamente con un *EXIT_CODE 0* al presionar la tecla _ESCCAPE_.

**Antes de subir tu juego es importante que verifiques que las condiciones de ganar y perder funcionen correctamente, saliéndo con los códigos esperados.**

## Configuraciones Adicionales

El launcher tiene la posibilidad de pasar argumentos a las aplicaciones que ejecuta a fin de que estas se adapten a los requerimientos de las partidas. Los argumentos son pasados como un _array de strings separados por espacios_. **Si no planeas tener tu juego en varios idiomas, podes ignorar esto**.

**Orden de los argumentos:**

1. Lenguage

**Valores de los argumentos:**

1. "ES" (por defecto) -> Alternativas: "EN".