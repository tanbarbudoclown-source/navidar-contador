# Gráficas en vivo para OBS

Panel web para controlar textos y gráficas de una transmisión desde una PC o un celular. La vista pública es una fuente de navegador para OBS y se actualiza al guardar desde el panel.

## Enlaces

- Panel privado: abrir la página principal del sitio y entrar con el usuario de Firebase Authentication.
- Vista para OBS: agregar `?view=overlay` al final de la URL publicada.
- Tamaño sugerido en OBS: 1920 × 1080.
- Moneda: no se usa; esta versión muestra nombres, redes y mensajes.

## Datos que se pueden mostrar

- Nombre, programa o canal.
- Cargo o segunda línea.
- Instagram, Facebook, YouTube y TikTok.
- Aviso o mensaje breve.
- Color de acento.
- Activar u ocultar la gráfica sin borrar los datos.

La vista para OBS coloca la gráfica abajo a la izquierda y deja transparente el resto del lienzo. El modo elegido determina si aparecen el nombre, las redes o el mensaje.

## Firebase

La configuración pública se encuentra en `firebase-config.js`. El panel usa Firebase Authentication con correo y contraseña. Realtime Database guarda los datos publicados en `/campaign/public`; solo el usuario administrador puede escribir, y la vista de OBS puede leer esa información.

Las reglas están en `database.rules.json`. Si se cambia el UID del administrador, también hay que actualizar las reglas en Firebase Console y publicarlas. No guardes contraseñas ni datos personales privados en los campos de la gráfica: la vista de OBS es pública.

## Publicación

GitHub Pages publica desde `main` y `/(root)`. Al subir un cambio a la rama, GitHub vuelve a desplegar el sitio. En OBS, usa la URL pública seguida de `?view=overlay` como fuente de navegador.
