# Sistema de roles y permisos

Los roles y permisos son creados e inicializados mediante un comando que es
`initialize_permissions`.
Este comando crea los permisos necesarios del sistema, asi como los roles por defecto.

La estructura del sistema de roles se crea pensando en la posibilidad de tener roles "custom"
por parte del usuario, los cuales pueden tener un grado de tuneo fino de permisos.

### Usuario custom "UserProfile"

Para el inicio de sesion se creo un nuevo usuario custom, el cual hereda toda la funcionalidad
del usuario auth de django, pero nos evita tener que manejar modelos de perfil, signals para la
creacion y mas overhead sobre el sistema de autentication.

Este modelo custom sobreescribe al modelo auth con las anotaciones, asi que se puede seguir
desarrollando completamente igual que con el usuario auth, pero tendremos metodos y capacidades
aumentadas mediante es modelo custom.

### Anadir nuevos permisos

Los roles estan contenidos dentro del archivo `permissions.py` del modulo `Authorization`.
Dentro de este archivo se encuentra una lista de los permisos existentes, asi como unas
constantes.

Para anadir nuevos permisos es **preciso que se creen nuevas constantes**, luego podremos
agregar estos permisos nuevos dentro de la lista de permisos.

Estos permisos seran generados automaticamente al correr el comando `initialize_permissions`.

TODO:
Ver para meter en el `settings.py` del ambiente de produccion, asi no tenemos que correr
manualmente este comando cada vez.

### Anadir nuevos roles

Para anadir nuevos roles por defecto primero creamos constantes en el archivo `roles.py`.

Luego de ello debemos registrar estos roles dentro del archivo
`management/commands/initialize_permissions.py`, donde veremos una lista de roles por defecto
del sistema, ahi agregaremos los roles seguido de una lista de permisos que seran asignados a
dicho rol.

Finalmente debemos asegurarnos de que estos roles por defecto no pueden ser eliminados.
Para ello vamos al archivo `signals.py` donde agregamos a la lista de "default_roles" el nuevo
rol que creamos.
