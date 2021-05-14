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
se le recomienda leer los artículos publicados en [DigitalOcean](https://www.digitalocean.com/community/tutorials/how-to-install-and-use-postgresql-on-ubuntu-20-04-es), así como el de [TecMint](https://www.tecmint.com/install-postgresql-and-pgadmin-in-ubuntu/). De forma resumida, los pasos serán los siguientes (favor de revisar los artículos antes mencionados):
1. Instalar el paquete.

`sudo apt install postgresql postgresql-contrib`

2. Crear al usuario que tendrá los permisos para la base de datos.

`sudo -u postgres createuser --interactive`

Para el ejemplo, se supondrá se crea al usuario "Tecnol0g1c#".

3. Crear la base de datos del proyecto.

`sudo -u postgres createdb bdtec`

Donde _bdtec_ para el ejemplo, será el nombre de la base de datos donde estará el proyecto. 

4. Ingresar a la consola de postgresql

`sudo su - postgres`

`psql`

5. Permitir que el usuario creado tenga facultades sobre la base 

`GRANT ALL PRIVILEGES ON DATABASE bdtec to Tecnol0g1c#;`

6. Permitir las conexiones remotas hacia la base de datos

