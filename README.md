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

## Por dentro

- [Three.js](https://threejs.org/) y JavaScript puro con [Vite](https://vite.dev/), sin frameworks.
- Todo corre en tu navegador: tus figuras se guardan ahí mismo y no se suben a ningún lado.
- Miles de cubos van rápido: las piezas iguales se dibujan juntas en una sola malla, y las fusionadas en una sola pieza con su bisel.
- La luz es de verdad: el sol proyecta sombras y las piezas que brillan iluminan lo que tienen alrededor.
- Exporta a formatos estándar: PNG, `.glb` para cualquier programa 3D y `.stl` o `.3mf` para la impresora.
- Los iconos, la paleta, las calcomanías y los ejemplos están hechos para la app.
- Cada cambio en `main` se publica solo en GitHub Pages.

¿Quieres correrlo en tu compu, ver el formato de los proyectos o cómo está armado el código? Está todo en [DESARROLLO.md](DESARROLLO.md).
