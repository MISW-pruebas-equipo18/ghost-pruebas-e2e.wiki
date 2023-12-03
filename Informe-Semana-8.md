## Análisis de los pros/contras de las herramientas usadas
### Kraken 

**Pros** 

* El diseño de los escenarios de pruebas es un ejercicio fundamental que puede provocar un dialogo continuo con los dueños del producto, los usuarios finales y el queipo de desarrollo. Ya que BDD permite diseñar estos escenarios en conjunto y con un lenguaje del usuario. 

* Kraken permite cumplir los patrones de implementación de pruebas de extremo a extremo: Given – When – Then y page object de forma rápida e intuitiva 

* Permite validar un sistema como un todo, mezclando las funcionalidades de forma que permite el reuso de código en las descripciones de los diferentes escenarios 

* Su curva de aprendizaje es corta teniendo conocimientos previos en lenguajes como javascript y conocimientos sobre selectores css y lectura del DOM 

* La documentación que se realiza en el proceso BDD es una documentación en constante evolución y se desarrolla; un excelente insumo para conocer la aplicación 

* Permite un buen manejo en los tiempos de espera de carga para el renderizado de los elementos HTML, lo cual facilita implementar escenarios diversos y/o inestables 

* Kraken elabora reportes detalles con el paso a paso de la ejecución de los escenarios de pruebas 

* Kraken permite una automatización de pruebas de extremo a extremo con proyectos que son fáciles de mantener a la par que la aplicación bajo pruebas evoluciona. 

**Contras** 

* Tiene dependencias en a pesar de ser un proceso sencillo en su instalación presenta problemas al ejecutar. Lo que dificulta tener un arranque en el momento de implementar la solución 

* Hay poca documentación que dificultad resolver dudas rápidamente 

* Hay una limitación con respecto a los Fakernames disponibles para la generación de datos aleatorios 

* No es posible definir tamaños para los campos aleatorios generados por Faker. Por lo que algunas condiciones no se cumplen en algunos campos 

* No existe una estrategia de TearDown que permita realizar fácilmente pruebas consecutivas y limpiar datos existentes 

### Cypress 

**Pros** 

* Permite crear escenarios de prueba complejos haciendo uso casi total de la interfaz de usuario. 

* Permite ejecutar un escenario de pruebas una gran cantidad de veces a partir del uso de ciclos. 

* Perite ejecutar escenarios en modo gráfico visualizando el navegador directamente y en modo headless que ahora recursos de maquina y tiempos de ejecución. 

* Es compatible con varios navegadores lo que amplía la cobertura de compatibilidad entre navegadores, 

* Permite el uso de pool de datos generados a priori y de manera aleatoria o dinámica para la ejecución de escenarios de prueba 

**Contras** 

* Algunos casos fallan por tiempos de respuesta ya sea de la máquina o de la red, lo que generaría datos de prueba inválidos si tenemos en cuenta que se ejecuten gran cantidad de escenarios en un mismo lote en un periodo de tiempo largo, significaría que se debe volver a correr para asegurar su funcionamiento. 

* Haría falta una extensión record and replay, que permita a partir de una ejecución inicial crear el código del escenario de pruebas y a partir de allí poder realizar modificaciones para adecuar la prueba a nuestras necesidades, si bien existen herramientas record and replay, sería bueno disfrutar de toda la potencia de Cypress con esta nueva característica. 

### Resemble 



**Pros:**

1.  **Fácil de usar:** Resemble.js proporciona una interfaz simple y fácil de usar para comparar imágenes, lo que facilita su implementación en proyectos web.
    
2.  **Personalización:** Permite ajustar parámetros y configuraciones para adaptarse a las necesidades específicas del usuario, como la tolerancia de diferencia.
    
3.  **Compatible con Node.js:** Puede ejecutarse tanto en el navegador como en entornos basados en Node.js, lo que aumenta su versatilidad.
    
4.  **Código abierto:** Al ser una biblioteca de código abierto, Resemble.js permite a los desarrolladores acceder al código fuente, modificarlo según sea necesario y contribuir a su desarrollo.
    
5.  **Documentación extensa:** La documentación asociada con Resemble.js es completa y proporciona ejemplos útiles para ayudar a los desarrolladores a integrar la biblioteca en sus proyectos.
    

**Contras:**

1.  **Dependencia de entorno:** La comparación de imágenes puede ser un proceso intensivo en recursos, especialmente para grandes conjuntos de datos. Esto podría afectar el rendimiento en entornos con recursos limitados.
    
2.  **Sensibilidad a cambios menores:** Dado que Resemble.js compara imágenes píxel por píxel, puede ser sensible a cambios pequeños o insignificantes en las imágenes, lo que puede generar falsos positivos o falsos negativos en la comparación.
    
3.  **Limitaciones en la precisión:** La precisión de la comparación depende de la calidad de las imágenes y la naturaleza de las diferencias. Algunas diferencias sutiles pueden pasar desapercibidas.
    
4.  **Falta de actualizaciones recientes:** A fecha de mi última actualización en enero de 2022, Resemble.js podría no haber recibido actualizaciones recientes, lo que podría afectar su compatibilidad con las últimas tecnologías y estándares web.