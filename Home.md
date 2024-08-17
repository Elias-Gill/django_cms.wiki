# Desarrollo del proyecto

Para este proyecto llegamos al acuerdo en utilizar las siguientes tecnologias:

- [Django](django.md)
- [Bulma](https://bulma.io/)

# Configuracion de su editor

El editor para el trabajo es a libre eleccion en tanto cumpla con las siguientes
configuraciones:

- **Linter**:
  configurar la integracion con `pylint` para control de estilo de codigo.
- **Formatter**:
  Configurar la integracion con `Black` para el formateo automatico de codigo.
  Ademas, configurar la integracion con `Isort` para el formateo de imports.

### VSCode

Para la configuracion de VSCode se pueden instalar las siguientes extensiones:

- Pylint (by Microsoft)
- Black (by Microsoft)
- Isort (by Microsoft)
- Python extensions package (by Microsoft, se instala automaticamente al abrir un proyecto
  python)

Luego vaya a configuraciones y realice los siguientes cambios:

- Tab size = 4
- Activar el formateado automatico activando los siguientes:
    + Format on Save
    + Format on Save Mode poner en "modificationsIfAvailable"
    + Format on Paste

Buscar informacion relacionada para otros editores.

# Convenciones de codigo

Para evitar inconvenientes con la legibilidad del codigo y para mantener un formato uniforme se
seguiran los siguientes lineamientos:

- Las recomendaciones del estandar de [python](guia_de_estilos.md)
- Utilizaremos **snake_case** para describir variables, funciones, metodos y nombres de
  archivos.
- Utilizar _constantes_ donde se pueda.
  Evitar lo mas posible strings _"magicos"_ sueltos.

## Convencion de commits

Para mantener el historial de commits vamos a utilizar el estandar de los [conventional
commits]("./Conventional commits.md").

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

TODO:
mas convenciones

# Workflow

TODO:
especificar Workflow 

```
┌──────┐     ┌────────┐     ┌─────┐     ┌────────┐     ┌────────┐
│ jira │ ──> │ codigo │ ──> │ git │ ──> │ github │ ──> │ deploy │
└──────┘     └────────┘     └─────┘     └────────┘     └────────┘
```

# Testing

TODO:
especificar formas de hacer testeo y workflow
