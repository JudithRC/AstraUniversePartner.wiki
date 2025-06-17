# API y Backend

En esta sección encontrarás la información básica sobre la API y el backend que dan soporte a Astra Universe Partner.

---

## Tecnologías utilizadas

- **Node.js**  
  Entorno de ejecución para el backend.
- **Express.js**  
  Framework web para construir la API REST.
- **MongoDB**  
  Base de datos NoSQL para almacenar usuarios, personajes, planetas, razas, etc.
- **JWT (JSON Web Tokens)**  
  Sistema de autenticación para gestionar sesiones de usuario.

---

## Estructura básica del backend

```
/backend
  /config         # Configuración general del backend (conexión a DB, variables globales, etc.)
  /controllers    # Lógica de negocio para cada ruta/endpoint (manejo de peticiones y respuestas)
  /middlewares    # Middlewares personalizados: autenticación, validaciones, logs, etc.
  /models         # Definición de los modelos/esquemas de datos (Mongoose)
  /routes         # Definición de los endpoints y su asociación a controladores y middlewares
  /utils          # Funciones auxiliares y helpers reutilizables
  server.js       # Punto de entrada de la API, inicializa el servidor y monta las rutas
```

### Descripción de carpetas y archivos principales

* **/config**  
  Configuración de la base de datos, variables de entorno y otros parámetros globales de la app.

* **/controllers**  
  Implementa la lógica de negocio de cada endpoint. Aquí se procesan las peticiones, se consulta la base de datos y se preparan las respuestas.

* **/middlewares**  
  Funciones que se ejecutan antes de los controladores para validar, autenticar o modificar las requests/responses.

* **/models**  
  Definición de la estructura de los datos que se almacenan (esquemas de usuario, planeta, raza, etc.).

* **/routes**  
  Define todos los endpoints de la API y los asocia con sus controladores y middlewares.

* **/utils**  
  Helpers para operaciones comunes: manejo de errores, formateo de datos, utilidades varias.

* **server.js**  
  Archivo principal que inicializa el servidor Express, conecta la base de datos y monta las rutas.

---

## Principales endpoints

### Autenticación

- `POST /api/auth/register` — Registro de nuevo usuario  
- `POST /api/auth/login` — Inicio de sesión

### Usuarios y personajes

- `GET /api/users/:id` — Obtener datos de usuario/personaje  
- `PUT /api/users/:id` — Actualizar datos de usuario/personaje

### Planetas y razas

- `GET /api/planets` — Listado de planetas  
- `GET /api/planets/:id` — Datos de un planeta  
- `GET /api/races` — Listado de razas  
- `GET /api/races/:id` — Datos de una raza

### Habilidades y misiones

- `GET /api/skills` — Listado de habilidades  
- `GET /api/missions` — Listado de misiones

---

## Variables de entorno importantes

Crea un archivo `.env` en la raíz del backend con las siguientes variables:

```
MONGODB_URI= # URI de tu base de datos MongoDB Atlas
JWT_SECRET= # Tu secreto para firmar JWT
FIREBASE_PROJECT_ID= # ID de tu proyecto Firebase
FIREBASE_CLIENT_EMAIL= # client_email de tu cuenta de servicio Firebase
FIREBASE_PRIVATE_KEY= # private_key de tu cuenta de servicio Firebase
PORT = # Puerto en el que se ejecutará tu aplicación
```

---

## Ejecución del backend

1. Instala las dependencias:
    ```
    npm install
    ```

2. Inicia el servidor:
    ```
    npm start
    ```

Esto levantará el backend en el puerto definido en la variable de entorno `PORT`.

---

## Notas

- Asegúrate de que MongoDB está en ejecución si usas la base de datos local.
- Amplía esta sección según evolucione la API.
- Consulta el código de cada endpoint en las carpetas `/routes` y `/controllers`.