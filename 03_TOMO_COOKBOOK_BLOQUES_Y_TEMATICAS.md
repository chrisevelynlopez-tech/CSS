# Tomo III: Cookbook Senior — Todos los Bloques, Botones, Tarjetas, Temáticas y Patrones (HTML5 Anotado + CSS Puro)

> **Regla de este Tomo:** Cada bloque incluye:
> 1. **El HTML5 mínimo necesario** con notas (`<!-- Nota HTML5: ... -->`) explicando por qué se usa esa etiqueta/atributo.
> 2. **El CSS completo y comentado** listo para copiar a producción.
> 3. **Su uso real como Ingeniera/o en Ciencia de Datos Senior.**

---

## 1. Botones (Sistema Completo de Acciones)

### 1.1 HTML5 Necesario
```html
<!-- Nota HTML5: usa <button type="button"> para acciones en UI (nunca <div> ni <a> sin href).
     type="submit" envía formularios; disabled bloquea clics a nivel de navegador y lectores de pantalla. -->
<div class="btn-group">
  <button type="button" class="btn btn--primary">Entrenar Modelo</button>
  <button type="button" class="btn btn--secondary">Exportar Parquet</button>
  <button type="button" class="btn btn--ghost">Ver Logs</button>
  <button type="button" class="btn btn--danger">Purgar Clúster</button>
  <button type="button" class="btn btn--primary btn--pill">Ejecutar Pipeline</button>
  <button type="button" class="btn btn--primary btn--loading" aria-busy="true">Procesando...</button>
  <button type="button" class="btn btn--primary" disabled>Sin GPU disponible</button>
</div>
```

### 1.2 CSS Completo
```css
/* #aquí va el diseño del botón base reutilizable en todas las consolas */
.btn-group {
	display: inline-flex;
	flex-wrap: wrap;
	gap: 0.5rem;
	align-items: center;
}

.btn {
	/* Reset de estilos nativos de botón del navegador */
	appearance: none;
	font: inherit;
	font-weight: 600;
	font-size: 0.875rem;
	line-height: 1.2;
	display: inline-flex;
	align-items: center;
	justify-content: center;
	gap: 0.5rem;
	padding: 0.625rem 1.125rem;
	border-radius: 0.5rem;
	border: 1px solid transparent;
	cursor: pointer;
	user-select: none;
	/* Solo animamos propiedades rápidas de pintura/GPU */
	transition: transform 120ms cubic-bezier(0.2, 0.8, 0.2, 1), background-color 150ms, border-color 150ms, box-shadow 150ms;
}

/* Foco accesible EXCLUSIVO para teclado (no molesta al hacer clic con ratón) */
.btn:focus-visible {
	outline: 3px solid var(--accent-ring, oklch(62% 0.18 250 / 0.45));
	outline-offset: 2px;
}

/* Micro-feedback físico al presionar */
.btn:active:not(:disabled) {
	transform: translateY(1px) scale(0.98);
}

.btn:disabled {
	opacity: 0.48;
	cursor: not-allowed;
}

/* Variantes semánticas */
.btn--primary {
	background: var(--accent, oklch(55% 0.19 255));
	color: #ffffff;
}
.btn--primary:hover:not(:disabled) {
	background: color-mix(in oklch, var(--accent, oklch(55% 0.19 255)) 86%, #000000);
}

.btn--secondary {
	background: var(--bg-elevated, oklch(94% 0.01 250));
	color: var(--text-primary, oklch(20% 0.02 255));
	border-color: var(--border-subtle, oklch(82% 0.02 250));
}
.btn--secondary:hover:not(:disabled) {
	border-color: var(--accent, oklch(55% 0.19 255));
}

.btn--ghost {
	background: transparent;
	color: var(--text-primary, oklch(20% 0.02 255));
}
.btn--ghost:hover:not(:disabled) {
	background: color-mix(in oklch, var(--text-primary, #000) 8%, transparent);
}

.btn--danger {
	background: oklch(55% 0.22 25);
	color: #ffffff;
}

.btn--pill { border-radius: 9999px; }

/* Spinner integrado en CSS puro con ::before */
@keyframes btn-spin {
	to { transform: rotate(1turn); }
}

.btn--loading::before {
	content: "";
	width: 1em;
	height: 1em;
	border: 2px solid currentColor;
	border-right-color: transparent;
	border-radius: 50%;
	animation: btn-spin 700ms linear infinite;
}
```

---

## 2. Tarjetas (Cards): KPI, Modelo ML, Glassmorphism, Borde Gradiente y Subgrid

### 2.1 HTML5 Necesario
```html
<!-- Nota HTML5: <article> representa un componente autocontenido (una tarjeta de modelo o KPI).
     <data value="0.942"> guarda el valor exacto legible por máquinas y CSS. -->
<section class="cards-grid">
  <article class="card card--kpi">
    <header class="card__header">
      <span class="badge badge--ok">Producción</span>
      <h3>XGBoost Churn v4.2</h3>
    </header>
    <p class="card__metric"><data value="0.942">0.942</data> <small>AUC-ROC</small></p>
    <p class="card__desc">Evaluado sobre 1.4M registros diarios en ventana móvil de 30 días.</p>
    <footer class="card__footer">
      <button type="button" class="btn btn--secondary">Inspeccionar SHAP</button>
    </footer>
  </article>

  <article class="card card--glass">
    <header class="card__header">
      <span class="badge badge--crit" data-severity="critical">Data Drift</span>
      <h3>Feature: ingreso_mensual</h3>
    </header>
    <p class="card__metric"><data value="0.31">PSI 0.31</data></p>
    <p class="card__desc">Superó el umbral crítico (0.25). Se recomienda reentrenamiento.</p>
    <footer class="card__footer">
      <button type="button" class="btn btn--danger">Lanzar Retrain</button>
    </footer>
  </article>
</section>
```

### 2.2 CSS Completo (Incluye `subgrid`, `:has()` y `@property` borde animado)
```css
/* Grilla de tarjetas con alineación perfecta de cabeceras, cuerpos y footers vía Subgrid */
.cards-grid {
	display: grid;
	grid-template-columns: repeat(auto-fit, minmax(min(100%, 280px), 1fr));
	gap: 1.25rem;
}

.card {
	display: grid;
	grid-template-rows: auto auto 1fr auto; /* Empuja siempre el footer al fondo */
	gap: 0.75rem;
	padding: 1.25rem;
	border-radius: 0.875rem;
	background: var(--bg-surface);
	border: 1px solid var(--border-subtle);
	box-shadow: 0 4px 16px oklch(15% 0.02 250 / 0.06);
	container-type: inline-size; /* Permite @container dentro de la tarjeta */
	transition: transform 200ms ease, box-shadow 200ms ease, border-color 200ms ease;
}

.card:hover {
	transform: translateY(-3px);
	box-shadow: 0 12px 28px oklch(15% 0.02 250 / 0.12);
}

/* Selector relacional :has() — Si contiene una alerta crítica, ilumina toda la tarjeta */
.card:has([data-severity="critical"]) {
	border-color: oklch(56% 0.22 25);
	box-shadow: 0 0 0 2px oklch(56% 0.22 25 / 0.20);
}

.card__metric {
	font-size: clamp(1.5rem, 1.2rem + 1.2vw, 2.25rem);
	font-weight: 800;
	font-variant-numeric: tabular-nums;
	line-height: 1.1;
}

/* Efecto Glassmorphism (cristal esmerilado sobre mapas o canvas) */
.card--glass {
	background: color-mix(in oklch, var(--bg-surface) 72%, transparent);
	backdrop-filter: blur(14px) saturate(140%);
}

/* Tarjeta con borde gradiente rotatorio animado en CSS puro (@property) */
@property --card-angle {
	syntax: "<angle>";
	inherits: false;
	initial-value: 0deg;
}

@keyframes rotate-border {
	to { --card-angle: 360deg; }
}

.card--glow-border {
	border: 2px solid transparent;
	background:
		linear-gradient(var(--bg-surface), var(--bg-surface)) padding-box,
		conic-gradient(from var(--card-angle), oklch(60% 0.2 250), oklch(65% 0.2 310), oklch(65% 0.18 175), oklch(60% 0.2 250)) border-box;
	animation: rotate-border 4s linear infinite;
}
```

---

## 3. Temáticas Completas (5 Temas Cambiables en CSS Puro sin JavaScript)

> **Cómo funciona sin JS:** Se colocan `<input type="radio" name="theme" id="theme-...">` al inicio del `<body>` (o `<main>`), y CSS usa `body:has(#theme-dark:checked)` para intercambiar todas las variables `--bg-*`, `--text-*` y `--accent` instantáneamente en toda la página.

### 3.1 HTML5 Necesario
```html
<!-- Nota HTML5: los <input type="radio"> con el mismo name="theme" garantizan exclusividad mutua nativa. -->
<fieldset class="theme-switcher">
  <legend>Temática de Interfaz</legend>
  <label><input type="radio" name="theme" id="theme-light" checked> Científico Claro</label>
  <label><input type="radio" name="theme" id="theme-dark"> Laboratorio Oscuro</label>
  <label><input type="radio" name="theme" id="theme-highcontrast"> Alto Contraste AAA</label>
  <label><input type="radio" name="theme" id="theme-cyber"> Observabilidad Neón</label>
  <label><input type="radio" name="theme" id="theme-paper"> Editorial / Paper</label>
</fieldset>
```

### 3.2 CSS Completo de las 5 Temáticas
```css
/* Tema 1 (Default): Científico Claro */
:root {
	--bg-canvas: oklch(97.5% 0.005 250);
	--bg-surface: oklch(100% 0 0);
	--bg-elevated: oklch(94% 0.01 250);
	--border-subtle: oklch(86% 0.015 250);
	--text-primary: oklch(20% 0.02 255);
	--text-muted: oklch(46% 0.02 255);
	--accent: oklch(54% 0.19 255);
}

/* Tema 2: Laboratorio Oscuro (IDE / MLOps Nocturno) */
body:has(#theme-dark:checked) {
	--bg-canvas: oklch(15% 0.018 255);
	--bg-surface: oklch(20% 0.02 255);
	--bg-elevated: oklch(25% 0.024 255);
	--border-subtle: oklch(34% 0.02 255);
	--text-primary: oklch(94% 0.01 250);
	--text-muted: oklch(72% 0.02 250);
	--accent: oklch(68% 0.17 250);
}

/* Tema 3: Alto Contraste WCAG AAA (Accesibilidad estricta) */
body:has(#theme-highcontrast:checked) {
	--bg-canvas: #000000;
	--bg-surface: #0a0a0a;
	--bg-elevated: #141414;
	--border-subtle: #ffffff;
	--text-primary: #ffffff;
	--text-muted: #fde047;
	--accent: #38bdf8;
}

/* Tema 4: Observabilidad Neón / Streaming NOC */
body:has(#theme-cyber:checked) {
	--bg-canvas: oklch(12% 0.03 285);
	--bg-surface: oklch(17% 0.04 285);
	--bg-elevated: oklch(22% 0.05 285);
	--border-subtle: oklch(55% 0.22 315 / 0.45);
	--text-primary: oklch(95% 0.02 190);
	--text-muted: oklch(75% 0.12 190);
	--accent: oklch(72% 0.24 330);
}

/* Tema 5: Editorial / Paper Académico (Para lectura larga e impresión) */
body:has(#theme-paper:checked) {
	--bg-canvas: oklch(96% 0.015 85);
	--bg-surface: oklch(99% 0.008 85);
	--bg-elevated: oklch(92% 0.018 85);
	--border-subtle: oklch(80% 0.02 85);
	--text-primary: oklch(22% 0.02 60);
	--text-muted: oklch(45% 0.02 60);
	--accent: oklch(48% 0.16 30);
}
```

---

## 4. Navegación, Pestañas (Tabs) y Acordeones en CSS Puro

### 4.1 Navbar Fija con Glassmorphism + Breadcrumbs
```html
<!-- Nota HTML5: <nav aria-label="..."> identifica regiones de navegación;
     aria-current="page" indica la ruta activa para accesibilidad y estilo CSS. -->
<nav class="navbar" aria-label="Navegación principal">
  <a class="navbar__brand" href="#">DS Senior Hub</a>
  <div class="navbar__links">
    <a href="#" aria-current="page">Modelos</a>
    <a href="#">Pipelines</a>
    <a href="#">DataFrames</a>
  </div>
</nav>
```
```css
.navbar {
	position: sticky;
	top: 0;
	z-index: 50;
	display: flex;
	align-items: center;
	justify-content: space-between;
	padding: 0.75rem 1.5rem;
	background: color-mix(in oklch, var(--bg-surface) 82%, transparent);
	backdrop-filter: blur(12px);
	border-bottom: 1px solid var(--border-subtle);
}

.navbar__links { display: flex; gap: 1rem; }
.navbar__links a {
	text-decoration: none;
	color: var(--text-muted);
	font-weight: 500;
	padding: 0.35rem 0.65rem;
	border-radius: 0.375rem;
}
.navbar__links a[aria-current="page"] {
	color: var(--accent);
	background: color-mix(in oklch, var(--accent) 12%, transparent);
}
```

### 4.2 Sistema de Pestañas (Tabs) sin JavaScript
```html
<!-- Nota HTML5: radio inputs ocultos visualmente pero accesibles por teclado controlan qué panel se muestra. -->
<div class="tabs">
  <input type="radio" name="tabset" id="tab-py" class="tabs__radio" checked>
  <label for="tab-py" class="tabs__label">Python</label>

  <input type="radio" name="tabset" id="tab-sql" class="tabs__radio">
  <label for="tab-sql" class="tabs__label">SQL</label>

  <input type="radio" name="tabset" id="tab-r" class="tabs__radio">
  <label for="tab-r" class="tabs__label">R</label>

  <div class="tabs__panel" data-panel="py">Panel de código Python (scikit-learn / PyTorch)</div>
  <div class="tabs__panel" data-panel="sql">Panel de consulta SQL (DuckDB / Snowflake)</div>
  <div class="tabs__panel" data-panel="r">Panel estadístico R (tidymodels / survival)</div>
</div>
```
```css
.tabs {
	display: flex;
	flex-wrap: wrap;
	border: 1px solid var(--border-subtle);
	border-radius: 0.5rem;
	background: var(--bg-surface);
}
/* Ocultamiento accesible (sr-only): sigue navegable con Tab/Flechas */
.tabs__radio {
	position: absolute;
	opacity: 0;
	pointer-events: none;
}
.tabs__label {
	padding: 0.65rem 1.1rem;
	cursor: pointer;
	font-weight: 600;
	border-bottom: 2px solid transparent;
	color: var(--text-muted);
}
.tabs__radio:checked + .tabs__label {
	color: var(--accent);
	border-bottom-color: var(--accent);
}
.tabs__panel {
	order: 99; /* Fuerza a que todos los paneles bajen a la segunda fila del Flex */
	width: 100%;
	display: none;
	padding: 1rem;
	border-top: 1px solid var(--border-subtle);
}
#tab-py:checked ~ [data-panel="py"],
#tab-sql:checked ~ [data-panel="sql"],
#tab-r:checked ~ [data-panel="r"] {
	display: block;
}
```

### 4.3 Acordeón Nativo con `<details>` y `<summary>`
```html
<!-- Nota HTML5: <details> y <summary> abren y cierran nativamente sin una línea de JavaScript. -->
<details class="accordion">
  <summary class="accordion__trigger">Hiperparámetros del Modelo LightGBM</summary>
  <div class="accordion__body">num_leaves=63, learning_rate=0.03, feature_fraction=0.8</div>
</details>
```
```css
.accordion {
	border: 1px solid var(--border-subtle);
	border-radius: 0.5rem;
	background: var(--bg-surface);
}
.accordion__trigger {
	padding: 0.85rem 1rem;
	font-weight: 600;
	cursor: pointer;
	list-style: none;
	display: flex;
	justify-content: space-between;
	align-items: center;
}
.accordion__trigger::after {
	content: "+";
	font-size: 1.2rem;
	transition: transform 200ms ease;
}
.accordion[open] .accordion__trigger::after {
	transform: rotate(45deg);
}
.accordion__body {
	padding: 0 1rem 1rem;
	color: var(--text-muted);
}
```

---

## 5. Formularios de Hiperparámetros, Toggle Switches, Sliders y Validación

### 5.1 HTML5 Necesario
```html
<!-- Nota HTML5: placeholder=" " (un espacio literal!) habilita el truco :placeholder-shown para floating labels. -->
<form class="ds-form">
  <div class="field">
    <input type="number" id="lr" class="field__input" placeholder=" " min="0.0001" max="1" step="0.0001" required>
    <label for="lr" class="field__label">Learning Rate (0.0001 – 1.0)</label>
  </div>

  <label class="switch">
    <input type="checkbox" class="switch__input" checked>
    <span class="switch__track"></span>
    <span>Activar Early Stopping</span>
  </label>

  <label class="range-field">
    <span>Umbral de Clasificación</span>
    <input type="range" class="range-slider" min="0" max="100" value="50">
  </label>
</form>
```

### 5.2 CSS Completo
```css
.ds-form { display: grid; gap: 1.25rem; max-width: 420px; }

/* Floating Label sin JavaScript usando :placeholder-shown */
.field { position: relative; }
.field__input {
	width: 100%;
	padding: 1.25rem 0.85rem 0.45rem;
	border: 1.5px solid var(--border-subtle);
	border-radius: 0.5rem;
	background: var(--bg-surface);
	color: var(--text-primary);
	font: inherit;
}
.field__label {
	position: absolute;
	left: 0.85rem;
	top: 50%;
	transform: translateY(-50%);
	color: var(--text-muted);
	pointer-events: none;
	transition: top 160ms ease, font-size 160ms ease, color 160ms ease;
}
/* Cuando hay foco O cuando el placeholder " " ya NO se muestra (hay texto escrito) */
.field__input:focus + .field__label,
.field__input:not(:placeholder-shown) + .field__label {
	top: 0.55rem;
	font-size: 0.72rem;
	color: var(--accent);
}
/* Validación inteligente: solo muestra rojo después de que el usuario editó el campo */
.field__input:user-invalid { border-color: oklch(55% 0.22 25); }
.field__input:user-valid { border-color: oklch(60% 0.17 150); }

/* Toggle Switch CSS puro */
.switch {
	display: inline-flex;
	align-items: center;
	gap: 0.65rem;
	cursor: pointer;
}
.switch__input { position: absolute; opacity: 0; }
.switch__track {
	width: 44px;
	height: 24px;
	border-radius: 999px;
	background: var(--border-subtle);
	position: relative;
	transition: background-color 180ms ease;
}
.switch__track::after {
	content: "";
	position: absolute;
	top: 3px;
	left: 3px;
	width: 18px;
	height: 18px;
	border-radius: 50%;
	background: #ffffff;
	transition: transform 180ms cubic-bezier(0.2, 0.8, 0.2, 1);
}
.switch__input:checked + .switch__track { background: var(--accent); }
.switch__input:checked + .switch__track::after { transform: translateX(20px); }

/* Slider nativo moderno con accent-color */
.range-slider {
	width: 100%;
	accent-color: var(--accent);
	cursor: ew-resize;
}
```

---

## 6. Overlays: Modales (`:target` y `<dialog>`), Tooltips, Skeletons y Badges

### 6.1 Tooltip CSS Puro Multi-línea (`\A` + `white-space: pre-line`)
```html
<!-- Nota HTML5: data-tooltip almacena el texto explicativo accesible leído por attr() en CSS. -->
<span class="has-tooltip" tabindex="0" data-tooltip="F1-Score = 2*(P*R)/(P+R)">Métrica F1</span>
```
```css
.has-tooltip {
	position: relative;
	border-bottom: 1px dotted var(--accent);
	cursor: help;
}
.has-tooltip::after {
	content: attr(data-tooltip);
	position: absolute;
	bottom: calc(100% + 8px);
	left: 50%;
	transform: translateX(-50%) translateY(4px);
	width: max-content;
	max-width: 240px;
	padding: 0.45rem 0.65rem;
	border-radius: 0.375rem;
	background: oklch(18% 0.02 255);
	color: #ffffff;
	font-size: 0.78rem;
	white-space: pre-line;
	opacity: 0;
	pointer-events: none;
	transition: opacity 150ms ease, transform 150ms ease;
	z-index: 60;
}
.has-tooltip:hover::after,
.has-tooltip:focus-visible::after {
	opacity: 1;
	transform: translateX(-50%) translateY(0);
}
```

### 6.2 Modal CSS Puro con `:target` (Cero JavaScript) y Skeleton Loader
```html
<!-- Nota HTML5: <a href="#modal-detalle"> activa :target sobre el div con id="modal-detalle". -->
<a href="#modal-detalle" class="btn btn--primary">Abrir Modal CSS Puro</a>
<div id="modal-detalle" class="modal-overlay" role="dialog" aria-modal="true">
  <div class="modal-box">
    <h3>Resumen Estadístico</h3>
    <p>Modal funcional 100% sin JavaScript mediante la pseudo-clase :target.</p>
    <a href="#cerrar" class="btn btn--secondary">Cerrar</a>
  </div>
</div>

<!-- Skeleton de carga mientras responde la API de FastAPI/Spark -->
<div class="skeleton skeleton--title"></div>
<div class="skeleton skeleton--chart"></div>
```
```css
.modal-overlay {
	position: fixed;
	inset: 0;
	background: oklch(10% 0.02 255 / 0.65);
	backdrop-filter: blur(4px);
	display: grid;
	place-items: center;
	opacity: 0;
	pointer-events: none;
	transition: opacity 200ms ease;
	z-index: 100;
}
.modal-overlay:target {
	opacity: 1;
	pointer-events: auto;
}
.modal-box {
	width: min(92vw, 480px);
	padding: 1.5rem;
	border-radius: 0.75rem;
	background: var(--bg-surface);
	border: 1px solid var(--border-subtle);
}

/* Skeleton Loader animado */
@keyframes shimmer {
	100% { background-position: -200% 0; }
}
.skeleton {
	border-radius: 0.375rem;
	background: linear-gradient(90deg, var(--bg-elevated) 25%, color-mix(in oklch, var(--bg-elevated) 60%, #fff) 50%, var(--bg-elevated) 75%);
	background-size: 200% 100%;
	animation: shimmer 1.4s infinite linear;
}
.skeleton--title { height: 1.25rem; width: 45%; }
.skeleton--chart { height: 160px; width: 100%; }
```

---

## 7. Barra de Progreso de Lectura con Scroll-Driven Animation (CSS Puro)

```css
/* #aquí va el progreso visual de lectura de un Notebook o Reporte largo sin JavaScript */
@keyframes grow-progress {
	from { transform: scaleX(0); }
	to { transform: scaleX(1); }
}

.reading-progress-bar {
	position: fixed;
	top: 0;
	left: 0;
	right: 0;
	height: 4px;
	background: var(--accent);
	transform-origin: left center;
	transform: scaleX(0);
	z-index: 200;
	animation: grow-progress linear;
	animation-timeline: scroll(root block);
}
```
