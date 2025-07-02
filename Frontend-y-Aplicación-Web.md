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
    /lib              # Utilidades y configuraciones
      utils.ts        # Funciones auxiliares (cn, etc.)
    /routes           # Declaración de rutas React Router 7
      home.tsx        # Ruta principal
    /services         # Lógica de acceso a la API y servicios externos
      authService.ts  # Servicios de autenticación
    /styles           # Estilos organizados por categoría
      globals.css     # Estilos globales y variables CSS
      components.css  # Estilos de componentes reutilizables
      sections.css    # Estilos específicos de secciones
      utilities.css   # Clases utilitarias y animaciones
      register.css    # Estilos específicos del registro (Tailwind)
      register-pure.css # Estilos del registro en CSS puro
    page.tsx          # Página principal que renderiza LandingPage
    test-setup.ts     # Configuración global para tests
  /lib                # Utilidades compartidas (duplicado para compatibilidad)
    utils.ts
  /__tests__          # Tests de nivel raíz
    RegisterPage.test.tsx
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

- **/**tests****: Pruebas unitarias organizadas por componente.
- **/ui**: Componentes base de shadcn/ui (Button, Card, Badge, etc.).
- **LandingPage.tsx**: Página principal con hero, features, CTA y footer.
- **RegisterPage.tsx**: Formulario completo de registro con validaciones.





### Estilos organizados

- **/app/styles**: Sistema de estilos modular y escalable.

- **globals.css**: Variables CSS, estilos base y contenedores responsivos.
- **components.css**: Estilos de componentes reutilizables (header, botones, cards).
- **sections.css**: Estilos específicos de secciones (hero, features, footer).
- **utilities.css**: Clases utilitarias, animaciones y helpers responsivos.
- **register.css**: Estilos del registro usando Tailwind CSS.
- **register-pure.css**: Versión en CSS puro para máxima compatibilidad.





### Servicios y utilidades

- **/app/services**: Lógica de acceso a APIs y servicios externos.
- **/app/lib** y **/lib**: Funciones auxiliares y utilidades compartidas.
- **/app/routes**: Configuración de rutas con React Router 7.


### Testing

- **/**tests**** y **/app/components/**tests****: Pruebas organizadas por nivel.
- **vitest.config.ts**: Configuración específica de testing.
- **vitest.setup.ts**: Mocks globales y configuración de entorno de pruebas.


---

## Principales rutas y pantallas

- `/` — Landing page principal con hero, características y llamadas a la acción
- `/register` — Registro de usuario con validaciones completas
- `/login` — Inicio de sesión (pendiente de implementación)
- `/profile` — Perfil de usuario autenticado (pendiente)
- `/planets` — Explorador de planetas (pendiente)
- `/skills` — Catálogo de habilidades (pendiente)
- `/missions` — Gestión de misiones (pendiente)


### Landing Page (`/`)

La página principal implementa un diseño moderno y responsivo con:

#### Secciones principales:

- **Header**: Navegación responsiva con menú móvil y botones de autenticación
- **Hero**: Sección principal con título llamativo, descripción y CTAs
- **Features**: Grid responsivo con 5 características principales del juego
- **CTA Final**: Llamada a la acción para registro de usuarios
- **Footer**: Enlaces organizados, redes sociales y información corporativa


#### Características técnicas:

- **Diseño responsivo**: Adaptado para móvil, tablet y desktop
- **Navegación móvil**: Menú hamburguesa con animaciones suaves
- **Gradientes y efectos**: Fondos con gradientes púrpura y efectos visuales
- **Iconografía consistente**: Uso de Lucide React para iconos
- **Accesibilidad**: ARIA labels, estructura semántica y navegación por teclado


#### Estilos modulares:

```css
/* Ejemplo de organización de estilos */
.hero-section {
  /* Estilos base en sections.css */
}

.btn-primary {
  /* Estilos de botones en components.css */
}

.container-responsive {
  /* Utilidades responsivas en utilities.css */
}
```

---

## Flujo técnico: pantalla de registro (`/register`)

### Descripción

El formulario de registro implementa un flujo completo de creación de cuentas con:

- **Validación en tiempo real**: Errores mostrados inmediatamente
- **Diseño inmersivo**: Fondo con logo semitransparente y efectos visuales
- **Estados de carga**: Indicadores visuales durante el envío
- **Manejo de errores**: Tanto de validación como del backend
- **Modal de éxito**: Confirmación visual al completar el registro
- **Navegación integrada**: Enlaces de retorno y navegación a login


### Validaciones implementadas

```typescript
// Validaciones del formulario
const validate = () => {
  const newErrors: ErrorMessages = {}
  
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

- **Fondo inmersivo**: Logo semitransparente de fondo con efectos de gradiente
- **Formulario centrado**: Card flotante con backdrop blur
- **Iconos en campos**: Iconos de Lucide React para mejor UX
- **Estados visuales**: Campos deshabilitados durante carga
- **Responsive**: Adaptado para todos los tamaños de pantalla


### Doble implementación de estilos

El registro incluye dos versiones de estilos para máxima flexibilidad:

#### 1. Versión Tailwind CSS (`register.css`)

```css
.register-input {
  @apply w-full px-4 py-3 bg-gray-800/50 border border-purple-900/30 rounded-lg;
}
```

#### 2. Versión CSS Puro (`register-pure.css`)

```css
.register-input {
  width: 100%;
  padding: 0.75rem 1rem;
  background-color: rgba(31, 41, 55, 0.5);
  border: 1px solid rgba(147, 51, 234, 0.3);
  border-radius: 0.5rem;
}
```

### Lógica de estado y manejo de errores

```typescript
interface ErrorMessages {
  nombre?: string
  email?: string
  password?: string
  confirmPassword?: string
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

### Configuración de testing

El proyecto utiliza **Vitest** con **Testing Library** para pruebas robustas:

```typescript
// vitest.config.ts
export default defineConfig({
  plugins: [tsconfigPaths()],
  test: {
    environment: "jsdom",
    setupFiles: "./vitest.setup.ts",
    globals: true,
    css: true,
  },
  resolve: {
    alias: {
      "~/": new URL("./app/", import.meta.url).pathname,
      "@/": new URL("./", import.meta.url).pathname,
    },
  },
})
```

### Estrategias de testing implementadas

#### 1. Mocking de dependencias

```typescript
// Mock de servicios
vi.mock("~/services/authService", () => ({
  registerUser: vi.fn(),
}))

// Mock de React Router
vi.mock("react-router", () => ({
  Link: ({ children, to, ...props }: any) => (
    <a href={to} {...props}>{children}</a>
  ),
}))
```

#### 2. Testing con contexto específico

```typescript
// Uso de data-testid para evitar ambigüedad
const header = screen.getByTestId("header")
expect(within(header).getByText("Features")).toBeInTheDocument()

// Funciones matcher personalizadas para textos fragmentados
expect(
  screen.getByText((content, element) => {
    return element?.tagName.toLowerCase() === "h1" && content.includes("Explore the")
  })
).toBeInTheDocument()
```

#### 3. Tests de componentes complejos

```typescript
describe("RegisterPage", () => {
  it("muestra errores de validación si los campos están vacíos", async () => {
    render(<TestRegisterPage />)
    
    fireEvent.click(screen.getByRole("button", { name: /create account/i }))
    
    expect(await screen.findByText(/username is required/i)).toBeInTheDocument()
    expect(screen.getByText(/email is required/i)).toBeInTheDocument()
    expect(screen.getByText(/password is required/i)).toBeInTheDocument()
  })
})
```

### Cobertura de testing

#### RegisterPage tests:

- ✅ Renderizado de campos y elementos UI
- ✅ Validaciones de formulario (campos vacíos, email inválido, contraseñas)
- ✅ Estados de carga y deshabilitación de campos
- ✅ Manejo de errores del backend
- ✅ Modal de éxito y navegación
- ✅ Limpieza de errores en nuevos envíos


#### LandingPage tests:

- ✅ Renderizado de todas las secciones (header, hero, features, CTA, footer)
- ✅ Navegación móvil (apertura/cierre de menú)
- ✅ Enlaces y navegación correcta
- ✅ Elementos de accesibilidad (ARIA labels, estructura de headings)
- ✅ Responsive design y elementos móviles


---

## Arquitectura de estilos

### Sistema de variables CSS

```css
:root {
  --purple-primary: #9333ea;
  --purple-secondary: #7c3aed;
  --purple-dark: #6b21a8;
  --gray-dark: #111827;
  --black: #000000;
  --white: #ffffff;
}
```

### Organización modular

1. **globals.css**: Base, variables, contenedores
2. **components.css**: Componentes reutilizables (header, botones, cards)
3. **sections.css**: Secciones específicas (hero, features, footer)
4. **utilities.css**: Clases utilitarias, animaciones, responsive helpers


### Responsive design

```css
/* Ejemplo de sistema responsivo */
.hero-title {
  font-size: 1.875rem; /* Mobile */
}

@media (min-width: 640px) {
  .hero-title {
    font-size: 2.25rem; /* Tablet */
  }
}

@media (min-width: 1024px) {
  .hero-title {
    font-size: 3.75rem; /* Desktop */
  }
}
```

---

## Buenas prácticas implementadas

### Desarrollo

- **Componentización modular**: Componentes puros, desacoplados y reutilizables
- **Tipado estricto**: TypeScript en todos los componentes y servicios
- **Estilos organizados**: Sistema modular con fallbacks CSS puros
- **Accesibilidad**: ARIA labels, navegación por teclado, estructura semántica
- **Responsive first**: Diseño móvil primero con breakpoints progresivos


### Testing

- **Mocking estratégico**: Servicios y dependencias externas mockeadas
- **Tests contextualizados**: Uso de `data-testid` y `within()` para precisión
- **Funciones matcher**: Para textos fragmentados por HTML
- **Cobertura completa**: Flujos críticos, validaciones y estados de error


### Performance

- **Lazy loading**: Componentes cargados bajo demanda
- **Optimización de assets**: Imágenes optimizadas y compresión
- **CSS modular**: Carga solo los estilos necesarios
- **Tree shaking**: Eliminación de código no utilizado


---

## Scripts disponibles

```shellscript
# Desarrollo
npm run dev          # Servidor de desarrollo con hot reload
npm run build        # Build de producción
npm run start        # Servidor de producción

# Testing
npm run test         # Ejecutar tests en modo watch
npm run test:ui      # Interfaz visual de Vitest
npm run test:coverage # Reporte de cobertura

# Calidad de código
npm run typecheck    # Verificación de tipos TypeScript
```

---

## Variables de entorno

```shellscript
# .env.example
VITE_API_URL=http://localhost:3000
VITE_APP_NAME=Astra Universe Partner
VITE_APP_VERSION=1.0.0
```

---

## Consideraciones de despliegue

### Docker

```dockerfile
# Dockerfile optimizado para producción
FROM node:18-alpine
WORKDIR /app
COPY package*.json ./
RUN npm ci --only=production
COPY . .
RUN npm run build
EXPOSE 3000
CMD ["npm", "start"]
```

### Optimizaciones de build

- **Code splitting**: Separación automática de chunks
- **Asset optimization**: Compresión de imágenes y minificación
- **CSS purging**: Eliminación de estilos no utilizados
- **Bundle analysis**: Análisis de tamaño de bundles


---

## Roadmap y próximas implementaciones

### Funcionalidades pendientes

- Página de login con autenticación
- Dashboard de usuario autenticado
- Explorador de planetas interactivo
- Sistema de habilidades y progresión
- Gestión de misiones y objetivos
- Perfil de usuario editable


### Mejoras técnicas

- Implementación de PWA
- Optimización de performance con React.memo
- Sistema de notificaciones en tiempo real
- Internacionalización (i18n)
- Modo oscuro/claro
- Animaciones avanzadas con Framer Motion


---

## Recursos y enlaces útiles

- **Documentación React Router 7**: [reactrouter.com](https://reactrouter.com)
- **Tailwind CSS**: [tailwindcss.com](https://tailwindcss.com)
- **Vitest**: [vitest.dev](https://vitest.dev)
- **Testing Library**: [testing-library.com](https://testing-library.com)
- **shadcn/ui**: [ui.shadcn.com](https://ui.shadcn.com)
- **Lucide Icons**: [lucide.dev](https://lucide.dev)


---

## Contribución y mantenimiento

Para contribuir al proyecto:

1. **Fork** el repositorio
2. **Crea** una rama para tu feature (`git checkout -b feature/nueva-funcionalidad`)
3. **Implementa** siguiendo las buenas prácticas documentadas
4. **Añade tests** para nueva funcionalidad
5. **Actualiza** la documentación si es necesario
6. **Envía** un pull request con descripción detallada


### Estándares de código

- Usar TypeScript estricto
- Seguir convenciones de naming establecidas
- Mantener cobertura de tests > 80%
- Documentar componentes complejos
- Optimizar para performance y accesibilidad