### Comunicación Serial

<p align="justify">
Para realizar la comunicación serial se utilizó la librería de python PySerial, la cual provee de un conjunto bastante amplio y robusto de funciones que realizan las aperturas y lectura del puerto serial a partir de las funciones y objetos:
</p>

* Serial (objeto que define un puerto serial abierto para lectura en el sistema operativo)
* read(n) (lee n bytes indicados desde la instancia del puerto serial abierto)

<p align="justify">
Una vez es abierto el puerto es posible empezar a leer los datos entramados a partir de la función get_pos(). Esta función realiza el desentramado de la data haciendo uso de la función unframeData(). A partir de esta se desentrama y se realizan los ajustes de la data para obtener una lectura correcta de los datos. 
</p>

### Interfaz gráfica 

<p align="justify">
La interfaz gráfica fue diseñada haciendo uso de la librería PyGame el diseño de juegos. Esta librería trabaja utilizando objetos denominados Surface predefinidos para poder realizar la asignación de los pixeles de la pantalla. Estos objetos contienen la ubicación, color o imagen que requieran, y el tipo de superficie que se desea dibujar (circulo o rectángulo). A partir de esto es posible crear los diferentes objetos que se requieran en el juego. 
</p>

<p align="justify">
Para llevar a cabo las animaciones se lleva a cabo un bucle que refresca constantemente la pantalla desplegada por PyGame. Este bucle no contiene un tiempo de refrescamiento predefinido por lo tanto, el desarrollador deberá utilizar la función pygame.time.delay() para indicar el tiempo de refrescamiento en milisegundos. Contenidos dentro de este bucle se encuentran las funciones que refrescan las posiciones y pixeles correspondientes a cada objeto creado. 
</p>

<p align="justify">
Para obtener la posición del mouse o del sensor se utiliza la librería com.py para realizar la comunicación serial con el dispositivo. Con esto es posible ubicar la “cuchilla” en la pantalla del juego. Luego, haciendo uso de la función pygame.sprite.collide_rect() es posible detectar la intersección entre las múltiples frutas y la cuchilla. Una vez que existe esta coincidencia la fruta es eliminada de la lista de frutas a ser pintadas en la pantalla. En el caso de que no exista coincidencia y la fruta caiga por si sola, esta es eliminada en un tiempo definido por sus parámetros de velocidad y aceleración asignados en el momento de la creación del objeto. La asignación de estos parámetros se hace a partir de la librería random.py sobre un rango definido de valores. 
</p>