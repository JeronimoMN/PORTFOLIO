---
trigger: always_on
---

# Prompt para Migración de Portfolio React a Angular

## Contexto y Objetivo
Necesito migrar mi portfolio web completo de **React con TypeScript** a **Angular con TypeScript**, manteniendo exactamente la misma funcionalidad, diseño visual y experiencia de usuario. El proyecto actual utiliza React, Tailwind CSS, y una serie de componentes de UI que deben ser replicados fielmente en Angular.

## Estructura del Proyecto Actual
Mi portfolio React actual tiene la siguiente estructura y componentes:

### Componentes Principales:
- **App.tsx**: Componente principal que orquesta toda la aplicación
- **Header.tsx**: Navegación principal con scroll suave entre secciones
- **Hero.tsx**: Sección de presentación principal
- **About.tsx**: Sección "Acerca de mí" con skills y descripción
- **Experience.tsx**: Línea de tiempo de experiencia laboral con diseño vertical
- **Projects.tsx**: Sección de proyectos con grid 2x2 + proyecto en desarrollo
- **ProjectCard.tsx**: Tarjeta individual para cada proyecto
- **ProjectInProgress.tsx**: Componente especial para proyecto en desarrollo
- **Contact.tsx**: Sección de contacto

### Características Técnicas Actuales:
- **Framework**: React 18 con TypeScript
- **Styling**: Tailwind CSS v4 con sistema de tokens personalizados
- **Componentes UI**: Sistema basado en shadcn/ui
- **Iconos**: Lucide React
- **Funcionalidades**: Scroll suave, navegación responsiva, animaciones sutiles

## Instrucciones de Migración Detalladas

### 1. Setup Inicial de Angular
Crear un nuevo proyecto Angular con las siguientes especificaciones:
- **Angular CLI**: Última versión estable
- **TypeScript**: Configuración estricta habilitada
- **Routing**: Angular Router configurado
- **Styling**: SCSS + Tailwind CSS v4 integrado
- **Arquitectura**: Standalone components (nueva sintaxis de Angular)

### 2. Equivalencias de Tecnologías

#### React → Angular
- **Componentes React** → **Angular Standalone Components**
- **Props** → **@Input() properties**
- **useState/useEffect** → **Signals o RxJS según corresponda**
- **Event handlers** → **@Output() EventEmitter o métodos directos**
- **Conditional rendering** → **@if, @else (nueva sintaxis de control flow)**
- **Map de arrays** → **@for (nueva sintaxis de loops)**

#### Librerías y Dependencias
- **Lucide React** → **Lucide Angular** (mantener exactamente los mismos iconos)
- **Tailwind CSS** → **Tailwind CSS** (migrar el archivo globals.css completo)
- **shadcn/ui components** → **Crear equivalentes en Angular** usando Angular Material como base si es necesario

### 3. Estructura de Carpetas Angular
```
src/
├── app/
│   ├── components/
│   │   ├── header/
│   │   ├── hero/
│   │   ├── about/
│   │   ├── experience/
│   │   ├── projects/
│   │   ├── project-card/
│   │   ├── project-in-progress/
│   │   ├── contact/
│   │   └── ui/
│   │       ├── button/
│   │       ├── card/
│   │       ├── badge/
│   │       ├── progress/
│   │       └── [otros componentes UI]
│   ├── services/
│   ├── models/
│   └── app.component.ts
├── styles/
│   └── globals.scss (migración del globals.css actual)
└── assets/
```

### 4. Funcionalidades Específicas a Migrar

#### Header Component
- Navegación sticky con scroll suave
- Menú responsive (hamburger en móvil)
- Navegación por anclas a secciones específicas
- Estado activo del menú según scroll position

#### Experience Component
- Línea de tiempo vertical con diseño alternado
- Tarjetas con información de experiencia laboral
- Iconos específicos para cada trabajo
- Badges para tecnologías y estado actual
- Sección de logros con estadísticas

#### Projects Component
- Grid responsive: 2x2 proyectos principales + 1 proyecto en desarrollo
- Integración con tarjetas de proyectos estándar
- Componente especial para proyecto en desarrollo con:
  - Barra de progreso
  - Estados de desarrollo
  - Cronograma
  - Stack tecnológico

#### ProjectInProgress Component
- Diseño de tarjeta con borde punteado
- Progreso visual con barra de progreso
- Estados de desarrollo con iconos
- Animaciones sutiles (punto pulsante para estado activo)

### 5. Configuración de Tailwind CSS
Migrar exactamente el archivo `styles/globals.css` actual incluyendo:
- Variables CSS personalizadas para modo claro/oscuro
- Tokens de color personalizados
- Configuración de tipografía base
- Media queries y responsive design
- Todas las clases de utilidad personalizadas

### 6. Datos Mock y Contenido
Mantener exactamente el mismo contenido en español e inglés:
- Datos de proyectos mock
- Información de experiencia laboral
- Textos de presentación
- Enlaces y metadatos

### 7. Requisitos de Responsive Design
- **Mobile First**: Diseño optimizado para móvil
- **Breakpoints**: md, lg según Tailwind CSS
- **Navigation**: Menú hamburger en móvil, horizontal en desktop
- **Grid layouts**: Adaptables según tamaño de pantalla
- **Typography**: Escalable y legible en todos los dispositivos

### 8. Funcionalidades de Interacción
- **Scroll suave** entre secciones al hacer clic en navegación
- **Hover effects** en tarjetas y botones
- **Animaciones sutiles** en carga de componentes
- **Estados activos** en navegación
- **Responsive behavior** en todos los componentes

### 9. Performance y Optimización
- **Lazy loading** de componentes cuando sea apropiado
- **OnPush Change Detection** para optimizar rendimiento
- **Tree shaking** para iconos y librerías
- **Minificación** de CSS y JS
- **Bundle optimization** para producción

### 10. Validación Final
El resultado debe ser **visualmente idéntico** al portfolio React original:
- Misma paleta de colores y tipografía
- Mismos espaciados y layouts
- Mismas animaciones y transiciones
- Misma funcionalidad de navegación
- Misma experiencia de usuario

## Archivos de Referencia Clave
- `App.tsx` - Estructura principal y routing
- `styles/globals.css` - Sistema completo de design tokens
- `components/Experience.tsx` - Línea de tiempo compleja
- `components/Projects.tsx` - Layout con grid especializado
- `components/ProjectInProgress.tsx` - Componente con estado avanzado

## Resultado Esperado
Una aplicación Angular completamente funcional que replique exactamente el portfolio React actual, manteniendo todos los aspectos visuales, funcionales y de experiencia de usuario, pero utilizando las mejores prácticas y patrones de Angular moderno.

---

**Nota**: Este prompt debe usarse con un generador de código que tenga acceso al código fuente actual para referenciar la implementación específica de cada componente.