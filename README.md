# Ilustraciones

Biblioteca de ilustraciones animadas reutilizables para videos hechos con [HyperFrames](https://hyperframes.heygen.com) (HTML + GSAP renderizado a MP4).

Cada pieza es una sub-composición en `compositions/<marca>/` (hoy solo `tropero/`). Un video nuevo se arma combinando piezas desde un `index.html`, sin copiar código.

## Catálogo

| Pieza | Archivo | Qué es | Tamaño |
|---|---|---|---|
| `campo` | `compositions/tropero/campo.html` | Cielo, sol, nubes, loma y pasto | 1080×1920 |
| `vaca` | `compositions/tropero/vaca.html` | Vaca con caravana en la oreja y ciclo de caminata (~3,2 s) | 620×430 |
| `vaca-caminando` | `compositions/tropero/vaca-caminando.html` | Vaca caminando (mismo ciclo que `vaca`) con cabeceo y oreja que se mueve; tiene versión SVG | 620×430 |
| `vaca-comiendo` | `compositions/tropero/vaca-comiendo.html` | Vaca comiendo pasto: baja la cabeza, levanta con pasto en la boca y mastica; cola y oreja se mueven | 620×430 |
| `caravana` | `compositions/tropero/caravana.html` | Caravana electrónica colgando de la oreja, se balancea y emite ondas | 520×560 |
| `dni-vaca` | `compositions/tropero/dni-vaca.html` | "DNI bovino": tarjeta con foto, caravana, raza, peso y chip; brillo al final | 680×440 |
| `baston-lector` | `compositions/tropero/baston-lector.html` | Bastón lector amarillo y negro con ondas; la pantalla pasa de LEYENDO a 456 789 OK | 720×440 |
| `vaca-pesandose` | `compositions/tropero/vaca-pesandose.html` | Vaca sobre balanza; el visor cuenta hasta 438 kg | 760×500 |
| `cuaderno` | `compositions/tropero/cuaderno.html` | Cuaderno espiralado; la lapicera escribe renglones y tilda cada uno | 560×560 |
| `persona-compu` | `compositions/tropero/persona-compu.html` | Persona tipeando en una laptop (de perfil) | 720×500 |
| `celular` | `compositions/tropero/celular.html` | Celular con lista de animales ("Tropas") que se va tildando | 360×600 |
| `jeringa` | `compositions/tropero/jeringa.html` | Jeringa que se vacía gota a gota + frasco de vacuna | 660×420 |
| `calendario` | `compositions/tropero/calendario.html` | Calendario de marzo con el día 18 resaltado y tilde de sanidad | 480×500 |
| `cuadernos-pila` | `compositions/tropero/cuadernos-pila.html` | Pila de cuadernos con el año en el lomo; se mecen y flota polvo | 640×560 |
| `mesa-noche` | `compositions/tropero/mesa-noche.html` | Mesa de cocina de noche: lámpara que titila, cuaderno donde se escribe, calculadora y mate | 960×760 |
| `cuaderno-mojado` | `compositions/tropero/cuaderno-mojado.html` | Cuaderno bordó empapado: gotas que caen y ondas en el charco | 640×600 |
| `silueta-vet` | `compositions/tropero/silueta-vet.html` | Silueta de veterinario con gorra y carpeta | 320×700 |
| `tranquera` | `compositions/tropero/tranquera.html` | Tranquera de madera (estática) | 1080×460 |
| `planillas-sueltas` | `compositions/tropero/planillas-sueltas.html` | Tres planillas (Pesadas, Sanidad, Compras) que se separan y aparece un "?" | 960×640 |
| `poste-corral` | `compositions/tropero/poste-corral.html` | Poste de corral con alambres (estático) | 460×900 |
| `estante-vacio` | `compositions/tropero/estante-vacio.html` | Estante con libros y un hueco punteado donde falta uno | 640×360 |
| `lupa` | `compositions/tropero/lupa.html` | Lupa que se balancea (se mueve por la escena para "buscar") | 300×340 |
| `barras-peso` | `compositions/tropero/barras-peso.html` | Tarjeta "Ganancia de peso": barras que crecen y línea ascendente | 400×290 |

Cada pieza nueva también tiene su versión estática en `svg/tropero/<pieza>.svg` (sin animar, fondo transparente), y `ilustraciones.html` es la hoja de contacto para verlas todas juntas. `videos/banco-ilustraciones.html` es un video que las muestra animadas.

Estilo común (el de la vaca): formas planas con esquinas redondeadas, sombra elíptica suave abajo, marrón `#a85a32`, crema `#faf3e6`, amarillo caravana `#f3c524`, verde Tropero `#9A9F25`, gris pizarra `#5B5548`.

## Cómo usar una pieza

En el `index.html` del video, cada pieza es un host con `data-composition-src`:

```html
<div id="campo" class="clip"
     data-composition-id="campo"
     data-composition-src="compositions/tropero/campo.html"
     data-start="0" data-duration="7.4" data-track-index="0"
     data-width="1080" data-height="1920"></div>
```

Reglas:

- El `data-composition-id` del host tiene que ser igual al de adentro del archivo de la pieza.
- Los `id` internos van con prefijo de la pieza (`vaca-tail`) para no chocar si se usa dos veces.
- Posición, tamaño y movimiento de la pieza en la escena se animan desde el `index.html` (ver `#cowWrap`). La animación propia de la pieza vive dentro de su archivo.

## Videos

Todos los videos comparten `compositions/`. El preview, el check y los snapshots de HyperFrames solo miran `index.html`, así que el repo funciona con un "video en curso" y una carpeta de videos guardados:

- `index.html`: el video en el que se está trabajando.
- `videos/<nombre>.html`: videos guardados.
- `renders/`: MP4 generados (no se suben a git).

```bash
npm run video:list                  # videos guardados
npm run video:save -- mi-video      # index.html -> videos/mi-video.html
npm run video:open -- mi-video      # videos/mi-video.html -> index.html (no pisa trabajo sin guardar; --force para pisar)
npm run video:render -- mi-video    # renderiza a renders/mi-video.mp4 sin tocar index.html
```

Para un video nuevo: guardá el actual con `video:save`, reemplazá `index.html` por el nuevo y seguí.

Ojo: si editás en Studio, los cambios van a `index.html`; guardalos con `video:save` antes de abrir otro video.

Videos guardados:

- `vaca-demo`: la vaca camina, zoom a la caravana, texto "Caravana electrónica".
- `banco-ilustraciones`: grilla con todas las piezas animadas (para ver el banco completo).
- `el-cuaderno`: video storytelling de Tropero (~53 s, 1080×1920) con voz en off, subtítulos, música y efectos. Escenas en `index.html`/`videos/el-cuaderno.html`, subtítulos en `compositions/el-cuaderno/`, audio en `assets/el-cuaderno/`.

## En otra computadora

```bash
git clone https://github.com/BGilRoces/ilustraciones.git
cd ilustraciones
npm run dev      # preview (descarga hyperframes la primera vez)
npm run check    # lint + layout + contraste
npm run render   # genera el MP4
```

Los renders (`*.mp4`) y la carpeta `.hyperframes/` no se suben. Las skills de HyperFrames se instalan por computadora: `npx hyperframes skills update`.

## Agregar piezas nuevas

1. Crear `compositions/<marca>/<nombre>.html` (hoy solo existe `tropero/`) con `<template>` (estilos, markup y script adentro), id propio y su timeline en `window.__timelines["<nombre>"]`.
2. Agregarla a la tabla del catálogo.
3. `npm run check` y `npx hyperframes snapshot --at ...` antes de commitear.
