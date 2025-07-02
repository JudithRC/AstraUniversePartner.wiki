# Astra Universe Partner – Frontend

Bienvenido/a a la documentación técnica del frontend de **Astra Universe Partner**. Aquí encontrarás información detallada sobre la arquitectura, tecnologías, estructura del proyecto, principales flujos, buenas prácticas de desarrollo, testing y consideraciones relevantes para desarrolladores.

---

## Tecnologías principales

- **React.js** – Biblioteca principal para desarrollar la interfaz de usuario.
- **TypeScript** – Tipado estático para mayor robustez y autocompletado.
- **React Router** – Navegación y gestión de rutas.
- **Axios** – Cliente HTTP para interactuar con la API backend.
- **Vite** – Bundler rápido para desarrollo y producción.
- **CSS Modules** – Encapsulamiento de estilos a nivel de componente.
- **Vitest + Testing Library** – Testing unitario e integración de componentes React.

---

## Estructura del proyecto

```
/frontend
  /public
    img/
  /app
    /assets           # Recursos estáticos: imágenes, íconos, fuentes
    /components       # Componentes reutilizables y específicos de UI
      /_tests_        # Pruebas unitarias y de integración de componentes
    /context          # Contextos globales (auth, theme, etc.)
    /navigation       # Configuración de rutas y navegación
    /routes           # Declaración de rutas y layouts principales
    /screens          # Vistas/páginas principales de la app
    /services         # Lógica de acceso a la API y servicios externos
    /utils            # Funciones auxiliares y validaciones
    App.tsx           # Componente raíz: providers, rutas, layout global
    index.tsx         # Punto de entrada: hidrata la app en el DOM
  .env.example        # Variables de entorno requeridas
  Dockerfile          # Configuración Docker para despliegue
  README.md           # Este archivo
```

---

## Descripción de carpetas y archivos clave

- **/public**: Recursos estáticos accesibles públicamente.
- **/app/assets**: Imágenes, logos, íconos, fuentes, etc.
- **/app/components**: Componentes React reutilizables. Cada componente puede incluir su propia hoja de estilos y pruebas.
  - **/_tests_**: Pruebas unitarias y de integración de componentes, usando Vitest y Testing Library.
- **/app/context**: Contextos globales con React Context API (ej: autenticación, usuario, tema).
- **/app/navigation**: Definición de rutas, navegación anidada, breadcrumbs, etc.
- **/app/routes**: Rutas principales y layouts de la app.
- **/app/screens**: Vistas (pages) principales, cada una representa una sección completa.
- **/app/services**: Acceso a APIs, configuración de Axios, lógica de servicios externos.
- **/app/utils**: Funciones auxiliares, helpers, validaciones y formateos.
- **App.tsx**: Inicialización global de la app, configuración de contextos, rutas y layout.
- **index.tsx**: Monta el componente raíz en el DOM y arranca la app.
- **.env.example**: Plantilla de variables de entorno requeridas.
- **Dockerfile**: Para construcción y despliegue en contenedores.

---

## Principales rutas y pantallas

- `/` — Dashboard o pantalla principal
- `/login` — Inicio de sesión
- `/register` — Registro de usuario (ver detalles técnicos abajo)
- `/profile` — Perfil de usuario autenticado
- `/planets` — Listado y detalle de planetas
- `/skills` — Explorador de habilidades
- `/missions` — Listado y gestión de misiones

Cada pantalla principal está implementada como un componente en `/app/screens`. La navegación se gestiona centralmente en `/navigation` y `/routes`.

---

## Flujo técnico: pantalla de registro (`/register`)

### Descripción

El formulario de registro permite a nuevos usuarios crear una cuenta en Astra Universe Partner. El flujo incluye:

- Validación de campos en frontend antes del envío al backend.
- Mensajes de error inmediatos y claros.
- Manejo de errores backend (p.ej., email duplicado).
- Modal de éxito al finalizar el registro.

### Validaciones implementadas

- **Usuario (`nombre`)**: obligatorio.
- **Email**: obligatorio y formato válido (`/^[^\s@]+@[^\s@]+\.[^\s@]+$/`).
- **Contraseña**: obligatoria, mínimo 6 caracteres.
- **Confirmación contraseña**: obligatoria, debe coincidir con la contraseña.

### Lógica relevante

- Los errores de validación se muestran debajo de cada campo.
- Los errores globales (del backend) se muestran arriba del formulario.
- El envío del formulario se realiza vía `registerUser` (en `/services/authService`).
- El formulario utiliza `<form noValidate>` para evitar validación nativa del navegador y forzar la validación de React en tests.
- Tras el éxito, se muestra un modal de confirmación.

### Extracto de código relevante

```tsx
<form className="register-form" onSubmit={handleSubmit} noValidate>
  <input
    type="text"
    name="nombre"
    placeholder="Username"
    value={nombre}
    onChange={...}
    autoComplete="username"
  />
  {errors.nombre && <div className="error-message">{errors.nombre}</div>}

  <input
    type="email"
    name="email"
    placeholder="Email"
    value={email}
    onChange={...}
    autoComplete="email"
  />
  {errors.email && <div className="error-message">{errors.email}</div>}

  <input
    type="password"
    name="password"
    placeholder="Password"
    value={password}
    onChange={...}
    autoComplete="new-password"
  />
  {errors.password && <div className="error-message">{errors.password}</div>}

  <input
    type="password"
    name="confirmPassword"
    placeholder="Confirm Password"
    value={confirmPassword}
    onChange={...}
    autoComplete="new-password"
  />
  {errors.confirmPassword && <div className="error-message">{errors.confirmPassword}</div>}

  {errors.global && <div className="global-error-message">{errors.global.map((msg, i) => <div key={i}>{msg}</div>)}</div>}

  <button type="submit" className="register-button">Sign Up</button>
</form>
```

#### Mensajes de error gestionados

- Username is required
- Email is required
- Email is not valid
- Password is required
- Password must be at least 6 characters
- Please confirm password
- Passwords do not match
- (Errores globales del backend: p.ej., email en uso)

### Testing

- Pruebas unitarias y de integración con **Vitest + Testing Library** en `app/components/_tests_/RegisterPage.test.tsx`.
- El test cubre:
  - Renderizado de campos y botón.
  - Validaciones y visualización de errores.
  - Errores de backend mockeados.
  - Mock de la función `registerUser`.
  - Uso de `<form noValidate>` para que la validación personalizada funcione en los tests.
- Para ejecutar los tests:
  ```
  npm run test
  ```
  o, si usas Vitest en modo watch:
  ```
  npx vitest
  ```

---

## Buenas prácticas

- Componentiza todo: mantén componentes puros, desacoplados y reutilizables.
- Centraliza llamadas a la API en `/services`.
- Usa contextos globales solo cuando sea necesario.
- Pon helpers y lógica auxiliar en `/utils`.
- Usa `noValidate` en formularios que requieran validación personalizada (especialmente para tests).
- Documenta cada componente y pantalla importante (JSDoc, comentarios, o en este README).
- No subas variables sensibles al repo: usa `.env` y `.env.example`.
- Mantén y expande la cobertura de tests en pantallas y flujos clave.

---

## Ejecución y desarrollo

1. **Instalación de dependencias**
    ```bash
    npm install
    ```

2. **Ejecución en modo desarrollo**
    ```bash
    npm run dev
    ```
    Por defecto, la app estará disponible en [http://localhost:5173](http://localhost:5173).

3. **Ejecución de tests**
    ```bash
    npm run test
    ```

---

## Notas y enlaces útiles

- Amplía y actualiza la documentación a medida que evolucione la app.
- Navega el código fuente de cada pantalla en `/screens` y componentes en `/components`.
- Los tests del registro de usuario están en `app/components/_tests_/RegisterPage.test.tsx`.
- Si añades rutas, flujos o contextos nuevos, documenta aquí la decisión y su lógica.
- Si tienes dudas sobre patrones de React, testing o arquitectura, consulta las guías internas del equipo o abre una issue.

---