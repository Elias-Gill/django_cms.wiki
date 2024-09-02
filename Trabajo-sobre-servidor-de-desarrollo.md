# Para trabajar sobre el sv de desarrollo
## Configuracion (gunicorn_user es un usuario del sistema se llama asi pero en el sv de desarrollo no se utiliza gunicorn)
Las configuraciones ya estan listas para utilizarse, solo es necesario ingresar como usuario gunicorn_user con su respectiva contraseña dada a los integrantes del grupo. 


1- Ir al directorio donde se encuentra el proyecto /home/gunicorn_user/proyecto_is2 

2- Una vez ubicados aqui como usuario gunicorn_user (Importante) ejecutamos `poetry shell` esto activara el entorno virtual y dependencias necesarias del proyecto.


3- Luego ejecutamos python `python manage.py runserver` y listo ya tenemos listo y podemos acceder desde el localhost por el puerto 8000


4- Para probar el funcionamiento podemos ejecutar `curl http://localhost:8000` y debe recibir respuesta 302 http 

****************************************************************************************************
**OBS: El servidor de desarrollo por el momento es una VM que corre en el entorno de VirtualBox**  *
****************************************************************************************************