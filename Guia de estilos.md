# Convenciones de Código en Python

Este documento ofrece una guía sobre las mejores prácticas y convenciones recomendadas para
escribir código en Python.
Seguir estas convenciones ayuda a mejorar la legibilidad del código, facilita su mantenimiento
y mejora la colaboración entre desarrolladores.

**Lectura**:
https://peps.python.org/pep-0008/

## 1. Nomenclatura

### 1.1. Variables y Funciones

#### 1.1.1 Variables

Utilizar nombres descriptivos y significativos.
Evitar el uso de nombres genéricos como `i`, `j`, `x`, etc., a menos que sean índices claros
en un bucle.

Ejemplo:
```python
# Mal
i = 0

# Bien
counter = 0
```

#### 1.1.1 Funciones

Los nombres de las funciones deben ser verbos y describir claramente lo que hace la función.

Ejemplo:
```python
# Mal
def f():
    pass

# Bien
def calcular_promedio(numeros):
    return sum(numeros) / len(numeros)
```

### 1.2. Constantes

Las constantes deben estar en mayúsculas con guiones bajos si contienen más de una palabra.

Ejemplo:
```python
PI = 3.14159
```

## 2. Formateo

- **Indentación**:
  Usar **cuatro** espacios para cada nivel de indentación.

Ejemplo:
```python
def funcion_ejemplo():
    print("Hola Mundo")
```

- **Espaciado**:
  Mantener un espacio alrededor de los operadores (por ejemplo, `=`).

Ejemplo:
```python
x = 10
```

## 3. Comentarios

Los comentarios deben ser claros y útiles.
Explicar por qué se hizo algo, no solo qué se hizo.

Ejemplo:
```python
# Calcular el promedio de una lista de números
def calcular_promedio(numeros):
    suma = sum(numeros)
    cantidad = len(numeros)
    return suma / cantidad
```

## 4. Importaciones

Organizar importaciones en el siguiente orden:
bibliotecas estándar, terceros, locales.

Ejemplo:
```python
import math
from mi_modulo_personalizado import mi_funcion
```

## 5. Manejo de Excepciones

Usar excepciones específicas cuando sea posible, en lugar de capturar todas las excepciones
con `except Exception`.

Ejemplo:
```python
try:
    resultado = dividir(10, 0)
except ZeroDivisionError:
    print("No se puede dividir por cero.")
```

## 6. Documentación

Documentar funciones y clases usando docstrings.
Esto incluye una breve descripción, parámetros, valores devueltos y cualquier otra
información relevante.

Ejemplo:
```python
def calcular_promedio(numeros):
    """
    Calcula el promedio de una lista de números.

    Parámetros:
    numeros (list): Lista de números para calcular el promedio.

    Retorna:
    float: El promedio de los números.
    """
    return sum(numeros) / len(numeros)
```

Siguiendo estas convenciones, puedes asegurarte de que tu código Python sea fácil de leer,
mantener y colaborar con otros desarrolladores.
