# Cata de turrones

App web para catar turrones: haz una foto de cada turrón, que cada catador le ponga una nota del 1 al 10 y la app calcula la media y muestra un ranking con podio. Con Firebase, todos los móviles ven las mismas notas en directo.

## Cómo se usa

1. **Catadores**: añade una vez a la gente que va a catar.
2. **Añadir turrón**: foto (cámara o galería) y nombre.
3. **Votar**: toca un turrón, toca a la persona y su nota. Al guardar, se selecciona sola la siguiente persona que aún no ha votado ese turrón. Con **+ Otro** añades a alguien sobre la marcha. Si alguien vuelve a votar, su nota se cambia y no cuenta dos veces.
4. **Ranking**: ordenado por la nota media. Los tres primeros salen en el podio.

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
5. **Authentication** → *Comenzar* → *Método de acceso* → activa **Anónimo**. Así la app reconoce cada móvil sin pedir login.
6. **PIN para borrar**: en *Firestore → Datos*, crea la colección `config` con un documento llamado `admin` y un campo `pin` de tipo **string** con tu PIN (por ejemplo `"483920"`). La app no puede leerlo. Solo lo consultan las reglas.
7. Sube las reglas de `firestore.rules`. Puedes pegarlas en la consola (*Firestore → Reglas → Publicar*) o usar la CLI:
   ```bash
   npm i -g firebase-tools
   firebase login
   firebase use --add            # elige tu proyecto
   firebase deploy --only firestore:rules
   ```

## Publicarla en internet

### Opción A: Firebase Hosting

La forma más sencilla es **Firebase Hosting**. Es gratis y funciona aunque el repositorio sea privado:

```bash
firebase deploy --only hosting
```

Te devuelve una URL del tipo `https://tu-proyecto.web.app` para compartir con los catadores.

### Opción B: GitHub Pages

1. El repositorio tiene que ser **público**, o tu cuenta tener GitHub Pro. Para hacerlo público: *Settings → General → Danger Zone → Change visibility → Public*.
2. *Settings → Pages* → **Source: Deploy from a branch** → Branch **main**, carpeta **/ (root)** → *Save*.
3. En uno o dos minutos la app estará en `https://deftglitter.github.io/CataTurrones/`.

Cada `git push` a `main` actualiza la web sola.

## Detalles

- Las fotos se reducen a 640 px en JPEG y se guardan dentro del documento de Firestore. No hace falta Firebase Storage.
- Colecciones: `turrones` (nombre, foto, fecha), `catadores` (nombre, fecha), `notas` (turrón, nombre, nota del 1 al 10, fecha), `admins` (móviles desbloqueados) y `config` (el PIN).
- **Borrar requiere PIN.** Cualquiera con la URL puede añadir turrones y votar, pero solo los móviles que hayan metido el PIN pueden borrar turrones, notas o catadores. Firestore lo comprueba con sus reglas, así que no sirve de nada saltarse la app. Cada móvil solo tiene que meter el PIN una vez.
- Usa un PIN de 6 cifras o más. Las reglas no limitan los intentos, y un PIN de 4 cifras se puede adivinar probando.
- Para cambiar el PIN, edita `config/admin` en la consola. Los móviles que ya estaban desbloqueados aparecen en la colección `admins`: borra su documento para quitarles el permiso.
- Si `firebase-config.js` está en `null`, la app funciona en **modo local** y guarda los datos solo en ese navegador.
- Archivos de la app instalable: `manifest.webmanifest`, `sw.js` e `icons/`.
- Todo está en `index.html`, sin proceso de build. El SDK de Firebase (v13.4.0) se carga desde el CDN oficial.
