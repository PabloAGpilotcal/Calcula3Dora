# Calcula3Dora

Calculadora de costos y precios de impresión 3D. Funciona en el navegador, se instala como app en el celular o la PC y anda sin internet.

Calcula: material, electricidad, desgaste de la impresora, mano de obra, embalaje, impresiones fallidas, margen y comisión de la plataforma.

## Publicarla en GitHub (GitHub Pages)

1. Entrá a https://github.com/new y creá un repositorio público llamado `calcula3dora`.
2. Hacé clic en **uploading an existing file** y arrastrá **el contenido** de esta carpeta (`index.html`, `manifest.webmanifest`, `sw.js`, `.nojekyll`, la carpeta `icons` y este README). Después **Commit changes**.
3. En el repositorio: **Settings → Pages**. En *Build and deployment* elegí **Deploy from a branch**, rama `main`, carpeta `/ (root)`, y **Save**.
4. A los 1 o 2 minutos queda en `https://TU-USUARIO.github.io/calcula3dora/`.

## Instalarla

- **Android (Chrome):** abrí el link y tocá **Instalar app** (o menú ⋮ → *Instalar aplicación*).
- **iPhone (Safari):** botón Compartir → **Agregar a pantalla de inicio**.
- **PC (Chrome/Edge):** ícono de instalar en la barra de direcciones.

## Agregar impresoras

Dentro de la app podés guardar tus propias configuraciones con el botón **Guardar**. Para sumar modelos a la lista fija, editá el objeto `PRINTERS` en `index.html` (nombre y W promedio).

Los consumos de la lista son estimaciones promedio durante la impresión. Para saber el tuyo con precisión, medilo con un enchufe medidor.

## Actualizar

Si cambiás `index.html`, subí también el número de `VERSION` en `sw.js` (por ejemplo `calcula3dora-v3`) para que las apps instaladas se actualicen.
