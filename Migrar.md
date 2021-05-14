# Migración desde Sybase hacia Postgresql

* [Instalación de Postgresql](#instalación-de-postgresql).
* Migración desde Sybase.

  * Obtener la información y descargar.
  * Adecuar la información.
  * Errores típicos de la migración.
  * Cargar la información hacia Postgresql.
* Permisos sobre la información.
 
## Instalación de Postgresql
Existe una gran cantidad de tutoriales referentes a la instalación (ya sea emplee Windows o alguna distribución de Linux); como referente,
se le recomienda ver el artículo publicado en [DigitalOcean](https://www.digitalocean.com/community/tutorials/how-to-install-and-use-postgresql-on-ubuntu-20-04-es). De manera resumida, los pasos serán los siguientes (favor de revisar el artículo antes mencionado):
1. Instalar el paquete

`sudo apt install postgresql postgresql-contrib pgadmin4`

2. Crear al usuario que tendrá los permisos para la base de datos

`sudo -u postgres createuser --interactive`

Para el ejemplo, se supondrá se crea al usuario "Tecnol0g1c#"
