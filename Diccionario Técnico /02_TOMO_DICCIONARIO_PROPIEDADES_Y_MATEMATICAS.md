# Tomo II: Diccionario Enciclopédico Completo de CSS (Selectores, Unidades, Funciones, Matemáticas y Todas las Propiedades)

> **Cómo usar este diccionario:** Cada sección define **qué es**, **su matemática o regla de evaluación exacta**, **todos sus valores posibles** y **su aplicación directa en Ingeniería en Ciencia de Datos**. Si un ingeniero senior pregunta *"¿cómo funciona X en CSS?"*, aquí está la respuesta completa sin tener que buscar en Google.

---

## 1. Cascada, Herencia y Especificidad (El Algoritmo Completo)

### 1.1 Fórmula de Especificidad $\vec{S} = (a, b, c) \in \mathbb{N}^3$
- **$a$**: cantidad de selectores de ID (`#id`).
- **$b$**: cantidad de clases (`.cls`), atributos (`[data-x="1"]`) y pseudo-clases (`:hover`, `:nth-child(2)`).
- **$c$**: cantidad de selectores de tipo (`table`, `div`) y pseudo-elementos (`::before`, `::after`).
- **Excepciones críticas:**
  - `*` (universal), combinadores (` `, `>`, `+`, `~`) y `:where(...)` tienen especificidad **$(0, 0, 0)$**.
  - `:is(...)` y `:not(...)` y `:has(...)` **no suman nada por sí mismos**, pero toman la **máxima especificidad** de sus argumentos.
  - `style="..."` en línea en HTML tiene precedencia por encima de cualquier selector de hoja externa (excepto `!important`).

### 1.2 Orden Total de la Cascada (De mayor a menor prioridad)
1. Transiciones CSS activas (`transition`).
2. Declaraciones `!important` (Agente de Usuario > Usuario > Autor, invirtiendo capas `@layer` en orden inverso).
3. Animaciones CSS activas (`@keyframes`).
4. Declaraciones normales del **Autor** organizadas por **`@layer`**:
   - La **última** `@layer` declarada gana siempre sobre las anteriores, independientemente de la especificidad dentro de ellas.
   - Reglas **fuera** de cualquier `@layer` (unlayered) ganan sobre las reglas dentro de `@layer` (para estilos normales).
5. Dentro del mismo nivel/capa: gana mayor vector $(a, b, c)$ en orden lexicográfico.
6. Empate exacto: gana la **última regla** escrita en el código fuente.

### 1.3 Palabras Clave Universales de Toda Propiedad
Toda propiedad CSS acepta estos 5 valores globales:
- `inherit`: toma el valor computado del elemento padre (útil para forzar herencia en `border` o `font` en `<input>`/`<button>`).
- `initial`: restaura el valor por defecto de la especificación W3C (¡ojo!: en `display`, `initial` es `inline`, no `block`).
- `unset`: equivale a `inherit` si la propiedad hereda naturalmente (`color`, `font-size`), o a `initial` si no hereda (`margin`, `border`).
- `revert`: vuelve al estilo por defecto del navegador (User-Agent stylesheet) o del usuario.
- `revert-layer`: deshace la regla actual y baja a la capa `@layer` anterior.

---

## 2. Diccionario Completo de Selectores y Combinadores

### 2.1 Selectores Básicos y Combinadores
- `*` — Universal: selecciona todos los nodos.
- `E` — Tipo: selecciona etiquetas HTML (`table`, `article`).
- `.clase` — Clase: `[class~="clase"]`.
- `#id` — Identificador único.
- `A B` — Descendiente (espacio): cualquier `B` dentro de `A` a cualquier profundidad.
- `A > B` — Hijo directo: `B` cuyo padre inmediato es `A`.
- `A + B` — Hermano adyacente: `B` inmediatamente después de `A` con el mismo padre.
- `A ~ B` — Hermano general: cualquier `B` posterior a `A` con el mismo padre.
- `&` — Nesting Selector (CSS Nesting nativo): referencia al selector padre dentro de un bloque anidado.

### 2.2 Selectores de Atributo (Clave para DataFrames y Ciencia de Datos)
- `[attr]`: tiene el atributo (`[disabled]`, `[data-outlier]`).
- `[attr="val"]`: igualdad exacta (`[data-status="critical"]`).
- `[attr~="val"]`: lista separada por espacios contiene `"val"`.
- `[attr|="val"]`: igual a `"val"` o empieza por `"val-"` (ej. `[lang|="es"]`).
- `[attr^="val"]`: empieza por `"val"` (`[href^="https"]`, `[data-pvalue^="0.00"]`).
- `[attr$="val"]`: termina en `"val"` (`[href$=".parquet"]`, `[href$=".csv"]`).
- `[attr*="val"]`: contiene la subcadena `"val"`.
- `[attr="val" i]` / `s`: insensible (`i`) o sensible (`s`) a mayúsculas/minúsculas.

### 2.3 Pseudo-clases Estructurales, Lógicas y de Estado
- **Estructurales:** `:root` (`<html>`), `:empty` (sin hijos ni texto), `:first-child`, `:last-child`, `:only-child`, `:first-of-type`, `:last-of-type`, `:only-of-type`.
- **Aritmética modular `:nth-child(An + B)`** ($n = 0, 1, 2, \dots$; índice base $1$):
  - `even` = `2n`, `odd` = `2n+1` (filas cebra en tablas de datos).
  - `:nth-child(-n+3)` = los primeros 3 elementos (Top-3 modelos/features).
  - `:nth-last-child(-n+3)` = los últimos 3 elementos.
  - `:nth-child(2n of .visible)` = filtra primero por `.visible` antes de contar pares.
- **Lógicas / Relacionales:**
  - `:is(A, B)` — unión manteniendo especificidad máxima.
  - `:where(A, B)` — unión con especificidad $(0,0,0)$ (ideal para librerías).
  - `:not(A)` — complemento de conjunto.
  - `:has(B)` — **selector padre**: `.card:has(.error)` selecciona `.card` si contiene `.error`. También sirve para lógica global sin JS: `html:has(#tema-oscuro:checked)`.
- **Interacción y Formularios:**
  - `:hover`, `:active`, `:focus`, `:focus-visible` (foco solo cuando viene de teclado/accesibilidad!), `:focus-within` (se activa si cualquier hijo tiene foco), `:target` (elemento cuyo `id` coincide con `#hash` de la URL), `:checked`, `:indeterminate`, `:disabled`, `:enabled`, `:read-only`, `:valid`, `:invalid`, `:user-invalid` (solo marca error tras interacción del usuario), `:in-range`, `:out-of-range`, `:placeholder-shown` (para labels flotantes).
- **Pseudo-elementos:**
  - `::before` / `::after`: cajas virtuales hijas (primera y última dentro del elemento; requieren `content`).
  - `::first-line` / `::first-letter`: estilizado editorial de reportes.
  - `::marker`: viñeta o número de `<li>` y `<summary>`.
  - `::selection`: estilo del texto subrayado por el usuario.
  - `::placeholder`: texto guía dentro de `<input>`/`<textarea>`.
  - `::backdrop`: fondo oscuro detrás de `<dialog>` modal o fullscreen.
  - `::file-selector-button`: estiliza el botón nativo de `<input type="file">`.

---

## 3. Unidades, Funciones Matemáticas y Colorimetría

### 3.1 Todas las Unidades CSS
| Categoría | Unidades | Definición y uso recomendado |
|---|---|---|
| **Absolutas** | `px`, `pt`, `pc`, `cm`, `mm`, `Q`, `in` | `1px = 1/96 in`. Usar `px` para bordes finos (`1px`), sombras y radios; usar `mm`/`pt` en `@media print`. |
| **Tipográficas** | `rem`, `em`, `ch`, `ex`, `cap`, `lh`, `rlh` | `rem` (raíz `<html>`) para tipografía/espaciados accesibles; `ch` (ancho de `"0"`) para columnas numéricas exactas; `lh` para alinear a múltiplos de línea. |
| **Viewport** | `vw`, `vh`, `vi`, `vb`, `vmin`, `vmax`, `dvh`, `svh`, `lvh` | `100dvh` se adapta a la barra dinámica de móviles; `vi`/`vb` son independientes de la dirección de escritura. |
| **Contenedor** | `cqw`, `cqh`, `cqi`, `cqb`, `cqmin`, `cqmax` | Porcentaje del tamaño del ancestro con `container-type: inline-size`. |
| **Grid / Ángulo / Tiempo** | `fr`, `deg`, `rad`, `grad`, `turn`, `s`, `ms` | `1turn = 360deg = 2π rad`. `fr` reparte espacio libre en CSS Grid. |

### 3.2 Funciones Matemáticas, Color y Diseño
- **Aritmética y límites:** `calc()`, `min()`, `max()`, `clamp(min, ideal, max)`, `abs()`, `sign()`, `round(nearest|up|down|to-zero, val, step)`, `mod()`, `rem()`.
- **Trigonometría y potencias (CSS Values L4):** `sin()`, `cos()`, `tan()`, `asin()`, `acos()`, `atan()`, `atan2(y, x)`, `pow(x, y)`, `sqrt()`, `hypot()`, `log()`, `exp()` — permiten posicionar puntos en gráficos polares y radiales en CSS puro:
  $$x = R \cdot \cos(\theta), \quad y = R \cdot \sin(\theta)$$
- **Variables y atributos:** `var(--nombre, fallback)`, `attr(data-x)` (en `content`), `env(safe-area-inset-top)`.
- **Colorimetría:**
  - `rgb(r g b / a)` y Hex `#RRGGBBAA` (espacio sRGB).
  - `hsl(h s% l% / a)` (cilindro perceptual no uniforme).
  - `hwb(h w% b% / a)` (matiz + blancura + negrura).
  - `oklab(L a b / a)` y **`oklch(L C H / a)`** (uniformidad perceptual humana: indispensable en Ciencia de Datos para mapas de calor honestos).
  - `color-mix(in oklch, color1 p1%, color2)` (mezcla interpolada en cualquier espacio de color).
  - `light-dark(colorClaro, colorOscuro)` (responde automáticamente a `color-scheme`).

---

## 4. Diccionario Completo de Propiedades CSS por Categoría

### 4.1 Modelo de Caja, Dimensiones y Desbordamiento
- **`box-sizing`**: `content-box` (default) | **`border-box`** (recomendado universalmente: `width` incluye padding y border).
- **Dimensiones físicas y lógicas:** `width`, `height`, `min-width`, `max-width`, `min-height`, `max-height`; equivalentes lógicos independientes de idioma: `inline-size`, `block-size`, `min-inline-size`, `max-inline-size`.
- **`aspect-ratio`**: `16 / 9`, `1 / 1` — reserva espacio antes de cargar imágenes/gráficos evitando *Cumulative Layout Shift (CLS)*.
- **Espaciado:** `margin` (`margin-inline`, `margin-block`, `margin: 0 auto`), `padding` (`padding-inline`, `padding-block`).
- **Bordes y Contornos:** `border` (`width style color`), `border-radius` (hasta 8 radios elípticos `a / b`), `outline` (**no ocupa espacio ni altera el Layout**, ideal para `:focus-visible`), `outline-offset`, `box-shadow: [inset] x y blur spread color`.
- **Desbordamiento y Scroll:** `overflow` (`visible`, `hidden`, `clip` [no crea scroll container, compatible con `sticky`!], `scroll`, `auto`), `overscroll-behavior: contain` (evita que el scroll de una tabla o modal arrastre toda la página), `scrollbar-gutter: stable` (evita saltos laterales cuando aparece la barra de scroll).

### 4.2 Flujo, Posicionamiento, Flexbox y CSS Grid
- **`display`**: `block`, `inline`, `inline-block`, `flex`, `inline-flex`, `grid`, `inline-grid`, `flow-root` (contiene `float` y frena colapso de márgenes sin `overflow: hidden`), `contents` (el nodo desaparece visualmente y sus hijos participan directo en el Grid/Flex del abuelo), `none` (elimina del Render Tree), `table` / `table-row` / `table-cell`.
- **`position`**:
  - `static` (flujo normal, ignora `top`/`left`/`z-index`).
  - `relative` (desplazamiento visual relativo a sí mismo conservando su espacio original; crea ancla para `absolute`).
  - `absolute` (sale del flujo; se posiciona respecto al ancestro posicionado más cercano).
  - `fixed` (anclado al viewport; ¡cuidado si un ancestro tiene `transform` o `filter`, porque entonces se ancla a ese ancestro!).
  - `sticky` (híbrido entre `relative` y `fixed` hasta alcanzar el umbral `top: 0`; requiere que ningún ancestro tenga `overflow: hidden`).
- **`inset`**: atajo para `top right bottom left` (`inset: 0;` llena todo el padre posicionado).
- **`z-index` e `isolation: isolate`**: orden de apilamiento. `isolation: isolate` crea un nuevo *Stacking Context* limpio sin usar `z-index: 9999`.
- **Flexbox (1D):**
  - Contenedor: `flex-direction` (`row | column | row-reverse | column-reverse`), `flex-wrap` (`nowrap | wrap`), `justify-content` (eje principal: `flex-start | center | flex-end | space-between | space-around | space-evenly`), `align-items` (eje transversal: `stretch | center | flex-start | flex-end | baseline`), `align-content`, `gap` (`row-gap`, `column-gap`).
  - Hijos: `flex: grow shrink basis` (`flex: 1` = `1 1 0%`), `align-self`, `order`.
- **CSS Grid (2D):**
  - Contenedor: `grid-template-columns`, `grid-template-rows`, `grid-template-areas`, `grid-auto-flow` (`row | column | dense`), `grid-auto-rows` / `grid-auto-columns`, `place-items`, `place-content`.
  - Hijos: `grid-column: start / end` (o `span 3`), `grid-row`, `grid-area`, `subgrid` (hereda las pistas del padre).

### 4.3 Tipografía, Lectura y Tablas
- **`font-family`**, **`font-size`**, **`font-weight`** (`100`–`900`), **`font-style`**.
- **`font-variant-numeric`**: `tabular-nums` (dígitos monoespaciados), `lining-nums`, `slashed-zero` (distingue `0` de `O`).
- **`line-height`**: sin unidad (`1.5`) es multiplicador del `font-size` de cada elemento (siempre preferible a usar `px` o `%`).
- **`text-align`**, **`vertical-align`**, **`text-decoration`**, **`text-underline-offset`**, **`text-transform`** (`uppercase | lowercase | capitalize`).
- **Truncado y envoltura:**
  - 1 línea: `white-space: nowrap; overflow: hidden; text-overflow: ellipsis;`.
  - $N$ líneas: `display: -webkit-box; -webkit-line-clamp: 2; -webkit-box-orient: vertical; overflow: hidden;`.
  - Palabras largas (URLs, hashes SHA256): `overflow-wrap: anywhere;` o `word-break: break-all;`.
  - Títulos equilibrados: `text-wrap: balance;` (títulos) y `text-wrap: pretty;` (párrafos sin viudas).
- **Tablas:** `table-layout: fixed` (renderizado $O(n)$ predecible) vs `auto`; `border-collapse: collapse | separate`; `border-spacing`.

### 4.4 Fondos, Filtros, Recortes y Efectos Visuales
- **`background`**: `background-color`, `background-image` (URL o gradientes), `background-position`, `background-size` (`cover | contain | 20px 20px`), `background-repeat`, `background-clip: text` (texto con gradiente).
- **`clip-path`**: `inset()`, `circle()`, `ellipse()`, `polygon(...)`, `path(...)` — recorta la caja a cualquier geometría (embudos, hexágonos, polígonos de radar).
- **`mask`** / **`mask-image`**: recorte con canal alfa usando gradientes o SVG.
- **`filter`**: aplica efectos al propio elemento (`blur()`, `brightness()`, `contrast()`, `drop-shadow()`, `grayscale()`, `saturate()`).
- **`backdrop-filter`**: aplica desenfoque/contraste **a lo que está detrás** del elemento (Glassmorphism: `backdrop-filter: blur(12px)`).
- **`mix-blend-mode`**: modos de fusión (`multiply`, `screen`, `overlay`, `difference`) útiles al superponer capas en visualizaciones.

### 4.5 Transformaciones, Transiciones y Animaciones
- **Propiedades individuales de transformación (CSS Transform L2):** `translate: x y z;`, `rotate: 45deg;`, `scale: 1.05;` (pueden animarse por separado sin sobreescribir `transform`).
- **`transform`**: `translate3d()`, `rotate3d()`, `scale3d()`, `skew()`, `matrix(a,b,c,d,tx,ty)`, `matrix3d(...)`.
- **`transform-origin`**, **`transform-style: preserve-3d`**, **`perspective`**, **`backface-visibility: hidden`**.
- **`transition`**: `property duration timing-function delay` + `transition-behavior: allow-discrete` (permite animar la entrada/salida de `display: none` junto a `@starting-style`).
- **`@keyframes` y `animation`**: `name duration timing-function delay iteration-count direction fill-mode play-state`.
- **Funciones de tiempo:** `linear`, `ease`, `ease-in`, `ease-out`, `ease-in-out`, `cubic-bezier(x1, y1, x2, y2)`, `steps(n, jump-end)`.

### 4.6 Consultas Condicionales, Capas y Optimización
- **`@media`**: `(min-width: ...)`, `(prefers-color-scheme: dark)`, `(prefers-reduced-motion: reduce)` (obligatorio por accesibilidad vestibular), `(hover: hover)` (distingue ratón de pantalla táctil), `print`.
- **`@container`**: consultas basadas en el tamaño del contenedor padre (`container-type: inline-size; container-name: panel;`).
- **`@supports`**: detección de soporte de características (`@supports (selector(:has(*)))`).
- **`@layer`**: arquitectura ordenada de cascada.
- **`@property`**: registro tipado de Custom Properties para animar gradientes o números.
- **`content-visibility: auto`** + `contain-intrinsic-size`: **acelera radicalmente** páginas enormes con miles de filas o celdas de notebook saltándose Layout y Paint de lo que está fuera de pantalla.
- **`scroll-snap-type` / `scroll-snap-align`**: carruseles y galerías con imán de scroll en CSS puro.

---

## 5. Preguntas Frecuentes de Entrevista / Trabajo Senior (Checklist Rápido)

1. **¿5 formas de centrar un elemento vertical y horizontalmente?**
   1) Grid: `display: grid; place-items: center;`
   2) Flex: `display: flex; justify-content: center; align-items: center;`
   3) Grid/Flex + margen automático en el hijo: `margin: auto;`
   4) Posicionamiento absoluto + transform: `position: absolute; inset: 50% auto auto 50%; transform: translate(-50%, -50%);`
   5) Posicionamiento absoluto + inset + margin: `position: absolute; inset: 0; margin: auto; width: fit-content; height: fit-content;`
2. **¿Por qué no funciona `position: sticky`?**
   - Falta `top` (o `inset-block-start`), o algún ancestro tiene `overflow: hidden | auto | scroll` (solución: usar `overflow: clip`).
3. **¿Diferencia entre `display: none`, `visibility: hidden` y `opacity: 0`?**
   - `display: none`: sale del flujo y del árbol de accesibilidad (no ocupa espacio).
   - `visibility: hidden`: invisible y no recibe eventos de ratón, pero **sigue ocupando espacio** en el Layout.
   - `opacity: 0`: invisible, **ocupa espacio y sigue recibiendo clics** (a menos que añadas `pointer-events: none`).
4. **¿Qué es `min-width: 0` en Flex/Grid y por qué salva tu layout?**
   - Por defecto, los ítems Flex/Grid tienen `min-width: auto` (no se encogen por debajo de su contenido mínimo como un `<pre>` largo o una `<table>`). Poner `min-width: 0` (o `minmax(0, 1fr)`) permite que el contenedor haga scroll horizontal o trunque texto sin romper la página.
