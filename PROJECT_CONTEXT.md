# Descripción general
- ¿Qué hace el sitio? Es un portafolio personal en línea para "Elian RD" (Elian Encarnación) que muestra proyectos, experiencia, educación y habilidades, además de proporcionar una forma de contacto.
- ¿Cuál es su objetivo? Servir como una carta de presentación profesional, exhibir el trabajo realizado, detallar la trayectoria educativa y profesional, y facilitar el contacto con posibles clientes o empleadores.
- Es bilingüe (español / inglés) y soporta tema claro y oscuro.

# Tecnologías utilizadas
- Vue 3 (Framework frontend, Composition API con `<script setup>`)
- Vite (Herramienta de construcción/Bundler)
- Vue Router (Enrutamiento SPA, con lazy-loading de vistas)
- Pinia (Manejo de estado: tema, idioma, menú)
- vue-i18n (Internacionalización ES/EN)
- Sass/SCSS (Preprocesador CSS para estilos)
- Swiper (Carrusel/Slider para la sección de proyectos)
- Boxicons (Iconografía, auto-alojada vía npm — no CDN)
- Google Fonts (Inter, Outfit, JetBrains Mono)

# Estructura del proyecto
- `public/`: Archivos estáticos servidos tal cual (`favicon.ico`, `ElianCV.pdf`, `robots.txt`).
- `src/`: Código fuente principal.
  - `assets/`: Recursos multimedia (imágenes `.webp`, logos SVG de tecnologías).
  - `components/`: Componentes reutilizables de Vue, organizados en subcarpetas (`home`, `header`, `skills`).
  - `data/`: Datos compartidos entre vistas (ej. `projects.js`).
  - `i18n/`: Configuración y mensajes de traducción (`index.js`, ES/EN).
  - `Layouts/`: Componentes de diseño que envuelven las vistas (`MainLayout.vue`).
  - `router/`: Configuración de Vue Router (`index.js`).
  - `sass/`: Archivos SCSS globales y variables (`_variables.scss`, `main.scss`, `global.scss`).
  - `stores/`: Estado de Pinia (`toggle.js`: tema, idioma, menú hamburguesa).
  - `views/`: Vistas/Páginas principales (`HomeView.vue`, `AboutView.vue`, `ProjectsView.vue`, `ContactView.vue`).
- `.github/workflows/`: Automatización CI/CD (`deploy.yml` para GitHub Pages).

# Flujo de navegación
El sitio funciona como una Single Page Application (SPA). El punto de entrada es `index.html`, que carga `src/main.js`.
`main.js` inicializa Vue, Pinia, el Router e i18n, y monta el componente `App.vue`.
`App.vue` sincroniza el `locale` de i18n con el estado de idioma del store.
La navegación entre secciones (Inicio, Sobre mí, Proyectos, Contacto) se maneja del lado del cliente con Vue Router; solo `HomeView` se importa de forma directa y el resto se carga con lazy-loading.

# Componentes principales
- `MainLayout.vue`: Estructura común (Header + slot + Footer); aplica la clase `dark` según el tema.
- Vistas:
  - `HomeView.vue`: Hero, estadísticas, skills, experiencia y carrusel de proyectos.
  - `AboutView.vue`: Intro con foto y bio, experiencia, educación y tecnologías.
  - `ProjectsView.vue`: Grid responsivo de tarjetas de proyecto con overlay de hover.
  - `ContactView.vue`: Página de contacto (columna de info + formulario).
- Componentes de Home (`Article1.vue`, `Article2.vue`, `TimelineExpirence.vue`, `Time.vue`): Construyen la página de inicio.
- `skills/SkillsMarquee.vue`: Marquesina de tecnologías.
- `ProjectsSwiper.vue`: Carrusel interactivo de proyectos (usa `src/data/projects.js`).
- `Header.vue` / `Footer.vue`: Navegación e información al pie.
- `header/ToggleTheme.vue`, `header/ToggleLanguage.vue`, `header/HamburgBotton.vue`: Controles de tema, idioma y menú.
- `FormContact.vue`: Formulario de contacto con validación (el envío está simulado; no hay backend conectado).

# Tema (claro/oscuro)
El tema se controla con el store Pinia `toggle` (`Theme`), persistido en `localStorage`. `MainLayout` añade la clase `.dark` en `.app-shell`; el modo claro es la ausencia de esa clase. Los componentes definen estilos base para modo oscuro y sobrescriben el claro con selectores `.app-shell:not(.dark) ...`. El tema por defecto es oscuro.

# Internacionalización (i18n)
Todos los textos viven en `src/i18n/index.js` bajo las claves `es` y `en`. `App.vue` observa `toggle.Languaje` y actualiza `locale` (`true` → inglés, `false` → español). Los componentes usan `t("clave")`.

# Estilos
Se utiliza SCSS. Los estilos globales están en `src/sass/`; `_variables.scss` define la paleta ("Editorial Nocturno": teal `#2fd6c4`, fondos, tokens de texto). Los estilos de cada componente se encapsulan con `<style scoped lang="scss">`. Diseño responsivo con `@media queries`; el tamaño base de fuente (rem) se ajusta en `html` según el ancho.

# Despliegue
Se publica en GitHub Pages (project site) en `https://elianrd.github.io/portafolio-n/`.
- El workflow `.github/workflows/deploy.yml` construye (`npm ci && npm run build`) y despliega vía GitHub Actions en cada push a `main`.
- `vite.config.js` fija `base: '/portafolio-n/'` solo en build; en desarrollo sirve desde la raíz.
- Se genera `404.html = index.html` para que las rutas del lado del cliente funcionen al recargar.

# Recursos
- Fuentes de Google (Inter, Outfit, JetBrains Mono).
- Iconos de Boxicons importados desde el paquete npm en `main.js` (`boxicons/css/boxicons.min.css`).
- Dependencias manejadas mediante `npm` (`package.json`).

# Convenciones del proyecto
- PascalCase para nombres de componentes y archivos `.vue`.
- kebab-case / BEM para las clases CSS.
- Composition API con `<script setup>`.
- Textos siempre vía i18n (no hardcodeados en la plantilla).

# Archivos importantes
- `index.html`: Plantilla principal.
- `src/main.js`: Punto de entrada (Vue, Pinia, Router, i18n, Boxicons).
- `src/i18n/index.js`: Mensajes de traducción.
- `src/sass/_variables.scss`: Paleta y tokens de diseño.
- `vite.config.js`: Configuración del bundler y `base` de Pages.
- `package.json`: Dependencias y scripts.
- `src/App.vue`: Componente raíz.

# Riesgos / pendientes
- Los datos de proyectos (`src/data/projects.js`) son placeholders; falta sustituirlos por proyectos reales (imágenes, enlaces demo/repo).
- El formulario de contacto no envía a ningún backend (envío simulado).
- En modo claro, el texto secundario (`$muted`) y los acentos teal tienen contraste bajo sobre blanco; es un punto global a revisar.
- Estilos repartidos entre archivos globales y componentes scoped pueden causar conflictos si no se documentan variables/clases globales.
- Actualizaciones de librerías (Swiper, Vue) pueden traer breaking changes si no se fijan versiones o se migran correctamente.
