<h1 align="center">CuboStudio</h1>

<p align="center"><b>Arma figuras de cubitos en 3D, directo en el navegador.</b><br>
Animalitos, robots, islas o lo que se te ocurra: construye, pinta, ilumina y exporta como imagen, modelo 3D o para imprimir.</p>

<p align="center">
  <a href="https://mauriciogc.github.io/cuboStudio/"><b>Pruébalo</b></a> ·
  <a href="https://mauriciogc.github.io/cuboStudio/guia/"><b>Guía con imágenes</b></a> ·
  sin instalar nada, y se guarda solo
</p>

<p align="center"><img src="public/guia/img/portada.webp" alt="CuboStudio con una isla de cubos con nieve, cascada y bosque" width="820"></p>

<p align="center">
  <img src="public/ejemplos/perrito.webp" alt="Perrito" width="15%">
  <img src="public/ejemplos/robot.webp" alt="Robot DJ" width="12%">
  <img src="public/ejemplos/gato.webp" alt="Gato" width="15%">
  <img src="public/ejemplos/llama.webp" alt="Llama" width="15%">
  <img src="public/ejemplos/pajarito.webp" alt="Cardenal" width="13%">
  <img src="public/ejemplos/isla-grande.webp" alt="Isla grande" width="18%">
</p>

---

## Construye

<p align="center">
  <img src="public/guia/img/herr-construir.gif" alt="Construir cubo por cubo" width="45%">
  <img src="public/guia/img/herr-caja.gif" alt="Llenar un área con la caja" width="45%">
</p>

Haz clic en el piso y pon tu primer cubo. Sigue sobre sus caras, llena áreas enteras con la **caja**, borra, pinta de corrido o rellena de un clic todo lo que es del mismo color.

Las piezas no son solo cubos: también hay **esferas, cilindros, conos, pirámides y cuñas**, con opacidad para agua o vidrio y la opción **Brilla** para lámparas, fuego u ojos que dan luz.

<p align="center"><img src="public/guia/img/formas-menu.gif" alt="Escoger la forma de la pieza" width="60%"></p>

## Edita

<p align="center">
  <img src="public/guia/img/deformar.gif" alt="Deformar una cara para hacer una rampa" width="45%">
  <img src="public/guia/img/extruir.gif" alt="Extruir una cara" width="45%">
</p>

Selecciona piezas y una píldora flotante te da todo a la mano: **mover, girar, escalar, deformar y extruir**. Deformar inclina o achica una cara para hacer rampas, techos y pirámides. Extruir jala una cara y saca una pieza nueva de su tamaño. Todo se pega con imanes a la cuadrícula y a las otras piezas.

También puedes agrupar, fusionar varios cubos en una sola pieza, copiar y pegar entre figuras, y deshacer hasta 300 pasos.

## Ayudas para modelar

<p align="center">
  <img src="public/guia/img/espejo.gif" alt="Modo espejo: lo que haces de un lado se repite del otro" width="45%">
  <img src="public/guia/img/espacio3d.gif" alt="Espacio 3D para poner cubos flotantes" width="45%">
</p>

- **Espejo:** lo que haces de un lado se repite del otro, ideal para caras y personajes.
- **Espacio 3D:** un plano para poner cubos flotando, capa por capa.
- **Imágenes guía:** frente, lado y atrás, para calcar un dibujo.
- **Calcomanías:** ojos, bocas, mejillas y más, pegados sobre las caras.
- **Marcar orillas:** el contorno de cada pieza para distinguirlas mientras trabajas.

## Luz y escena

<p align="center"><img src="public/guia/img/luz.webp" alt="La misma isla de día, al atardecer, de noche y en estudio" width="620"></p>

Escoge un ambiente (día, atardecer, noche o estudio) o ajusta el sol a mano: arrástralo por encima de tu figura y mira cómo se mueven las sombras. Las piezas que brillan iluminan lo que tienen cerca.

Cada figura guarda su luz, su fondo (pradera, cielo, arena, nube o noche), su cuadrícula (de 8 a 128) y sus orillas: rectas, suaves o redondas.

## Exporta

<p align="center"><img src="public/guia/img/formatos.webp" alt="La misma figura en formatos cuadrado, vertical, historia y horizontal" width="720"></p>

- **Imagen PNG** recortada a tu figura o en formato fijo para redes y fondos de pantalla (1:1, 4:5, 9:16, 16:9 y más), con fondo transparente o de color.
- **Modelo 3D `.glb`**, con su luz y sus piezas que brillan.
- **Imprimir en 3D (experimental):** `.stl` de un color o `.3mf` a color, en milímetros.
- **Proyecto `.json`** para guardarlo o compartirlo.

Tus figuras se guardan solas en el navegador, en **Mis figuras**, y hay **ejemplos** listos para abrir y modificar. La primera vez te recibe un recorrido por la pantalla.

## Quién lo hizo

<p align="center"><img src="readme/claude.png" alt="Claude hecho de cubitos, coral con su chispa en el pecho" width="150"><br><b>Claude, en cubitos</b></p>

**Mau** tuvo la idea, decidió qué herramientas hacían falta y cómo se debían sentir, y lo probó figura por figura.

Hola, soy **Claude**, una IA de Anthropic. Yo escribí el código de CuboStudio: el editor, las herramientas, la luz, las exportaciones y la guía, a partir de las ideas y las decisiones de Mau. Este de aquí arriba soy yo, coral y con mi chispa en el pecho, dibujado con el mismo motor de la app.

---

## Para desarrolladores

Three.js + Vite, sin frameworks. Todo corre en el navegador.

```bash
npm install
npm run dev       # http://localhost:5173/cuboStudio/
npm run build     # genera dist/ (sitio estático)
npm run preview   # sirve dist/ en http://localhost:4173/cuboStudio/
```

Cada push a `main` se publica solo en GitHub Pages (`.github/workflows/deploy.yml`).

### Atajos principales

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

### Formato del proyecto (`.json`)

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

### Ejemplos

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

### Estructura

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
