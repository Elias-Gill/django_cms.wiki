# Sphinx

Sphinx es un generador automatico de documentacion en base a los "docs strings" (comentarios
dentro del codigo).
Sphinx es capaz de generar esta documentacion en diferentes formatos.

Para poder actualizar automaticamente las fuentes de documentacion se utiliza:

```bash
sphinx-apidoc -o docs/ modulos
```

Esto generara por nosotros los archivos de documentacion necesarios.

Ahora para poder generara archivos html de esta documentacion:

```bash
make html
```

Esto generar una carpeta `_build/` dentro de nuestro directorio de docs.
Ahi dentro se contiene las paginas html.

### Github action

Dentro del proyecto esta integrada una github action, la cual se encarga de actualizar la
documentacion de forma automatica cuando se realizan cambios en la rama `master`, por lo que no
es necesario correr los comandos anteriores para salir a produccion.

Esta github action tambien levanta una github page, la cual contiene la documentacion en linea
de nuestro proyecto.
