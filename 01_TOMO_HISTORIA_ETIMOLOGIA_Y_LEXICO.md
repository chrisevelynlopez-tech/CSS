# Tomo I: Historia Total, Etimología (PIE → Latín → Hoy), Anatomía Léxica y Motor Interno de CSS

> **Objetivo de este Tomo:** Que nunca tengas que buscar en Google de dónde viene CSS, cómo piensa el navegador desde que lee el primer byte `0x20` hasta que pinta un píxel en la GPU, o por qué un solo espacio o tabulación cambia el comportamiento completo de una interfaz científica.

---

## 1. Línea de Tiempo Histórica Completa (De la Oralidad Indoeuropea a la Web GPU)

### 1.1 Raíces Proto-Indoeuropeas (PIE) y Evolución Latina
Antes de que existieran las computadoras, los humanos ya necesitaban reglas geométricas y lingüísticas para **separar el significado del texto de su presentación visual** (jerarquía, márgenes, columnas, énfasis).

| Término CSS | Raíz PIE | Latín | Ruta histórica hasta CSS |
|---|---|---|---|
| **Cascading** | `*kad-` (caer) | *cadere* → *casicare* | Italiano *cascata* (caída de agua por niveles) → francés *cascade* → inglés *cascading*. Describe el descenso jerárquico de prioridades de estilo. |
| **Style** | `*steig-` (punzar) | *stilus* (punzón de metal/hueso para cera) | De herramienta física de escritura pasó a "modo propio de expresar o dar forma". En CSS: capa de presentación separada del contenido. |
| **Sheet** | `*skeu-` / `*sked-` (lámina, cortar) | *scida* / *scheda* (hoja de papiro) | Inglés antiguo *scēte* → *style sheet* en imprenta tradicional: hoja maestra de especificaciones tipográficas. |
| **Rule** | `*reg-` (guiar recto) | *regula* (vara recta de medición) | Instrumento de carpinteros y escribas para trazar líneas de margen → norma formal `selector { prop: val; }`. |
| **Selector** | `*se-` + `*leg-` | *seligere* (escoger aparte) | Operación lógica de filtrado sobre un conjunto de nodos del DOM. |
| **Property** | `*pro-` + `*pri-` | *proprius* (propio, no ajeno) | Cualidad medible intrínseca de una caja visual. |
| **Value** | `*wal-` (tener fuerza) | *valere* (equivaler, valer) | Magnitud física, cromática o simbólica asignada a una propiedad. |
| **Specificity** | `*spek-` (observar) | *species* + *facere* | Grado de particularidad de una regla para desempatar conflictos. |
| **Inheritance** | `*ghe-` (dejar atrás) | *heres* / *hereditas* | Transmisión automática de rasgos tipográficos de padres a hijos. |
| **Font** | `*gheu-` (verter, fundir) | *fundere* (fundir metal) | Francés antiguo *fonte* (tipos móviles de plomo fundido de Gutenberg). |
| **Pixel** | `*peig-` (marcar, pintar) | *pingere* → *pictura* + *elementum* | *Picture Element* (1965, JPL/NASA para imágenes espaciales) → unidad mínima lógica de pantalla. |
| **Margin / Padding / Border** | `*merg-` / `*ped-` / `*bhrd-` | *margo* (orilla), *pad* (cojín), *bordus* | Fronteras geométricas concéntricas del espacio tipográfico. |
| **Tab / Space** | `*tep-` / `*spe-` | *tabula* (tabla numérica) / *spatium* (distancia) | Paradas columnares para alinear cifras y separación entre glifos. |
| **Matrix / Grid** | `*mater-` / `*ghredh-` | *matrix* (molde) / *gradus* (escalón) | Estructuras cartesianas $M \times N$ para organizar datos y transformaciones lineales. |

### 1.2 El Problema Pre-CSS ("Comer sopa con las manos", 1986–1995)
1. **1986 — SGML (ISO 8879):** Nace el estándar de documentos estructurados. Se diseñó pensando que el contenido debía ser independiente del dispositivo, usando lenguajes externos de estilo como **DSSSL** (basado en Scheme/Lisp, demasiado complejo para la web).
2. **1991 — HTML 1.0 (Tim Berners-Lee, CERN):** Etiquetas semánticas puras (`<h1>`, `<p>`, `<dl>`). Sin control visual.
3. **1993–1995 — Mosaic y Netscape Navigator:** La explosión comercial introduce etiquetas visuales dentro del HTML: `<font face="..." color="...">`, `<center>`, `<blink>`, `bgcolor`, y el abuso masivo de `<table>` anidadas con `spacer.gif` transparentes de $1\times 1$ px para posicionar bloques.
4. **Consecuencia fatal para Ciencia de Datos:** Mezcla de datos con presentación, archivos gigantes, cero accesibilidad para lectores de pantalla y mantenimiento imposible a escala.

### 1.3 Nacimiento y Era Moderna (1994–2026)
- **10 oct 1994:** **Håkon Wium Lie** publica *Cascading HTML Style Sheets (CHSS)*.
- **1995–1996 (CSS1):** **Bert Bos** se une; nace **CSS Level 1** (diciembre 1996): selectores básicos, fuentes, colores, modelo de caja, `float`.
- **1998 (CSS2) y 2011 (CSS2.1):** `position` (`relative`, `absolute`, `fixed`), `z-index`, `@media`, `table` layout, `::before`/`::after`.
- **2012–2019 (Modularización CSS3):** Módulos independientes: Media Queries, Transforms/Transitions/Animations, **Flexbox** (1D), **CSS Grid** (2D), **Custom Properties (`--var`)**.
- **2020–2026 (CSS Moderno / Baseline):**
  - `@layer` (capas de cascada explícitas)
  - `:has()` (selector padre/relacional)
  - `@container` + unidades `cqw`/`cqh` (componentes verdaderamente modulares)
  - `subgrid` (alineación entre tarjetas hermanas)
  - `oklch()`, `oklab()`, `color-mix()`, `light-dark()` (colorimetría perceptual)
  - `@property` (variables CSS tipadas y animables)
  - CSS Nesting nativo (`&`)
  - `<dialog>` + `@starting-style` + `transition-behavior: allow-discrete`
  - Scroll-driven animations (`animation-timeline: scroll() / view()`)
  - View Transitions API y CSS Anchor Positioning.

---

## 2. Cómo Procesa el Navegador Tu CSS (Critical Rendering Path)

Cuando un navegador carga una página web, ejecuta esta cadena física y algorítmica:

```text
Bytes UTF-8 (.css)
   │
   ▼  1. Tokenización (CSS Syntax Level 3: lexer carácter por carácter)
Tokens (<ident>, <dimension>, <whitespace>, <hash>, <function>, etc.)
   │
   ▼  2. Parsing & Recuperación de Errores
CSSOM (CSS Object Model) — Árbol de reglas en memoria
   │
   ├─── Se combina con el DOM (HTML5) ───▶ 3. Cascade & Computed Values
   │                                           (resuelve var(), calc(), herencia)
   ▼
Render Tree (solo nodos visibles; display:none NO entra aquí)
   │
   ▼  4. Layout / Reflow (CPU — O(N) o mayor)
   │     Calcula geometría exacta: x, y, width, height de cada caja.
   │     Disparado por: width, height, margin, padding, font-size, display, top/left.
   ▼
   5. Paint / Rasterization (CPU / Skia)
   │     Convierte cajas, texto, sombras y bordes en píxeles (bitmaps).
   │     Disparado por: color, background, box-shadow, border-color.
   ▼
   6. Composite (GPU — 60 a 120 FPS)
         Combina capas en memoria de video.
         Propiedades que SOLO tocan Composite: transform, opacity, filter (parcial).
```

> **Regla de Oro Senior de Rendimiento:**
> En animaciones en tiempo real (dashboards IoT, hover sobre 5,000 puntos, barras de progreso), **anima únicamente `transform` (`translate`, `scale`, `rotate`) y `opacity`**. Nunca animes `width`, `height`, `top`, `left` o `margin` porque obligan a recalcular todo el Layout en cada frame (60 veces por segundo).

---

## 3. Anatomía Léxica Ultra-Granular (Espacios, Tabulaciones y Cada Token)

### 3.1 El Espacio (`U+0020`, `' '`) — 5 Reglas Que Todo Senior Domina
1. **Colapso sintáctico:** Entre propiedad y valor (`color:red;` = `color :  red ;`), el lexer colapsa cualquier cantidad de espacios/tabs en `<whitespace-token>` irrelevante.
2. **Combinador Descendiente (¡Un espacio cambia el conjunto matemático!):**
   - `.card.alert` $\rightarrow$ elementos que tienen **ambas** clases a la vez ($A \cap B$).
   - `.card .alert` $\rightarrow$ elementos `.alert` que son **descendientes** de `.card` ($\{y \in B \mid \exists x \in A: x \prec y\}$).
3. **Prohibido entre número y unidad:** `10px` es un `<dimension-token>`; `10 px` son dos tokens distintos y la regla es **descartada silenciosamente**.
4. **Obligatorio alrededor de `+` y `-` en `calc()`:**
   - `calc(100% - 20px)` $\rightarrow$ **válido**.
   - `calc(100%-20px)` $\rightarrow$ **inválido** (ambigüedad léxica con signo unario e identificadores con guion).
   - Para `*` y `/`, el espacio es opcional sintácticamente, pero obligatorio por claridad.
5. **Control visual en el texto HTML (`white-space`):**
   - `normal`: colapsa múltiples espacios/tabs/saltos a un espacio y envuelve líneas.
   - `nowrap`: colapsa espacios pero impide salto de línea (ideal para botones y encabezados de tabla).
   - `pre`: preserva cada espacio y tabulación literal sin envolver (logs, código Python/SQL, TSV).
   - `pre-wrap`: preserva espacios/tabs **y** envuelve líneas si no caben en el contenedor.
   - `pre-line`: colapsa espacios/tabs pero **sí respeta** saltos de línea `\n` o `\A`.
   - `break-spaces`: igual que `pre-wrap`, pero permite envolver incluso en una secuencia larga de espacios al final de línea.

### 3.2 La Tabulación (`U+0009`, `\t`) y `tab-size`
- **En el archivo `.css`:** sirve para indentar reglas anidadas (`@media`, `@layer`, Nesting `&`). El lexer la trata como espacio blanco.
- **En el texto renderizado:** cuando `white-space` es `pre`, `pre-wrap` o `break-spaces`, la propiedad `tab-size` fija el ancho de cada parada de tabulación:
  $$x_{\text{siguiente}} = \left(\left\lfloor \frac{x}{W_T} \right\rfloor + 1\right) \cdot W_T$$
  - `tab-size: 4;` $\rightarrow$ estándar para Python, Scala, Julia, JSON y SQL.
  - `tab-size: 8;` $\rightarrow$ valor inicial del navegador (estándar clásico de terminal Unix/TSV).
  - `tab-size: 2rem;` $\rightarrow$ parada en longitud física fija.

### 3.3 Saltos de Línea y Secuencias de Escape (`\A`, `\`)
- El lexer normaliza `\r\n` y `\f` a `\n` (`U+000A`).
- Dentro de `content: "..."`, un salto literal rompe la cadena (`<bad-string-token>`). Para insertar saltos de línea en pseudo-elementos `::before`/`::after` (tooltips multi-línea), se usa **`\A`** combinado con **`white-space: pre-line;`**:
  ```css
  .celda::after {
    content: "Media: 42.1\A Desv. Est.: 3.4";
    white-space: pre-line;
  }
  ```
- **Escapes de identificadores:** Si una clase generada automáticamente empieza con dígito (`.1ra-columna` es inválido en CSS), debe escaparse en Unicode: `.\31 ra-columna`.

### 3.4 Comentarios (`/* ... */`)
- Comienzan en `/*` y terminan en el **primer** `*/`.
- CSS **no admite** `//` ni comentarios anidados.
- `/*! ... */` es una convención para que los minificadores conserven licencias o metadatos.

### 3.5 Recuperación de Errores de CSS (Por Qué CSS Nunca "Crashea" la Página)
Si un motor encuentra una propiedad o valor desconocido (ej. `oklch()` en un navegador de 2015, o un error tipográfico `colro: red;`), **no detiene la página ni lanza una excepción**: simplemente descarta esa declaración hasta el siguiente `;` o `}` y continúa procesando el resto de la hoja. Esto permite escribir *fallbacks* en orden progresivo:
```css
.alerta {
  background: #dc2626;               /* Fallback sRGB universal */
  background: oklch(55% 0.22 25);    /* Sobrescribe si el navegador soporta OKLCH */
}
```
