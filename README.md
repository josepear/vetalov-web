# VETALOV Carpinteros — web

Sitio web estático de **VETALOV Carpinteros**, carpintería a medida en Gran Canaria.
Diseño, fabricación e instalación: armarios, vestidores, cocinas, salones,
puertas, escaleras y carpintería para hostelería.

**Producción:** <https://vetalov.com> (activo, SSL Let's Encrypt)
**Staging:** <https://vetalov.pearandco.es> (activo)
**Copia:** <https://josepear.github.io/vetalov-web/> (GitHub Pages)

> **Aviso:** los datos de contacto ya son los reales de la web anterior.
> Quedan pendientes el NIF y la revisión legal del aviso legal.

Sin frameworks ni compilación: HTML, CSS y JavaScript puro. El sitio principal
se publica en Cloudflare Pages desde este repositorio.

## Documentación

- [Infraestructura y estado](docs/INFRAESTRUCTURA.md): DNS, Cloudflare, IONOS,
  credenciales locales, diagnóstico y tareas pendientes.
- [Migración desde IONOS](docs/ionos.md): SFTP, DNS y correo.
- [Panel de contenidos](docs/cms.md): plan del CMS.

## Ver el sitio en local

Desde esta carpeta:

```bash
python3 -m http.server 8000
```

Abre <http://localhost:8000>. También puedes abrir `index.html` directamente,
aunque el servidor local reproduce mejor el comportamiento final.

## Datos de contacto y pendientes

Los datos de contacto son los reales de la web anterior. Se editan en un único
archivo, `assets/js/site.js`.

### `assets/js/site.js`

| Campo | Valor actual |
| --- | --- |
| `phone` | `+34679550762` |
| `phoneDisplay` | `679 550 762` |
| `whatsapp` | `34679550762` |
| `email` | `info@vetalov.com` |
| `instagram` | `https://www.instagram.com/vetalov_carpinteros/` |
| `facebook` | `https://www.facebook.com/vetalovcarpinteros/` |
| `linkedin` | `https://www.linkedin.com/company/vetalov-carpinteros/` |
| `area` | `Gran Canaria` |
| `address` | `C/ Sao Paulo, 6 · Centro de Emprendedores · 35008 Las Palmas de Gran Canaria` |
| `url` | `https://vetalov.com` |

Al cambiar estos valores se actualizan automáticamente todos los teléfonos,
emails, enlaces de WhatsApp, redes sociales, la dirección y la zona de trabajo
del sitio.

### Datos tomados de la web anterior

El HTML guardado en `../web antigua completa/Vetalov carpinteros _ Amamos la
veta..html` se usó para actualizar teléfono, email, dirección y redes sociales.
Esa copia solo incluía la portada, el formulario y el pie; las páginas
«Manifiesto» y «Nuestros trabajos» no estaban guardadas.

### Otros datos por completar

- **Aviso legal** (`aviso-legal.html`): NIF y revisión legal del texto. El
  domicilio ya está actualizado; hay una nota interna visible al final.
- **Dominio**: los metadatos `og:image` y la línea `Sitemap` de `robots.txt`
  usan rutas relativas / un dominio provisional. Cuando exista dominio final,
  conviene poner URLs absolutas en `og:url` y `og:image`.
- **Fotografías**: las fotos de proyectos son reales del cliente. Las dos fotos
  de taller (`taller-*.jpg` y `artesania-1400.jpg`) provienen de la carpeta
  `fotos Adobe Stock` del cliente: **confirma que la licencia cubre uso web**
  antes de publicar.

## Estructura

```text
vetalov-web/
├── index.html              Portada
├── servicios.html          Servicios y preguntas frecuentes
├── proyectos.html          Galería filtrable con lightbox
├── contacto.html           Formulario + contacto directo
├── aviso-legal.html        Aviso legal y privacidad
├── proximamente.html       Página de “web en construcción”
├── 404.html                Página de error
├── assets/
│   ├── css/styles.css      Todos los estilos
│   ├── js/site.js          Datos de contacto editables
│   ├── js/main.js          Menú, filtros, lightbox y formulario
│   └── img/                Logos, iconos y fotos optimizadas
├── scripts/build-cloudflare.sh  Copia los archivos públicos a dist/
├── docs/
│   ├── INFRAESTRUCTURA.md  Estado, DNS, Cloudflare, IONOS y pendientes
│   ├── ionos.md            Pasos para sustituir la web de IONOS
│   └── cms.md              Plan del panel de contenidos
├── .github/workflows/pages.yml  Despliegue espejo en GitHub Pages
├── robots.txt
└── README.md
```

Las imágenes de proyectos están en dos tamaños: `-800.jpg` para las rejillas y
`-1600.jpg` para el lightbox. Los originales sin tratar siguen en
`../VETALOV_C/WEB` y `../fotos Adobe Stock`.

## Despliegue

### Cloudflare Pages (principal)

El sitio principal se publica en **<https://vetalov.com>** (y
`www.vetalov.com`), con `vetalov-web.pages.dev` como dominio del proyecto y
`vetalov.pearandco.es` como staging.

- Proyecto de Cloudflare Pages conectado al repositorio
  `josepear/vetalov-web`, rama `main`.
- **Build command:** `sh scripts/build-cloudflare.sh`
- **Build output directory:** `dist`
- Cada push a `main` lanza un despliegue automático. El script copia solo los
  archivos públicos a `dist/` (carpeta ignorada por git).
- **Dominio principal:** `vetalov.com` y `www.vetalov.com`, con certificado
  Universal SSL de Let's Encrypt y TLS 1.3.
- **Staging:** `vetalov.pearandco.es`, un CNAME proxificado a
  `vetalov-web.pages.dev`.
- El DNS del dominio está en Cloudflare; el correo sigue en IONOS.

### GitHub Pages (copia)

También se publica una copia en **<https://josepear.github.io/vetalov-web/>**
mediante GitHub Actions. Si no se quiere mantener, basta con desactivar Pages
en **Settings → Pages** o eliminar `.github/workflows/pages.yml`.

## Página de “web en construcción”

Está en **<https://vetalov.com/proximamente.html>** (y en
<https://vetalov.pearandco.es/proximamente.html>) y en `proximamente.html`.
Incluye el logo, los canales de contacto, los iconos de Instagram, Facebook y
LinkedIn, el teléfono, WhatsApp, email, dirección y un enlace a Google Maps.

La captura de 1440 × 900 está en `../pantallazos/proximamente-1440.png` y la
versión para compartir en `assets/img/proximamente-preview.jpg`.

Para usarla como portada temporal en IONOS, súbela como `index.html` o
configura `DirectoryIndex proximamente.html` (ver `docs/ionos.md`).

## Migración desde IONOS

Los pasos completos, con las dos opciones (subir por SFTP o mover el dominio a
Cloudflare Pages) y las precauciones con el correo, están en
[`docs/ionos.md`](docs/ionos.md).

## Panel de contenidos

El plan del CMS —modelo de contenido, opciones y fases— está en
[`docs/cms.md`](docs/cms.md). La recomendación es separar el contenido del
diseño y conectar Pages CMS o Decap CMS al repositorio.

## Formulario de contacto

Ahora mismo el formulario **no envía a ningún servidor**: valida los campos y
abre el programa de correo del visitante con el mensaje ya redactado. Es la
opción más simple y no requiere backend.

Si prefieres recibir los envíos sin depender del cliente de correo, sustituye
el bloque del formulario en `assets/js/main.js` por un servicio como
[Formspree](https://formspree.io), Netlify Forms o un endpoint propio.

## Cambiar fotos o añadir proyectos

1. Exporta la foto a unos **1600 px de ancho** en JPG (calidad ~82).
2. Guarda dos versiones en `assets/img/proyectos/`: `nombre-1600.jpg` y
   `nombre-800.jpg`.
3. Añade un `<button class="tile">` en `proyectos.html` con los atributos
   `data-cat`, `data-full`, `data-title`, `data-project` y `data-alt`.
4. Añade la categoría al filtro si es nueva y actualiza el contador.

## Accesibilidad y rendimiento

- HTML semántico, enlace «saltar al contenido» y foco visible.
- Menú móvil con `aria-expanded`, `aria-hidden` e `inert`.
- Galería operable con teclado (`Tab`, `Esc`, flechas) y lightbox nativo
  `<dialog>`.
- Imágenes con `width`/`height`, `loading="lazy"` y textos alternativos.
- Respeta `prefers-reduced-motion`.
- Sin cookies propias ni analítica (ver aviso legal).

## Pendiente / ideas

- Conectar el formulario a un servicio real de envío.
- Añadir `sitemap.xml` y URLs absolutas cuando exista dominio definitivo.
- Añadir testimonios reales de clientes cuando el cliente los facilite.
- Revisar y ampliar la galería con más proyectos y fotos de detalle.
