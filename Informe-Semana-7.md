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

## Escenarios aleatorios

| Scenario Name                                              | Description                                                                                                                                                                                                                                            |
|-----------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **POST - Create and Edit a Post with Random Title and Body**         | Given a user is logged in, when the user creates a new post with a random title and body, then the user edits the post, modifying both the title and body.                                                                                         |
| **POST - Create, Edit, and Delete a Post with Random Title and Body** | Given a user is logged in, when the user creates a new post with a random title and body, and deletes the post, then the post should no longer exist.                                                                                              |
| **POST - Put a Post as Draft and Publish It with Random Title and Body** | Given a user is logged in, when the user creates a new post with a random title and body, puts the post as a draft, and publishes the draft, then the post should be visible to the public.                                                             |
| **POST - Create, and Unpublish a Post with Random Title and Body**     | Given a user is logged in, when the user creates a new post with a random title and body, and unpublishes the post, then the post should not be visible to the public.                                                                              |
| **POST - Delete a Post Created with Random Data**                    | Given a user is logged in, when the user creates a new post with random data, and deletes the post, then the post should no longer exist.                                                                                                            |
| **MEMBERS - Create a Member with Random Name and Email**              | Given a user is logged in, when the user creates a new member with a random name and email, then the member should be successfully created.                                                                                                           |
| **MEMBERS - Create a Member with Random Name and Invalid Email**     | Given a user is logged in, when the user creates a new member with a random name and an invalid email, then the member creation should fail due to an invalid email.                                                                                   |
| **MEMBERS - Create a Member with Empty Name and Random Email**       | Given a user is logged in, when the user creates a new member with an empty name and a random email, then the member creation should fail due to an empty name.                                                                                       |
| **MEMBERS - Edit a Member with Random Name and Email**               | Given a user is logged in, when the user edits an existing member with a random name and email, then the member should be successfully edited.                                                                                                          |
| **MEMBERS - Edit a Member with Random Name and Invalid Email**      | Given a user is logged in, when the user edits an existing member with a random name and an invalid email, then the member editing should fail due to an invalid email.                                                                                |
| **MEMBERS - Edit a Member with Empty Name and Random Email**        | Given a user is logged in, when the user edits an existing member with an empty name and a random email, then the member editing should fail due to an empty name.                                                                                    |
| **MEMBERS - Delete a Member Created with Random Data**              | Given a user is logged in, when the user creates a new member with random data, and deletes the member, then the member should no longer exist.                                                                                                       |
| **TAGS - Create a Tag with Random Name and Description**            | Given a user is logged in, when the user creates a new tag with a random name and description, then the tag should be successfully created.                                                                                                            |
| **TAGS - Create a Tag with Random Name and Invalid Description**    | Given a user is logged in, when the user creates a new tag with a random name and an invalid description, then the tag creation should fail due to an invalid description.                                                                           |
| **TAGS - Create a Tag with Invalid Name and Random Description**    | Given a user is logged in, when the user creates a new tag with an invalid name and a random description, then the tag creation should fail due to an invalid name.                                                                               |
| **TAGS - Edit a Tag with Random Name and Description**               | Given a user is logged in, when the user edits an existing tag with a random name and description, then the tag should be successfully edited.                                                                                                          |
| **TAGS - Edit a Tag with Random Name and Invalid Description**      | Given a user is logged in, when the user edits an existing tag with a random name and an invalid description, then the tag editing should fail due to an invalid description.                                                                        |
| **TAGS - Edit a Tag with Invalid Name and Random Description**      | Given a user is logged in, when the user edits an existing tag with an invalid name and a random description, then the tag editing should fail due to an invalid name.                                                                            |
| **TAGS - Delete a Tag Created with Random Data**                    | Given a user is logged in, when the user creates a new tag with random data, and deletes the tag, then the tag should no longer exist.                                                                                                               |
| **PAGINAS - Create and Edit a Page with Random Title and Body**     | Given a user is logged in, when the user creates a new page with a random title and body, then the user edits the page, modifying both the title and body.                                                                                            |
| **PAGINAS - Create, Edit, and Delete a Page with Random Title and Body** | Given a user is logged in, when the user creates a new page with a random title and body, and deletes the page, then the page should no longer exist.                                                                                                |
| **PAGINAS - Put a Page as Draft and Publish It with Random Title and Body** | Given a user is logged in, when the user creates a new page with a random title and body, puts the page as a draft, and publishes the draft, then the page should be visible to the public.                                                        |
| **PAGINAS - Create, and Unpublish a Page with Random Title and Body**     | Given a user is logged in, when the user creates a new page with a random title and body, and unpublishes the page, then the page should not be visible to the public.                                                                            |
| **PAGINAS - Delete a Page Created with Random Data**                    | Given a user is logged in, when the user creates a new page with random data, and deletes the page, then the page should no longer exist.                                                                                                               |


## Pruebas realizadas con Cypress

Para el caso de la ejecución de escenarios de prueba en Cypress se aplicaron las estrategias de generación de datos correspondientes a pool de datos a-priori y escenarios de prebas ejecutados a partir de datos aleatorios, para lo cual en la carpeta fixtures se crearon archivos JSON que contienen los distintos arreglos de datos usados durante las pruebas, a continuación se evidencia la carpeta.

![image](https://github.com/MISW-pruebas-equipo18/ghost-pruebas-e2e/assets/142758558/b0dd45fa-88b1-4498-b6f3-d58df0f9ff76)

Luego de tener la base de la información procedimos a crear un nuevo apartado para las pruebas de la semana VII, lo anterior con el objetivo de mantener la estructura e información de las anteriores semanas, sin embargo, los escenarios de la semana VI fueron la base de las pruebas actuales, tomando su estructura y usandola en un iterador forEach, para cada prueba se creo un atributo id que corresponde al titulo del escenario contenido en la estrutuca "it"  de cypress

![image](https://github.com/MISW-pruebas-equipo18/ghost-pruebas-e2e/assets/142758558/d7fb8ac7-49f4-45ab-99c3-461af0b767ea)

Es necesario tener en cuenta que para mantener una estructura adecuada durante las pruebas se separaron en "it" algunos pasos con el fin de que el código fuera mucho mas sencillo de modificar en caso de ajustes y bugs, aunque este fue un comentario a corregir en las semanas pasadas, se trató de minimizar su uso como en el ejemplo a continuación, en el cual dejamos la información como estaba al principio luego de iterar sobre los datos a priori.

![image](https://github.com/MISW-pruebas-equipo18/ghost-pruebas-e2e/assets/142758558/872499d5-58fe-4296-825c-54c0f4fe3955)

Teniendo en cuenta la descripción de la semana 7 del archivo [README.MD](https://github.com/MISW-pruebas-equipo18/ghost-pruebas-e2e#readme) se ejecutaron los escenarios según las estrategias descritas anteriormente presentando los siguientes resultados:

51 escenarios ejecutados, de los cuales 35 fueron satisfactorios y 16 fueron negativos.

![image](https://github.com/MISW-pruebas-equipo18/ghost-pruebas-e2e/assets/142758558/de8c97bd-e594-4622-8c1b-b24157864227)

Adicionalmente, es de aclarar que los escenarios positivos fueron aquellos donde se identificó que aunque pudieran tener datos vacios, aleatorios o extensos son posibles en Ghost y su assert o should se cumple, mientras que los escenarios negativos el assert o should no se cumple.

![image](https://github.com/MISW-pruebas-equipo18/ghost-pruebas-e2e/assets/142758558/6311cb6d-a836-4540-a250-e6b0dac74e66)

Tal como se mencionó anteriormente, los escenarios, su descripción, la estrategia y las herramientas utiizadas se encuentran descritas en el documento [EscenariosDatosAleatorios.xlsx](https://uniandes.sharepoint.com/:x:/s/PruebasAutomatizadas220/EWG23SiQztFIq1-w4N7MiH0BHNvcpehwNgkwgyB4IKyJzw?e=xFbaEj)