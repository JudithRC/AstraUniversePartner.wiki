# Estructura del Proyecto

Esta sección describe la organización de los archivos y carpetas principales del proyecto. Es ideal para quienes deseen entender el proyecto o contribuir a su desarrollo.

---

## Estructura de carpetas

```
/backend
  /config        # Configuración de la aplicación: conexión a BD, variables globales, etc.
  /controllers   # Lógica para responder a las rutas de la API (controladores de recursos)
  /middlewares   # Middlewares personalizados: autenticación, validaciones, logs, etc.
  /models        # Definición de los modelos de datos/esquemas (ej: Mongoose)
  /routes        # Definición de endpoints y asociación a controladores
  /utils         # Helpers y funciones auxiliares reutilizables
  server.js      # Entry point del backend, inicializa el servidor y la API
  .env.example   # Variables de entorno de ejemplo para desarrollo o producción

/frontend
  /public        # Archivos públicos estáticos (favicon, manifest, imágenes públicas)
  /src
    /assets         # Recursos estáticos: imágenes, fuentes, estilos globales
    /components     # Componentes reutilizables de React (botones, cards, loaders, etc.)
    /context        # Providers y contextos globales de React (ej: auth, tema)
    /navigation     # Configuración y componentes para la navegación de la app
    /routes         # Definición de rutas principales, layouts y vistas anidadas
    /screens        # Vistas principales (pages) de la aplicación
    /services       # Lógica de consumo de APIs y servicios externos
    /utils          # Helpers y utilidades generales (formateo, validaciones, etc.)
    App.tsx         # Componente raíz de la app; configura providers, rutas y layouts globales
    index.tsx       # Punto de entrada; monta la app en el DOM
  .env.example   # Variables de entorno de ejemplo para frontend
  Dockerfile     # Configuración para contenedores Docker (frontend)
  README.md      # Documentación y guía básica de uso

.gitignore        # Archivos/carpetas ignorados por Git
Dockerfile        # Configuración para contenedores Docker (backend)
LICENSE           # Licencia del proyecto
README.md         # Documentación general del proyecto
```

---

## Descripción de carpetas y archivos principales

### `/backend`

* **/config**  
  Configuración general del backend: conexión a base de datos, variables de entorno, parámetros globales, etc.

* **/controllers**  
  Lógica asociada a cada recurso de la API. Los controladores procesan las peticiones, llaman a los modelos y devuelven respuestas.

* **/middlewares**  
  Funciones que interceptan las requests antes de llegar al controlador. Se usan para validación, autenticación, manejo de errores, logging, etc.

* **/models**  
  Definición de los modelos de datos. Aquí se describe la estructura de cada entidad de la base de datos.

* **/routes**  
  Aquí se definen los endpoints de la API y se asocian a sus controladores y middlewares.

* **/utils**  
  Helpers y utilidades de uso general en el backend.

* **server.js**  
  Entry point de la API: inicializa el servidor, configura middlewares globales y monta las rutas.

* **.env.example**  
  Variables de entorno de ejemplo necesarias para ejecutar el backend.

---

### `/frontend`

* **/public**  
  Archivos estáticos accesibles públicamente (favicon, manifest, imágenes que no requieren procesamiento).

* **/src/assets**  
  Imágenes, fuentes, íconos y recursos estáticos usados en la app.

* **/src/components**  
  Componentes genéricos y reutilizables (botones, tarjetas, spinners, etc.).

* **/src/context**  
  Providers y contextos globales de React, como autenticación, temas o usuario global.

* **/src/navigation**  
  Lógica y definición de la navegación (React Router, navegadores anidados, breadcrumbs, etc.).

* **/src/routes**  
  Definición de las rutas principales y layouts de la app. Aquí se agrupan las rutas y se definen las jerarquías de navegación.

* **/src/screens**  
  Vistas principales (pages) de la app, cada una representa una página o sección completa.

* **/src/services**  
  Lógica para consumo de APIs, configuración de instancias de Axios, manejo de servicios externos, etc.

* **/src/utils**  
  Funciones utilitarias y helpers de uso general (formateo de datos, validaciones, etc.).

* **App.tsx**  
  Componente raíz de la app; aquí se inicializa la app, se configuran providers, rutas y layouts globales.

* **index.tsx**  
  Punto de entrada principal; monta el componente raíz en el DOM.

* **.env.example**  
  Variables de entorno de ejemplo necesarias para el frontend.

---

## Buenas prácticas

* Mantener controladores, modelos y middlewares desacoplados en el backend.
* Reutilizar componentes desde `/components` en el frontend para evitar duplicación.
* Separar lógica de negocio y de presentación en ambos entornos.
* Documentar las funciones, helpers y componentes principales.
* Mantener la configuración y las credenciales sensibles fuera del código fuente (usar variables de entorno).
* Utilizar `/services` para centralizar la comunicación con APIs externas.

