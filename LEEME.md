# Entreno — tu app de entrenamiento

App web (PWA) que lee tus datos de Intervals.icu en directo y te comunica con tu entrenador en Claude.

## Publicarla en GitHub Pages (gratis)

1. Entra en github.com → botón **New** (nuevo repositorio) → nombre `entreno` → **Public** → **Create repository**.
2. En la página del repositorio pulsa **uploading an existing file** y arrastra TODOS estos archivos
   (index.html, manifest.json, sw.js, icon-192.png, icon-512.png, icon-512-maskable.png, LEEME.md) → **Commit changes**.
3. **Settings → Pages** → en "Branch" elige **main** y **/(root)** → **Save**.
4. Espera 1–2 minutos. Tu app estará en `https://TU-USUARIO.github.io/entreno/`.

## Instalarla en el móvil

1. Abre esa dirección en Chrome del móvil.
2. Pon tu ID de atleta y tu API key de Intervals (Settings → Developer Settings) y pulsa **Guardar**.
   La clave se queda solo en tu móvil: no está en GitHub.
3. Menú de Chrome (⋮) → **Añadir a pantalla de inicio**.

## Actualizarla

Cuando te pase una versión nueva, sube los archivos otra vez al repositorio (Add file → Upload files), reemplazando los anteriores.
