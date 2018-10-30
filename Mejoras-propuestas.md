### Los grupos vacíos se abren automáticamente
Al destapar una casilla sin minas alrededor, automáticamente se destapan las casillas adyacentes. Esto, además de ayudar al jugador a destapar zonas enteras, crea el efecto de "abrir tablero", que es muy gratificante.


### Cuando se termina el juego, se muestran todas las minas
Al ganar o al perder la partida, se destapan todas las minas descubriendo su posición. Esto permite al jugador conocer la disposición de las minas en el tablero. Si perdió, le sirve como ayuda para entender sus fallos.


### Las casillas se pueden marcar con banderas y con interrogantes
Al hacer click derecho sobre una casilla, ésta se marca con una bandera. Haciendo sucesivos clicks derechos se cambia la marca por un interrogante y se desmarca la casilla.


### Pulsar los dos botones del ratón en una casilla descubierta destapa las de su alrededor
Además, sólo se destapan las que no estén marcadas con una bandera y, si alguna está marcada con un interrogante, no ocurre nada.


### El tablero y el botón de empezar usan imágenes en vez de texto
Cada botón y cada panel del tablero tienen un icono. Las acciones del jugador cambian los iconos.
[Los iconos se obtuvieron de aquí.](http://haikudou.blogspot.com/2015/01/a-haiku-minesweeper-update-and-theme.html)


### El juego tiene varias dificultades, y se puede crear una partida personalizada
Al inicio de cada partida se presenta un panel para elegir entre tres modos de dificultad y tres tamaños del tablero.
Además, se puede elegir introducir una cantidad arbitrada por el jugador.

La dificultad representa el número de casillas libres por cada casilla con minas. Por lo tanto, cuanto más bajo sea el número más difícil será el juego.

El tamaño representa la cantidad de casillas por lado del tablero, creando así un tablero cuadrado de número^2 casillas.

Al reiniciar una partida, el panel recuerda la configuración de la partida anterior, el jugador sólo tiene que pulsar "Aceptar" si no quiere realizar cambios.


### El primer movimiento del jugador siempre es seguro.
Como en el Buscaminas original. Para evitar la situación en la que el jugador pierde inmediatamente al empezar a jugar, si la primera vez que se destapa una casilla ésta contiene una mina, la mina se traslada a otro lugar aleatorio del tablero.

No cambia el número de minas total, la mina "busca" otro lugar que no contenga ya una mina, ni tampoco puede volver a su lugar original.


### Contador de tiempo
La esquina superior izquierda de la interfaz contiene un panel con un contador que empieza a funcionar tras el primer movimiento del jugador.

Al terminar una partida, en el panel que muestra al jugador su puntuación también aparece su tiempo de partida.