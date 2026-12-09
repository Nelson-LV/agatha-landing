# Landing AGATHA · HIVEND Solutions

Página estática publicada con GitHub Pages: `index.html` (HTML, CSS y JS en un solo archivo) + `assets/img/`. Sin build ni dependencias; `.nojekyll` debe quedarse.

## Estructura
- Contenido (equipo, documentos, sprints, capturas): solo en el bloque `CONTENIDO EDITABLE` al final de `index.html`. No dupliques datos en el marcado.
- Estilos: variables CSS en `:root` (`--navy`, `--blue`, `--teal`, etc.) con `light-dark()`. Reutiliza esas variables; no metas colores sueltos.
- Tipografía: Geist (texto) y JetBrains Mono (`.mono`), cargadas desde Google Fonts.
- Imágenes del sitio van en `assets/img/`. Fotos del equipo: `assets/img/equipo/`, cuadradas ~400×400 JPG.

## Identidad visual
- `Identidad visual/` tiene los logos y recursos de marca originales. Está en `.gitignore`: es referencia local, no se publica.
- Si la página necesita un logo, exporta una versión optimizada (PNG/SVG liviano) a `assets/img/` y enlaza esa copia, nunca el original.
- Usa la versión negativa del logo sobre fondos oscuros y la normal sobre claros.

## Diseño y movimiento
- Vista previa local: configuración `landing` en `.claude/launch.json` (http://localhost:5500). La intro sale en cada carga; con "reducir movimiento" se omite salvo que se fuerce con `?intro`.
- Para criterio visual de la landing usa `design-taste-frontend` (taste-skill); para diseñar, rediseñar o pulir UI, `impeccable` y `emil-design-eng`; para animaciones, `animate` y `review-animations`; para rendimiento de animaciones, `animation-performance` (en `.claude/skills/`).
- Anima solo `transform` y `opacity`, y respeta `prefers-reduced-motion`.
- La página va siempre en modo oscuro (`color-scheme:dark`). Revisa que funcione en móvil (≥ 360 px de ancho).

## Buenas prácticas
- Cambios pequeños y enfocados; no reformatees el archivo completo.
- Texto de la página en español.
- Antes de dar algo por terminado, abre `index.html` en el navegador y revisa la consola.
