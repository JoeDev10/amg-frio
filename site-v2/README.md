# AMG Frío

Sitio estático de una página para AMG Frío (refrigeración y climatización, base en Berazategui). HTML, CSS y JavaScript, sin framework ni dependencias. Se publica en GitHub Pages: [https://joedev10.github.io/amg-frio/](https://joedev10.github.io/amg-frio/).

## Verlo en tu computadora

En esta carpeta (`site-v2/`):

```bash
python3 -m http.server 43123
```

Abrí `http://127.0.0.1:43123`.

## Cómo se publica (importante)

Lo que está publicado **no es esta carpeta**: es `bundle/index.html`, un único archivo con el CSS, el JS, las fuentes y las imágenes incrustados como data URIs. El repositorio sirve ese archivo desde la raíz. Por eso `css/`, `js/` e `img/` dan 404 en el sitio en vivo.

Editar `site-v2/` y subirlo **no cambia nada** si no se regenera el bundle. El flujo real es:

1. Editar lo que haga falta dentro de `site-v2/`.
2. Desde la carpeta que contiene `site-v2/`, correr:

   ```bash
   python3 build_bundle.py
   ```

   Eso escribe `bundle/index.html` y copia `bundle/img/og-cover.jpg`.
3. Publicar **los dos**: el `index.html` en la raíz del repositorio y `img/og-cover.jpg` junto a él.

`og-cover.jpg` es la única imagen que no se incrusta: las previsualizaciones de WhatsApp, Facebook y X necesitan una URL absoluta a un archivo real. Si falta ese archivo, el sitio funciona igual pero el enlace compartido se ve sin imagen.

No hay paso de build más allá de eso. El `.nojekyll` evita que Pages procese el sitio con Jekyll.

## Editar los datos (un solo lugar)

Abrí `js/config.js`.

| Campo | Para qué sirve |
| --- | --- |
| `businessName` | Nombre visible. Hoy: `AMG Frío`. |
| `siteUrl` | URL pública. La usan el canonical, Open Graph y el schema. |
| `logoLines` | Wordmark del logo: `AMG` y `FRIO`. |
| `tagline` | Bajada del logo: Refrigeración y Climatización. |
| `whatsappNumber` | Número para los links `wa.me`, solo dígitos. Hoy: `5491157303266`. |
| `whatsappDisplay` | Cómo se muestra el teléfono. Hoy: `+54 9 11 5730-3266`. |
| `metaPixelId` | Píxel de Meta. **Vacío = no se carga nada y no se rastrea a nadie.** Con el ID puesto, la página avisa a Meta la visita (`PageView`), cada clic en WhatsApp o llamar (`Contact`) y cada envío del formulario (`Lead`). Antes de activarlo, leé la nota de abajo. |
| `addressLine` | «Dónde trabajamos» y footer. Hoy: `Juan María Gutiérrez · Berazategui`. |
| `zonas` | Texto de cobertura en el inicio, la FAQ y el footer. |
| `localidades` | Chips de la sección «Dónde trabajamos». **Falta que Martín confirme la lista.** |
| `confianza` | Franja de cuatro ítems debajo del inicio. `icono` acepta `truck`, `pin`, `store`, `chat` o `snow`. |
| `caminos` | Las tres fotos de «¿Qué venís a hacer?». Cada una lleva a una sección. |
| `rubros` | Las secciones de cámaras, comercio, aire y mantenimiento: `titulo`, `bajada`, `puntos`, `accion` (texto del botón) y `mensaje` (texto de WhatsApp; si falta, usa `messages` con el mismo id). La foto sale del servicio que nombra `servicio`. Opcionales: `etiqueta` (título arriba de la lista) y `para` (chips de a quién va dirigido). |
| `diagnostico` | Atajos de síntomas del inicio. Cada ítem abre WhatsApp con el problema ya escrito. `icono` elige el dibujo: `termometro`, `hielo`, `heladera`, `ruido`, `split`, `nueva`, `agenda` u `otro` (están en `ICONOS_LINEA`, en `main.js`). |
| `pasos` | Los pasos de «Cómo trabajamos». |
| `camaras` | Lo técnico de cámaras, plegado en «Ver más»: `mas` (título y bajada del desplegable), señales de falla, conservación/congelación y qué define el equipo. El título, la lista y el botón de la sección están en `rubros`. |
| `services` | Tarjetas de servicios y opciones del formulario. Cada una tiene `titulo`, `descripcion`, `imagen`, `alt`, `mensaje` (texto de WhatsApp) y `destacado`. |
| `trabajos` | Galería. Dejala vacía hasta tener fotos reales. Cada ítem: `{ titulo, descripcion, imagen, alt }`. |
| `showTrabajos` | `false` oculta la sección Trabajos y su ítem del menú. |
| `showAntesDespues` | `false` oculta Antes y después. |
| `showReviews` | `false` oculta Reseñas. Pasalo a `true` solo cuando haya reseñas reales en `reviews` (`{ nombre, texto }`). |
| `showClientLogos` | `false` oculta la franja «Confían en nosotros». Con `true`, carga logos reales en `clientLogos` (`{ nombre, imagen, alt }`). |
| `messages` | Mensajes prellenados del hero, el botón flotante y mantenimiento. |

### Lo que NO se edita desde `config.js`

Están escritos en `index.html` a propósito, para que los lean también los buscadores que no ejecutan JavaScript:

- `<title>`, la meta description, el canonical y las etiquetas Open Graph y Twitter.
- El bloque `schema-org` (datos del negocio y catálogo de servicios).
- El bloque `schema-faq` (preguntas frecuentes para los resultados enriquecidos de Google).
- El texto de las preguntas frecuentes.

Si cambiás el teléfono, las zonas o los servicios en `config.js`, actualizá también esos bloques del `<head>` y la FAQ.

El `schema-faq` solo incluye preguntas con respuesta confirmada. Las dos que están pendientes quedan fuera a propósito: Google penaliza el contenido provisorio en los datos estructurados.

## Fotos

La foto del inicio es libre (Pexels). Las de los servicios (cámaras, heladeras, aire y mantenimiento) se generaron con IA en Canva, en el estilo de los folletos. Ninguna es un trabajo de AMG Frío.

Reemplazalas por fotos reales de Martín:

- `img/hero.webp` — técnico o equipo en el inicio
- `img/servicios/camaras.webp`
- `img/servicios/mantenimiento.webp`
- `img/servicios/aires.webp`
- `img/servicios/comercial.webp`
- `img/servicios/industrial.svg` y `img/servicios/compresor.svg` — hoy son ilustraciones; podés cambiar la ruta en `config.js` por un `.webp`
- `img/og-cover.jpg` — la imagen que se ve al compartir el enlace (1200 × 630). Se genera a partir del hero; si cambiás el hero, conviene rehacerla.

Créditos de las fotos de stock, para reemplazar:

- Inicio: José Andrés Pacheco Cortes, Pexels
- Cámaras, heladeras, aire y mantenimiento: generadas con IA en Canva (diciembre de 2026)

Los trabajos de la galería no se inventan: se cargan en `trabajos` cuando haya fotos.

## Antes de activar el píxel de Meta

El código ya está puesto y queda dormido mientras `metaPixelId` esté vacío: no se pide ningún archivo a Facebook y no se rastrea a nadie. Para encenderlo hace falta el ID del Administrador de Eventos de Meta.

Dos cosas a tener en cuenta antes:

1. **Solo sirve si se van a hacer campañas.** El píxel existe para medir los avisos de Facebook e Instagram y armar públicos. Sin campañas no aporta nada y suma un pedido a un servidor de Meta en cada visita.
2. **Hay que avisarle al visitante.** En Argentina rige la Ley 25.326 de Protección de Datos Personales. Lo habitual es sumar un aviso de cookies y una página de privacidad. Hoy el sitio no tiene ninguna de las dos porque no hace falta: no rastrea nada. En cuanto se active el píxel, sí hacen falta.

## Decisiones tomadas a propósito

- **No hay mapa.** Se sacó a pedido y no se vuelve a agregar.
- **No hay datos inventados.** Ni años de experiencia, ni matrícula, ni cantidad de clientes, ni reseñas, ni garantías, ni urgencias 24 horas, ni precios. La competencia del rubro publica varias de esas cosas; acá no se ponen hasta que Martín las confirme.
- **No hay «Llamar ahora» ni barra de llamar.** Se sacaron a pedido: la página no tiene que ser «llame ya». El teléfono queda en un renglón discreto debajo del formulario y en el pie.
- **Un solo botón verde.** El verde lleno de WhatsApp va solo en el botón flotante. Los de cada sección y el del formulario son blancos (`btn-soft`), y los del inicio y el cierre también (`btn-light`).
- **No hay planes de mantenimiento.** Se sacaron a pedido. La sección explica qué incluye cada visita y se arma la propuesta por WhatsApp.
- **Trabajos, Antes y después, Reseñas y Clientes están ocultos**, no borrados. Se activan desde `config.js` cuando haya material real.

## Pendiente de confirmar con Martín

1. **Si el diagnóstico tiene costo.** La FAQ hoy dice que se aclara por WhatsApp antes de coordinar, sin prometer nada.
2. **Si factura.** Mismo criterio: la FAQ dice que se consulta por WhatsApp.
3. **La lista de localidades** de `localidades` en `config.js`. Está armada con las localidades de Zona Sur; hay que sacar las que no cubra.
4. **La dirección base** `Juan María Gutiérrez · Berazategui`.
5. **Fotos reales** de trabajos, de frío industrial y de compresores.
6. **Reseñas** de clientes, cuando las haya.

Cuando se confirmen 1 y 2, conviene sumar esas preguntas al bloque `schema-faq` del `<head>`.
