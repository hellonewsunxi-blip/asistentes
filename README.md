# Asistentes para tiendas

Widgets de atención (burbuja + chat) para tiendas en línea. Cada marca jala el suyo con una línea de código.

Este archivo existe para que cualquiera (persona o IA) pueda entender el proyecto sin preguntar.

---

## Qué hay aquí

| Archivo | Qué es |
|---|---|
| `index.html` | Panel interno. Lista los widgets, muestra el renglón de cada uno y lo copia con un botón |
| `widget-malandra.js` | Widget de Malandra Jewelry |
| `widget-malandra-izq.js` | Igual, pero con la burbuja a la izquierda (cuando la marca ya tiene botón de WhatsApp a la derecha) |
| `widget-analusia.js` | Widget de Ana Luisa (en inglés) |

Cada `.js` es **autónomo**: trae su CSS, su HTML, sus imágenes en base64 y sus respuestas. No depende de nada externo, ni de librerías, ni de un servidor. Es JavaScript puro.

---

## Cómo se instala en el sitio de una marca

Se pega **una vez**, antes de `</body>`:

```html
<script src="https://asistentes-cyan.vercel.app/widget-malandra.js" defer></script>
```

No bloquea la página: el widget se monta aislado en un **shadow DOM**, así que no se mezclan los estilos con el sitio del cliente. Solo la burbuja y el chat reciben clics.

**Dónde va, según la plataforma:**
- Shopify: Tienda online, Temas, Editar código, `layout/theme.liquid`, antes de `</body>`
- Wix, Squarespace, Webflow: en el código personalizado del pie de página
- Página propia: en el `index.html`, antes de `</body>`

---

## Cómo agregar una marca nueva

1. Crear el widget con la plantilla (ver más abajo) y guardarlo como `widget-<marca>.js`.
2. Subirlo a este repositorio: `Add file`, `Upload files`, `Commit changes`.
3. Vercel publica solo en unos 20 segundos. No hay que tocar Vercel.
4. Agregar la marca al arreglo `WIDGETS` de `index.html` y volver a subir ese archivo.
5. Probar el link: `https://asistentes-cyan.vercel.app/widget-<marca>.js` debe devolver código, no un 404.
6. Instalarlo en una página de prueba y preguntarle 4 cosas antes de mandarlo al cliente.

---

## Reglas que no se rompen

- **Nunca se borra un archivo de este repositorio.** Un widget borrado apaga la burbuja de un cliente que ya pagó.
- **Nunca se renombra un archivo publicado.** El renglón que ya se mandó al cliente pide un nombre exacto.
- **Aquí solo se agrega.** Agregar no rompe nada; quitar sí.
- **El nombre del archivo y su lugar no cambian nunca.** El contenido sí puede cambiar.
- **No inventar datos del negocio.** Si un precio o una política no está confirmada, el asistente manda a la persona al WhatsApp de la marca.

---

## Cómo está hecho por dentro

Cada archivo `.js` es una función que se auto-ejecuta. Adentro tiene tres partes:

1. `CSS` — los estilos, con variables para el acento y la tinta de la marca
2. `HTML` — la burbuja, el menú de dos opciones, el chat, la tira de piezas
3. Un bloque de configuración `var C = {...}` — **aquí está todo lo que cambia entre marcas**

Campos de la configuración:

| Campo | Qué controla |
|---|---|
| `acento`, `tinta` | Colores de la marca |
| `marcaCorta`, `titulo`, `subtitulo` | Nombre en el encabezado del chat |
| `globo` | El globo chico junto a la burbuja ("¿Te ayudo?") |
| `whatsapp` | Link de WhatsApp o de su mesa de ayuda |
| `logoBurbuja` | Logo en base64 |
| `saludo` | Primer mensaje del asistente |
| `rapidas`, `rapidasPieza` | Los botones de preguntas frecuentes |
| `faq` | Arreglo de respuestas: `{k: [palabras clave], a: "respuesta"}` |
| `piezas` | Catálogo: `{corto, nombre, precio, antes, material, img}` |
| `t` | Textos de la interfaz (idioma) |
| `moneda`, `locale`, `decimales` | Formato de precios |
| `lado` | `"izq"` para mover la burbuja a la izquierda |
| `abajo` | Separación extra del borde inferior, en px |

El motor de respuesta es por palabras clave: busca coincidencias en `faq` y, si hay una pieza seleccionada, contesta sobre esa pieza. **No es un modelo de lenguaje y no inventa**: si no encuentra nada, usa el campo `noSe`.

---

## Herramientas

- **Hosting:** Vercel (proyecto `asistentes-cyan`)
- **Repositorio:** GitHub (`hellonewsunxi-blip/asistentes`)
- **Fuentes de los widgets:** plantilla `template.html` + un script por marca que inyecta el bloque de configuración

---

## Precios vigentes

| Concepto | México | Internacional |
|---|---|---|
| Instalación (primeros 3 clientes) | $600 MXN | — |
| Instalación normal | $1,500 MXN | $150 a $400 USD |
| Mantenimiento mensual | $150 MXN | $29 a $49 USD |

El mantenimiento cubre: que siga prendido, cambios de texto, promos y ajustes.

---

## Aviso

Los widgets son conceptos independientes. No están afiliados a las marcas, no están conectados a sus tiendas y no procesan pedidos reales. Cada widget lleva ese aviso escrito abajo del chat y no se quita.
