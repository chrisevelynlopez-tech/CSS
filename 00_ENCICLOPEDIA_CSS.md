# Enciclopedia Total de CSS: Del Proto-Indoeuropeo y el Latín hasta la Ciencia de Datos Moderna

> **Índice General de la Obra Completa (Fuente de Consulta Senior — Cero Búsquedas Externas):**
> - **[Tomo I — Historia Total, Etimología (PIE → Latín), Motor del Navegador y Léxico Byte a Byte](./01_TOMO_HISTORIA_ETIMOLOGIA_Y_LEXICO.md)**
> - **[Tomo II — Diccionario Enciclopédico de Selectores, Unidades, Funciones, Todas las Propiedades y Preguntas Senior](./02_TOMO_DICCIONARIO_PROPIEDADES_Y_MATEMATICAS.md)**
> - **[Tomo III — Cookbook Senior: Todos los Bloques (Botones, Tarjetas, 5 Temáticas, Tabs, Formularios, Modales, Tooltips) con HTML5 Anotado + CSS](./03_TOMO_COOKBOOK_BLOQUES_Y_TEMATICAS.md)**
> - **[Portal Vivo Interactivo (`index.html`)](./index.html)** — Abre este archivo en tu navegador para probar en vivo las 5 temáticas sin JavaScript, todos los bloques y navegar por las 12 aplicaciones analíticas de [`paginas_ciencia_datos/`](./paginas_ciencia_datos/).

> **Nota metodológica ("La metáfora de la cuchara"):**
> En esta enciclopedia cada pieza de CSS —desde un simple espacio en blanco `U+0020` o una tabulación `\t` hasta una transformación matricial 3D o un espacio de color `oklch()`— se explica en **cinco dimensiones inseparables**:
> 1. **El problema antiguo ("comer sopa con las manos"):** qué dolía antes de que existiera esa pieza.
> 2. **Qué es ("la cuchara"):** definición exacta dentro de la especificación W3C.
> 3. **De qué está hecho (anatomía léxica y bytes):** tokens, caracteres exactos, espacios y reglas de parseo.
> 4. **Su matemática y física interna ("la función matemática del hierro según la temperatura"):** las ecuaciones, vectores, matrices, geometría y teoría de orden que ejecutan el motor de renderizado y la GPU.
> 5. **Para qué sirve en Ingeniería en Ciencia de Datos ("comer la sopa"):** cómo un Ingeniero en Ciencia de Datos Senior usa esa pieza para comunicar, modelar, monitorear y operar sistemas analíticos complejos.

---

## Parte I: Genealogía Lingüística, Histórica y Técnica (Proto-Indoeuropeo → Latín → Hoy)

### 1. Raíces Proto-Indoeuropeas (PIE, ~4500–2500 a.C.) y Latín Clásico

Aunque CSS nació en 1994 en el CERN (Suiza), **cada palabra que lo define es el resultado de más de 6,000 años de evolución conceptual humana** sobre cómo ordenar el espacio, la jerarquía y la forma visual:

| Concepto CSS | Raíz Proto-Indoeuropea (PIE) | Evolución al Latín | Significado original → Salto a CSS |
|---|---|---|---|
| **Cascading** (*Cascada*) | **`*kad-`** ("caer, hundirse, descender por gravedad") | ***cadere*** ("caer") → latín vulgar *casicare* → italiano *cascata* ("caída de agua por niveles") | Así como el agua cae por peldaños de roca donde cada nivel decide qué se queda y qué sigue bajando, la **Cascada** es un algoritmo determinista de caída por niveles de prioridad para resolver conflictos cuando múltiples reglas apuntan al mismo elemento. |
| **Style** (*Estilo*) | **`*steig-`** ("pinchar, punzar, marcar con punta") | ***stilus*** ("punzón de hierro o hueso usado para grabar sobre tablillas de cera") | De *stilus* nació la idea de "la manera característica en que un autor graba o da forma a un texto". En CSS, un *style* es la **forma visual separada del contenido** (la cera grabada vs. la letra misma). |
| **Sheet** (*Hoja*) | **`*skeu-` / `*sked-`** ("cubrir, cortar en láminas, dividir") | ***scida / scheda*** ("tira de papiro", "hoja suelta") → inglés antiguo *scēte* ("paño, lámina") → *sheet* | En tipografía e imprenta (desde Gutenberg, s. XV), una **hoja de estilos** (*style sheet*) era un pliego maestro de papel donde el maestro impresor anotaba márgenes, tipos, interlineados y cajas para no repetir instrucciones en cada página. |
| **Rule** (*Regla*) | **`*reg-`** ("mover en línea recta, dirigir, gobernar") | ***regula*** ("vara recta de medición, norma") | Una regla CSS (`selector { propiedad: valor; }`) es literalmente una vara recta que gobierna cómo debe medirse y dibujarse un subconjunto del documento. |
| **Selector** (*Selector*) | **`*se-` + `*leg-`** ("apartar" + "recoger, elegir, leer") | ***seligere*** (*se-* aparte + *legere* escoger) → *selectus* | El selector es la función lógica que **recoge aparte** un subconjunto de nodos del árbol DOM sin tocar los demás. |
| **Property** (*Propiedad*) | **`*pro-` + `*pri-`** ("lo que está delante de uno, propio") | ***proprius*** ("particular, propio de algo, no compartido") → *proprietas* | Atributo intrínseco medible de una caja visual (`width`, `color`, `opacity`). |
| **Value** (*Valor*) | **`*wal-`** ("ser fuerte, tener vigor, valer") | ***valere*** ("tener fuerza, equivaler a") → *valorem* | La magnitud numérica, geométrica o cromática asignada a una propiedad. |
| **Inheritance** (*Herencia*) | **`*ghe-`** ("dejar atrás, vacío") | ***heres / hereditas*** ("sucesor que recibe bienes de sus padres") | Propagación automática de propiedades tipográficas (`color`, `font-family`) de nodos ancestros a descendientes en el árbol. |
| **Specificity** (*Especificidad*) | **`*spek-`** ("observar, mirar") | ***species*** ("aspecto, clase particular") + ***facere*** ("hacer") → *specificus* | Medida vectorial exacta de cuán "particular y único" es un selector frente a una regla general. |
| **Margin / Padding / Border** | **`*merg-`** ("límite, frontera") / **`*ped-`** ("rellenar, apretar") / **`*bhrd-`** ("borde, tabla") | ***margo*** ("orilla de un campo"), inglés med. *pad* ("cojín de relleno"), latín tardío *bordus* | Geometría física de la caja: el colchón interno (*padding*), la cerca (*border*) y el terreno vacío alrededor (*margin*). |
| **Grid / Matrix** | **`*ghredh-`** ("caminar, paso") / **`*mater-`** ("madre, matriz") | ***gradus*** ("escalón, trama"), ***matrix*** ("molde madre") | Sistema bidimensional de coordenadas cartesianas para alinear información (como una matriz matemática $M_{m\times n}$). |
| **Flex** (*Flexible*) | **`*plek-`** ("trenzar, doblar") | ***flectere*** ("doblar, curvar") → *flexus* | Cajas elásticas capaces de absorber o ceder espacio libre proporcionalmente. |
| **Tab / Space** | **`*tep-` / `*spe-`** ("estirar, extender") | ***tabula*** ("tabla de cálculo con columnas") / ***spatium*** ("extensión, distancia") | Separadores físicos en imprenta y tabuladores de columnas numéricas. |

---

### 2. El Problema Antiguo: "Comer sopa con las manos" (1991–1996)

Cuando Tim Berners-Lee creó HTML en 1991 en el CERN para compartir artículos de física, HTML solo describía **estructura lógica** (`<h1>`, `<p>`, `<ul>`), y cada navegador decidía cómo se veía.
Cuando la web explotó comercialmente (1993–1995 con Mosaic y Netscape), las empresas querían diseño visual. Al no existir CSS, HTML se contaminó con etiquetas de presentación:

```html
<!-- EL INFIERNO PRE-CSS (HTML 3.2, ~1995): "Comer sopa con las manos" -->
<table border="0" cellpadding="0" cellspacing="0" width="100%">
  <tr>
    <td bgcolor="#003366">
      <font face="Arial" size="4" color="#FFFFFF">
        <b><center>Reporte Estadístico</center></b>
      </font>
    </td>
  </tr>
</table>
```

**Por qué era insostenible (especialmente para ciencia y datos):**
1. **Mezcla mortal de datos y apariencia:** Si tenías 500 páginas de reportes científicos y querías cambiar el tamaño de letra de los títulos o resaltar valores atípicos (*outliers*), tenías que editar manualmente 500 archivos HTML.
2. **Ceguera para máquinas y accesibilidad:** Un lector de pantalla o un scraper científico no sabía si una `<table>` era una **matriz de datos real** o un **truco visual para poner un menú a la izquierda**.
3. **Pesadilla de ancho de banda y mantenimiento:** Tablas anidadas de 8 niveles + miles de `<font>` + imágenes `spacer.gif` de $1\times 1$ píxel para simular márgenes.

---

### 3. Nacimiento y Evolución hasta Hoy (1994–2026)

1. **10 de octubre de 1994:** **Håkon Wium Lie** (colega de Tim Berners-Lee en el CERN) publica la primera propuesta: *Cascading HTML Style Sheets* (CHSS). Su idea revolucionaria: que **el autor, el usuario y el navegador negocien** el estilo en cascada usando pesos numéricos (¡al principio incluso propuso porcentajes de influencia tipo `h1.font.size = 24pt 60%`!).
2. **1995–1996 (CSS1):** **Bert Bos** (creador del navegador Argo) se une a Håkon. Juntos formalizan el lenguaje declarativo que conocemos hoy. En diciembre de **1996** el W3C publica **CSS Level 1** (colores, fuentes, márgenes, cajas básicas).
3. **1998 (CSS2) y 2011 (CSS2.1):** Se añaden posicionamiento (`absolute`, `fixed`, `relative`), `z-index`, `@media` (impresión vs pantalla), `table` layout y pseudo-elementos. CSS2.1 tardó años en estabilizarse por las guerras de navegadores (IE6 vs estándares).
4. **2000s–2010s (Modularización CSS3):** En lugar de lanzar un "CSS3 monolítico", el W3C divide CSS en módulos independientes:
   - *Selectors Level 3/4*, *Box Model*, *Color*, *Backgrounds & Borders*, *Media Queries* (Diseño Responsivo, Ethan Marcotte 2010).
   - **Flexbox (2012–2017):** Adiós a `float: left` y hacks de `clear: both`.
   - **CSS Grid (2017):** Primera maquetación bidimensional nativa de la historia de la web.
   - **CSS Custom Properties (`--var`, 2016):** Variables reactivas en tiempo real evaluadas por el navegador.
5. **Era Moderna (2020–2026+):** CSS ya es un motor de ingeniería de interfaces completo:
   - **`@layer` (Cascade Layers):** Control explícito y algebraico de la cascada sin guerras de `!important`.
   - **`:has()`:** Selector relacional padre/hermano ("selecciona esta tarjeta de modelo ML *si contiene* una alerta de drift").
   - **Container Queries (`@container` y unidades `cqw`/`cqh`):** Componentes analíticos que se adaptan al tamaño de su panel, no solo de la pantalla.
   - **Subgrid:** Alineación perfecta entre tarjetas y tablas anidadas.
   - **CSS Color Level 4/5 (`oklch()`, `color-mix()`):** Colorimetría perceptualmente uniforme (crucial para visualización científica).
   - **CSS Nesting nativo**, **Funciones trigonométricas (`sin()`, `cos()`, `atan2()`)**, **Scroll-driven animations**, **View Transitions** y **CSS Anchor Positioning**.

---

## Parte II: Desglose Ultra-Granular del Lenguaje CSS (Hasta el Último Byte, Espacio y Tabulación)

Según la especificación oficial **CSS Syntax Module Level 3**, antes de que el navegador dibuje un solo píxel, el texto CSS pasa por un **Tokenizador (Lexer)** carácter por carácter (código de punto Unicode). Nada en CSS es mágico: cada carácter tiene una función formal.

---

### 1. El Espacio en Blanco (`U+0020`, `' '`)

- **Problema antiguo:** En el código máquina y primeros lenguajes posicionales (como Fortran en tarjetas perforadas), las columnas fijas dictaban el significado; un espacio de más destruía el programa. Por el contrario, en texto libre sin reglas claras, los motores ambiguan dónde termina un identificador y empieza otro.
- **Qué es:** Es el carácter ASCII/Unicode `U+0020` (Space). Junto con `\t`, `\n`, `\r` y `\f`, forma la categoría léxica **`<whitespace-token>`**.
- **De qué está hecho:** Un solo byte `0x20` en UTF-8. En el tokenizador CSS, cualquier secuencia continua de 1 o más espacios/tabs/saltos de línea se colapsa en **un único `<whitespace-token>`** (excepto dentro de cadenas `"..."`).
- **Su Matemática y Reglas Estrictas (¡CUIDADO! El espacio en CSS NO siempre es inofensivo):**
  1. **Regla de Colapso en Declaraciones (donde el espacio es solo legibilidad):**
     - `color:red;` y `color :   red ;` producen exactamente los mismos tokens útiles (`ident(color)`, `colon`, `ident(red)`, `semicolon`).
  2. **Regla Crítica #1 — El Espacio como Operador de Descendencia (Combinador):**
     - `.card.active` $\neq$ `.card .active`
     - **Sin espacio (`.card.active`):** Intersección lógica de conjuntos en el mismo nodo: $\{x \in V \mid \text{card}(x) \land \text{active}(x)\}$.
     - **Con espacio (`.card .active`):** Relación ancestral en el árbol DOM: $\{y \in V \mid \text{active}(y) \land \exists x \in \text{Ancestros}(y): \text{card}(x)\}$. ¡Un solo byte `0x20` cambia por completo el significado topológico de la consulta!
  3. **Regla Crítica #2 — El Espacio Prohibido entre Número y Dimensión:**
     - `16px` = `<dimension-token>(valor=16, unidad="px")` $\rightarrow$ **VÁLIDO**.
     - `16 px` = `<number-token>(16)` + `<whitespace-token>` + `<ident-token>("px")` $\rightarrow$ **INVÁLIDO** (el navegador descarta toda la declaración).
  4. **Regla Crítica #3 — El Espacio Obligatorio en `calc()` alrededor de `+` y `-`:**
     - En CSS, `-` y `+` pueden ser parte de un identificador (`--mi-variable`, `margin-top`) o signo unario (`-10px`).
     - Por eso, en `calc(100% - 20px)`, **los espacios antes y después de `-` son obligatorios**:
       - `calc(100%-20px)` $\rightarrow$ **INVÁLIDO** (se parsea erróneamente como porcentaje seguido de dimensión negativa o token inválido).
       - `calc(100% - 20px)` $\rightarrow$ **VÁLIDO** (resta algebraica).
       - En `*` y `/` (`calc(100% / 3)`) el espacio es opcional sintácticamente, pero obligatorio por convención de lectura.
  5. **Regla Crítica #4 — El Espacio en el Renderizado (`white-space` y `word-spacing`):**
     - Dentro del texto HTML estilizado por CSS, `white-space: normal` colapsa múltiples `U+0020` en un solo espacio visual de ancho típico $\approx 0.25\text{em}$ (dependiendo de la métrica del glifo espacio en la fuente).
     - Con `white-space: pre` o `break-spaces`, cada `0x20` conserva su ancho métrico exacto.
- **Para qué sirve en Ciencia de Datos:**
  - En selectores de dashboards complejos, distinguir `.panel .metrica` (cualquier métrica dentro del panel) de `.panel.metrica` (el propio panel es métrica).
  - En grids adaptativos con `calc(100% - var(--sidebar-width))` donde olvidar un espacio rompe todo el layout del notebook o dashboard.
  - En visualización de salidas de consola Python, logs de entrenamiento de redes neuronales y matrices impresas en texto donde `white-space: pre` preserva la alineación columnar exacta.

---

### 2. La Tabulación (`U+0009`, `\t`)

- **Problema antiguo:** En tablas numéricas y código fuente, alinear columnas con decenas de espacios era frágil (si cambiabas un dígito, toda la columna se corría) y consumía memoria preciosa en los primeros terminales.
- **Qué es:** El carácter de control horizontal Tab (`U+0009`, byte `0x09` en UTF-8).
- **Cómo actúa en dos mundos distintos de CSS:**
  1. **Dentro del archivo `.css` (Código Fuente):**
     - El tokenizador CSS trata `\t` de forma idéntica a `U+0020`: como `<whitespace-token>`.
     - Sirve para **indentación jerárquica** (mostrar anidamiento de `@media`, `@layer`, `@supports`, CSS Nesting).
     - *Nota de combinador:* Incluso escribir `.tabla\t.celda` (un tab entre dos selectores) funciona como combinador descendiente válido, aunque es mala práctica visual.
  2. **En el texto renderizado por CSS (`tab-size`):**
     - Por defecto en HTML, `white-space: normal` colapsa `\t` a un espacio simple.
     - Pero cuando un científico de datos muestra código Python, TSV (*Tab-Separated Values* — archivos separados por tabulaciones!) o logs de Spark usando `white-space: pre` o `pre-wrap`, **CSS controla físicamente cuánto mide cada `\t`** mediante la propiedad `tab-size`.
- **Su Matemática (`tab-size`):**
  - El algoritmo de *tab stops* (paradas de tabulación) no suma un ancho fijo, sino que salta al **siguiente múltiplo entero** de $T$ (donde $T = \text{tab-size}$, por defecto `8` caracteres `ch`, o una longitud como `4` o `2rem`).
  - Fórmula de posición horizontal tras una tabulación desde la columna actual $x$:
    $$x_{\text{nuevo}} = \left( \left\lfloor \frac{x}{W_T} \right\rfloor + 1 \right) \cdot W_T$$
    donde $W_T$ es el ancho de $T$ espacios de la fuente actual (si `tab-size` es un entero) o la longitud explícita (si `tab-size: 40px`).
- **Para qué sirve en Ciencia de Datos:**
  - Mostrar datasets **TSV** (muy usados en bioinformática, NLP y corpus lingüísticos porque el texto contiene comas pero no tabs) directamente alineados en el navegador con `white-space: pre; tab-size: 16; font-family: monospace;`.
  - Renderizar tracebacks de **Python** (donde la indentación de 4 espacios o tabs define bloques lógicos) con `tab-size: 4;` para evitar que un tabulador gigante de 8 espacios empuje el código fuera de pantalla.

---

### 3. Saltos de Línea (`\n` LF `U+000A`, `\r\n` CRLF `U+000D 0x0A`, `\f` FF `U+000C`)

- **Qué son:** Delimitadores de línea en el archivo fuente. El tokenizador CSS normaliza `\r\n` y `\f` a `\n` antes de tokenizar (por seguridad y consistencia entre Windows CRLF y Linux/macOS LF).
- **Comportamiento especial en Cadenas (`"..."`):**
  - Un salto de línea literal **no escapado** dentro de una cadena CSS (`content: "hola\nmundo"`) **ROMPE la cadena** (produce un `<bad-string-token>`), a menos que escapes el salto con `\` al final de la línea o uses `\A` (código hexadecimal Unicode para `U+000A`):
    ```css
    .tooltip::after {
      content: "Precisión: 0.94\A Recall: 0.91"; /* \A = salto de línea real */
      white-space: pre-line; /* Obligatorio para que \A se dibuje como salto */
    }
    ```
- **Para qué sirve en Ciencia de Datos:** Tooltips CSS puros multi-línea sobre gráficos y métricas que muestran múltiples KPIs apilados sin necesidad de JavaScript ni elementos DOM adicionales.

---

### 4. Comentarios (`/* ... */`)

- **Problema antiguo:** Sin comentarios, un código declarativo con números mágicos (`z-index: 9999`, `flex: 0 0 280px`) se vuelve indescifrable a los 3 meses.
- **Qué es y de qué está hecho:** Empieza exactamente con `/` + `*` (`0x2F 0x2A`) y termina en el primer `*` + `/` (`0x2A 0x2F`). **CSS NO soporta `//` para comentarios de una línea** ni comentarios anidados (`/* a /* b */ c */` falla porque el primer `*/` cierra el comentario y deja `c */` como basura sintáctica).
- **Física del parser:** El tokenizador **descarta** los comentarios antes de construir el CSSOM (excepto si hay reglas especiales de minificación como `/*! ... */` para licencias). Cero costo en tiempo de ejecución tras la descarga, pero **esencial como documentación de contratos entre Ciencia de Datos, Backend SQL/Python y Frontend**.

---

### 5. Cada Token de Puntuación y Operador en CSS

| Símbolo / Token | Nombre Técnico (CSS Syntax L3) | Función Exacta y Matemática | Uso en Ciencia de Datos |
|---|---|---|---|
| `{` y `}` | `<{-token>` / `<}-token>` | Delimitan el **Bloque de Declaración** (el cuerpo de una regla) o bloques anidados de `@media`, `@layer`, `@keyframes`. | Encapsulan las reglas visuales de cada widget analítico o estado de alerta. |
| `:` | `<colon-token>` | **Doble rol:** (1) Separa `propiedad : valor` dentro de `{}`; (2) Prefija una **pseudo-clase** de estado (`:hover`, `:checked`, `:has()`, `:nth-child()`). | Estilizar estados dinámicos sin JS (ej. resaltar fila de dataframe al pasar el cursor `tr:hover`). |
| `::` | Doble `<colon-token>` | Prefija un **pseudo-elemento** (`::before`, `::after`, `::marker`), creando cajas virtuales en el árbol de renderizado sin ensuciar el HTML. | Inyectar unidades (`" ms"`, `"%"`), etiquetas de ejes o barras de error CSS puras. |
| `;` | `<semicolon-token>` | **Terminador de declaración** (separador). La última declaración antes de `}` puede omitirlo, pero incluirlo evita errores al añadir líneas y facilita la **recuperación de errores** (si una línea falla, el parser salta hasta el siguiente `;` y sigue leyendo). | Crucial para degradación elegante: si un navegador antiguo no entiende `oklch(...)`, se pone un fallback antes y el parser sobrevive al `;`. |
| `,` | `<comma-token>` | Operador de **unión de conjuntos** en selectores (`.btn, .tab` = $A \cup B$) y separador de argumentos en funciones (`rgb(r, g, b)` cuando no usa sintaxis moderna con `/`) o múltiples fondos/sombras. | Aplicar un mismo estilo base a múltiples tipos de gráficas (`.bar-chart, .line-chart, .heatmap`). |
| `(` y `)` | `<(-token>` / `<)-token>` | Delimitan llamadas a **funciones** (`calc()`, `var()`, `clamp()`, `oklch()`, `linear-gradient()`) y expresiones lógicas en `@media (...)` o `:not(...)`. | Cálculos matemáticos responsivos y paletas paramétricas. |
| `[` y `]` | `<[-token>` / `<]-token>` | **Selector de atributos** HTML: `[data-status="drift"]`, `[data-pvalue^="0.00"]`. | **ORO PURO EN CIENCIA DE DATOS:** Permite que CSS lea atributos semánticos de datos (`data-severity`, `data-cluster`, `data-model-state`) directamente desde el HTML generado por Python/SQL y pinte alertas automáticas sin clases extra! |
| `@` | `<at-keyword-token>` | Inicia **At-rules** (directivas de control global, no selectores): `@import`, `@media`, `@supports`, `@layer`, `@keyframes`, `@font-face`, `@page`, `@container`, `@property`, `@scope`. | Controlar impresión PDF (`@page`), temas oscuros (`@media`), diseño por panel (`@container`) y tipado fuerte de variables (`@property`). |
| `*` | `<delim-token>('*')` | **Selector universal** (todo nodo $\forall x \in V$, especificidad $0$) o **multiplicación** en `calc(var(--n) * 1rem)`. | Reset de `*, *::before, *::after { box-sizing: border-box; }` para que las matemáticas de layouts analíticos nunca se rompan. |
| `>` | `<delim-token>('>')` | **Combinador hijo directo**: $A > B \iff \text{padre}(B) = A$. | Evita que estilos de una tabla principal contaminen sub-tablas anidadas dentro de celdas. |
| `+` | `<delim-token>('+')` | **Combinador hermano adyacente**: $A + B \iff B$ sigue inmediatamente a $A$ con el mismo padre. | Estilizar una etiqueta o mensaje de error inmediatamente después de un input numérico inválido. |
| `~` | `<delim-token>('~')` | **Combinador hermano general**: $A \sim B \iff B$ aparece después de $A$ bajo el mismo padre. | Patrón "Checkbox Hack" (`#toggle:checked ~ .panel`) para abrir/cerrar paneles de hiperparámetros en **CSS puro sin JS**. |
| `!` | `<delim-token>('!')` | Solo válido en `!important` al final de una declaración. Eleva la declaración a lo más alto de la cascada (invirtiendo orden entre autor y usuario). | Reservar únicamente para utilidades críticas de accesibilidad o estados de fallo crítico en sistemas de monitoreo. |
| `.` | `<delim-token>('.')` | Prefijo de **clase** (`.kpi-card`) o separador decimal en números (`0.5`, `.5`). | Estructuración modular de componentes reutilizables (BEM: `.bloque__elemento--modificador`). |
| `#` | `<hash-token>` | Prefijo de **ID** (`#main-canvas`) o literal de **color hexadecimal** (`#1e293b`, `#ff0055aa`). | Colores hexadecimales rápidos y anclajes `:target` para navegación multi-vista sin JS. |
| `--` | `<ident-token>` con prefijo `--` | Define una **Custom Property (Variable CSS)** dinámica con herencia en el DOM: `--learning-rate: 0.001;`. | Parametrizar escalas de gráficos, anchos de barras (`style="--val: 78%"`), temas corporativos y tokens matemáticos. |
| `/` | `<delim-token>('/')` | División en `calc(100% / 12)`, separador de **canal alfa** en color moderno (`oklch(65% 0.2 250 / 0.8)`), y separador inicio/fin en Grid (`grid-column: 1 / 4`). | Dividir dashboards en 12 columnas exactas y controlar transparencias en capas superpuestas de gráficas. |

---

## Parte III: Diccionario Enciclopédico de Componentes, Matemática y Uso en Ciencia de Datos

### 1. La Cascada, Herencia y Especificidad (El Motor de Decisión)

- **Problema antiguo:** Si dos reglas dicen qué color tiene un número negativo (una regla general dice `negro` y una regla de pérdida financiera dice `rojo`), ¿cuál gana? Sin una función de resolución determinista, el resultado sería caótico o dependiente del azar.
- **Qué es:** Un algoritmo de orden total estricto que toma todas las declaraciones aplicables a un elemento y elige exactamente **una ganadora** por propiedad.
- **Matemática de la Especificidad:**
  - Todo selector se mapea a una 3-tupla (vector) en $\mathbb{N}^3$:
    $$\vec{S} = (a, b, c)$$
    - $a =$ número de selectores de **ID** (`#id`).
    - $b =$ número de **clases** (`.cls`), **atributos** (`[data-x]`) y **pseudo-clases** (`:hover`, `:nth-child()`).
    - $c =$ número de **tipos de elemento** (`table`, `div`) y **pseudo-elementos** (`::before`).
  - **Orden lexicográfico** (¡NO es base 10! Un selector `(0, 11, 0)` sigue perdiendo contra `(1, 0, 0)`):
    $$(a_1, b_1, c_1) > (a_2, b_2, c_2) \iff (a_1 > a_2) \lor (a_1 = a_2 \land b_1 > b_2) \lor (a_1 = a_2 \land b_1 = b_2 \land c_1 > c_2)$$
  - **Nota moderna (`:where()` vs `:is()`):** `:where(.a, #b)` fuerza su especificidad a $(0,0,0)$, mientras que `:is(.a, #b)` toma el máximo $\max(\vec{S})$ de sus argumentos.
- **Jerarquía completa de la Cascada (de mayor a menor peso):**
  1. Transiciones activas (`transition`).
  2. Declaraciones `!important` de Agente de Usuario (navegador) → Usuario → Autor (en orden inverso al normal).
  3. Animaciones activas (`@keyframes`).
  4. Declaraciones normales del Autor ordenadas por **`@layer`** (la última capa declarada gana sobre las anteriores, ¡sin importar la especificidad dentro de cada capa!).
  5. Empate dentro de la misma capa $\rightarrow$ gana mayor $\vec{S} = (a, b, c)$.
  6. Empate de especificidad $\rightarrow$ gana la última regla escrita en el flujo del archivo (orden de fuente).
- **En Ciencia de Datos:** Con `@layer reset, tokens, layout, charts, alerts;` garantizas matemáticamente que una alerta de `data-drift="critical"` SIEMPRE pinte el borde rojo sobre cualquier estilo de tarjeta o gráfica, sin usar `!important` ni hacks.

---

### 2. El Modelo de Caja (Box Model) y Sistemas de Coordenadas

- **Problema antiguo:** En maquetación sin modelo de caja uniforme, añadir un borde de `2px` o relleno de `16px` rompía el ancho de las columnas y empujaba gráficos hacia abajo.
- **Qué es:** Cada elemento HTML genera una caja rectangular compuesta por 4 capas concéntricas: *Content* (contenido), *Padding* (relleno interno), *Border* (borde) y *Margin* (margen externo).
- **Matemática exacta:**
  - Con `box-sizing: content-box` (default histórico):
    $$W_{\text{ocupado}} = w + p_{\text{izq}} + p_{\text{der}} + b_{\text{izq}} + b_{\text{der}} + m_{\text{izq}} + m_{\text{der}}$$
    Si $w = 50\%$ y agregas $p = 10\text{px}$, dos cajas de $50\%$ suman $100\% + 40\text{px} > 100\%$ y **se desbordan**.
  - Con `box-sizing: border-box` (estándar de ingeniería):
    $$W_{\text{borde\_ext}} = w \quad \Longrightarrow \quad W_{\text{contenido}} = \max\left(0,\; w - p_{\text{izq}} - p_{\text{der}} - b_{\text{izq}} - b_{\text{der}}\right)$$
    Aquí $50\% + 50\% = 100\%$ exacto independientemente de rellenos y bordes.
  - **Colapso de márgenes verticales (Block Formatting Context):** Cuando dos bloques se apilan verticalmente con margen inferior $m_1$ y superior $m_2$:
    $$m_{\text{efectivo}} = \begin{cases} \max(m_1, m_2) & \text{si } m_1 \ge 0, m_2 \ge 0 \\ \min(m_1, m_2) & \text{si } m_1 < 0, m_2 < 0 \\ m_1 + m_2 & \text{si tienen signos opuestos} \end{cases}$$
    (En Flexbox y Grid los márgenes **nunca colapsan**).
- **En Ciencia de Datos:** Garantiza precisión milimétrica en matrices de confusión, grillas de KPIs y barras de progreso donde `width: 100%` debe coincidir exactamente con el eje $X$.

---

### 3. Flexbox (Algoritmo de Distribución Unidimensional)

- **Problema antiguo:** Centrar verticalmente una métrica o hacer que 4 tarjetas de KPIs compartieran el ancho sobrante requería JavaScript o `display: table-cell`.
- **Qué es:** Motor de layout 1D (fila o columna) que distribuye espacio libre positivo o déficit negativo entre ítems hijos.
- **Matemática de `flex: <grow> <shrink> <basis>`:**
  - Sea $W_{\text{cont}}$ el ancho del contenedor y $b_i$ el `flex-basis` de cada ítem $i \in \{1 \dots n\}$.
  - **Espacio libre:** $\Delta = W_{\text{cont}} - \sum_{i=1}^n b_i$.
  - **Si $\Delta > 0$ (sobra espacio):** cada ítem crece según su peso $g_i$ (`flex-grow`):
    $$w_i = b_i + \Delta \cdot \frac{g_i}{\sum_{k=1}^n g_k}$$
  - **Si $\Delta < 0$ (falta espacio):** cada ítem se encoge proporcionalmente a su peso $s_i$ ponderado por su tamaño base $b_i$ (`flex-shrink`):
    $$w_i = b_i - |\Delta| \cdot \frac{s_i \cdot b_i}{\sum_{k=1}^n s_k \cdot b_k}$$
    *(sujeto a restricciones `min-width` / `max-width`, resueltas iterativamente congelando ítems que tocan su límite)*.
- **En Ciencia de Datos:** Barras de herramientas de Notebooks, barras apiladas proporcionales (100% stacked bar charts hechos con puro `flex-grow: var(--peso)`!), encabezados de tablas analíticas y tarjetas de resumen.

---

### 4. CSS Grid (Algoritmo Matricial Bidimensional)

- **Problema antiguo:** Las interfaces con barra lateral, cabecera fija, panel de filtros, gráfica principal y consola de logs requerían frameworks pesados (Bootstrap de 12 columnas con `float`) o tablas falsas.
- **Qué es:** Un sistema de **coordenadas matriciales 2D** con líneas numeradas $1 \dots m+1$ (filas) y $1 \dots n+1$ (columnas), o negativos $-1$ desde el extremo opuesto.
- **Matemática de la unidad `fr` (fracción de espacio libre):**
  - Dadas pistas fijas de suma $F$ (ej. `260px`) y pistas flexibles $r_1\text{fr}, r_2\text{fr}, \dots$:
    $$\text{Espacio\_disponible} = W_{\text{cont}} - F - \text{gaps}$$
    $$\text{Tamaño\_pista}_j = \text{Espacio\_disponible} \cdot \frac{r_j}{\max\left(1,\; \sum_k r_k\right)}$$
  - **Magia responsiva sin media queries:** `grid-template-columns: repeat(auto-fit, minmax(280px, 1fr))` calcula dinámicamente cuántas columnas enteras $N = \lfloor \frac{W + \text{gap}}{280 + \text{gap}} \rfloor$ caben, y reparte el remanente por igual.
- **En Ciencia de Datos:** Dashboards ejecutivos completos, **matrices de confusión** $K \times K$, **matrices de correlación (Heatmaps)**, calendarios de actividad/estacionalidad, **Subgrid** para alinear títulos, gráficas y pies de múltiples tarjetas de modelos ML.

---

### 5. Unidades, Funciones Matemáticas y Tipografía Fluida

- **Unidades clave:**
  - `px`: Píxel de referencia CSS ($1\text{px} = \frac{1}{96}\text{in}$ a distancia de lectura estándar).
  - `rem`: Relativo al `font-size` del elemento raíz `<html>` (típicamente $16\text{px}$). Garantiza accesibilidad.
  - `em`: Relativo al `font-size` del elemento actual (se compone multiplicativamente si se anida).
  - `ch`: Ancho del glifo `"0"` de la fuente actual. **Oro en Ciencia de Datos:** `width: 12ch` garantiza que quepan exactamente 12 dígitos numéricos.
  - `vw` / `vh` / `dvh`: $1\%$ del ancho/alto del viewport (`dvh` = *Dynamic Viewport Height*, se ajusta a barras móviles).
  - `cqw` / `cqh`: $1\%$ del ancho/alto del **contenedor padre** (`container-type: inline-size`).
- **Matemática de `clamp(min, preferido, max)`:**
  $$\text{clamp}(a, x, b) = \max\big(a,\; \min(x, b)\big)$$
  Para hacer tipografía o márgenes que escalen linealmente entre $W_1 = 320\text{px}$ (tamaño $y_1 = 1\text{rem}$) y $W_2 = 1280\text{px}$ (tamaño $y_2 = 2\text{rem}$), se calcula la recta $y = m \cdot x + n$:
  $$m = \frac{y_2 - y_1}{W_2 - W_1}, \quad \text{preferido} = (100 \cdot m)\text{vw} + n\text{rem}$$
- **Propiedad tipográfica indispensable en Ciencia de Datos:**
  - `font-variant-numeric: tabular-nums lining-nums;`
  - Obliga a que el dígito `1` ocupe exactamente el mismo ancho horizontal que el `8` o el `0`. Sin esto, en una tabla financiera, una matriz o un contador en vivo, los números "bailan" horizontalmente y pierden alineación decimal.

---

### 6. Colorimetría Moderna (`rgb`, `hsl` vs `oklch`) — Ciencia de la Percepción Visual

- **El problema antiguo en Ciencia de Datos:** Si usas `hsl(hue, 80%, 50%)` para crear una escala de calor (heatmap), el amarillo (`hue: 60`, `L: 50%`) se ve **mucho más brillante** para el ojo humano que el azul (`hue: 240`, `L: 50%`), aunque matemáticamente tengan la misma `L=50%`. ¡Eso **distorsiona visualmente los datos** y crea falsos clusters!
- **Qué es `oklch(L C H / alfa)` (Björn Ottosson, 2020, integrado en CSS Color 4):**
  - $L \in [0\%, 100\%]$: **Luminosidad perceptual real** (dos colores con $L=65\%$ se ven igual de claros para el ojo humano, sea azul, rojo o amarillo).
  - $C \in [0, \sim 0.4]$: **Croma** (saturación real sin perder luminosidad).
  - $H \in [0^\circ, 360^\circ)$: **Matiz (Hue)** en ángulo polar.
- **Matemática de escalas analíticas con `oklch()` + `color-mix()`:**
  - Escala secuencial sin sesgo: mantener $H$ fijo y variar $L$ linealmente de $95\%$ a $30\%$.
  - Escala divergente (ej. correlación de $-1$ a $+1$): pasar de $H_1 = 25^\circ$ (rojo) pasando por blanco neutro ($L=96\%, C=0$) hasta $H_2 = 250^\circ$ (azul), manteniendo simetría exacta en $\Delta L$.
  - Accesibilidad para daltonismo (Okabe-Ito / Viridis): garantizada mediante contraste de luminosidad $L$, no solo matiz $H$.

---

### 7. Gráficas CSS Puras, `clip-path`, Transformaciones Afines y GPU

- **Gráficas sin JS usando gradientes:**
  - `conic-gradient(var(--c1) 0% 35%, var(--c2) 35% 75%, var(--c3) 75% 100%)` dibuja gráficos de pastel y dona (con `mask` radial en el centro) usando integración angular $0^\circ \to 360^\circ$ directamente en el shader de la GPU.
  - `linear-gradient` repetitivo (`repeating-linear-gradient`) dibuja cuadrículas cartesianas milimetradas y líneas de tendencia/referencia sin un solo `<svg>` o `<canvas>`.
- **Transformaciones 2D/3D (`transform`):**
  - En el espacio homogéneo 2D, `matrix(a, b, c, d, tx, ty)` multiplica cada vértice $(x, y, 1)^T$:
    $$\begin{bmatrix} x' \\ y' \\ 1 \end{bmatrix} = \begin{bmatrix} a & c & t_x \\ b & d & t_y \\ 0 & 0 & 1 \end{bmatrix} \begin{bmatrix} x \\ y \\ 1 \end{bmatrix}$$
  - Una rotación de ángulo $\theta$ es $a=\cos\theta, b=\sin\theta, c=-\sin\theta, d=\cos\theta$.
  - **Física del rendimiento (Critical Rendering Path):**
    - Cambiar `width`, `top` o `margin` dispara **Reflow (Layout)** $O(N)$ en CPU + **Repaint** + **Composite**.
    - Cambiar **`transform`** y **`opacity`** salta Layout y Paint y se ejecuta directamente en la **GPU (Compositor Thread)** a 60–120 FPS. Crucial en dashboards de streaming IoT en tiempo real.
- **Curvas de Bézier para Animaciones (`cubic-bezier(x1, y1, x2, y2)`):**
  $$B(t) = (1-t)^3 P_0 + 3(1-t)^2 t P_1 + 3(1-t)t^2 P_2 + t^3 P_3, \quad t \in [0, 1]$$
  donde $P_0=(0,0)$, $P_3=(1,1)$. La pendiente $\frac{dy}{dx}$ determina la velocidad instantánea de la transición de datos.

---

### 8. Arquitectura Moderna: `@layer`, `@container`, `@property` y `@media print`

- **`@layer`**: Resuelve el problema de colisión en equipos grandes de Ciencia de Datos + Ingeniería Frontend.
- **`@container (min-width: 500px)`**: Una gráfica de matriz de confusión puede vivir en un panel estrecho de un Notebook o en pantalla completa en un proyector; su CSS se adapta a *su propio contenedor*, no al tamaño de la ventana.
- **`@property --valor-kpi { syntax: '<number>'; inherits: false; initial-value: 0; }`**: Registra el tipo matemático de una variable CSS para que el navegador pueda **interpolar y animar numéricamente** variables en `conic-gradient` o contadores sin JavaScript.
- **`@media print` y `@page`**: Permite que el mismo dashboard web del científico de datos se imprima o exporte a PDF ejecutivo con saltos de página limpios (`break-inside: avoid`), encabezados repetidos en tablas largas (`thead { display: table-header-group; }`) y eliminación de barras laterales interactivas.
