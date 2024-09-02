## Sistema de roles y permisos

Los roles por defecto y los permisos del sistema son creados e inicializados de manera
automatica al realizar las migraciones.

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

Estos permisos seran generados automaticamente luego de correr las migraciones.

TODO:
Ver para meter en el `settings.py` del ambiente de produccion, asi no tenemos que correr
manualmente este comando cada vez.

### Anadir nuevos roles

Para anadir nuevos roles por defecto primero creamos constantes en el archivo `roles.py`.

Luego de ello debemos registrar estos roles dentro de la lista de roles por defecto del
sistema, ahi agregaremos los roles seguido de una lista de permisos que seran asignados a dicho
rol.

---
### ⚠️ **IMPORTANT NOTICE**

🚨🚨 **This is a big warning !** 🚨🚨

Para anadir nuevos permisos se debe seguir la siguiente convencion:

Comenzar con el nombre del modulo al que va dirigido el permiso.
Ejs:

- ROLE_VIEW_PERMISSION = "**role**_view_permission"
- ROLE_MANAGE_PERMISSION = "**role**_manage_permission"
- CATEGORY_MANAGE_PERMISSION = "**category**_manage_permission"

Tanto para constantes como especialmente al codename del permiso.
