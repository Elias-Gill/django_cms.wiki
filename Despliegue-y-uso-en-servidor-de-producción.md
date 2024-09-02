# Observaciones acerca de la VM de produccion
En el entorno de produccion ya estan absolutamente configurados gunicorn y nginx como servicios. Ya estan en estado para iniciar con el sistema operativo por lo cual al iniciar la maquina virtual ya debe estar levantado el servicio y la forma de acceder seria desde el navegador e ingresando a la ip del servidor y debe lanzar el loggin del sistema por ej: `ipdelservidor` por ejemplo puede ser 192.168.100.100. Tener en cuenta que la VM viene con ip estaticas por lo cual hay que fijarse si la red donde esta conectada es accesible y modificar los parametros de red necesatio con el comando `nmtui`. Recordar que esta VM es configurada para usarse en el entorno de virtualizacion de virtualbox.

##  Modificaciones de codigo para despliegue de nuevos features
Para realizar los despliegues luego de realizar cambios basta con reiniciar el servicio de gunicorn con el comando `systemctl restart gunicorn` ya que esta configurado gunicorn para conectarse con poetry y aplicar cambios. Para revisar que gunicorn fue reiniciado correctamente y que el servicio este activo se debe ejecutar `systemctl status gunicorn` 

## Consideraciones adicionales:
## Archivos estáticos
Si has realizado cambios en los archivos estáticos (CSS, JavaScript, imágenes), debes asegurarte de ejecutar collectstatic para recopilar los archivos estáticos y reiniciar Nginx para que sirva los nuevos archivos.

`poetry run python manage.py collectstatic`
`sudo systemctl restart nginx`

## Migraciones de base de datos:
 Si tus cambios incluyen modificaciones en el esquema de la base de datos, no olvides ejecutar las migraciones antes de reiniciar Gunicorn:

`poetry run python manage.py migrate`

## Supervisión de logs: 
Después de reiniciar Gunicorn, es buena práctica revisar los logs de Gunicorn y Nginx para asegurarte de que no haya errores:

`sudo journalctl -u gunicorn`
`sudo journalctl -u nginx`