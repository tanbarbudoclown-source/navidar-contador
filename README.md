# Navidar — contador en vivo

Contador manual para una campaña solidaria. Tiene un panel de administración para anotar aportes y una vista pública pensada para agregar a OBS como Fuente de navegador. No procesa pagos ni solicita datos de donantes.

## Vista rápida

- Panel: `index.html` (sin configurar Firebase funciona en modo demostración local).
- Vista para OBS: `index.html?view=overlay`.
- Moneda inicial: ARS.
- Colores: azul profundo, turquesa, coral y dorado.

## Para sincronizar el panel con OBS

La vista de demostración guarda datos en el navegador actual. Para que los cambios se sincronicen desde el panel publicado hacia OBS, configurá Firebase Realtime Database y autenticación de administrador:

1. Creá un proyecto Firebase y una app web.
2. En Authentication, habilitá el proveedor Correo electrónico/Contraseña y creá el usuario administrador.
3. Creá una Realtime Database.
4. En Authentication > Usuarios, copiá el UID del usuario administrador.
5. En `database.rules.json`, reemplazá `REEMPLAZAR_POR_UID_ADMIN` por ese UID y publicá estas reglas.
6. En `firebase-config.js`, completá `apiKey`, `projectId` y `databaseURL` con los valores de la app web. Para pesos argentinos, dejá `currency: "ARS"`.
7. Publicá los archivos en un hosting HTTPS.
8. En OBS, agregá una Fuente de navegador con la URL pública seguida de `?view=overlay`. Usá 1920 × 1080 para una escena horizontal.

Las reglas permiten lectura pública del total para que OBS pueda mostrarlo. Solo el UID administrador puede cambiar la campaña o los aportes. No guardes nombres, teléfonos ni comprobantes en el historial.

## Operación

1. Abrí la página del panel e iniciá sesión.
2. Anotá cada aporte y presioná **Sumar al contador**.
3. Si hubo un error, quitá el registro desde el historial.
4. Cambiá nombre, frase o meta en **Campaña y meta**.
5. La vista de OBS refleja los cambios en pocos segundos.

## GitHub Pages

El proyecto es estático y puede publicarse en GitHub Pages. Antes de hacerlo, configurá Firebase y las reglas de seguridad descritas arriba. La página administrativa requiere las credenciales del usuario creado en Firebase Authentication.
