# Microcontrolador
Para este proyecto, se utilizó como componente principal el microcontrolador MC9S08QE128 y la tarjeda de adquisición DEMOQE128.

<p align="center">
  <img width="510" height="441" src="https://github.com/adgp97/ProyectoB/blob/dev2/Wiki/DEMOQE128%2BMC9S08QE128.png">
</p>

# Acelerómetro 
Se utilizó el acelerómetro A7621, implementado en el modulo MMA7261Q.

<p align="center">
  <img src="https://github.com/adgp97/ProyectoB/blob/dev2/Wiki/Acelerometro.png">
</p>

# Circuito de protección 

<p align="justify">
Como etapa de acondicionamiento de la señales de entrada del microcontrolador, se implementaron los siguientes circuitos de protección.
</p>

Para el ***acelerómetro***, se implementó un circuito te protección como el que se muestra a continuación para cada una de las direcciones (X y Y).

<p align="center">
  <img src="https://github.com/adgp97/ProyectoB/blob/dev2/Wiki/Analogico.PNG">
</p>

<p align="justify">
El circuito consta de un buffer realizado a partir de uno de los 4 op amps del integrado LM324, que se conecta a un diodo Zener de 3 voltios a través de una resistencia de 200 Ω. Además, se utiliza un capacitor electrolítico en la entrada de alimentación del integrado para evitar el rizado. La función del buffer es limitar la corriente que proviene de la señal analógica, mientras que el Zener se encarga de limitar la entrada de voltaje al microcontrolador a 3 voltios.
</p>

Para el caso de los sensores ***digitales***, se utilizaron los pulsadores de la tarjeta de adquisición del microcontrolador, razón por la cual no fue necesario un circuito de acondicionamiento.

# Etapa de alimentación de componentes y sensores

Para el integrado ***LM324***, se utiliza un circuito regulador como el que se muestra a continuación.

<p align="center">
  <img src="https://github.com/adgp97/ProyectoB/blob/dev2/Wiki/Regulador.PNG">
</p>

<p align="justify">
El circuito consta de un diodo de potencia que se conecta a la fuente y al regulador de 5 voltios, además de capacitores que eliminan el rizado de los voltajes de salida y de entrada. Los capacitores de 10 y 100uF son electrolíticos, el del 100pF es de tántalo. La salida es de 5 voltios.
</p>

Para el ***acelerómetro***, se utilizó un circuito como el que se muestra en la siguiente imagen.

<p align="center">
  <img src="https://github.com/adgp97/ProyectoB/blob/dev2/Wiki/Reg_acc.png">
</p>

<p align="justify">
El integrado LM217 es un regulador por ajuste de retroalimentación por divisor de voltaje. Las resistencias son escogidas de acuerdo a las especificaciones del datasheet de manera que a la salida se obtengan 3 voltios. Al igual que el caso anterior, se agregan capacitores de 10uF para mitigar el rizado en las terminales del regulador.
</p>

# Asignación de puertos
La asignación de los puertos de entrada del microcontrolador se lista a continuación.
* Canales analógicos: Eje X pin PTF0 y eje Y pin PTF1
* Canales digitales: D0 pin PTA6 y D1 pin PTA7
