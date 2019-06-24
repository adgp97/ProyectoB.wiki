<p align="justify">
Como cada dirección ( X y Y) se muestrean, procesas y envían por separado, se diseñó una trama de tres bytes con cabecera distinta para diferenciar si el dato filtrado corresponde al eje X o Y. Las tramas resultantes se muestran a continuación.
</p>

### Trama de datos de la coordenada X:

<p align="center">
   <img src="https://github.com/adgp97/ProyectoB/blob/master/Wiki/trama_x.png">
</p>

### Trama de datos de la coordenada Y:

<p align="center">
   <img src="https://github.com/adgp97/ProyectoB/blob/master/Wiki/trama_y.png">
</p>

<p align="justify">
La diferencia entre las dos tramas es que la del eje X empieza con 10 y la del eje Y con 11. Seguido a estos bits, se tienen los bits de los sensores digitales (pulsadores) y por último, parte de los bits de la data. Las cabeceras de los bytes 2 y 3 son iguales (10 para el segundo byte y 01 para el tercero) seguido de los bits de la data.
</p>
