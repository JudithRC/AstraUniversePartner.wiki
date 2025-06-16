# API y Backend

En esta sección encontrarás la información básica sobre la API y el backend que dan soporte a Astra Universe Partner.

---

## Tecnologías utilizadas

- **Node.js**  
  Entorno de ejecución para el backend.
- **Express.js**  
  Framework web para construir la API REST.
- **MongoDB**  
  Base de datos MySQL para almacenar usuarios, personajes, planetas, razas, etc.
- **JWT (JSON Web Tokens)**  
  Sistema de autenticación para gestionar sesiones de usuario.

---

## Estructura básica del backend

```
/backend
  /controllers     # Lógica de negocio y controladores de rutas
  /models          # Modelos de datos (Mongoose)
  /routes          # Definición de rutas (endpoints)
  /middlewares     # Middlewares para autenticación, validaciones, etc.
  /utils           # Funciones auxiliares
  /config          # Configuración (DB, variables de entorno)
  server.js        # Punto de entrada del servidor
```

## Principales endpoints
* Autenticación

   * POST /api/auth/register — Registro de nuevo usuario
   * POST /api/auth/login — Inicio de sesión

## Usuarios y personajes

   * GET /api/users/:id — Obtener datos de usuario/Personaje
   * PUT /api/users/:id — Actualizar datos de usuario/Personaje


## Planetas y razas

   * GET /api/planets — Listado de planetas
   * GET /api/planets/:id — Datos de un planeta
   * GET /api/races — Listado de razas
   * GET /api/races/:id — Datos de una raza

## Habilidades y misiones

   * GET /api/skills — Listado de habilidades
   * GET /api/missions — Listado de misiones

***

## Variables de entorno importantes

Crea un archivo .env en la raíz del backend con las siguientes variables:

```
PORT=3000
MONGODB_URI=mongodb://localhost:27017/astradb
JWT_SECRET=tu_clave_secreta
```
***

## Ejecución del backend

1. Instala las dependencias:

```
npm install
```

2. Inicia el servidor:

```
npm start
```

El backend quedará escuchando en el puerto definido en la variable de entorno.

***

## Notas

* Asegúrate de que MongoDB está en ejecución si usas la base de datos local.
* Amplía esta sección según evolucione la API.
* Puedes consultar el código de cada endpoint en la carpeta /routes y /controllers.
