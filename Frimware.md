<p align="justify">
Para la creación y sintetización del proyecto, se utiliza CodeWarrior Development Studio V10.6 junto con la herramienta Processor Expert. 
</p>

<p align="justify">
Al comienzo del proyecto se seleccionó el microcontrolador MC9S08QE128 y se configuró la fuente del reloj como un oscilador externo de 50 MHz y la frecuencia del reloj del bus interno a su máximo valor,  25.16 MHz.
</p>

<p align="justify">
Se utilizaron los siguientes componentes de la librería de Processor Expert:
</p>

<li align="justify"><b>ADC</b>: conversor analógico/digital. Canal analógico 0 y 1 (coordenadas X y Y) a los puertos PTF0 y PTF1, respectivamente; resolución de 8 bits y tiempo de conversión 3.18 us.</li>
<li align="justify"><b>AsynchroSerial</b>: comunicación serial asíncrona. Ancho del buffer de salida de 8 bytes, tasa de baudios 115200.</li>
<li align="justify"><b>BitIO</b>: entrada/salida de un bit. Puertos PTA2 y PTA3 configurados como entrada y asignados a los pulsadores P0 y P1. El microcontrolador opera con lógica negativa.</li>
<li align="justify"><b>TimerInt</b>: interrupción periódica. Período de interrupción de 0.5 ms (2000 samples/s).</li>

# Diagrama de flujo del código
El código puede ser representado mediante el siguiente diagrama de flujo.

<p align="center">
  <img width="477" height="1030" src="https://github.com/adgp97/ProyectoB/blob/dev2/Wiki/diag_cod_compl_mejorado.png">
</p>


# Buffer circular

<p align="justify">
Un buffer circular es una forma particular de agregar (o sobrescribir) y extraer (o leer) datos de un arreglo, con un enfoque FIFO (first in, first out). La siguiente imagen muestra un esquema general de un buffer circular
</p>

<p align="center">
   <img src="https://github.com/adgp97/ProyectoB/blob/dev2/Wiki/circular_buffer.png">
</p>

<p align="justify">
En la imagen, se hace uso de dos apuntadores "read" y "write" cuya función es indicar el primer elemento introducido y el punto de inicio de lectura del arreglo, y la posición siguiente al último elemento introducido en donde se puede introducir el nuevo dato, respectivamente. La lectura del arreglo comienza desde la posición apuntada por "read", incrementando su valor, hasta el valor anterior a "write". De manera similar, "write" avanza hasta que se encuentra con "read". Se debe implementar una verificación para que, al llegar al final del arreglo, la siguiente posición a la que señale el apuntador sea la primera posición del arreglo.
</p>

<p align="justify">
La implmentación realizada para este proyecto es similar pero difiere en ciertos aspectos. En primer lugar, se asume que el buffer siempre esta lleno, de forma que solo hace falta utilizar un apuntador, denominado "offset", el cual indica la posición donde se va a almacenar la muestra mas reciente, sobrescribiendo el dato que existía y, al incrementar el apuntador en 1, se coloca en la posición donde se encuentra la muestra mas antigua, que es donde se comenzará a leer cuando empiece el procedimiento de filtrado. 
</p>

<p align="justify">
Claramente, cuando se inicia el proceso de muestreo, ocurrirán errores debido a que el buffer no está lleno con data útil. La frecuencia de muestreo es 2 KHz, con un filtro de 26 coeficientes, la salida del filtro será errónea durante los primeros 26 ms (el periodo de muestreo es 0.5ms, el filtrado erróneo ocurre 26 veces hasta que el buffer se llene, para cada uno de los canales dando un total de 26ms)
</p>

# Filtro digital

<p align="justify">
Se implementó el algoritmo de la convolución para realizar el proceso de filtrado. Como se mencionó anteriormente, el apuntador "offset" termina señalando a la muestra más antigua luego de que se añade una nueva. La fórmula de convolución indica que la muestra más antigua debe multiplicarse por el último elemento del arreglo de coeficientes del filtro, razón por la cual se implementó un ciclo "for" que con un índice que decrece. Adicionalmente, se debe verificar constantemente si el arreglo de muestras llegó a su fin para reiniciar el indice del arreglo y que continúe el proceso sin errores. Se incluyó la posibilidad de desactivar el filtro al presionar el pulsador PTD2 del DEMOQE128. A continuación, se muestra el código utilizado para definir la convolución y el filtrado de la señal.
</p>

```c
for (k = h_len - 1; k >= 0; k--){
     //This loop calculates the convolution given that the buffer is full.
     y += h[k]*x[offset];	//Filtering process
     offset = (offset==(h_len-1) ? 0:offset + 1);	//This checks if the offset is at the end of the array. If so, it resets. If not, it is incremented by one.
}
```

<p align="justify">
Para estimar el máximo orden del filtro que se podía implementar, se utilizó el debugger de CodeWarrior con la opción Multilink, que permite debuggear con el microcontrolador. Se establecieron dos breakpoints: uno al inicio del código y otro en la instrucción que habilita la interrupción, de manera que, si luego de habilitar la bandera de muestreo, el siguiente breakpoint volvía a ser la instrucción de habilitar la bandera, significa que la interrupción ocurrió antes de que se terminara el proceso de muestreo, filtrado y enviado por puerto serial. Se encontró que, en ocasiones, esta prueba fallaba, saltándose los breakpoints, y se implementó un contador al final del código de manera que se pudiera observar si el proceso se ejecutó satisfactoriamente antes de la siguiente interrupción. El resultado fue que el orden máximo soportado por esta implementación del filtro FIR es 25 (arreglo de 26 coeficientes).
</p>

<p align="justify">
Para generar los coeficientes se utilizó Matlab, específicamente la función "fir1" que recibe como parámetros la frecuencia de corte normalizada respecto a la frecuencia de Nyquist (mitad de la frecuencia de muestreo), el orden del filtro y el tipo de filtro. En este caso, como la frecuencia de muestreo era 2 KHz y la frecuencia de corte era 350 Hz (ancho de banda del acelerómetro), la frecuencia normalizada resultó ser 0.35.
</p> 

<p align="justify">
Por defecto, Matlab retorna los coeficientes en datos de tipo double y normalizados. Para poder realizar el proceso de filtrado más óptimamente, se normalizaron los coeficientes del filtro respecto al mayor y se multiplicaron por 127, para luego ser redondeados hacia abajo (función parte entera - floor).
</p> 


# Interrupciones periódicas

<p align="justify">
Para garantizar que las muestras sean tomadas periódicamente, se implementó una interrupción temporal cada 0.5 ms que habilita la opción de muestreo mediante la asignación de 1 a la bandera samp_flg.
</p>
