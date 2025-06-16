# Estructura del Proyecto

Esta sección describe la organización de los archivos y carpetas principales de Astra Universe Partner. Ideal para quienes deseen entender el proyecto o contribuir a su desarrollo.

---

## Estructura de carpetas

```
/src
  /api            # Funciones para llamar a endpoints (axios instances)
  /components     # Componentes genéricos: Button, Card, Avatar, Loader…
  /screens
    Auth
      LoginScreen.js
      RegisterScreen.js
    Home
      MapScreen.js
      PlanetaDetailScreen.js
    Profile
      ProfileScreen.js
      EditProfileScreen.js
    Catalogs
      HabilidadesScreen.js
      MisionesScreen.js
    Offline
      LoreOfflineScreen.js
  /navigation     # Definiciones de navegadores (Stacks / Tabs)
  /context        # (Opcional) Contexto para manejar auth y user global
  /utils          # Helpers: formatFecha, validarEmail, etc.
  /assets         # Imágenes, íconos estáticos
App.js
```

## Descripción de carpetas y archivos principales
* `/api`

    Contiene funciones y configuraciones para interactuar con la API (por ejemplo, instancias de Axios).

* `/components`

    Componentes reutilizables en toda la app, como botones, tarjetas, avatares y loaders.

* `/screens`

    Contiene las pantallas principales de la app, organizadas por módulos:

   * Auth: Login y registro de usuario.
   * Home: Mapa y detalles de planetas.
   * Profile: Perfil y edición de personaje.
   * Catalogs: Listados de habilidades y misiones.
   * Offline: Lore y descripciones accesibles sin conexión.

* `/navigation`
    
    Lógica y definición de la navegación de la app (stacks, tabs).

* `/context`
    
    (Opcional) Proveedores de contexto global, por ejemplo, para autenticación o usuario.

* `/utils`
    
    Funciones utilitarias y helpers (formateo de fechas, validaciones, etc.).

* `/assets`
    
    Recursos estáticos como imágenes e íconos.

### **App.js**
    
    Punto de entrada de la aplicación. Aquí se inicializa la app y se configura la navegación principal.

***

## Buenas prácticas
* Mantener los componentes y pantallas lo más desacoplados posible.
* Reutilizar componentes desde /components para evitar duplicación de código.
* Mantener la lógica de negocio fuera de los componentes de UI cuando sea posible (utiliza /api, /utils y /context).
* Documentar las funciones y componentes principales.