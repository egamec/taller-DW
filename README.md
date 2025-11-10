**INSTRUCCIONES PARA INSTALACIÓN Y EJECUCIÓN DEL PROYECTO**

Este proyecto crea un servidor Node.js con Express conectado a una base de datos PostgreSQL. Incluye endpoints para registrar y consultar usuarios.

**1. Requisitos previos**

Antes de iniciar, asegúrate de tener instalado:

Node.js y npm
Descarga desde: https://nodejs.org/

PostgreSQL y pgAdmin
Descarga desde: https://www.postgresql.org/download/

**2. Instalar dependencias del proyecto**

Abre una terminal dentro de la carpeta del proyecto.

Ejecuta el siguiente comando:

npm install


Esto instalará las dependencias necesarias:

express

cors

pg

**3. Configurar la base de datos PostgreSQL**
**3.1 Crear la base de datos y la tabla**

Existen dos opciones para crear la estructura de base de datos.

Opción A: Ejecutar el archivo SQL incluido

Abre pgAdmin o la consola de PostgreSQL.

Ejecuta el archivo create_database.sql:

\i ruta/completa/create_database.sql


Este archivo crea:

La base de datos usuarios_db

La tabla usuarios

Opción B: Crear la base de datos manualmente

Crear la base de datos:

CREATE DATABASE usuarios_db;


Conectarse a la base de datos:

\c usuarios_db;


Crear la tabla:

CREATE TABLE usuarios (
  id SERIAL PRIMARY KEY,
  nombre VARCHAR(50),
  correo VARCHAR(100),
  contraseña VARCHAR(100)
);

**4. Configurar credenciales de PostgreSQL**

En el archivo db.js, actualiza la configuración con tus datos reales de PostgreSQL:

password: 'tu_contraseña'


Si tu usuario, host o puerto son diferentes, modifícalos en el mismo archivo.

**5. Ejecutar el servidor**

En la terminal, dentro del proyecto, ejecuta:

npm start


Si todo está configurado correctamente, verás un mensaje indicando que el servidor está en funcionamiento y que la conexión a PostgreSQL fue exitosa.

**6. Probar la API**
Probar que el servidor responde

Abrir en el navegador:

http://localhost:3000/


Debe mostrar el mensaje indicando que el servidor funciona.

Probar consulta a la tabla usuarios

Solicitud GET:

GET http://localhost:3000/usuarios


Esto devolverá la lista de usuarios registrados.

Probar creación de usuarios

Solicitud POST:

POST http://localhost:3000/usuarios


Body en formato JSON:

{
  "nombre": "Juan",
  "correo": "juan@mail.com",
  "contraseña": "123456"
}
