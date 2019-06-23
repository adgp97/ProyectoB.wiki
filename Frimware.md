<p align="justify">
Para la creación y sintetización del proyecto, se utiliza CodeWarrior Development Studio V10.6 junto con la herramienta Processor Expert. 
</p>

<p align="justify">
Al comienzo del proyecto se seleccionó el microcontrolador MC9S08QE128 y se configuró la fuente del reloj como un oscilador externo de 50 MHz y la frecuencia del reloj del bus interno a su máximo valor,  25.16 MHz.
</p>

<p align="justify">
Se utilizaron los siguientes componentes de la librería de Processor Expert:
</p>

<li align="justify"><b>ADC</b>: conversor analógico/digital.</li>
Canal analógico 0 y 1 (coordenadas X y Y) a los puertos PTF0 y PTF1, respectivamente; resolución de 8 bits y tiempo de conversión 3.18 us.
<li align="justify"><b>AsynchroSerial</b>: comunicación serial asíncrona. Ancho del buffer de salida de 8 bytes, tasa de baudios 115200.</li>
<li align="justify"><b>BitIO</b>: entrada/salida de un bit. Puertos PTA2 y PTA3 configurados como entrada y asignados a los pulsadores P0 y P1. El microcontrolador opera con lógica negativa.</li>
<li align="justify"><b>TimerInt</b>: interrupción periódica. Período de interrupción de 0.5 ms (2000 samples/s).</li>

# Diagrama de flujo del código

# Buffer circular

<p align="justify">
Un buffer circular es una forma particular de agregar (o sobreescribir) y extraer (o leer) datos de un arreglo, con un enfoque FIFO (first in, first out). La siguiente imagen muestra un esquema general de un buffer circular
</p>

<p align="center">
   <img src="https://github.com/adgp97/ProyectoB/blob/dev2/Wiki/circular_buffer.png">
</p>

<p align="justify">
En la imagen, se hace uso de dos apuntadores "read" y "write" cuya función es indicar el primer elemento introducido y el punto de inicio de lectura del arreglo, y la posición siguiente al último elemento introducido en donde se puede introducir el nuevo dato, respectivamente. La lectura del arreglo comienza desde la posición apuntada por "read", incrementando su valor, hasta el valor anterior a "write". De manera similar, "write" avanza hasta que se encuentra con "read". Se debe implementar una verificación para que, al llegar al final del arreglo, la siguiente posición a la que señale el apuntador sea la primera posición del arreglo.
</p>

<p align="justify">
La implmentación realizada para este proyecto es similar pero difiere en ciertos aspectos. En primer lugar, se asume que el buffer siempre esta lleno, de forma que solo hace falta utilizar un apuntador, denominado "offset", el cual indica la posición donde se va a almacenar la muestra mas reciente, sobreescribiendo el dato que existía y, al incrementar el apuntador en 1, se coloca en la posición donde se encuentra la muestra mas antigua, que es donde se comenzará a leer. 
</p>