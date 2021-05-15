# Migración desde Sybase hacia Postgresql

* [Instalación de Postgresql](#instalación-de-postgresql).
* [Migración desde Sybase](#migración-desde-sybase).

  * [Obtener la información y descargar.](#obtener-la-información-y-descargar)
  * [Adecuar la información.](#adecuar-la-información)
  * [Cargar la información hacia Postgresql.](#cargar-la-información-hacia-postgresql)
  * Errores típicos de la migración.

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

>
>`sudo su - postgres`
>
>`psql`
>

5. Permitir que el usuario creado tenga facultades sobre la base 

`GRANT ALL PRIVILEGES ON DATABASE bdtec to Tecnol0g1c#;`

6. Permitir las conexiones remotas hacia la base de datos

`sudo vim /etc/postgresql/13/main/pg_hba.conf`

Para el ejemplo, se supondrá que la versión que tiene instalada es la 13; en caso de contar con otra versión, solamente deberá ajustar la ruta anterior por la correspondiente (no tendrá impacto alguno). 
Además, se supone el uso del editor "vim" que no necesariamente tiene instalado en su sistema; por lo que, si no está acostumbrado a emplearlo, puede emplear "nano" en su lugar (es decir, cambiar sudo _vim_ por sudo _nano_).

Una vez que esté en el archivo para ser editado, necesita modificarlo para que se observe lo siguiente:
>
> host    all             all             127.0.0.1/32            md5
>
> #IPv6 local connections:
>
> host    all             all             ::1/128                	md5
>

Hecho esto, reinicie el servicio de Postgresql

`sudo systemctl restart postgresql`

7. El siguiente paso, será el de instalar la interfaz gráfica _pgadmin4_ que le permitirá realizar acciones administrativas sobre la base de datos, o hacer acciones de consulta, respaldo, etc., para ello (suponiendo que cuenta con una distribución de Linux basada en Debian)
>
>`curl https://www.pgadmin.org/static/packages_pgadmin_org.pub | sudo apt-key add`
>
>`sudo sh -c 'echo "deb https://ftp.postgresql.org/pub/pgadmin/pgadmin4/apt/$(lsb_release -cs) pgadmin4 main" > /etc/apt/sources.list.d/pgadmin4.list && apt update'`
>

Por último, instale el paquete

`sudo apt install pgadmin4-web`

Esta acción le instalará varios paquetes que le permitirán tener instalado a pgadmin4 sobre Apache 2; en caso de que no contar con éste último (por ejemplo, porque tiene Nginx), entonces instale pgadmin4 en su lugar.

Hecho ésto, debe correr el script de configuración

`sudo /usr/pgadmin4/bin/setup-web.sh`

A fin de que únicamente el usuario que designe pueda acceder a esta interfaz gráfica. El formato del usuario autorizado debe ser tipo correo electrónico.

Para mayor información respecto a instalación, no olvide consultar el sitio oficial de [Pgadmin](https://www.pgadmin.org/download/).

## Migración desde Sybase

Una vez que cuente con Postgresql instalado, el siguiente paso será el de restaurar la base de datos con respecto a la del proyecto SII a fin de que cuente tanto con la estructura así como con las tablas requeridas para poder emplear el sistema.

### Observación

Debido a que el sistema fué creado en el Instituto Tecnológico de Ensenada (ITE), el schema empleado no es el público sino uno llamado precisamente _ITE_. Si usted llegara a cambiar el nombre del esquema, deberá entonces modificar los procedimientos almacenados a fin de que no tenga problemas al momento de buscar la información.

Una vez tenga clonado el proyecto, encontrará dentro de la carpeta _bd_ al archivo _sii.sql_, mismo que contiene la estructura necesaria para que pueda usar al sistema (obviamente, las tablas no contienen nada de información ya que el siguiente paso será el de migrar la información desde Sybase hacia su base de postgres).

Desde terminal, mueva al archivo _sii.sql_ hacia otra ruta (por ejemplo, /home/<su_usuario>/Escritorio/migracion)

`sudo mv sii.sql /home/<su_usuario>/Escritorio/migracion/sii.sql`

Aún en consola, ingrese a postgresql

`sudo -i -u postgres`

Restablezca (restaure) la base de datos

`psql -h localhost -p 5432 -U postgres -f “/home/<su_usuario>/Escritorio/migracion/sii.sql” bdtec`

Suponiendo sea _bdtec_ el nombre de la base de datos que haya creado para el proyecto. En cuestión de segundos, contará con la base de datos del proyecto lista para que pueda migrar la información y tener con SII en activo.

## Obtener la información y descargar

Las tablas creadas en la base de datos de Postgre ya contienen llaves foráneas; por lo que, posiblemente se le recomienda eliminarlas e irlas activando conforme realice las migraciones correspondientes. 

El orden que se empleó en particular durante la migración de Sybase hacia Postgre fue el siguiente:

1. Carreras.
2. Organigrama.
3. Nivel escolar.
4. Tipo materia.
5. Materias.
6. Materias carreras.
7. Estatus alumno.
8. Tipos evaluación.
9. Planes de estudio.
10. Períodos escolares.
11. Aulas.
12. Personal.
13. Alumnos.
14. Alumnos Generales.
15. Historial alumnos
16. Selección Materias.
17. Grupos.
18. Horarios.
19. Nivel de estudios.
20. Avisos reinscripción.

Las estructuras de las tablas de Sybase hacia PostgreSQL no necesariamente son exactamente iguales, ya que en varias ocasiones, se observaron columnas que no tienen nada de información; por lo que **es sumamente importante verifique las columnas de cada tabla de Postgre vs Sybase**. En la carpeta _tablas_ encontrará un archivo comprimido en el formato 7z con una imagen de las estructuras de cada tabla así como sus relaciones.

Como se empleó Linux, los programas que se emplearán serán:

* [LibreOffice](https://es.libreoffice.org/)
* [Sublime](https://www.sublimetext.com/3)

### Ejemplo de migración de tabla

El proceso que se realizará a continuación como ejemplo, es que el debe realizarse por cada tabla; por lo que, se indicará el proceso para la tabla "carreras".

#### Aviso

Cada institución puede modificar las tablas en base a sus requerimientos; la estructura presentada está en función al ITE debido a los cambios que se realizaron al sistema para irlo ajustando a sus necesidades.

#### Paso 1
Desde sybcentral, realice la consulta

`SELECT * FROM carreras`

![Consulta de carreras desde isql](https://user-images.githubusercontent.com/11702322/118344060-2b2ddf80-b4e1-11eb-9a5f-b3229c0dc226.png)

#### Paso 2 
Descargue la información como un archivo de texto (no cierre la consulta, la va a requerir)

![Seleccionar Data->Export](https://user-images.githubusercontent.com/11702322/118344308-6977ce80-b4e2-11eb-85bc-8345a9652c9c.png)

Posteriormente

![Dejar la opción delimited text file](https://user-images.githubusercontent.com/11702322/118344446-d723fa80-b4e2-11eb-8bc4-190f73938cae.png)

Guarde el archivo en la ruta /opt/sybase y preferentemente, el nombre de la tabla que esté migrando para indicarle que es extensión .txt
No olvide la codificación UTF-8

![Guardar en opt - sybase](https://user-images.githubusercontent.com/11702322/118344550-88c32b80-b4e3-11eb-97ef-dd4bef7f02e5.png)

No olvide que la ventana de isql aún se encuentra activa.

### Adecuar la información

El archivo creado está en la ruta de /opt/sybase, por lo que deberá moverlo a una nueva ubicación y cambiarle las propiedades del archivo, ya que actualmente, siendo _sybase_ el propietario de la ruta /opt/sybase/ el archivo "le pertenece". 

#### Paso 1

Mover el archivo hacia la ubicación donde esté realizando la migración (todas las anotaciones se realizan suponiendo Linux).

Desde terminal

`sudo mv /opt/sybase/carreras.txt /home/<su_usuario>/Escritorio/migracion/carreras.txt`

Ahora, para cambiar al propietario del archivo

>
>`cd /home/<su_usuario>/Escritorio/migracion/`
>
>`sudo chown <su_usuario>:<su_usuario> carreras.txt`
>

#### Paso 2

Abra el archivo empleando Sublime y agregue (rotule) cada columna de la tabla, basándose en la ventana de isql. Cada nombre de la columna, deberá ser separada por una coma.

![Abrir con sublime y agregar nombre de cada columna](https://user-images.githubusercontent.com/11702322/118380048-f9c21c00-b593-11eb-95d8-15833bf80645.png)

#### Paso 3

Desde LibreOffice Calc, seleccione "Archivo->Abrir" y seleccione el archivo correspondiente. 

En la ventana de opciones, debe marcar el recuadro de "Otros", como la figura lo muestra

![Marcar la opción otro](https://user-images.githubusercontent.com/11702322/118380166-9be20400-b594-11eb-9252-4cf728c275f0.png)

#### Paso 4

Con el archivo abierto, lo primero que debe realizar es reemplazar los espacios vacíos por el término NULL; para ello, diríjase a Editar -> Buscar y reemplazar y, en la nueva ventana, en el recuadro de _Buscar_ no escriba nada (así el sistema buscará los recuadros vacíos) y en _Reemplazar_ indique NULL, como se muestra a continuación

![Seleccione Reemplazar como NULL](https://user-images.githubusercontent.com/11702322/118380473-d2b91980-b596-11eb-9cf8-e4c7bbf82e21.png)

Seleccionar _Reemplazar todo_.

#### Paso 5

Debe ajustar las columnas del archivo al como deberán quedar las columnas en _Postgre_. Si es necesario agregar columnas o eliminar columnas, es en este paso en donde se realiza, ya que, esta será la información que deberá migrarse.

Terminado el ajuste de las columnas, ahora en Archivo -> Guardar como, seleccione un formato tipo *CSV*.

#### Paso 6

Una vez creado el archivo CSV, vuelva a abrirlo con el editor Sublime a fin de reemplazar (eliminar) el símbolo "'" que LibreOffice le anexará durante la conversión.

Para ello, en el menú busque _Find -> Replace_ donde en _Find_ deberá indicar el símbolo ' y en reemplazar, dejarlo en blanco (**NO** vaya a dar un espacio en blanco; simplemente es no indicar nada).

![Eliminar '](https://user-images.githubusercontent.com/11702322/118380674-65a68380-b598-11eb-8888-bd2681ffebcd.png)

Hecho esto, no olvide guardar el archivo.

### Cargar la información hacia Postgresql

Desde terminal, ingrese como el usuario Postgresql 

`sudo -i -u postgres`

Acceda a la base de datos

`psql -U postgres -h localhost -d bdtec`

La instrucción correspondiente a la migración, es la siguiente

`COPY "ITE".<nombre_tabla> FROM '/home/<su_usuario>/Escritorio/migracion/<archivo.csv>' DELIMITER ',' NULL AS 'NULL' CSV HEADER;`

Para el ejemplo (suponiendo es la migración para la tabla "carreras"), entonces sería algo como lo siguiente:

>COPY "ITE".carreras  FROM  '/home/ricardo/Escritorio/migracion/carreras.csv'  DELIMITER ','  NULL  AS  'NULL'  CSV  HEADER;

No olvide terminar con punto y coma (es una instrucción SQL). En caso de haber errores, el sistema le indicará la línea correspondiente al error.

Mediante esta instrucción, el copiar la información del archivo CSV hacia la tabla es realizada en segundos (suponiendo no tenga errores el archivo).

