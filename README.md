# vanilla_alpha

Componente web (`<vanilla-alpha>`) para reproducir vídeo con transparencia (canal alfa) en el navegador. El vídeo se usa como un MP4 normal en el que el color y el alfa van "empaquetados" en el mismo fotograma, y un shader WebGL los combina al dibujar en un `<canvas>`.

## Cómo funciona

- El vídeo MP4 apila el color en la mitad superior y el alfa (en escala de grises) en la mitad inferior.
- El componente reproduce el vídeo en un elemento `<video>` oculto, copia cada fotograma a una textura WebGL y, en el fragment shader, toma el color de la mitad superior y el alfa de la inferior.
- Está hecho con [Lit](https://lit.dev/) (`src/vanilla-alpha.js`) y se compila con [Vite](https://vite.dev/).

## Uso

```html
<script type="module" src="/src/vanilla-alpha.js"></script>

<vanilla-alpha src="./orb_VP9_packed.mp4" autoplay loop muted playsinline></vanilla-alpha>
```

El elemento mide 640x360 px por defecto; se puede cambiar su tamaño con CSS.

### Atributos

`src`, `autoplay`, `loop`, `muted`, `playsinline`.

### Métodos

`play()`, `pause()`, `stop()`, `seek(segundos)`, `setSrc(url)`.

### Propiedades de solo lectura

`currentTime`, `duration`, `paused`, `ended`.

### Eventos

| Evento | Cuándo |
|---|---|
| `va-ready` | WebGL inicializado |
| `va-source-loaded` | Metadatos cargados (`detail`: `duration`, `videoWidth`, `videoHeight`) |
| `va-firstframe` | Primer fotograma dibujado |
| `va-playing`, `va-paused`, `va-ended` | Cambios de estado de reproducción |
| `va-time` | Avance de la reproducción (`detail`: `currentTime`, `duration`, `progress`) |
| `va-error` | Error de vídeo (`detail`: `code`, `message`) |

## Preparar un vídeo con alfa

El script `misc_folder/pack-alpha.ps1` (PowerShell, requiere `ffmpeg` en el PATH) convierte un WebM VP9 con alfa en un MP4 empaquetado y genera imágenes de previsualización:

```powershell
./misc_folder/pack-alpha.ps1 ruta/al/video.webm
```

La salida es `<nombre>_packed.mp4` (H.264, `yuv420p`, 25 fps).

## Estructura

```
src/vanilla-alpha.js   Componente <vanilla-alpha>
src/index.css          Estilos de la página de ejemplo
index.html             Página de demostración con cuatro vídeos superpuestos
public/                Vídeos MP4 empaquetados de ejemplo
misc_folder/           Vídeos originales, previsualizaciones y script de empaquetado
vite.config.js         Configuración de Vite (base: /vanilla_alpha/)
```

## Desarrollo y compilación

Requiere Node.js (el flujo de GitHub Actions usa Node 20).

```sh
npm install
npm run dev       # servidor de desarrollo
npm run build     # genera dist/
npm run preview   # sirve dist/ localmente
```

## Publicación

El flujo `.github/workflows/static.yml` compila el proyecto y lo publica en GitHub Pages con cada push a `main` (también se puede lanzar a mano).
