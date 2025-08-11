# SeguViaje

## Por: Alejandro Naranjo Marin

### Preguntas:

#### ¿Qué entiendes por “endpoint” en el contexto de una API?
Un endpoint bajo el contexto de una API es una direccion (URL) especifica que representa un punto de acceso en el que se puede acceder al contenido y funcionalidades de la API.

#### ¿Cuál es la diferencia entre un endpoint público y uno privado?
Ademas de que a uno publico cualquier persona puede acceder, su uso comun es para mostrar datos generales de acceso libre como listas, noticias, etc.
Por otro lado el acceso a uno privado requiere una autorización como API keys, tokens JWT, etc, y su uso normalmente es para datos sensibles o que cambian el estado del sistema.

#### ¿Qué información de un usuario consideras confidencial y no debería exponerse?
Considero que informacion como contraceñas, numeros personales, numeros de documento, correos electronicos, direcciones, e informaciones financieras son de las cosas que deberian ser mejor resguardadas y no ser expuestas, aunque puede que en casos muy especificos se puedan mostrar algunas como numeros de telefonos y direcciones dependiendo de la funcionalidad del programa.

#### ¿Por qué es importante definir bien los métodos HTTP (GET, POST, PUT/PATCH, DELETE) en cada endpoint?
Porque comunican la intencion y el comportamiento del endpoit, y eso impacta qen la claridad, seguridad, mantenibilidad y estandares de la API. Al usarlos correctamente se puede ayudar a que otros desarrolladores entiendan la API sin tener que leer toda la documentacion. 
Se debe tener en cuenta que:
GET -> Se usa para obtener datos sin modificarlos
POST -> Se usa para crear un nuevo recurso
PUT/PATCH -> Se usa para actualizar un recurso existente 
DELETE -> Se usa para eliminar un recurso

#### ¿Qué tipo de información requiere autenticación en este sistema?

