# Ultra Games BA – Mapa de sponsors

Mapa 3D interactivo del **Microestadio Univ. Decano Ing. Eugenio Ricciolini – UTN Gral. Pacheco** (Av. H. Yrigoyen 288, General Pacheco) para la competencia de CrossFit **Ultra Games BA**.

Sirve para mostrarle a cada sponsor dónde va a estar su puesto y para vender los espacios que quedan libres. Se puede abrir desde el celular (por ejemplo, desde un link de WhatsApp).

**Sitio online:** https://alejo2712.github.io/ultragamesbalanding/

## Qué incluye

- Estadio en 3D a escala real (en metros): tribuna norte, cancha hundida de 40 × 20 m, baños, baranda, pasillo interior, fila de puestos, techo cubierto y playa exterior.
- Nave cerrada como la real (según fotos y ficha técnica de la UTN FRGP): techo de chapa en arco con cabriadas reticuladas blancas, muros claros con banda de ventanas altas, tribuna de hormigón con escaleras de narices amarillas y negras, barandas rojas y cartel "MICROESTADIO" en la fachada. Los muros y el techo más cercanos a la cámara se ocultan solos para ver el interior.
- Puestos ocupados con el nombre del sponsor (o su logo) y puestos libres resaltados como **DISPONIBLE**.
- Panel de detalle de cada puesto (medidas, m², acceso y visibilidad) con el botón **Quiero este espacio**, que abre WhatsApp con un mensaje ya escrito.
- Vistas de cámara predefinidas, filtro "Solo disponibles", referencias y botón **Descargar imagen** (PNG).

Todo está en un solo archivo: `index.html`. No hace falta instalar nada ni compilar.

## Cómo editar los sponsors

Abrí `index.html` y buscá el objeto `VENUE_DATA` al principio del `<script>`. Ahí está todo lo editable.

**Asignar o liberar un puesto interior** (lista `row`, de oeste a este):

```js
{ type: 'booth', id: 9, group: 'B', sponsor: 'NUEVA MARCA', note: '...' },  // ocupado
{ type: 'booth', id: 10, group: 'B', sponsor: null, note: '...' },          // DISPONIBLE
```

**Posiciones exteriores** (lista `outdoor`, E1–E7 = fila junto al techo, E8–E14 = fila exterior):

```js
{ id: 'E3', sponsor: 'MARCA' },
```

**WhatsApp de contacto:** cambiá `whatsapp` por el número real, en formato internacional, sin `+` ni espacios (por ejemplo `5491112345678`). El texto del mensaje está en `whatsappMessage`.

**Otros datos:** las medidas están en `dims` (las que no figuraban en el plano están marcadas con `estimated`). Los colores de la escena están en `colors`. El color de acento (verde) se cambia en la variable CSS `--accent`, al principio del `<style>`.

Los datos clave (capacidad, cantidad de puestos y m² disponibles) se calculan solos a partir de `VENUE_DATA`.

## Cómo agregar logos

1. Guardá el logo en PNG dentro de la carpeta `logos/`, con **el mismo nombre que el sponsor** en `VENUE_DATA`. Por ejemplo: `logos/IKR.png`, `logos/BOOSTER.png`.
2. Listo: el logo aparece en el frente del puesto, en la etiqueta flotante y en el panel de detalle. Si no hay archivo, se muestra el nombre en texto.

Si el archivo tiene otro nombre, indicalo a mano: `{ type: 'booth', id: 1, sponsor: 'IKR', logo: 'logos/ikr-horizontal.png', ... }`.

Recomendación: PNG horizontal con fondo transparente o blanco, de unos 600 px de ancho.

## Links directos

- `?vista=planta` abre una vista directamente (`general`, `planta`, `pasillo`, `exterior`, `tribuna`).
- `?puesto=9` o `?puesto=E3` abre el panel de ese puesto. Sirve para mandarle a un sponsor el link de su espacio.

## Probarlo en tu compu

Los logos no cargan si abrís el archivo con doble clic. Levantá un servidor local en la carpeta del proyecto:

```bash
python3 -m http.server 8000
# y abrí http://localhost:8000
```

## Publicación

El sitio se publica con GitHub Pages desde la rama `main` (carpeta raíz). Cada push a `main` actualiza el sitio en uno o dos minutos.
