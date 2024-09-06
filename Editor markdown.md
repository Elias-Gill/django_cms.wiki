A continuacion se detatlla como funciona la implementacion del editor markdown.

Cabe mencionar que el codigo fuente de dicha implementacion esta directamente sacada del
siguiente repositorio:
[django-mdeditor](https://github.com/pylixm/django-mdeditor)

## MDeditor

Para la implementacion del editor markdown por parte del frontend se utiliza el editor
md-editor, el cual permite ademas subir imagenes.

Para conectar dicho editor en el backend, lo que se hace es exponer un endpoint donde el editor
frontend mandara las imagenes subidas.
Este endpoint se encuentra en el modulo llamado `mdeditor`:

```python
# mdeditor.views.py

import datetime
import os

from django.conf import settings
from django.http import HttpResponseForbidden, JsonResponse
from django.utils.decorators import method_decorator
from django.views import generic
from django.views.decorators.csrf import csrf_exempt

from modulos.Authorization.permissions import POST_CREATE_PERMISSION

from .configs import MDConfig

MDEDITOR_CONFIGS = MDConfig("default")

class UploadView(generic.View):
    #...

def upload_local(file_name, file_extension, upload_image):
    #...
```

Se puede observar la clase `UploadView` la cual es la vista responsable de recibir las
peticiones de subida de imagenes.
Dentro de dicha clase contamos con una funcion `upload_image`, la cual se ecnarga de guardar la
imagen dentro del sistema de archivos. 

Si deseamos subirla a un servicio de terceros, o realizar pruebas en un entorno de testing,
esta tan facil como sobreescribir dicha funcion para realizar las tareas que deseamos.

El path donde son guardadas las imagenes localmente esta definido dentro del settings.py

```python
# settings.py

MEDIA_ROOT = os.path.join(BASE_DIR, "uploads")
MEDIA_URL = "/media/"
X_FRAME_OPTIONS = "SAMEORIGIN"
```

El endpoint que se expone se encuentra en `mdeditor.urls`:
```python
urlpatterns = [
    url_func(r'^uploads/$', UploadView.as_view(), name='uploads'),
]
```

### Incorporacion con modelos

Para incorporar el editor dentro de los modelos, simplemente podemos utilizar el `field`
custom:

```python
# Create your models here.
class Post(models.Model):
    title = models.CharField(max_length=80)
    content = MDTextField(name="content")
    # ...
```

Este field nos permite generar automaticamente el editor cuando utilizamos vistas basadas en
clases.

```python
class NewPostForm(ModelForm):
    class Meta:
        model = Post
        fields = ["title", "category", "content", "status", "tags"]
```

Para poder mostrar dicha vista, la template que utilizamos es la siguiente:

```html
{% extends 'base.html' %}
{% load static %}
{% block content %}
<form method = "post" action = "./" style="margin-left: 30px">
    {% csrf_token %}
    {{ form.media }}
    {{ form.as_p }}
    <div class="form-group">
        <input type="submit" class="btn btn-primary" value="Enviar">
    </input>
    </div>
</ form>
{% endblock content %}
```

El modulo de editor en el endpoint se encarga de cargar los archivos estaticos de la carpeta
`static` de manera correcta.
