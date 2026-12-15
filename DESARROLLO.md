# CuboStudio para desarrolladores

Cómo correrlo, sus atajos, el formato de los proyectos, cómo agregar ejemplos y qué hace cada archivo. Para conocer la app, ve el [README](README.md) o la [guía con imágenes](https://mauriciogc.github.io/cuboStudio/guia/).

## Correrlo

Three.js + Vite, sin frameworks. Todo corre en el navegador.

```bash
npm install
npm run dev       # http://localhost:5173/cuboStudio/
npm run build     # genera dist/ (sitio estático)
npm run preview   # sirve dist/ en http://localhost:4173/cuboStudio/
```

Cada push a `main` se publica solo en GitHub Pages (`.github/workflows/deploy.yml`).

## Atajos principales

| Herramienta | Tecla | | Acción | Tecla |
|---|---|---|---|---|
| Seleccionar | A | | Deshacer / rehacer | Ctrl+Z / Ctrl+Shift+Z |
| Selección rectangular | R | | Copiar / pegar / duplicar | Ctrl+C / V / D |
| Construir | B | | Agrupar / desagrupar | Ctrl+G / Ctrl+Shift+G |
| Caja | O | | Fusionar / separar | Ctrl+J / Ctrl+Shift+J |
| Borrar | E | | Espejo X | M |
| Pintar | P | | Marcar orillas | L |
| Rellenar | K | | Espacio 3D | V (capas con Q / W) |
| Gotero | I | | Imágenes guía | H |
| Calcomanía | S | | Mover el sol | U |
| | | | Vistas iso, frente, lado, atrás, arriba | 1 a 5 (F encuadra) |
| | | | Mis figuras / exportar / guardar | G / Ctrl+E / Ctrl+S |

Shift+clic borra, Alt+clic toma el color y Ctrl/⌘ + arrastrar construye o borra de corrido. La ayuda (**?**) tiene la lista completa.

## Formato del proyecto (`.json`)

```jsonc
{
  "format": "cubostudio",
  "version": 2,
  "size": 24,                 // cuadrícula
  "bevel": "soft",            // orillas: flat | soft | round (opcional)
  "background": "pradera",    // fondo (opcional)
  "light": { "preset": "noche", "sun": "#a9c1ff", "sunI": 0.5, "az": 140, "el": 50,
             "amb": "#4d5f99", "ground": "#151a2b", "ambI": 0.45,
             "shadows": true, "soft": 6, "glow": 1.6 },   // luz (opcional)
  "palette": ["#4fa3e0", "#ffe066/cube/2/0/3,1,1/0,0.5,0", "…"],
  "voxels": [x, y, z, índiceDePaleta, …],
  "stickers": [[px, py, pz, cara, diseño, color, tamaño, volteo], …],
  "name": "Mi figura"
}
```

Cada entrada de la paleta describe una pieza:

```text
#rrggbb[aa][*]/forma/cara/giro/ancho,alto,fondo/dx,dy,dz|gN
```

- `aa`: opacidad; `*`: la pieza brilla.
- `forma`: `cube`, `sphere`, `cylinder`, `cone`, `pyramid`, `wedge`, `compound:x,y,z,w,h,d;…` (piezas fusionadas)
  o `deform:dx,dy,dz,…` (cubo deformado: cuánto se corre cada una de sus 8 esquinas, en fracciones de su tamaño).
- `ancho,alto,fondo` / `dx,dy,dz`: tamaño y desplazamiento dentro de la casilla (pasos de 0.1).
- `|gN`: grupo.

Un cubo normal es solo su color.

## Ejemplos

Viven en `public/ejemplos/` como `.json` (el mismo formato que exporta la app) con su miniatura `.webp`.
El orden y los datos de la galería salen de `public/ejemplos/index.json`:

```json
{ "id": "gato", "name": "Gato", "file": "gato.json", "thumb": "gato.webp", "size": 24, "pieces": 428 }
```

Para agregar uno:

1. Exporta el proyecto `.json` desde la app.
2. Cópialo a `public/ejemplos/` y agrégalo a `index.json`.
3. Genera su miniatura de 256 px con `window.cubo.renderStandalone(modelo, { size: 256, type: 'image/webp' })`
   y aplica antes sus orillas con `window.cubo.setBevel(data.bevel ?? 'soft')`.

## Estructura

| Archivo | Qué hace |
|---|---|
| `src/model.js` | Datos: mapa disperso de piezas, formas, tamaños, grupos, ocupación, calcomanías y serialización |
| `src/voxel-mesh.js` | Dibuja las piezas (`InstancedMesh` por forma y opacidad, mallas propias para bloques y fusionadas), orillas y contornos |
| `src/compound.js` | Geometría de piezas fusionadas: unión de cajas en una malla con bisel curvo |
| `src/editor.js` | Herramientas, raycast, vista previa, selección, grupos, fusionar, copiar/pegar e historial |
| `src/gizmo.js` | Gizmo de mover/girar, manijas de escalar e imanes |
| `src/sun-gizmo.js` | Sol arrastrable para orientar la luz |
| `src/deform-tool.js` | Deformar y Extruir caras de cubos y bloques (manijas e imanes) |
| `src/stage.js` | Renderer, cámara, luces, piso, fondos y vistas |
| `src/exporter.js` | PNG (pantalla o recortado), GLB, STL y 3MF para impresión 3D y miniaturas |
| `src/stickers.js` | Calcomanías: diseños en canvas, texturas y colocación por cara |
| `src/references.js` | Imágenes guía |
| `src/workplane.js` | Plano del Espacio 3D |
| `src/storage.js` | `localStorage` (figuras y preferencias) + IndexedDB (imágenes guía) |
| `src/examples.js` | Carga de ejemplos desde `public/ejemplos/` |
| `src/tooltip.js` | Tooltips con nombre, atajo y descripción |
| `src/icons.js` / `src/palette.js` | Íconos de la interfaz y paleta de colores |
| `src/tour.js` | Recorrido por la pantalla (globitos paso a paso) |
| `src/main.js` | Interfaz: paneles, píldora de selección, galería, modales, atajos y autoguardado |
| `public/guia/` | Guía para usuarios (página con capturas y animaciones de la app) |

Para depurar, en la consola del navegador está `window.cubo`
(`stage`, `editor`, `store`, `refs`, `renderStandalone`, `VoxelModel`, `setBevel`).
