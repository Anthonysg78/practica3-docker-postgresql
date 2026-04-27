#  Práctica 3: Persistencia de Datos con Docker y PostgreSQL

##  Asignatura
Tendencias Tecnológicas

##  Estudiante
Anthony Sagbay

##  Objetivo
Analizar cómo Docker maneja la persistencia de datos en una base de datos PostgreSQL, comparando el uso de contenedores sin volumen y con volumen.

---

#  PARTE 1: Base de datos sin volumen

## 🔹 Crear contenedor PostgreSQL

docker run -d --name server_db1 -e POSTGRES_PASSWORD=1234 -p 5432:5432 postgres

---

## 🔹 Conexión a la base de datos

Se utilizó DataGrip o TablePlus con los siguientes datos:

- Host: localhost  
- Puerto: 5432  
- Usuario: postgres  
- Contraseña: 1234  

---

## 🔹 Crear base de datos

CREATE DATABASE test;

---

## 🔹 Crear tabla

CREATE TABLE customer (
    id SERIAL PRIMARY KEY,
    fullname VARCHAR(100),
    status VARCHAR(20)
);

---

## 🔹 Insertar datos

INSERT INTO customer (fullname, status)
VALUES ('Anthony Sagbay', 'activo');

---

## 🔹 Verificar datos

SELECT * FROM customer;

---

## 🔹 Eliminar contenedor

docker stop server_db1  
docker rm server_db1  

---

## 🔹 Recrear contenedor

docker run -d --name server_db1 -e POSTGRES_PASSWORD=1234 -p 5432:5432 postgres

---

## 🔹 Resultado

 La base de datos test ya no existe  
 Los datos se perdieron  

 Conclusión: Sin volumen, Docker elimina todos los datos al borrar el contenedor.

---

#  PARTE 2: Base de datos con volumen

## 🔹 Crear volumen

docker volume create pgdata

---

## 🔹 Crear contenedor con volumen

docker run -d --name server_db2 -e POSTGRES_PASSWORD=1234 -p 5433:5432 -v pgdata:/var/lib/postgresql/data postgres

---

## 🔹 Conexión a la base de datos

- Host: localhost  
- Puerto: 5433  
- Usuario: postgres  
- Contraseña: 1234  

---

## 🔹 Crear base de datos

CREATE DATABASE test;

---

## 🔹 Crear tabla

CREATE TABLE customer (
    id SERIAL PRIMARY KEY,
    fullname VARCHAR(100),
    status VARCHAR(20)
);

---

## 🔹 Insertar datos

INSERT INTO customer (fullname, status)
VALUES ('Anthony Sagbay', 'activo');

---

## 🔹 Verificar datos

SELECT * FROM customer;

---

## 🔹 Eliminar contenedor

docker stop server_db2  
docker rm server_db2  

---

## 🔹 Recrear contenedor con volumen

docker run -d --name server_db2 -e POSTGRES_PASSWORD=1234 -p 5433:5432 -v pgdata:/var/lib/postgresql/data postgres

---

## 🔹 Resultado

La base de datos test existe  
La tabla customer existe  
 Los datos se mantienen  

 Conclusión: El volumen permite la persistencia de datos.

---

#  Evidencias

A continuación se presentan capturas del proceso:

- Contenedor en ejecución (`docker ps`)
- Conexión en DataGrip / TablePlus
- Creación de la base de datos
- Creación de la tabla
- Inserción de datos
- Verificación de persistencia

Ejemplo:

![Contenedor](img/contenedor.png)
![Tabla](img/tabla.png)
![Datos](img/datos.png)

---

#  Audio

Se adjunta archivo de audio explicando lo aprendido en la práctica:

audio.mp3

---

#  Conclusión General

Docker permite ejecutar bases de datos de forma rápida y eficiente mediante contenedores.  
Sin embargo, si no se utilizan volúmenes, los datos se pierden al eliminar el contenedor.  

El uso de volúmenes es fundamental para garantizar la persistencia de la información, especialmente en entornos reales y productivos.

---

