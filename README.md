# FiberHome HG6145F — recuperación de acceso admin

[Español](#español) · [English](#english)

![Modelo](https://img.shields.io/badge/router-HG6145F-informational)
![Firmware](https://img.shields.io/badge/firmware-INTL%20RP2934-blue)
![Licencia](https://img.shields.io/badge/licencia-MIT-green)
![Uso](https://img.shields.io/badge/uso-solo%20tu%20propio%20router-red)

> **Aviso legal / Disclaimer**
>
> Este proyecto es para **recuperar el acceso a un router FiberHome HG6145F de tu propiedad** cuando el ISP cambió la contraseña de administrador y no la conoces. No es una herramienta de acceso remoto ni un exploit para redes de terceros. Usarlo contra equipos ajenos puede ser ilegal.
>
> El script es de **solo lectura**: no cambia contraseñas, no resetea el router y no modifica la configuración. Aun así, úsalo bajo tu responsabilidad y revisa el código antes de ejecutarlo.
>
> El backup de configuración contiene credenciales de tu red. **No lo compartas** ni publiques capturas sin redactar.

---

## Español

### ¿Qué es?

Un PoC (proof of concept) en JavaScript que recupera la contraseña de administrador de un **FiberHome HG6145F con firmware internacional (INTL)** desde el propio backup de configuración del router.

La contraseña de admin **no está hardcodeada** y **es distinta en cada equipo**: el script la obtiene dinámicamente del backup de tu router. Por eso puede servirte aunque la clave de tu equipo no coincida con la de otro.

### ¿Para quién?

Para el dueño del router que:

- puede entrar con el usuario normal (`user`), pero no con `admin`;
- no quiere resetear de fábrica y perder la configuración;
- necesita la clave de admin para cambiar el WiFi, el TR-069, el reenvío de puertos o el acceso remoto.

### ¿Qué hace exactamente?

1. Inicia sesión con el usuario normal en la página de login del router.
2. Pide al router que genere el backup de configuración (`down_cfgfile`).
3. Descarga el archivo `usrconfig_conf`.
4. Lo descifra: el backup está ofuscado con XOR y un contador; el script **detecta automáticamente** el desplazamiento.
5. Extrae `WebSuperPassword` y las `KeyPassphrase` del backup y las descifra con AES-128-ECB usando la clave que emplea el firmware.
6. Inicia sesión como `admin` con la contraseña recuperada.
7. Muestra el usuario/contraseña de admin y las claves WiFi en un panel, y deja el detalle en la consola.

No se cambia ninguna contraseña ni se envía información a internet. Todo ocurre en tu navegador, dentro de tu red local.

### Compatibilidad

| Modelo | Firmware | Estado |
| --- | --- | --- |
| FiberHome HG6145F | INTL `RP2934` | ✅ Probado |
| FiberHome HG6145F | Otros firmware INTL | ⚠️ Puede funcionar; reportar |
| Otros FiberHome | — | ❌ No probado |

El script está pensado para las páginas `login_inter.html` y `main_inter.html`. Si tu firmware usa otras rutas, puede requerir ajustes.

### Requisitos

- Estar conectado a la LAN del router (WiFi o cable).
- Un navegador de escritorio: Chrome, Edge o Firefox.
- Conocer la contraseña del **usuario normal** (normalmente `user` / `user1234`, o la que figura en la etiqueta del router).
- No necesitas Python, Node ni instalar nada.

> Si el ISP también cambió la contraseña del usuario normal y no la tienes, este método no puede empezar. En ese caso tendrás que contactar al ISP o usar la etiqueta del equipo.

### Uso rápido — consola del navegador (recomendado)

1. Conéctate al router y abre `http://192.168.1.1` (o la IP de tu gateway).
2. Inicia sesión con el usuario normal (`user` / `user1234` o el de la etiqueta).
3. Cuando estés en la página principal, abre las herramientas de desarrollo:
   - Chrome/Edge: `F12` o `Ctrl+Shift+I` → pestaña **Console**.
   - Firefox: `F12` → **Consola**.
4. Abre el archivo [`poc.js`](poc.js), copia **todo** su contenido y pégalo en la consola.
   - Si Chrome muestra el aviso de “no pegues código que no entiendes”, escribe `allow pasting` y pulsa Enter.
5. Pulsa Enter y espera entre 10 y 30 segundos.
6. Lee el panel de resultado y la consola. El panel muestra la clave de admin y las claves WiFi.
7. Cierra sesión en el router, entra como `admin` con la contraseña recuperada y **cámbiala** desde la interfaz.

La consola mostrará algo parecido a esto (valores de ejemplo, no reales):

```text
[FH-Recovery] Iniciando recuperacion en http://192.168.1.1/html/main_inter.html
[FH-Recovery] Login OK -> http://192.168.1.1/html/main_inter.html
[FH-Recovery] Sesion de usuario normal OK.
[FH-Recovery] Backup descargado: 10034 bytes
[FH-Recovery] Backup descifrado (XOR i+104).
[FH-Recovery] *** Admin recuperado del backup: admin / ******** ***
[FH-Recovery] WiFi 1 (fh_XXXXXX) = ********
[FH-Recovery] WiFi 5 (fh_XXXXXX_5G) = ********
[FH-Recovery] *** LOGIN ADMIN OK ***
[FH-Recovery] Usuario: admin
[FH-Recovery] Contrasena: ********
```

### Uso alternativo — bookmarklet

1. Muestra la barra de marcadores del navegador.
2. Crea un marcador nuevo con cualquier nombre (por ejemplo `FH Recovery`).
3. En el campo **URL** pega el contenido completo de [`poc.js`](poc.js). El archivo ya empieza con `javascript:`.
4. Abre el router, inicia sesión como usuario normal y pulsa el marcador.
5. Si el navegador elimina el prefijo `javascript:` al pegar, escríbelo a mano al principio de la URL.

> Algunos navegadores limitan la longitud de los marcadores. Si no funciona, usa la consola o Tampermonkey.

### Tampermonkey (opcional)

Tampermonkey permite ejecutar el script automáticamente al entrar a la página principal del router.

1. Instala la extensión **Tampermonkey** en tu navegador.
2. Crea un script nuevo y reemplaza su contenido por este encabezado:

```javascript
// ==UserScript==
// @name         FiberHome HG6145F - recuperar admin
// @namespace    https://github.com/isackson99/fiberhome-hg6145f
// @version      1.0.0
// @description  Recupera la contrasena de admin desde el backup de configuracion (solo tu propio router)
// @match        http://192.168.1.1/html/main_inter.html*
// @match        http://192.168.100.1/html/main_inter.html*
// @match        http://192.168.0.1/html/main_inter.html*
// @grant        none
// @run-at       document-idle
// ==/UserScript==

// Pega aqui el contenido completo de poc.js
```

3. Debajo del encabezado, pega **todo** el contenido de [`poc.js`](poc.js). La primera línea (`javascript:`) es válida como etiqueta de JavaScript y no molesta.
4. Guarda el script y abre la página principal del router con sesión de usuario normal.
5. El script se ejecuta solo. Si tu router usa otra IP o ruta, ajusta los `@match`.

Si prefieres no pegar el archivo, puedes agregar esta línea al encabezado para cargarlo desde GitHub:

```javascript
// @require https://raw.githubusercontent.com/isackson99/fiberhome-hg6145f/main/poc.js
```

La opción `@require` descarga código remoto: úsala solo si confías en el repositorio y tienes conexión a internet. La opción de pegar el archivo local no hace peticiones externas.

### Configuración

Al principio de `poc.js` puedes ajustar:

| Constante | Valor por defecto | Para qué |
| --- | --- | --- |
| `BASIC_USER` | `user` | Usuario normal del router |
| `BASIC_PASS` | `user1234` | Contraseña del usuario normal |
| `ASK_IF_BASIC_LOGIN_FAILS` | `true` | Pide usuario/contraseña si el login normal falla |
| `CFG_XOR_K` | `104` | Valor inicial del XOR; el script prueba 0..255 si no coincide |
| `CFG_AES_KEY` | `ABCDEFGHIJKLMNOP` | Clave AES-128-ECB del firmware |
| `ADMIN_USER` | `admin` | Usuario administrador por defecto |

Si tu router usa otra IP, cambia también `LOGIN_PAGE` si la ruta no es `/html/login_inter.html`.

### Solución de problemas

| Síntoma | Causa probable | Solución |
| --- | --- | --- |
| `login basico fallo` o redirección a `index.html` | La contraseña de `user` no es `user1234` | Usa la de la etiqueta del router; el script te la pedirá si `ASK_IF_BASIC_LOGIN_FAILS` está activo |
| `No pude descargar usrconfig_conf` o error `502` | La sesión no generó el archivo o expiró | Vuelve a iniciar sesión como `user`, espera unos segundos y ejecuta otra vez |
| `session_valid: 0` | Sesión vencida o bloqueada | Cierra sesión, vuelve a entrar y reintenta |
| `login_result: 2` o mensaje de bloqueo | Varios intentos fallidos de admin | Espera **30 minutos** y vuelve a ejecutar; la clave del backup suele ser correcta |
| `No pude detectar el XOR del backup` | El firmware usa otro formato | Abre un issue con el modelo, firmware y los primeros bytes del backup (sin credenciales) |
| `No encontre/descifre WebSuperPassword` | La clave AES cambió en ese firmware | Abre un issue con la versión de firmware; no adjuntes el backup completo |
| El panel no aparece | Error de JavaScript o CSP | Revisa la consola (`F12`); prueba pegando el script en la consola en lugar del bookmarklet |
| Muchos `403` en la consola | Es normal con la sesión de usuario | El script solo los usa para reconocimiento; el login admin es el que habilita el resto |
| El script avisa que el modelo no es HG6145F | Otro modelo o firmware | Puede funcionar parcialmente; no está garantizado |

### Seguridad y buenas prácticas

- **No compartas el backup** `usrconfig_conf`: contiene la contraseña de admin, las claves WiFi, credenciales TR-069/ACS y otros datos de tu red.
- El script no descarga archivos a tu equipo; si haces capturas de pantalla, bórralas cuando termines.
- Después de recuperar el acceso, **cambia la contraseña de admin** y las claves WiFi desde la interfaz del router.
- Desactiva el acceso de administración desde WAN/Internet si no lo necesitas.
- No ejecutes el script en redes públicas, hoteles, oficinas o routers que no sean tuyos.
- El script no tiene telemetría ni envía datos a ningún servidor. La opción `@require` de Tampermonkey es la única que descarga código externo.

### Preguntas frecuentes

**¿Esto cambia mi contraseña?**  
No. Solo lee el backup y prueba el login. El cambio de contraseña lo haces tú después, desde la interfaz.

**¿La contraseña de admin es la misma para todos los HG6145F?**  
No. Es por equipo. El script la recupera de tu propio backup; no hay una clave universal en el repositorio.

**¿Funciona si reseteo el router de fábrica?**  
El reset restaura la configuración por defecto y puedes perder el acceso del ISP. Este método está pensado justamente para evitar el reset.

**¿Necesito internet?**  
No, si pegas el archivo localmente. Solo necesitas estar en la LAN del router.

**¿Funciona en el móvil?**  
No es recomendable: necesitas consola de escritorio o un bookmarklet. Usa un navegador de escritorio.

**¿Puedo usarlo en un HG6145F1, HG6245 u otro modelo?**  
No está probado. La lógica puede variar. Si te animas, prueba y reporta el resultado sin datos sensibles.

**¿Qué hago si el ISP cambió también la clave de `user`?**  
Este método necesita una sesión de usuario normal. Si no la tienes, contacta al ISP o revisa la etiqueta del router.

**¿Es legal?**  
En tu propio equipo y con autorización, sí. En equipos de terceros, no. Consulta las leyes de tu país.

### Reportar un modelo o un fallo

Abre un issue con:

- modelo y versión de firmware (por ejemplo `HG6145F` / `RP2934`);
- operador/país (si quieres);
- si el login de `user` funcionó;
- si el backup se descargó;
- la salida de la consola **redactada** (sin contraseñas, SSID, MAC, IP públicas ni backups).

No adjuntes el archivo `usrconfig_conf` ni capturas con credenciales visibles.

### Licencia

MIT. Copyright (c) 2026 isackson99.

<details>
<summary>Texto completo de la licencia MIT</summary>

```text
MIT License

Copyright (c) 2026 isackson99

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

</details>

---

## English

### What is this?

A JavaScript proof of concept that recovers the administrator password of a **FiberHome HG6145F running international (INTL) firmware** from the router's own configuration backup.

The admin password is **not hardcoded** and **differs per device**: the script reads it dynamically from your router's backup. That is why it can work even if your unit's password is different from someone else's.

### Who is it for?

For the router owner who:

- can log in with the regular user account (`user`) but not as `admin`;
- does not want to factory reset and lose the configuration;
- needs admin access to change WiFi, TR-069, port forwarding or remote management.

### What does it do?

1. Logs in with the regular user account on the router login page.
2. Asks the router to generate a configuration backup (`down_cfgfile`).
3. Downloads the `usrconfig_conf` file.
4. Decrypts it: the backup is obfuscated with XOR and a counter; the script **auto-detects** the offset.
5. Extracts `WebSuperPassword` and the `KeyPassphrase` values and decrypts them with AES-128-ECB using the firmware key.
6. Logs in as `admin` with the recovered password.
7. Shows the admin username/password and WiFi keys in a panel, with full details in the console.

It does not change any password or send data to the internet. Everything runs in your browser, inside your local network.

### Compatibility

| Model | Firmware | Status |
| --- | --- | --- |
| FiberHome HG6145F | INTL `RP2934` | ✅ Tested |
| FiberHome HG6145F | Other INTL firmware | ⚠️ May work; please report |
| Other FiberHome models | — | ❌ Not tested |

The script targets `login_inter.html` and `main_inter.html`. Other firmware paths may need adjustments.

### Requirements

- Be connected to the router LAN (WiFi or Ethernet).
- A desktop browser: Chrome, Edge or Firefox.
- The **regular user** password (usually `user` / `user1234`, or the one printed on the router label).
- No Python, Node or extra software required.

> If your ISP also changed the regular user password and you do not have it, this method cannot start. In that case, contact your ISP or check the router label.

### Quick start — browser console (recommended)

1. Connect to the router and open `http://192.168.1.1` (or your gateway IP).
2. Log in with the regular user account (`user` / `user1234` or the label credentials).
3. Once on the main page, open the developer tools:
   - Chrome/Edge: `F12` or `Ctrl+Shift+I` → **Console** tab.
   - Firefox: `F12` → **Console**.
4. Open [`poc.js`](poc.js), copy **all** of its contents and paste it into the console.
   - If Chrome shows the “don't paste code you don't understand” warning, type `allow pasting` and press Enter.
5. Press Enter and wait 10–30 seconds.
6. Read the result panel and the console. The panel shows the admin password and WiFi keys.
7. Log out of the router, log in as `admin` with the recovered password and **change it** from the web UI.

The console output will look similar to this (example values, not real):

```text
[FH-Recovery] Iniciando recuperacion en http://192.168.1.1/html/main_inter.html
[FH-Recovery] Login OK -> http://192.168.1.1/html/main_inter.html
[FH-Recovery] Sesion de usuario normal OK.
[FH-Recovery] Backup descargado: 10034 bytes
[FH-Recovery] Backup descifrado (XOR i+104).
[FH-Recovery] *** Admin recuperado del backup: admin / ******** ***
[FH-Recovery] WiFi 1 (fh_XXXXXX) = ********
[FH-Recovery] WiFi 5 (fh_XXXXXX_5G) = ********
[FH-Recovery] *** LOGIN ADMIN OK ***
[FH-Recovery] Usuario: admin
[FH-Recovery] Contrasena: ********
```

### Alternative — bookmarklet

1. Show the browser bookmarks bar.
2. Create a new bookmark with any name (for example `FH Recovery`).
3. In the **URL** field, paste the full contents of [`poc.js`](poc.js). The file already starts with `javascript:`.
4. Open the router, log in as the regular user and click the bookmark.
5. If the browser strips the `javascript:` prefix when pasting, type it manually at the beginning of the URL.

> Some browsers limit bookmark length. If it does not work, use the console or Tampermonkey.

### Tampermonkey (optional)

Tampermonkey can run the script automatically when you open the router's main page.

1. Install the **Tampermonkey** extension in your browser.
2. Create a new script and replace its contents with this header:

```javascript
// ==UserScript==
// @name         FiberHome HG6145F - admin recovery
// @namespace    https://github.com/isackson99/fiberhome-hg6145f
// @version      1.0.0
// @description  Recovers the admin password from the configuration backup (your own router only)
// @match        http://192.168.1.1/html/main_inter.html*
// @match        http://192.168.100.1/html/main_inter.html*
// @match        http://192.168.0.1/html/main_inter.html*
// @grant        none
// @run-at       document-idle
// ==/UserScript==

// Paste the full contents of poc.js here
```

3. Below the header, paste **all** of [`poc.js`](poc.js). Its first line (`javascript:`) is a valid JavaScript label and does no harm.
4. Save the script and open the router's main page with a regular user session.
5. The script runs by itself. If your router uses a different IP or path, adjust the `@match` lines.

If you prefer not to paste the file, add this line to the header to load it from GitHub:

```javascript
// @require https://raw.githubusercontent.com/isackson99/fiberhome-hg6145f/main/poc.js
```

`@require` downloads remote code: use it only if you trust the repository and have internet access. Pasting the local file makes no external requests.

### Configuration

At the top of `poc.js` you can adjust:

| Constant | Default | Purpose |
| --- | --- | --- |
| `BASIC_USER` | `user` | Regular router user |
| `BASIC_PASS` | `user1234` | Regular user password |
| `ASK_IF_BASIC_LOGIN_FAILS` | `true` | Prompts for credentials if the normal login fails |
| `CFG_XOR_K` | `104` | Initial XOR value; the script tries 0..255 if it does not match |
| `CFG_AES_KEY` | `ABCDEFGHIJKLMNOP` | Firmware AES-128-ECB key |
| `ADMIN_USER` | `admin` | Default administrator username |

If your router uses another IP, also change `LOGIN_PAGE` if the path is not `/html/login_inter.html`.

### Troubleshooting

| Symptom | Likely cause | Fix |
| --- | --- | --- |
| `login basico fallo` or redirect to `index.html` | The `user` password is not `user1234` | Use the router label password; the script will prompt if `ASK_IF_BASIC_LOGIN_FAILS` is enabled |
| `No pude descargar usrconfig_conf` or `502` | The session did not generate the file or expired | Log in as `user` again, wait a few seconds and rerun |
| `session_valid: 0` | Expired or blocked session | Log out, log in again and retry |
| `login_result: 2` or blocked message | Too many failed admin attempts | Wait **30 minutes** and rerun; the backup password is usually correct |
| `No pude detectar el XOR del backup` | The firmware uses another format | Open an issue with model, firmware and the first bytes of the backup (no credentials) |
| `No encontre/descifre WebSuperPassword` | The AES key changed in that firmware | Open an issue with the firmware version; do not attach the full backup |
| The panel does not appear | JavaScript or CSP error | Check the console (`F12`); try pasting the script into the console instead of the bookmarklet |
| Many `403` messages in the console | Normal with a regular user session | The script only uses them for reconnaissance; the admin login unlocks the rest |
| The script warns that the model is not HG6145F | Another model or firmware | It may work partially; not guaranteed |

### Security and good practices

- **Do not share** the `usrconfig_conf` backup: it contains the admin password, WiFi keys, TR-069/ACS credentials and other network data.
- The script does not download files to your computer; delete any screenshots when you are done.
- After recovering access, **change the admin password** and WiFi keys in the router UI.
- Disable WAN/Internet administration if you do not need it.
- Do not run the script on public, hotel, office or third-party networks.
- The script has no telemetry and sends no data to any server. Tampermonkey's `@require` option is the only part that downloads external code.

### FAQ

**Does this change my password?**  
No. It only reads the backup and tries the login. You change the password yourself afterwards from the web UI.

**Is the admin password the same on every HG6145F?**  
No. It is per device. The script recovers it from your own backup; there is no universal key in this repository.

**Does it work after a factory reset?**  
A factory reset restores defaults and may lose ISP access. This method is meant to avoid the reset.

**Do I need internet access?**  
No, if you paste the file locally. You only need to be on the router LAN.

**Does it work on mobile?**  
Not recommended: you need desktop dev tools or a bookmarklet. Use a desktop browser.

**Can I use it on an HG6145F1, HG6245 or another model?**  
Not tested. The logic may differ. If you try, report the result without sensitive data.

**What if the ISP also changed the `user` password?**  
This method needs a regular user session. If you do not have it, contact your ISP or check the router label.

**Is it legal?**  
On your own device and with authorization, yes. On third-party devices, no. Check your local laws.

### Reporting a model or a bug

Open an issue with:

- model and firmware version (for example `HG6145F` / `RP2934`);
- operator/country (optional);
- whether the `user` login worked;
- whether the backup was downloaded;
- the **redacted** console output (no passwords, SSIDs, MAC addresses, public IPs or backups).

Do not attach `usrconfig_conf` or screenshots with visible credentials.

### License

MIT. Copyright (c) 2026 isackson99.
