## La sintaxis del buscador

El sistema contiene un buscador avanzado de posts, el cual soporta una sintaxis especial para
poder realizar busquedas de forma mas avanzada que solo por titulo del post.

Dicha sintaxis esta descrita a continuacion:

```txt
titulo del post [filtros]

 o 

{filtros}
```
El contenido a buscar sera buscado entre los titulos de las publicaciones de manera directa.
Los filtros son opcioneales dentro de la sintaxis.

En caso de no proporcionar un titulo de post, entonces seran aplicada la busqueda por filtros.
La cadena de busqueda no puede estar vacia ni contener solamente espacios.

Los filtros disponibles:
- \#titulo:
   actua filtrando los posts que contengan en el titulo la frase de busqueda.
   No es necesario suministrar este filtro, su uso esta pensado para las negaciones (siga
   leyendo para aprender sobre ellas).
- \#categoria:
   filtrara por la categoria que elijamos de manera que el nombre de la categoria contenga al
   string de filtrado
- \#contenido:
   buscara en el cuerpo del contenido de tal forma que buscara posts que contengan dicha
   palabra en el cuerpo.
   Las busquedas por contenido podrian tardar mas que las demas.
- \#autor:
   buscara posts que tengan el nombre del autor.
- \#tags:
   filtra posts que contengan los tags proporcionados.
   Formato `#tags: tag1,tag2,tag3`
- \#after:
   filtra posts que fueron creados despues de la fecha proporcionada.
   El formato de fecha es `dd/mm/yyyy`
- \#before:
   filtra posts que fueron creados antes de la fecha proporcionada.
   El formato de fecha es `dd/mm/yyyy`

NOTA:
las busquedas son case insensitive, es decir, se considera que `hola = HOLA = HoLa`

#### Ejemplos de uso:
```txt
futbol #categoria: deportes #before: 12/08/2024
                    ↓
todos los posts que contengan en su titulo "futbol", que la categoria contenga el nombre
"deportes" y que fueron creados antes del 12/08/2024
```

La busqueda tampoco necesita ser exacta, ya que se buscara que la cadena se contenga dentro de
los campos.
```txt
Go #contenido: bases de datos #categoria: pro #autor: elias
                    ↓
Todos los posts que contengan "Go" en el titulo, que dentro del contenido aparezca la frase
"bases de datos", que la categoria contenga "pro" (serian seleccionadas categorias como: programacion, 
propagacion, promocion) y que el autor tenga como parte del nombre "elias".
```

Para la busqueda con tags simplemente proporcionar una lista de tags separadas por comas. 
```txt
#tags: barca, madrid, 
                ↓
Todos los posts que contengan los tags "barca" o "madrid" o ambos
```

NOTA:
los tags realizan una "union", es decir, que los tags `barca, madrid` buscaran publicaciones
que contengan "barca" o "madrid" o ambos.

### Negaciones

Las busquedas tambien pueden realizarse con negaciones, de tal forma de que ignoremos ciertas
busquedas.
Esto se realiza aplicando el operador `!` despues del filtro de busqueda. 

Los campos que soportan dicho operador son:

- categoria 
- autor 
- contenido 
- titulo 

#### Ejemplos de uso:
```txt
futbol #categoria!: deportes
    ↓
todos los posts que contengan en su titulo "futbol", que NO contengan "deportes" en su
categoria.
```

Si quisieramos filtrar los titulos que NO contengan una clave de busqueda:
```txt
#titulo!: Go
                ↓
Todos los posts que NO contengan "Go" en el titulo.
```
