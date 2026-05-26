# MIDTERM-BD---2026---SERVILIMAR
Este repositorio contiene la solución completa para el Primer Examen Práctico del curso de Bases de Datos (750006-C) de la Universidad del Valle. 

Incluye:
- Despliegue multi-contenedor con Docker (PostgreSQL 14 & pgAdmin 4),
- Script DDL (Estructura de la base de datos 'servilimar') con integridad referencial completa.
- Script DML (Población de datos con mínimo 10 registros lógicos por tabla).

# En esta ocasion usamos DOCKER, para relizar el ejercicio de manera eficiente.

# Para crear el DBMS se usa el siguiente comando, puedes cambiar "Steven" por el nombre que tu desees.
"docker run --name Steven -e POSTGRES_USER=ulimar -e POSTGRES_PASSWORD=ex4men_db -p 5432:5432 postgres:14"

# Para conectar el DBMS con PGADMIN se usa el siguiente comando.
(PGADMIN es el administrador de nuestra DBMS, nos permite ver de manera visual nuestra Base de Datos).

docker run --rm -p 5050:80 -e "PGADMIN_DEFAULT_EMAIL=usuario@servilimar.com" -e "PGADMIN_DEFAULT_PASSWORD=limar#123" dpage/pgadmin4

# Acceso a PGADMIN.
http://localhost:5050 ; Email: usuario@servilimar.com ; Password: limar#123

# Registro de un Nuevo Servidor.
New Server -> Connection -> Host name/address = host.docker.internal (Con esto podemos ahora si empezar a crear nuestras tablas de manera eficaz).

# DDL & DML.
Usando Query Tool podemos crear las tablas usando CREATE (DDL).
Usando este mismo comando podemos insertar los datos a estas tablas usando INSERT INTO (DML).

# Realizar busquedas.
Dentro de Query Tool, si usas SELECT * FROM "Nombre de la Tabla", podras visualizar los datos de esta misma, relizando asi tus consultas necesarias.

@Author Jhon Steven Angulo Nieves
