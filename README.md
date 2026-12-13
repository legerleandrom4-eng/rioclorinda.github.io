# Río Paraguay en Clorinda

Tablero público con la altura del río Paraguay en Puerto Pilcomayo y un mapa de exposición estimada a crecidas para Clorinda, Formosa.

- `index.html`: la página.
- `dem.json`: relieve del mapa (AWS Terrain Tiles, datos abiertos), calibrado al ajuste de 51 m sobre la escala.
- `data/nivel.json`: último dato y serie histórica. Lo actualiza solo GitHub cada 3 horas.
- `scripts/actualizar.py`: baja el dato de Prefectura Naval Argentina y, de respaldo, del INA (serie 55).
- `.github/workflows/actualizar.yml`: programa la actualización.

## Cómo publicarlo (una sola vez)

1. En GitHub, **New repository**. Nombre: `rio-clorinda`. Público. Crear.
2. **Add file → Upload files** y arrastrar todo el contenido de esta carpeta (incluida la carpeta `.github`). **Commit changes**.
   - Si al arrastrar no aparece `.github` (está oculta en algunas computadoras): **Add file → Create new file**, nombre `.github/workflows/actualizar.yml`, pegar el contenido del archivo y guardar.
3. **Settings → Actions → General → Workflow permissions**: elegir **Read and write permissions** y guardar.
4. **Settings → Pages → Build and deployment**: Source **Deploy from a branch**, rama **main**, carpeta **/ (root)**. Guardar.
5. **Actions → Actualizar altura del río → Run workflow**, para la primera actualización.
6. En 1 o 2 minutos el sitio queda en `https://SU-USUARIO.github.io/rio-clorinda/`.

## Dominio propio (opcional)

Comprar el dominio (por ejemplo en NIC Argentina, `.com.ar`), cargarlo en **Settings → Pages → Custom domain** y crear en el DNS un registro CNAME hacia `SU-USUARIO.github.io`.

## Para tener en cuenta

- GitHub puede demorar las tareas programadas varios minutos y las pausa si el repositorio pasa 60 días sin cambios (con actualizaciones cada 3 horas eso no ocurre).
- Si Prefectura publica "S/E" (sin escala), el sitio muestra el último valor válido y la demora en horas.
- La sección de estaciones de Paraguay (DINAC) se actualiza a mano, editando la línea `const PY=` en `index.html`.
- Es una estimación orientativa: no reemplaza los avisos de Defensa Civil.
