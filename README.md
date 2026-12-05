# Landing page del equipo AGATHA (HIVEND Solutions)

Página estática: `index.html` + `assets/img/`. No necesita compilación.

## Editar contenido
Todo lo que cambia está al final de `index.html`, en el bloque `CONTENIDO EDITABLE`:
- `equipo`: nombre, iniciales, rol, área, documentos y `foto`.
  Para poner una foto, guárdela en `assets/img/equipo/` (cuadrada, ~400×400 px, JPG) y escriba la ruta,
  por ejemplo `foto:'assets/img/equipo/nelson.jpg'`. Si `foto` está vacío se muestran las iniciales.
- `documentos`: entregables 04–09. Al llenar `url` aparece el botón "Abrir"; vacío muestra "En elaboración".
- `sprints`: el estado (Completado / En curso / Pendiente) se calcula solo con la fecha de hoy.
- `capturas`: para cambiar una captura, reemplace el archivo en `assets/img/` o cambie la ruta.

## Publicar en GitHub Pages
1. Suba `index.html` y la carpeta `assets/` a la raíz de un repositorio (o a `/docs`).
2. Settings → Pages → Deploy from a branch → rama `main`, carpeta `/` (o `/docs`).
3. La página queda en `https://<usuario>.github.io/<repositorio>/`.
