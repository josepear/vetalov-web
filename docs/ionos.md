# Pasar la web de IONOS a la nueva

Hay dos caminos. Elige uno antes de tocar nada.

## Antes de empezar: copia de seguridad

1. Descarga todos los archivos actuales del dominio desde IONOS
   (**File Manager** o **SFTP/FTP**).
2. Si la web actual es WordPress, exporta también la base de datos.
3. Anota los registros DNS actuales, sobre todo los de correo: **MX, SPF, DKIM,
   DMARC** y `autodiscover`.

No borres nada hasta comprobar que la copia está completa y que el correo sigue
funcionando.

---

## Opción A — Mantener el alojamiento de IONOS (subir archivos)

Ventaja: no tocas DNS ni el correo. Inconveniente: cada actualización es manual,
salvo que configuremos un despliegue automático por SFTP.

1. Genera la versión publicable:

   ```bash
   sh scripts/build-cloudflare.sh
   ```

   Se crea la carpeta `dist/` con solo los archivos públicos.

2. Entra en **IONOS → Sitios web → tu dominio → Archivos / File Manager** o
   conéctate por **SFTP**. La raíz del dominio suele ser `/` o `/public_html`;
   IONOS lo indica en el panel.

3. Sube **el contenido** de `dist/` (no la carpeta en sí) a la raíz del dominio,
   sobrescribiendo `index.html` y `assets/`.

4. Si había un `index.php` de WordPress, el servidor puede seguir sirviendo ese
   archivo. Añade un `.htaccess` en la raíz con:

   ```apache
   DirectoryIndex index.html
   ```

   O renombra/elimina el `index.php` antiguo después de la copia de seguridad.

5. Comprueba el certificado SSL en IONOS y fuerza HTTPS.

6. Prueba `https://vetalov.com`, todas las páginas y los enlaces de contacto.

7. Opcional: puedo preparar un workflow de GitHub Actions que suba `dist/` por
   SFTP en cada push (necesitaría host, usuario y contraseña/clave como secrets).

### Para usar solo la página de “web en construcción”

1. Sube `proximamente.html` y la carpeta `assets/` a la raíz.
2. Renómbrala a `index.html` (o configura `DirectoryIndex proximamente.html`).
3. Cuando la web completa esté lista, vuelve a subir el `index.html` real.

---

## Opción B — Mover el dominio a Cloudflare Pages (recomendada a medio plazo)

Ventaja: cada push a `main` publica automáticamente. Inconveniente: cambiar los
nameservers afecta a **todos** los servicios del dominio (web, correo,
subdominios). Hay que conservar los registros de correo.

1. En Cloudflare: **Add a site → `vetalov.com` → plan Free**.
2. Revisa los registros DNS importados y añade los que falten, especialmente:
   - **MX** de IONOS (correo).
   - **TXT** de SPF, DKIM y DMARC.
   - Cualquier subdominio en uso (`mail`, `autodiscover`, etc.).
3. En IONOS (como registrador), cambia los **nameservers** por los que te dé
   Cloudflare.
4. En Cloudflare Pages → proyecto `vetalov-web` → **Custom domains**, añade
   `vetalov.com` y `www.vetalov.com`.
5. Crea los registros DNS:
   - `@` → CNAME `vetalov-web.pages.dev` (proxificado; Cloudflare aplana el
     CNAME en el dominio raíz).
   - `www` → CNAME `vetalov-web.pages.dev` (proxificado).
   - No borres los MX/TXT del correo.
6. Espera a que el dominio y el SSL estén en estado **active**.
7. Prueba la web y el correo. El alojamiento de IONOS se puede cancelar cuando
   todo funcione; el dominio y el correo pueden seguir en IONOS.

> Si prefieres no mover DNS todavía, quédate con la Opción A y cambia a
> Cloudflare más adelante.

---

## Qué hace falta para que lo haga yo

- Acceso al panel de IONOS o credenciales SFTP (nunca en el repositorio).
- Confirmar si el correo `info@vetalov.com` está en IONOS y qué registros DNS
  usa.
- Decidir si quieres mantener IONOS o mover el dominio a Cloudflare.

Los pasos se pueden ejecutar sin tocar el correo si elegimos la Opción A.
