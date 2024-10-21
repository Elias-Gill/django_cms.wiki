# Manual de desarrollo

Para este proyecto llegamos al acuerdo en utilizar las siguientes **dependencias**:

- [Django](Django.md)
- [Bulma](https://bulma.io/)
- [Poetry](https://python-poetry.org/) (instalar con pip)
- Python 3.11 o 3.12
- Git 
- Github
- El editor de su preferencia (ver configuracion)
- Jira

El proyecto se garantiza que se pueda correr desde la **terminal** de comandos.

## Configuracion del entorno

### Instalacion de dependencias

Primero debe asegurarse de tener instalados `python 3.11 o 3.12` y el comando `pip`
(generalmente ya viene en la instalacion de python).

Una vez que ya cuente con las dependencias necesarias debe proceder a instalar `poetry`, el
cual es el manejador de paquetes y dependencias que utilizamos en este proyecto.
Para ello puede ejecutar el siguiente comando:

```bash
pip install poetry
```

O realizar la instalacion con su manejador de paquetes en caso de estar utilizando _linux_.

Luego de instalar poetry se recomienda crear y activar un ambiente virtual, aunque no es
necesario.
Para ello consulte la documentacion oficial:
https://docs.python.org/es/3/tutorial/venv.html

Luego puede pasar a instalar las dependencias de manera automatica utilizando el comando:

```bash
poetry install
```

Poetry se encargara de descargar e instalar las versiones de librerias necesarias tanto para el
desarrollo como para el deploy de nuestro proyecto.

### Configuracion del editor

El editor para el trabajo es a libre eleccion en tanto cumpla con las siguientes
configuraciones:

- **Linter**:
  Configurar la integracion con `pylint` y `djlint` para control de estilo de codigo.
- **Formatter**:
  Configurar la integracion con `Black` para el formateo automatico de codigo.
  Ademas, configurar la integracion con `Isort` para el formateo de imports.

#### Configuracion de VSCode

Para la configuracion de VSCode se pueden instalar las siguientes extensiones:

- Pylint (by Microsoft)
- Black (by Microsoft)
- Isort (by Microsoft)
- Djlint (de Monosans)
- Python extensions package (by Microsoft, se instala automaticamente al abrir un proyecto
  python)

Luego vaya a configuraciones y realice los siguientes cambios:

- Tab size = 4
- Activar el formateado automatico activando los siguientes:
    + Format on Save
    + Format on Save Mode poner en "modificationsIfAvailable"
    + Format on Paste

Buscar informacion relacionada para otros editores.

## Convenciones de codigo

Para evitar inconvenientes con la legibilidad del codigo y para mantener un formato uniforme se
seguiran los siguientes lineamientos:

- Las recomendaciones del estandar de [python](guia_de_estilos.md)
- Nombrar las funciones, metodos y archivos con nombres en **ingles**.
- Utilizaremos **snake_case** para describir variables, funciones, metodos y nombres de
  archivos.
  Para nombrar _aplicaciones_ usaremos **KebabCase** y las guardaremos en la carpeta _modulos_.
- Utilizar _constantes_ donde se pueda.
  Evitar lo mas posible los strings _"magicos"_.

### Convencion de commits

Para mantener el historial de commits vamos a utilizar el estandar de los
[conventional commits](Conventional_commits.md).

Es preciso que los mensajes de commit sean entendibles y descriptivos.
No se aceptan mensajes de commit como "se creo una variable", "feature nueva", "solucione un
bug", "pizza con ketchup".

Un ejemplo de mensaje de commit bueno:
```txt
---- ejemplo 1 ----
feat: soporte de creacion de usuarios

Anadiendo la posibilidad de creacion de nuevos usuarios utilizando un form web.
ticket: 1209

---- ejemplo 2 ----
fix: resolviendo problemas con creacion de usuario

Resolviendo el bug de creacion de usuarios cuando la cedula es repetida
ticket: 12093
```

## Workflow

Para el workflow con las herramientas de desarrollo utilizaremos el siguiente workflow:

- Para le manejo de git y github se utilizara `trunk based`.
- TODO:
  anadir mas cosas

```
┌──────┐     ┌────────┐     ┌─────┐     ┌────────┐     ┌────────┐
│ jira │ ──> │ codigo │ ──> │ git │ ──> │ github │ ──> │ deploy │
└──────┘     └────────┘     └─────┘     └────────┘     └────────┘
```

## Testing

Para ejecutar la suit de test basta con tener todas las dependencias instaladas (ver seccion de
dependencias) y ejecutar el comando:

```bash
pytest
```

Este comando ejecutara la suit de tests y generara el informe correspondiente.

ASi tambien una github action sera desplegada a modo de correr la suit de tests al meomento de
realizar un pull request.

# Ambiente de produccion

Para el ambiente de produccion se tiene configuracioines especiales.
Para ello se requiere setear una variable de entorno llamada `PRODUCTION_DEPLOY = true`.

Con esto la configuracion especial de django para produccion sera cargada automaticamente.
Ademas de ello para hacer que funcione el sistema de notificaciones por email se requiere de
una API key de google para gmail.

### API_KEYS necesarias y variables de entorno

```bash
export DISQUS_API_KEY = "foobarfoobar"
export SENDGRID_API_KEY = "foobarfoobar"
```
