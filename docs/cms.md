# Panel de contenidos (CMS) — plan

## Situación actual

El sitio es HTML, CSS y JavaScript estático. Los textos, servicios, proyectos y
datos de contacto están escritos directamente en los archivos. Para cambiar algo
hay que editar código y hacer un push.

El despliegue ya es automático: GitHub → Cloudflare Pages (`main` → producción).

## Objetivo

Que una persona sin conocimientos de código pueda:

- editar textos de la portada, servicios, proyectos y páginas legales;
- añadir, ocultar o reordenar proyectos y fotos;
- cambiar teléfonos, email, dirección y redes sociales;
- editar títulos y descripciones SEO;
- previsualizar antes de publicar;
- publicar sin tocar el repositorio a mano.

## Enfoque recomendado

1. **Separar contenido y diseño.** Pasar los datos a archivos estructurados
   (Markdown/JSON) y generar el HTML en un paso de build.
2. **Usar un CMS basado en Git.** Los cambios se guardan como commits en GitHub;
   Cloudflare Pages reconstruye y publica. No hay base de datos ni servidor que
   mantener.
3. **Mantener el diseño actual** como plantillas del generador.

### Herramientas posibles

| Opción | Ventajas | Inconvenientes |
| --- | --- | --- |
| **Pages CMS** | Sin backend, se conecta a GitHub, interfaz sencilla, edición de Markdown/JSON e imágenes | Requiere reorganizar el contenido en archivos |
| **Decap CMS** | Open source, muy probado, flujo editorial | Necesita configurar OAuth (GitHub/Netlify) |
| **Sanity / Storyblok** | Muy potente para imágenes y proyectos, vista previa en vivo | Más configuración y dependencia de un servicio |
| **WordPress en IONOS** | Familiar | Pesado, más mantenimiento y seguridad; rompe el enfoque estático |

**Recomendación:** Pages CMS o Decap CMS sobre un sitio generado con **Astro** o
**Eleventy**, desplegado en Cloudflare Pages.

## Modelo de contenido propuesto

```text
content/
├── site.json            Teléfonos, email, dirección, redes, zona, SEO
├── home.json            Hero, presentación, proceso, valores, CTA
├── services/
│   ├── armarios.md
│   ├── cocinas.md
│   └── ...
├── projects/
│   ├── recibidor-cristal.md
│   └── ...
├── pages/
│   ├── aviso-legal.md
│   └── privacidad.md
└── images/              Fotos originales y optimizadas
```

Cada proyecto tendría: título, categoría, cliente/proyecto, descripción, texto
alternativo, imagen y orden. Cada servicio: título, resumen, bullets, imagen y
ancla.

## Flujo editorial

1. La persona entra al panel (`/admin` o el dominio del CMS).
2. Edita y guarda: se crea un commit en GitHub.
3. Cloudflare genera una **preview** de esa rama.
4. Si todo está bien, se publica en `main` y sale a producción.

## Fases

1. **Fase 1 — Estructura de contenido.** Mover textos, servicios, proyectos y
   datos de contacto a archivos y generar las páginas desde plantillas. El
   diseño no cambia.
2. **Fase 2 — CMS.** Conectar Pages CMS o Decap, definir campos, imágenes y
   permisos.
3. **Fase 3 — Publicación y extras.** Vista previa, borradores, SEO por página,
   redirects, analítica sin cookies y roles.

## Lo que hace falta decidir

- ¿Quién va a editar el contenido y con qué frecuencia?
- ¿Quieres editar también fotos y proyectos, o solo textos?
- ¿Preferimos Pages CMS (más simple) o un CMS headless más potente?
- ¿Mantenemos el HTML actual o pasamos a Astro/Eleventy para el generador?

Con esas respuestas se puede preparar la Fase 1 sin rehacer el diseño.
