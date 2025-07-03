# Astra Universe Partner – Frontend

Bienvenido/a a la documentación técnica del frontend de **Astra Universe Partner**. Aquí encontrarás información detallada sobre la arquitectura, tecnologías, estructura del proyecto, principales flujos, buenas prácticas de desarrollo, testing y consideraciones relevantes para desarrolladores.

---

## Tecnologías principales

- **React.js 19** – Biblioteca principal para desarrollar la interfaz de usuario con las últimas características.
- **TypeScript** – Tipado estático para mayor robustez y autocompletado.
- **React Router 7** – Navegación y gestión de rutas con App Router.
- **Axios** – Cliente HTTP para interactuar con la API backend.
- **Vite** – Bundler rápido para desarrollo y producción.
- **Tailwind CSS 4** – Framework CSS utility-first para estilos responsivos.
- **CSS Modules + Pure CSS** – Encapsulamiento de estilos a nivel de componente con fallbacks CSS puros.
- **Vitest + Testing Library** – Testing unitario e integración de componentes React.
- **Lucide React** – Biblioteca de iconos moderna y consistente.
- **shadcn/ui** – Componentes UI reutilizables y accesibles.

---

## Estructura del proyecto

```plaintext
/frontend
  /public
    /img
      banner.png      # Logo principal para fondos
  /app
    /components       # Componentes reutilizables y específicos de UI
      /__tests__      # Pruebas unitarias y de integración de componentes
      /ui             # Componentes base de shadcn/ui
      LandingPage.tsx # Página principal del sitio
      RegisterPage.tsx # Formulario de registro
      LoginPage.tsx   # Formulario de login (nuevo)
    /lib              # Utilidades y configuraciones
      utils.ts        # Funciones auxiliares (cn, etc.)
    /routes           # Declaración de rutas React Router 7
      home.tsx        # Ruta principal
      login.tsx       # Ruta de login (nuevo)
      register.tsx    # Ruta de registro
    /services         # Lógica de acceso a la API y servicios externos
      authService.ts  # Servicios de autenticación
    /styles           # Estilos organizados por categoría
      globals.css     # Estilos globales y variables CSS
      components.css  # Estilos de componentes reutilizables
      sections.css    # Estilos específicos de secciones
      utilities.css   # Clases utilitarias y animaciones
      register.css    # Estilos específicos del registro (Tailwind)
      register-pure.css # Estilos del registro en CSS puro
      login.css       # Estilos específicos del login (nuevo)
    page.tsx          # Página principal que renderiza LandingPage
    test-setup.ts     # Configuración global para tests
  /lib                # Utilidades compartidas (duplicado para compatibilidad)
    utils.ts
  /__tests__          # Tests de nivel raíz
    RegisterPage.test.tsx
    LoginPage.test.tsx # Tests de login (nuevo)
  .env.example        # Variables de entorno requeridas
  package.json        # Dependencias y scripts
  tsconfig.json       # Configuración TypeScript
  vite.config.ts      # Configuración Vite con React Router
  vitest.config.ts    # Configuración específica de Vitest
  vitest.setup.ts     # Setup global para Vitest
  tailwind.config.ts  # Configuración Tailwind CSS
  Dockerfile          # Configuración Docker para despliegue
  README.md           # Este archivo
```

---

## Descripción de carpetas y archivos clave

### Estructura de componentes

- **/app/components**: Componentes React reutilizables con arquitectura modular.
  - **/__tests__**: Pruebas unitarias organizadas por componente.
  - **/ui**: Componentes base de shadcn/ui (Button, Card, Badge, etc.).
  - **LandingPage.tsx**: Página principal con hero, features, CTA y footer.
  - **RegisterPage.tsx**: Formulario completo de registro con validaciones.
  - **LoginPage.tsx**: Formulario de login con validaciones y modal de éxito (nuevo).

### Estilos organizados

- **/app/styles**: Sistema de estilos modular y escalable.
  - **globals.css**: Variables CSS, estilos base y contenedores responsivos.
  - **components.css**: Estilos de componentes reutilizables (header, botones, cards).
  - **sections.css**: Estilos específicos de secciones (hero, features, footer).
  - **utilities.css**: Clases utilitarias, animaciones y helpers responsivos.
  - **register.css**: Estilos del registro usando Tailwind CSS.
  - **register-pure.css**: Versión en CSS puro para máxima compatibilidad.
  - **login.css**: Estilos específicos para la pantalla de login (nuevo).

### Servicios y utilidades

- **/app/services**: Lógica de acceso a APIs y servicios externos.
- **/app/lib** y **/lib**: Funciones auxiliares y utilidades compartidas.
- **/app/routes**: Configuración de rutas con React Router 7.

### Testing

- **/__tests__** y **/app/components/__tests__**: Pruebas organizadas por nivel.
- **vitest.config.ts**: Configuración específica de testing.
- **vitest.setup.ts**: Mocks globales y configuración de entorno de pruebas.

---

## Principales rutas y pantallas

- `/` — Landing page principal con hero, características y llamadas a la acción
- `/register` — Registro de usuario con validaciones completas
- `/login` — Inicio de sesión con validaciones, manejo de errores y modal de éxito **(implementado)**
- `/profile` — Perfil de usuario autenticado (pendiente)
- `/planets` — Explorador de planetas (pendiente)
- `/skills` — Catálogo de habilidades (pendiente)
- `/missions` — Gestión de misiones (pendiente)

---

### Login Page (`/login`)

La pantalla de login implementa un flujo completo de autenticación de usuario con:

#### Secciones principales:

- **Fondo inmersivo**: Logo semitransparente y patrones visuales.
- **Formulario centrado**: Card flotante con campos de usuario y contraseña.
- **Iconos en campos**: Lucide React para mejorar la experiencia de usuario.
- **Botón de envío**: Estado de carga y deshabilitación durante el proceso.
- **Modal de éxito**: Confirmación visual tras login exitoso.
- **Navegación**: Enlaces a registro y retorno a la landing.

#### Validaciones implementadas

```typescript
// Validaciones del formulario de login
const validate = () => {
  const newErrors: ErrorMessages = {}

  if (!nombre.trim()) newErrors.nombre = "Username is required"
  if (!password) newErrors.password = "Password is required"

  return newErrors
}
```

#### Lógica de estado y manejo de errores

```typescript
interface ErrorMessages {
  nombre?: string
  password?: string
  global?: string[]
}

// Estados del componente
const [errors, setErrors] = useState<ErrorMessages>({})
const [loading, setLoading] = useState(false)
const [successDialogOpen, setSuccessDialogOpen] = useState(false)

// Manejo de envío
const handleSubmit = async (e: React.FormEvent) => {
  e.preventDefault()
  setErrors({}) // Limpiar errores previos

  const validationErrors = validate()
  if (Object.keys(validationErrors).length > 0) {
    setErrors(validationErrors)
    return
  }

  setLoading(true)
  try {
    const result = await loginUser({ nombre, password })
    if (result.errores) {
      setErrors({ global: result.errores.map(err => err.msg) })
    } else if (result.token) {
      setSuccessDialogOpen(true)
    }
  } catch (err) {
    setErrors({ global: ["Unexpected error. Please try again later."] })
  }
  setLoading(false)
}
```

#### Características del diseño

- **Fondo visual**: Logo y patrones de fondo con gradientes.
- **Formulario accesible**: Inputs con iconos, placeholders y auto-complete.
- **Errores claros**: Mensajes de error por campo y globales.
- **Modal de éxito**: Mensaje de bienvenida tras login correcto.
- **Responsive**: Adaptado a todos los dispositivos.
- **Enlaces rápidos**: Acceso a registro y retorno a home.

#### Ejemplo de estilos modulares

```css
/* login.css */
.login-input {
  /* Estilos base para inputs de login */
}
.login-error {
  /* Estilos para mensajes de error */
}
.login-modal {
  /* Estilos para el modal de éxito */
}
```

---

## Flujo técnico: pantalla de registro (`/register`)

La pantalla de registro permite a nuevos usuarios crear una cuenta con:

- **Validaciones en tiempo real**: Errores mostrados al instante.
- **Diseño limpio y centrado**: Formulario en el centro con fondo visual.
- **Estados de carga**: Indicador visual durante el registro.
- **Manejo de errores**: Mensajes claros del backend.
- **Modal de éxito**: Confirmación tras registro exitoso.
- **Navegación a login**: Enlace directo para usuarios existentes.

### Validaciones implementadas

```typescript
// Validaciones del formulario de registro
const validate = () => {
  const newErrors: any = {}

  if (!nombre.trim()) newErrors.nombre = "Username is required"
  if (!email.trim()) newErrors.email = "Email is required"
  else if (!isValidEmail(email)) newErrors.email = "Email is not valid"
  if (!password) newErrors.password = "Password is required"
  else if (password.length < 6) newErrors.password = "Password must be at least 6 characters"
  if (!confirmPassword) newErrors.confirmPassword = "Please confirm password"
  else if (password !== confirmPassword) newErrors.confirmPassword = "Passwords do not match"

  return newErrors
}
```

### Características del diseño

- **Fondo visual**: Logo de fondo y patrones decorativos.
- **Formulario centrado**: Card flotante con campos de registro.
- **Iconos en campos**: Lucide React para mejor UX.
- **Estados visuales**: Inputs y botón deshabilitados durante carga.
- **Modal de éxito**: Mensaje de bienvenida tras registro correcto.
- **Responsive**: Adaptado a todos los tamaños de pantalla.

### Lógica de estado y manejo de errores

```typescript
// Estados del componente
const [errors, setErrors] = React.useState<any>({})
const [loading, setLoading] = React.useState(false)
const [successDialogOpen, setSuccessDialogOpen] = React.useState(false)

// Manejo de envío
const handleSubmit = async (e: React.FormEvent) => {
  e.preventDefault()
  setErrors({}) // Limpiar errores previos

  const validationErrors = validate()
  if (Object.keys(validationErrors).length > 0) {
    setErrors(validationErrors)
    return
  }

  setLoading(true)
  try {
    const result = await registerUser({ nombre, email, password })
    if (result.errores) {
      setErrors({ global: result.errores.map(err => err.msg) })
    } else if (result.token) {
      setSuccessDialogOpen(true)
    }
  } catch (err) {
    setErrors({ global: ["Unexpected error. Please try again later."] })
  }
  setLoading(false)
}
```

---

## Sistema de testing

El sistema de testing se basa en Vitest y Testing Library, permitiendo pruebas unitarias y de integración en componentes React.

### Configuración básica

- **vitest.config.ts**: Configuración principal de Vitest.
- **vitest.setup.ts**: Archivos de configuración y mocks globales.

### Ejecución de tests

- **Modo interactivo**: `npm run test:watch`
- **Modo silencioso**: `npm run test`

### Cobertura de testing

#### RegisterPage tests:

- ✅ Renderizado de campos y elementos UI
- ✅ Validaciones de formulario (campos vacíos)
- ✅ Errores de backend mostrados correctamente
- ✅ Estados de carga y deshabilitación de campos
- ✅ Modal de éxito y cierre del modal
- ✅ Navegación y enlaces correctos

#### LoginPage tests:

- ✅ Renderizado de campos y elementos UI
- ✅ Validaciones de formulario (campos vacíos)
- ✅ Estados de carga y deshabilitación de campos
- ✅ Manejo de errores del backend y errores inesperados
- ✅ Modal de éxito y cierre del modal
- ✅ Limpieza de errores en nuevos envíos
- ✅ Navegación y enlaces correctos

---

## Arquitectura de estilos

El sistema de estilos se basa en Tailwind CSS y CSS Modules, permitiendo un diseño responsivo y modular.

### Estructura de archivos CSS

- **globals.css**: Variables y estilos globales.
- **components.css**: Estilos de componentes reutilizables.
- **sections.css**: Estilos específicos de secciones.
- **utilities.css**: Clases utilitarias y animaciones.
- **register.css**: Estilos específicos del registro.
- **login.css**: Estilos específicos del login.

### Ejemplo de uso de Tailwind CSS

```tsx
<button className="bg-blue-500 text-white py-2 px-4 rounded">
  Register
</button>
```

---

## Buenas prácticas implementadas

- **Componentes reutilizables**: Uso de componentes base y específicos.
- **Validaciones claras**: Validaciones de formulario inmediatas y mensajes de error.
- **Manejo de estados**: Estados de carga y deshabilitación de campos durante procesos asíncronos.
- **Modals para feedback**: Uso de modals para confirmar acciones exitosas.
- **Navegación intuitiva**: Enlaces claros a registros, logins y retorno a la página principal.

---

## Scripts disponibles

- `dev`: Inicia el servidor de desarrollo.
- `build`: Construye la aplicación para producción.
- `serve`: Sirve la aplicación construida.
- `test`: Ejecuta los tests en modo silencioso.
- `test:watch`: Ejecuta los tests en modo interactivo.

---

## Variables de entorno

Las variables de entorno se definen en un archivo `.env` en la raíz del proyecto y se accede a ellas mediante `import.meta.env`.

Ejemplo de variables:

```
VITE_API_URL=https://api.astrauniverse.com
```

---

## Consideraciones de despliegue

Para el despliegue, se recomienda usar Docker. El proyecto incluye un `Dockerfile` en la raíz que define cómo construir la imagen de la aplicación.

Pasos básicos:

1. Construir la imagen: `docker build -t astra-universe-frontend .`
2. Correr el contenedor: `docker run -p 3000:3000 astra-universe-frontend`

---

## Roadmap y próximas implementaciones

### Funcionalidades pendientes

- Dashboard de usuario autenticado
- Explorador de planetas interactivo
- Sistema de habilidades y progresión
- Gestión de misiones y objetivos
- Perfil de usuario editable

### Mejoras técnicas

- Optimización de imágenes y assets
- Mejora en el sistema de caching
- Actualización de dependencias y librerías

---

## Recursos y enlaces útiles

- [Documentación de React](https://reactjs.org/docs/getting-started.html)
- [Documentación de TypeScript](https://www.typescriptlang.org/docs/)
- [Documentación de Vite](https://vitejs.dev/guide/)
- [Documentación de Tailwind CSS](https://tailwindcss.com/docs)
- [Documentación de Vitest](https://vitest.dev/guide/)
- [Documentación de Lucide React](https://lucide.dev/docs/react)

---

## Contribución y mantenimiento

Para contribuir al proyecto:

1. Haz un fork del repositorio.
2. Crea una nueva rama para tu feature o bugfix.
3. Realiza tus cambios y asegúrate de que los tests pasen.
4. Envía un pull request describiendo tus cambios.

---

## Notas finales

Gracias por formar parte de la comunidad de **Astra Universe Partner**. Tu contribución y feedback son esenciales para mejorar y expandir este proyecto. ¡Juntos haremos de este un gran lugar para explorar y jugar!
