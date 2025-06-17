# Frontend y Aplicación Web

En esta sección encontrarás la información básica sobre el frontend que da soporte a Astra Universe Partner.

---

## Tecnologías utilizadas

- **React.js**  
  Biblioteca principal para construir la interfaz de usuario.
- **React Router**  
  Librería para manejo de rutas y navegación.
- **TypeScript**  
  Superset de JavaScript para tipado estático.
- **Axios**  
  Cliente HTTP para consumir la API backend.
- **Vite**  
  Herramienta para desarrollo y construcción rápida del proyecto.
- **CSS Modules / Styled Components**  
  (Opcional, según el caso) Para estilos y diseño.

---

## Estructura básica del frontend

```
/frontend
  /public             # Archivos públicos (favicon, index.html, imágenes públicas)
  /src
    /assets           # Imágenes, íconos y recursos estáticos usados en la app
    /components       # Componentes reutilizables de UI (botones, tarjetas, formularios, etc.)
    /context          # Providers y contextos globales (auth, theme, etc.)
    /navigation       # Configuración de navegación y routers
    /routes           # Definición de rutas y layouts principales de la app
    /screens          # Vistas principales (pages) de la aplicación
    /services         # Lógica de consumo de APIs y servicios externos (axios, etc.)
    /utils            # Helpers y utilidades generales (formateo, validaciones, etc.)
    App.tsx           # Componente raíz de la app; configura providers, rutas y layouts globales
    index.tsx         # Punto de entrada; monta el componente raíz en el DOM
  .env.example        # Variables de entorno de ejemplo necesarias para el frontend
  Dockerfile          # Configuración para contenedores Docker (frontend)
  README.md           # Documentación y guía básica de uso
```

---

## Descripción de carpetas y archivos principales

* **/public**  
  Archivos estáticos accesibles públicamente (favicon, index.html, imágenes públicas).

* **/src/assets**  
  Imágenes, fuentes y recursos estáticos.

* **/src/components**  
  Componentes genericos y reutilizables de la interfaz de usuario.

* **/src/context**  
  Providers de contexto global para manejar estados compartidos (ej: autenticación, usuario, tema).

* **/src/navigation**  
  Lógica y definición de la navegación (React Router, navegadores anidados, breadcrumbs, etc.).

* **/src/routes**  
  Definición de las rutas principales y layouts de la app. Aquí se agrupan las rutas y se definen jerarquías de navegación.

* **/src/screens**  
  Vistas principales (pages) de la app, cada una representa una página o sección completa.

* **/src/services**  
  Lógica de consumo de APIs, configuración de instancias de Axios, manejo de servicios externos, etc.

* **/src/utils**  
  Helpers y utilidades generales (formateo de datos, validaciones, etc.).

* **App.tsx**  
  Componente raíz de la app; aquí se inicializa la app, se configuran providers, rutas y layouts globales.

* **index.tsx**  
  Punto de entrada principal; monta el componente raíz en el DOM.

* **.env.example**  
  Variables de entorno de ejemplo necesarias para el frontend.

---

## Principales rutas y pantallas

- `/` — Página principal o dashboard
- `/login` — Pantalla de inicio de sesión
- `/register` — Pantalla de registro de usuario
- `/profile` — Perfil de usuario
- `/planets` — Listado y detalle de planetas
- `/skills` — Listado de habilidades
- `/missions` — Listado de misiones
- ...otras rutas relevantes según los módulos de la app

---

## Buenas prácticas

- Mantener componentes y vistas desacoplados y reutilizables.
- Centralizar llamadas a la API en `/services`.
- Gestionar el estado global de la app usando contextos cuando sea necesario.
- Utilizar `/utils` para lógica auxiliar y validaciones.
- Documentar los componentes, vistas y servicios principales.
- Mantener la configuración y las credenciales sensibles fuera del código fuente (usar variables de entorno).

---

## Ejecución del frontend

1. Instala las dependencias:
    ```
    npm install
    ```

2. Inicia el servidor de desarrollo:
    ```
    npm run dev
    ```

La aplicación estará disponible en el puerto configurado (por defecto, suele ser el 5173).

---

## Notas

- Amplía esta sección conforme evolucione la app.
- Consulta el código de cada pantalla en `/screens` y los componentes reutilizables en `/components`.