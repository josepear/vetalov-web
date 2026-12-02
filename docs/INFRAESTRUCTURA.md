# Infraestructura y estado del proyecto

Documento de referencia para recordar cómo está montado todo y qué falta.
Última actualización: **02/12/2026**.

> El repositorio es público. **Nunca** guardes aquí contraseñas, tokens ni
> claves. Las credenciales locales viven en `~/.config/vetalov/` con permisos
> `600`.

## Resumen rápido

| Elemento | Valor |
| --- | --- |
| Repo | <https://github.com/josepear/vetalov-web> |
| Producción | <https://vetalov.com> (activo, SSL Let's Encrypt) |
| Staging | <https://vetalov.pearandco.es> (funciona) |
| URL Pages | <https://vetalov-web.pages.dev> (bloqueada en algunas redes, ver abajo) |
| Espejo GitHub Pages | <https://josepear.github.io/vetalov-web/> |
| Hosting web | Cloudflare Pages, proyecto `vetalov-web` |
| DNS y SSL | Cloudflare, zona `vetalov.com` |
| Correo | IONOS (`mx00.ionos.es`, `mx01.ionos.es`) |
| Registrador del dominio | IONOS |
| Carpeta local | `/Volumes/RAID/CLIENTES/VETALOV/vetalov-web` |

```mermaid
flowchart TD
    U[Visitante] --> CF[Cloudflare DNS + SSL]
    CF --> P[Cloudflare Pages · vetalov-web]
    P --> G[GitHub · main]
    CF --> M[IONOS · correo MX]
    CF --> S[vetalov.pearandco.es · staging]
```

## Arquitectura

- **Web:** sitio estático HTML/CSS/JS publicado en **Cloudflare Pages**.
- **Código:** repositorio de GitHub `josepear/vetalov-web`, rama `main`.
- **Deploy:** integración nativa de Cloudflare Pages con GitHub. Cada push a
  `main` ejecuta `sh scripts/build-cloudflare.sh` y publica `dist/`.
- **DNS:** gestionado en Cloudflare (nameservers `curt` y `mimi`).
- **Correo:** sigue en IONOS. Los registros MX, SPF, DMARC y autodiscover se
  copiaron a Cloudflare antes de cambiar los nameservers.
- **Staging:** `vetalov.pearandco.es`, un CNAME dentro de la zona
  `pearandco.es` (también en Cloudflare), apuntando también a Pages.
- **IONOS:** ya no sirve la web una vez completada la propagación de DNS. Se
  mantiene por el dominio y el correo.

## Dominios y URLs

| URL | Qué es | Estado |
| --- | --- | --- |
| `https://vetalov.com` | Producción | Activo · TLS 1.3 · certificado Let's Encrypt |
| `https://www.vetalov.com` | Producción (www) | Activo · TLS 1.3 · certificado Let's Encrypt |
| `https://vetalov.pearandco.es` | Staging / revisión | Activo |
| `https://vetalov-web.pages.dev` | Dominio del proyecto Pages | Activo en Cloudflare; en algunas redes da error por interceptación local |
| `https://josepear.github.io/vetalov-web/` | Espejo GitHub Pages | Activo |

### Certificado SSL

- **Universal SSL** de Cloudflare con Let's Encrypt, activo desde el
  02/12/2026.
- Cubre `vetalov.com` y `*.vetalov.com`.
- La validación se completó por TXT en `_acme-challenge.vetalov.com`.
- Los dominios `vetalov.com` y `www.vetalov.com` están **active** en Pages.
- Renovación automática por Cloudflare; no hay que hacer nada.

### Nota sobre `pages.dev`

En la red local desde la que se montó el proyecto, `vetalov-web.pages.dev`
devuelve un certificado autofirmado ajeno (`core1.netops.test`). Es una
interceptación de red (proxy/filtro DNS), no un problema de Cloudflare. En
datos móviles u otra red funciona. Para revisar, usa
`vetalov.pearandco.es`.

## DNS de `vetalov.com` (Cloudflare)

| Tipo | Nombre | Valor | Proxy |
| --- | --- | --- | --- |
| CNAME | `vetalov.com` (raíz) | `vetalov-web.pages.dev` | Proxificado (naranja) |
| CNAME | `www` | `vetalov-web.pages.dev` | Proxificado |
| MX | raíz | `mx00.ionos.es` (prioridad 10) | Solo DNS |
| MX | raíz | `mx01.ionos.es` (prioridad 10) | Solo DNS |
| TXT | raíz | `v=spf1 include:_spf-eu.ionos.com ~all` | Solo DNS |
| CNAME | `_dmarc` | `dmarc.ionos.es` | Solo DNS |
| CNAME | `autodiscover` | `adsredir.ionos.info` | Solo DNS |
| CNAME | `_domainconnect` | `_domainconnect.ionos.com` | Solo DNS |

- Los CNAME de correo deben quedar **sin proxy**.
- No se detectó registro DKIM con los selectores habituales. Si IONOS firma el
  correo con DKIM, hay que localizar su selector y añadir el TXT.
- Copia de los registros previos al cambio:
  `VETALOV/dns-vetalov-antes.json` (fuera del repo).

## Cloudflare

| Dato | Valor |
| --- | --- |
| Cuenta | `6b67134c35c061f8af16b8e8d74636ad` |
| Zona `vetalov.com` | `be5a831f96d5912e12e59dd6ab72206b` |
| Nameservers | `curt.ns.cloudflare.com`, `mimi.ns.cloudflare.com` |
| Proyecto Pages | `vetalov-web` |
| Rama de producción | `main` |
| Build command | `sh scripts/build-cloudflare.sh` |
| Output | `dist` |
| Dominios del proyecto | `vetalov-web.pages.dev`, `vetalov.pearandco.es`, `vetalov.com`, `www.vetalov.com` |

El proyecto Pages está conectado por Git; no hay tokens de Cloudflare guardados
en GitHub ni en el repositorio.

## IONOS

- El dominio está registrado en IONOS y el correo sigue allí.
- **DNS:** los nameservers se cambiaron de `ns*.ui-dns.*` a los de Cloudflare.
  En IONOS, la zona DNS propia queda desactivada al usar nameservers externos.
- **Web:** se subió el sitio a la raíz del espacio web por SFTP. La raíz estaba
  prácticamente vacía (solo un `index.html` que redirigía a `defaultsite`); no
  se encontraron archivos de WordPress.
- **Base de datos de WordPress:** si sigue existiendo, se borra en
  **IONOS → Bases de datos → phpMyAdmin**. Por SFTP no se puede.
- **Certificado SSL Starter Wildcard `*.vetalov.com`:** no cubre el dominio
  raíz `vetalov.com`. Ya no es necesario para la web al estar en Cloudflare.
  No hace falta borrarlo; si se elimina, se revoca de forma permanente.
- **Acceso SFTP:** host y usuario en el panel de IONOS. La contraseña está en
  local, no en el repo. El host y el usuario no se documentan aquí.

### Si hubiera que volver atrás

1. En IONOS, restaurar los nameservers `ns1031.ui-dns.com`,
   `ns1049.ui-dns.biz`, `ns1095.ui-dns.org`, `ns1106.ui-dns.de`.
2. Restaurar los registros DNS desde `dns-vetalov-antes.json` o desde el panel
   de IONOS.
3. La web seguiría en el espacio web de IONOS, porque los archivos se subieron
   allí.

## Credenciales y archivos locales

Nada de esto se sube al repositorio:

| Archivo | Contenido |
| --- | --- |
| `~/.config/vetalov/cloudflare.token` | API token de Cloudflare (permisos Pages + DNS/Zone de `vetalov.com` y `pearandco.es`) |
| `~/.config/vetalov/ionos-password` | Contraseña SFTP de IONOS |
| `VETALOV/guardar-token-cloudflare.py` | Guarda el token con `getpass` |
| `VETALOV/guardar-password-ionos.py` | Guarda la contraseña SFTP con `getpass` |
| `VETALOV/ionos-lftp.sh` | Wrapper de `lftp` para IONOS (lee la contraseña del archivo) |
| `VETALOV/cf-wrangler.sh` | Wrapper de Wrangler usado para un deploy directo puntual |
| `VETALOV/dns-vetalov-antes.json` | Copia de los registros DNS antes del cambio |

Todos los archivos sensibles tienen permisos `600`. Si el token se ha
compartido o pegado en un chat, conviene **revocarlo y crear otro**.

## Comandos útiles

### Ver la web en local

```bash
cd /Volumes/RAID/CLIENTES/VETALOV/vetalov-web
python3 -m http.server 8000
```

### Generar la carpeta publicable

```bash
cd /Volumes/RAID/CLIENTES/VETALOV/vetalov-web
sh scripts/build-cloudflare.sh
```

### Publicar

```bash
git add -A
git commit -m "Cambios"
git push
```

Cloudflare Pages despliega solo desde `main`. También existe el workflow
`.github/workflows/pages.yml`, que publica una copia en GitHub Pages.

### Subir a IONOS por SFTP (solo si se mantiene el hosting)

```bash
sh /Volumes/RAID/CLIENTES/VETALOV/ionos-lftp.sh "ls"
sh /Volumes/RAID/CLIENTES/VETALOV/ionos-lftp.sh "mirror -R /Volumes/RAID/CLIENTES/VETALOV/vetalov-web/dist /"
```

### Comprobar DNS

```bash
dig @1.1.1.1 +short NS vetalov.com
dig @8.8.8.8 +short NS vetalov.com
dig @1.1.1.1 +short A vetalov.com
dig +short MX vetalov.com
dig +short TXT vetalov.com
```

### Comprobar TLS

```bash
printf 'Q\n' | openssl s_client -connect vetalov.com:443 \
  -servername vetalov.com -brief
```

Errores vistos durante la puesta en marcha (ya resueltos):

- `SSL alert 80 / no peer certificate available`: el servidor no presentaba
  certificado (IONOS).
- `SSL alert 40 / handshake failure`: Cloudflare aún no tenía certificado
  emitido para el hostname.

Estado actual (02/12/2026): TLS 1.3, certificado `CN=vetalov.com` verificado
correctamente, y `CN=www.vetalov.com` en el otro hostname.

### Comprobar Cloudflare por API

```bash
python3 - <<'PY'
import pathlib, requests
tok = (pathlib.Path.home() / ".config/vetalov/cloudflare.token").read_text().strip()
S = requests.Session(); S.headers.update({"Authorization": "Bearer " + tok})
B = "https://api.cloudflare.com/client/v4"
ACC = "6b67134c35c061f8af16b8e8d74636ad"
z = (S.get(B + "/zones", params={"name": "vetalov.com"}).json().get("result") or [{}])[0]
print("Zona:", z.get("status"), z.get("name_servers"))
for n in ("vetalov.com", "www.vetalov.com"):
    d = (S.get(f"{B}/accounts/{ACC}/pages/projects/vetalov-web/domains/{n}").json().get("result") or {})
    print(n, d.get("status"), (d.get("validation_data") or {}).get("status"))
PY
```

## Estado pendiente (a 02/12/2026)

- [x] **Propagación DNS.** Nameservers de Cloudflare activos y propagados.
- [x] **SSL y Pages para `vetalov.com`.** Certificado emitido y dominios
      `active`.
- [ ] **NIF y revisión legal** del aviso legal (`aviso-legal.html`).
- [ ] **Borrar la base de datos de WordPress** en IONOS si ya no se usa.
- [ ] **DKIM:** comprobar si IONOS usa DKIM y añadir el registro.
- [ ] **Contenido de la web antigua:** las páginas «Manifiesto» y «Nuestros
      trabajos» no estaban en el HTML guardado. Si se quieren sus textos, hay
      que guardarlas.
- [ ] **CMS / panel de contenidos:** plan en [`docs/cms.md`](cms.md). Pendiente
      decidir y ejecutar la Fase 1.
- [ ] **Revisar si se mantiene** el espejo de GitHub Pages y el hosting de
      IONOS.
- [ ] **Rotar el token de Cloudflare** si se compartió.

## Historial resumido

1. Se creó el sitio estático con la identidad de VETALOV y fotos reales.
2. Se publicó el repositorio en GitHub y se creó el proyecto de Cloudflare
   Pages `vetalov-web`.
3. Se añadió el staging `vetalov.pearandco.es` con SSL.
4. Se extrajeron los datos reales de la web anterior (teléfono, email,
   dirección y redes) y se integraron.
5. Se creó la página `proximamente.html` y su captura.
6. Se intentó sustituir la web de IONOS por SFTP; la raíz no contenía
   WordPress, solo un `defaultsite`.
7. Se añadió `vetalov.com` a Cloudflare, se copiaron los registros de correo y
   se cambiaron los nameservers en IONOS.
8. Queda la emisión del certificado y la validación de los dominios de Pages.
9. El 02/12/2026 Let's Encrypt validó el certificado por TXT y
   `vetalov.com`/`www.vetalov.com` pasaron a **active** con TLS 1.3.
