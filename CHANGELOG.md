# Estado actual
Portafolio personal construido como SPA con Vue 3 + Vite. Secciones: Inicio, Sobre mí, Proyectos y Contacto. Es bilingüe (ES/EN) vía vue-i18n, con tema claro/oscuro (Pinia + `localStorage`), estilos en SCSS con metodología BEM y paleta "Editorial Nocturno", carrusel de proyectos con Swiper e íconos de Boxicons auto-alojados. Se despliega automáticamente en GitHub Pages mediante GitHub Actions.

# Historial de cambios

## 2026-12-14

### Cambios realizados
- Actualización de la documentación técnica (`PROJECT_CONTEXT.md` y `CHANGELOG.md`) para reflejar el estado actual del proyecto.

### Motivo
Mantener la documentación alineada con la arquitectura real tras el rediseño, las nuevas páginas y la configuración de despliegue.

---

## Rediseño y nuevas funcionalidades (sesiones recientes)

### Internacionalización y tema
- Internacionalización ES/EN con `vue-i18n`; todos los textos centralizados en `src/i18n/index.js`.
- Tema claro/oscuro controlado por el store Pinia `toggle` y persistido en `localStorage` (por defecto oscuro); overrides de modo claro con `.app-shell:not(.dark)`.

### Rediseño general
- Refactor de estilos a metodología BEM y paleta "Editorial Nocturno" (teal `#2fd6c4`).
- Eliminación de componentes y stores en desuso (`Timeline.vue`, `TimelineEducation.vue`, iconos antiguos, `CardSkill`/`SkillContainer`, `counter.js`).
- Lazy-loading de rutas, mejoras de SEO (meta description, Open Graph) y assets optimizados a `.webp`.

### Página de Contacto
- `ContactView` rediseñada como página de dos columnas (información de contacto + redes + formulario).
- `FormContact` adaptado al sistema de diseño y al tema claro/oscuro.

### Páginas Sobre mí y Proyectos
- `AboutView`: intro con foto y bio, experiencia (reutiliza `TimelineExpirence`), educación y tecnologías (`SkillsMarquee`).
- `ProjectsView`: grid responsivo de tarjetas de proyecto con overlay de hover.
- Datos de proyectos extraídos a `src/data/projects.js`, compartidos entre el carrusel de Home y el grid de Proyectos.

### Correcciones de UI (modo claro)
- Mejora de contraste de los botones "Ver CV" / "Contáctame" y de los íconos de redes sociales.
- Hover del botón "Ver CV" como espejo invertido del botón ghost (relleno según el tema) y borde teal para que no se disuelva en modo oscuro.
- Hover visible de los íconos de redes en modo claro (relleno con el color de cada marca).

### Iconografía
- Boxicons migrado del CDN (unpkg) al paquete npm, importado en `main.js`, para evitar que los íconos desaparezcan al fallar la carga externa.

### Despliegue
- Configuración de GitHub Pages con GitHub Actions (`.github/workflows/deploy.yml`).
- `base: '/portafolio-n/'` en el build; fallback `404.html = index.html` para el enrutado SPA; enlace del CV consciente del `base`.

---

## 2026-07-08

### Cambios realizados
- Análisis inicial del proyecto y creación de la documentación técnica (`PROJECT_CONTEXT.md` y `CHANGELOG.md`).

### Archivos modificados
- `PROJECT_CONTEXT.md` (Nuevo archivo)
- `CHANGELOG.md` (Nuevo archivo)

### Motivo
Establecer una base documental sólida antes de realizar modificaciones o nuevas implementaciones en el código.

### Impacto
Sin impacto en la ejecución del código ni en la experiencia del usuario final. Mejora en la mantenibilidad del proyecto.
