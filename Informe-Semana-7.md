## Pruebas realizadas con Kraken

Las estrategias implementadas para la generación de datos aleatorios se enfocaron en los siguientes puntos:

* Lograr generar datos de frontera validos y fuera de frontera de manera eficiente.
* Lograr obtener datos que permiten realizar ciclos o iteraciones del flujo.

## Escenarios pseudoaleatorios 

Por medio la herramienta Mockaroo se construye un esquema de datos con los siguientes campos:

![imagen](https://github.com/MISW-pruebas-equipo18/ghost-pruebas-e2e/assets/143090482/38b21b96-d2f7-43c3-af87-4d213814c0ed)

donde se establecen los limites superior mas y menos 1 para los campos titulo de una página y nombre y descripción de un tag.

Este esquema de datos es expuesto por medio de un API 

![imagen](https://github.com/MISW-pruebas-equipo18/ghost-pruebas-e2e/assets/143090482/9314e47c-5592-45b7-bed0-52e6c93c795e)

Que puede ser accedida en el siguiente enlace: https://my.api.mockaroo.com/titulos_pages_tags.json?key=ecc92df0

Los escenarios que implementan esta estrategia se encuentran en el archivo: PseudoAleatorio.feature que corresponden del 47 al 66 para mayor detalle puede consultar el inventario de escenarios: https://uniandes.sharepoint.com/:x:/s/PruebasAutomatizadas220/EWG23SiQztFIq1-w4N7MiH0BHNvcpehwNgkwgyB4IKyJzw?e=YcMV5K debe ingresar con la cuenta Uniandes

La aplicación de esta estrategia permitió identificar el issue reportado en el presente repositorio, ya que su comportamiento anormal en la ejecución de la prueba automatizada y luego las verificaciones nos permite concluir que tiene cierta inconsistencia.


## Escenarios a priori  

Por medio de la herramienta Mockaroo se construye una esquema para obtener datos de prueba generando correos y claves:

![imagen](https://github.com/MISW-pruebas-equipo18/ghost-pruebas-e2e/assets/143090482/7c200487-c139-4c97-89c5-e4060054912e)

la cual permite obtener el un archivo json:

![imagen](https://github.com/MISW-pruebas-equipo18/ghost-pruebas-e2e/assets/143090482/c5fd34b6-280a-4039-9ed7-41539f3d76d0)

Este archivo fue alojado en la carpeta Datapool del proyecto con el nombre: datosLogin.json 

![imagen](https://github.com/MISW-pruebas-equipo18/ghost-pruebas-e2e/assets/143090482/8305dac5-32bb-42da-9989-2125eb88d3a2)

Al anterior archivo le ingresamos el usuario y clave correcta que nos permite hacer la autenticación de forma correcta.

Los escenarios que implementan esta estrategia se encuentran en el archivo: apriori.feature que corresponden del 67 al 73 para mayor detalle puede consultar el inventario de escenarios: https://uniandes.sharepoint.com/:x:/s/PruebasAutomatizadas220/EWG23SiQztFIq1-w4N7MiH0BHNvcpehwNgkwgyB4IKyJzw?e=YcMV5K debe ingresar con la cuenta Uniandes

Estos datos son consultados de forma aleatoria por el escenario automatizada un máximo de de tres veces, donde se verifica que el proceso de login se exitoso.




