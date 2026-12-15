# Cata de turrones

App web para catar turrones: haz una foto de cada turrón, que cada catador le ponga una nota del 1 al 10 y la app calcula la media y muestra un ranking con podio. Con Firebase, todos los móviles ven las mismas notas en directo.

## Cómo se usa

1. **Añadir turrón**: foto (cámara o galería) y nombre.
2. **Votar**: toca un turrón, escribe tu nombre y elige una nota del 1 al 10. Si votas otra vez con el mismo nombre, tu nota se cambia y no cuenta dos veces.
3. **Ranking**: ordenado por la nota media. Los tres primeros salen en el podio.

## Instalarla en el iPhone

1. Publica la app (ver *Publicarla en internet* más abajo) y abre su URL en **Safari**.
2. Toca **Compartir** (el cuadrado con la flecha) → **Añadir a pantalla de inicio** → **Añadir**.
3. Ya tienes el icono del turrón en tu pantalla de inicio. Se abre a pantalla completa, sin barra de Safari, y usa la cámara del iPhone para las fotos.

La app se guarda en el iPhone (service worker), así que abre al instante incluso sin cobertura. Para ver y guardar notas compartidas necesita internet.

## Configurar Firebase (una sola vez)

1. Entra en https://console.firebase.google.com y crea un proyecto. Basta con el plan gratuito (Spark).
2. **Firestore Database** → *Crear base de datos* → elige una ubicación (por ejemplo `eur3`) → modo producción.
3. **Configuración del proyecto** → *Tus apps* → añade una app **Web** (`</>`). Copia el objeto `firebaseConfig`.
4. Pega ese objeto en `firebase-config.js`, en lugar de `null`:
   ```js
   window.FIREBASE_CONFIG = { apiKey: "...", authDomain: "...", projectId: "...", storageBucket: "...", messagingSenderId: "...", appId: "..." };
   ```
   Estas claves no son secretas y pueden ir en el repositorio. La seguridad la dan las reglas de Firestore.
5. Sube las reglas de `firestore.rules`. Puedes pegarlas en la consola (*Firestore → Reglas → Publicar*) o usar la CLI:
   ```bash
   npm i -g firebase-tools
   firebase login
   firebase use --add            # elige tu proyecto
   firebase deploy --only firestore:rules
   ```

## Publicarla en internet

La forma más sencilla es **Firebase Hosting**. Es gratis y funciona aunque el repositorio sea privado:

```bash
firebase deploy --only hosting
```

Te devuelve una URL del tipo `https://tu-proyecto.web.app` para compartir con los catadores.

También puedes usar GitHub Pages, aunque con un repositorio privado necesita un plan de pago de GitHub.

## Detalles

- Las fotos se reducen a 640 px en JPEG y se guardan dentro del documento de Firestore. No hace falta Firebase Storage.
- Colecciones: `turrones` (nombre, foto, fecha) y `notas` (turrón, nombre, nota del 1 al 10, fecha).
- No hay inicio de sesión: cualquiera que tenga la URL puede añadir, votar y borrar. Las reglas solo comprueban que los datos son válidos.
- Si `firebase-config.js` está en `null`, la app funciona en **modo local** y guarda los datos solo en ese navegador.
- Archivos de la app instalable: `manifest.webmanifest`, `sw.js` e `icons/`.
- Todo está en `index.html`, sin proceso de build. El SDK de Firebase (v13.4.0) se carga desde el CDN oficial.
