# Documentación Astra Universe Partner — Backend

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
  /api
    /config         # Configuración general del backend (conexión a DB, variables globales, etc.)
    /controllers    # Lógica de negocio para cada ruta/endpoint (manejo de peticiones y respuestas)
    /middlewares    # Middlewares personalizados: autenticación, validaciones, logs, etc.
    /models         # Definición de los modelos/esquemas de datos (Mongoose)
    /routes         # Definición de los endpoints y su asociación a controladores y middlewares
    /utils          # Funciones auxiliares y helpers reutilizables
    /tests          # Tests automáticos del backend
  server.js         # Punto de entrada de la API, inicializa el servidor y monta las rutas
```

### Descripción de carpetas y archivos principales

* **/api/config**  
  Configuración de la base de datos, variables de entorno y otros parámetros globales de la app.

* **/api/controllers**  
  Implementa la lógica de negocio de cada endpoint. Aquí se procesan las peticiones, se consulta la base de datos y se preparan las respuestas.

* **/api/middlewares**  
  Funciones que se ejecutan antes de los controladores para validar, autenticar o modificar las requests/responses.

* **/api/models**  
  Definición de la estructura de los datos que se almacenan (esquemas de usuario, planeta, raza, etc.).

* **/api/routes**  
  Define todos los endpoints de la API y los asocia con sus controladores y middlewares.

* **/api/utils**  
  Helpers para operaciones comunes: manejo de errores, formateo de datos, utilidades varias.

* **/api/tests**  
  Pruebas automáticas para asegurar la calidad y seguridad del backend.

* **server.js**  
  Archivo principal que inicializa el servidor Express, conecta la base de datos y monta las rutas principales de la API.

---

## Principales endpoints

### Autenticación

#### `POST /api/auth/register` — Registro de nuevo usuario  
Crea un nuevo usuario en la plataforma.

**Body esperado**:  
```json
{
  "nombre": "string (requerido, único)",
  "email": "string (requerido, único, email válido)",
  "password": "string (requerido, mínimo 6 caracteres)"
}
```

**Respuestas**:
- `201 Created` — Usuario registrado correctamente.  
  `{ "msg": "Usuario registrado correctamente" }`
- `400 Bad Request` — Datos inválidos o usuario ya existente.

---

#### `POST /api/auth/login` — Inicio de sesión  
Permite a un usuario autenticarse y obtener un token JWT.

**Body esperado**:  
```json
{
  "nombre": "string (requerido)",
  "password": "string (requerido)"
}
```

**Respuestas**:
- `200 OK` — Inicio de sesión exitoso.  
  ```json
  {
    "msg": "Login exitoso",
    "token": "jwt_token_generado"
  }
  ```
- `400 Bad Request` — Credenciales inválidas o campos faltantes.  
  ```json
  {
    "errores": [
      { "msg": "Credenciales inválidas" }
    ]
  }
  ```

**Notas de seguridad**:
- El token JWT debe enviarse en el header `Authorization` como `Bearer <token>` para acceder a rutas protegidas.
- No se retornan datos sensibles del usuario en la respuesta.

---

### Usuarios y personajes

#### `GET /api/users/:id` — Obtener datos de usuario/personaje  
**Requiere autenticación (JWT)**.

**Header requerido:**  
```
Authorization: Bearer <token>
```

**Respuestas**:
- `200 OK` — Devuelve los datos del usuario/personaje.
- `401 Unauthorized` — Si el token es inválido o falta.

---

#### `PUT /api/users/:id` — Actualizar datos de usuario/personaje  
**Requiere autenticación (JWT)**.

**Header requerido:**  
```
Authorization: Bearer <token>
```

**Respuestas**:
- `200 OK` — Datos actualizados correctamente.
- `400 Bad Request` — Datos inválidos.
- `401 Unauthorized` — Si el token es inválido o falta.

---

### Galaxias

#### `GET /galaxias` — Listado de galaxias  
Devuelve un array con todas las galaxias existentes en la base de datos.

**Requiere autenticación (JWT)**.

**Header requerido:**  
```
Authorization: Bearer <token>
```

**Respuesta exitosa**:  
- `200 OK` — Devuelve un array de objetos con los campos: `_id`, `nombre`, `descripcion`, `imagenURL`.

```json
[
  {
    "_id": "661fc7f216c46f2bb0c48898",
    "nombre": "Vía Láctea",
    "descripcion": "Nuestra galaxia",
    "imagenURL": "https://cdn.example.com/vialactea.jpg"
  },
  {
    "_id": "661fc7f216c46f2bb0c48897",
    "nombre": "Andrómeda",
    "descripcion": "Una galaxia cercana",
    "imagenURL": "https://cdn.example.com/andromeda.jpg"
  }
]
```

**Errores posibles**:
- `401 Unauthorized` — Token JWT inválido o ausente.
- `500 Internal Server Error` — Error al acceder a la base de datos.

---

### Planetas

#### `GET /planetas` — Listado de planetas  
Devuelve un array con todos los planetas registrados.

**Requiere autenticación (JWT)**.

**Header requerido:**
```
Authorization: Bearer <token>
```

**Respuesta exitosa**:
- `200 OK` — Lista de planetas con campos como `_id`, `nombre`, `descripcion`, `coordenadasMapa`, `imagenURL`, `galaxia`.

**Errores posibles**:
- `401 Unauthorized` — Token JWT inválido o ausente.
- `500 Internal Server Error` — Error del servidor.

#### `GET /planetas/:id` — Detalles de un planeta  
Devuelve la información detallada de un planeta específico por ID.

**Requiere autenticación (JWT)**.

**Header requerido:**
```
Authorization: Bearer <token>
```

**Respuesta exitosa**:
- `200 OK` — Objeto con todos los campos del planeta incluyendo relaciones pobladas: `galaxia`, `fundadorUsuarioID`, `razasAsociadas`.

**Errores posibles**:
- `401 Unauthorized` — Token inválido o ausente.
- `404 Not Found` — El ID del planeta no existe.
- `500 Internal Server Error` — Error inesperado del servidor.

---

### Habilidades y misiones

#### `GET /api/skills` — Listado de habilidades  
Devuelve un array con todas las habilidades disponibles.

#### `GET /api/missions` — Listado de misiones  
Devuelve un array con todas las misiones disponibles.

---

## Variables de entorno importantes

Crea un archivo `.env` en la raíz del backend con las siguientes variables:

```
MONGODB_URI= # URI de tu base de datos MongoDB Atlas
JWT_SECRET= # Tu secreto para firmar JWT
FIREBASE_SERVICE_ACCOUNT_PATH= # Ruta al archivo de cuenta de servicio de Firebase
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
- Consulta el código de cada endpoint en las carpetas `/api/routes` y `/api/controllers`.
