
* [Escenarios](#Escenarios)
    * [Escenario 1](#escenario-1)
    * [Escenario 2](#escenario-2)
    * [Escenario 3](#escenario-3)
    * [Escenario 4](#escenario-4)
    * [Escenario 5](#escenario-5)
    * [Escenario 6](#escenario-6)
    * [Escenario 7](#escenario-7)
    * [Escenario 8](#escenario-8)
    * [Escenario 9](#escenario-9)
    * [Escenario 10](#escenario-10)
    * [Escenario 11](#escenario-11)
    * [Escenario 12](#escenario-12)
    * [Escenario 13](#escenario-13)
    * [Escenario 14](#escenario-14)
    * [Escenario 15](#escenario-15)
    * [Escenario 16](#escenario-16)
    * [Escenario 17](#escenario-17)
    * [Escenario 18](#escenario-18)
    * [Escenario 19](#escenario-19)
    * [Escenario 20](#escenario-20)

## Escenarios

Listado de escenarios realizados con Cypress

### escenario 1

| Característica​ | Publicar y editar un Post |
|---|---|
| Escenario | Publicar y Editar un Post con Campos Inválidos |
|  | Deseo publicar un nuevo Post y luego editar sus detalles, pero esta vez introduciendo información incorrecta en algunos campos. Al guardar los cambios, espero recibir notificaciones de errores y que los cambios no se apliquen hasta que corrija los campos. Después, quiero agregar los datos válidos y asegurarme de que las modificaciones se hayan aplicado correctamente. |

### escenario 2

| Característica​ | Publicar, Editar, y Borrar un Post |
|---|---|
| Escenario | Publicar, Editar, y Borrar un Post |
|  | Como usuario, quiero publicar un nuevo Post, editarlo para introducir cambios, y luego borrarlo. Al eliminarlo, espero que el Post ya no exista en el sistema y que se refleje en el listado de Posts. |

### escenario 3

| Característica​ | Crear un post como borrador, editarlo y publicarlo |
|---|---|
| Escenario | Crear un Post, Mantenerlo como Draft, Editar y Publicar |
|  | Deseo comenzar a crear un nuevo Post y guardarlo como borrador para asegurarme de que no esté público. Luego, quiero editarlo y publicarlo, verificando que ahora sí sea visible para todos los usuarios. |

### escenario 4

| Característica​ | Listar Posts |
|---|---|
| Escenario | Verificar el Listado de Posts Inicial |
|  | Como usuario, quiero verificar el listado de Posts inicial para asegurarme de que no haya cambios. Después, planeo crear un nuevo Post y comprobar que el listado se actualice correctamente. Al borrar un Post, espero que el listado se ajuste en consecuencia, confirmando que la eliminación fue exitosa. |

### escenario 5

| Característica​ | Crear un tag |
|---|---|
| Escenario | Para difundir mis contenidos ​Como​ usuario registrado Quiero crear etiquetas con éxito |
|  | Dado que el usuario está registrado en ghost Cuando realice la validación correcta de usuario y clave y ingrese a la funcionalidad tags opción new tag y asigne un nombre, escriba una descripción y un color y salve los cambios del nueva tag Entonces se pueda visualizar en la lista de tags |

### escenario 6

| Característica​ | editar un tag |
|---|---|
| Escenario | Para actualizar la forma de organizar mis contenidos ​Como​ usuario registrado Quiero editar una etiqueta del blog |
|  | Dado que el usuario está registrado en ghost y tiene varias etiquetas creadas Cuando realice la validación correcta de usuario y clave y ingrese a la funcionalidad tags y seleccione una etiqueta del listado y modifique su nombre, descripción o color y confirme la actualización Entonces la etiqueta se visualice con los cambios realizados en el listado de etiquetas |

### escenario 7

| Característica​ | eliminar un tag |
|---|---|
| Escenario | Para actualizar la forma de organizar mis contenidos ​Como​ usuario registrado Quiero eliminar una etiqueta del blog |
|  | Dado que el usuario está registrado en ghost y tiene varias etiquetas creadas Cuando realice la validación correcta de usuario y clave y ingrese a la funcionalidad tags y seleccione una etiqueta del listado y elimine la etiqueta Entonces la etiqueta no se visualice en el listado |

### escenario 8

| Característica​ | asignar un tag |
|---|---|
| Escenario | Para organizar mis contenidos en el blog ​Como​ usuario registrado Quiero asignar una etiqueta a una página del blog |
|  | Dado que el usuario está registrado en ghost y tiene varias paginas y etiquetas creadas Cuando realice la validación correcta de usuario y clave y ingrese a la funcionalidad pages edite una pagina para agregar un tag y seleccione el botón update Entonces en el listado de tags se aumente el número de post en uno. |

### escenario 9

| Característica​ | publicar una página |
|---|---|
| Escenario | Para difundir mis contenidos ​Como​ usuario registrado Quiero publicar una página con éxito |
|  | Dado que el usuario está registrado en ghost Cuando realice la validación correcta de usuario y clave y ingrese a la funcionalidad pages opción new pages y asigne un titulo, escriba un parrafo y confirme que ha finalizado la edición de la nueva página Entonces se pueda visualizar una nueva página en el blog |
### escenario 10

| Característica​ | listar las páginas |
|---|---|
| Escenario | Para organizar mis contenidos ​Como​ usuario registrado Quiero listar las páginas del blog |
|  | Dado que el usuario está registrado en ghost y tiene varias páginas creadas Cuando realice la validación correcta de usuario y clave y ingrese a la funcionalidad pages opción new pages y seleccione el tipo de ordenamiento de las pages por la más nuevo, la más antigua Entonces el listado de páginas se pueda visualizar según el tipo de ordenamiento |

### escenario 11

| Característica​ | editar una página |
|---|---|
| Escenario | Para actualizar mis contenidos ​Como​ usuario registrado Quiero editar una página del blog  |
|  | Dado que el usuario está registrado en ghost y tiene varias páginas creadas Cuando realice la validación correcta de usuario y clave y ingrese a la funcionalidad pages y seleccione una página en la opción editar y modifique el contenido de sus párrafos y confirme la actualización Entonces la página se visualice con el ajuste realizado  |

### escenario 12

| Característica​ | des-publicar una página |
|---|---|
| Escenario | Para actualizar mis contenidos ​Como​ usuario registrado Quiero des-publicar una página con éxito |
|  | Dado que el usuario está registrado en ghost y tiene varias páginas creadas Cuando realice la validación correcta de usuario y clave y ingrese a la funcionalidad pages y seleccione una página en la lista y oprima el botón de unpublish y confirme la operación Entonces la página se encuentre en estado borrador  |

### escenario 13

| Característica​ | Inicio de sesión datos incorrectos |
|---|---|
| Escenario | Para asegurar el ingreso a la aplicación, como Staff quiero asegurar la existencia de restricciones para el ingreso de credenciales de autenticación en Ghost |
|  | DADO que se debe garantizar el acceso mediante usuario y contraseña válidos, CUANDO un usuario requiera ingresar a la aplicación con credenciales incorrectas o mediante campos vacios ENTONCES se debe restringir su ingreso hasta que suministre la información correcta |

### escenario 14

| Característica​ | Cambio de contraseña |
|---|---|
| Escenario | Para garantizar el acceso al sistema, como Staff quiero verificar el ingreso al sistema mediante el uso de credenciales actualizadas  |
|  | DADO que se debe garantizar mecanismos de seguridad para ingreso a Ghost, CUANDO un usuario realice cambio de contraseña ENTONCES se permitir el ingreso a la aplicación únicamente con la nueva contraseña |

### escenario 15

| Característica​ | Cambio de contraseña, datos incorrectos |
|---|---|
| Escenario | Para fortalecer la seguridad de la aplicación, como Staff quiero verificar que de no poder realizar el cambio de la contraseña, se pueda seguir ingresando bajo la misma definida para asegurar el acceso al sistema |
|  | DADO que es posible no saber la contraseña de un usuario para ingresar a GHOST, CUANDO un usuario haya ingresado al sistema debe restringir cambios de contraseña ENTONCES el usuario debería seguir ingrasando con su contraseña actual |

### escenario 16

| Característica​ | Cambio nombre o Alias del Staff |
|---|---|
| Escenario | Para permitir la personalización de la aplicación, como Staff quiero poder realizar el cambio del nombre asociado al usuario Staff administrador |
|  | DADO que es posible realizar el cambio en información básica del administrador, CUANDO realice un cambio del nombre completo, ENTONCES el cambio debe reflejarse de manera inmediata |

### escenario 17

| Característica​ | Agregar un nuevo miembro |
|---|---|
| Escenario | Para permitir agregar un nuevo miembro, como administrador quiero poder un nuevo miembro a la plataforma |
|  | DADO un explorador que se ubique en la pagina de miembros, CUANDO agregue un nuevo miembro, ENTONCES el nuevo usuario debe aparecer en el dashboard de miembros |

### escenario 18

| Característica​ | Editar un miembro, dato de correo |
|---|---|
| Escenario | Para cambiar la info de un miembro, como administrador quiero poder editar la informacion de nombre de ese miembro |
|  | DADO un explorador que se ubique en la pagina de miembros, CUANDO edite la informacion de correo de un miembro, ENTONCES el nuevo usuario debe aparecer en el dashboard de miembros con el nuevo correo |


### escenario 19

| Característica​ |Staff, invitar un miembro al staff |
|---|---|
| Escenario | Para incrementar los miembros del staff, como administrador quiero poder invitar un nuevo miembro |
|  | DADO un explorador que se ubique en la pagina de staff, CUANDO le de click al boton de invitar miembros, ENTONCES debo poder llenar el campo de correo de ese nuevo miembro del staff en una nueva ventana |

### escenario 20

| Característica​ |Staff, los comentarios deberian estar activos en la sección de notificaciones de correo del profile del owner |
|---|---|
| Escenario | Para poder tener opciones de notificacion de comentarios, como administrador quiero poder tener activo los comments en la seccion de notificaciones de un usuario con rol owner |
|  | DADO un explorador que se ubique en la pagina de staff, CUANDO le de click al boton de view profile de un owner, ENTONCES debo poder visualizar el profile y ver activo las notificaciones de comentarios |


