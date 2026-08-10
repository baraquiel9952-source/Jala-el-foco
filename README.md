# Jala el Foco

## Deploy en Render (via GitHub)

### Opcion A: Blueprint automatico (recomendado)
1. Sube todo el contenido de esta carpeta a un repo de GitHub (incluye `render.yaml` en la raiz).
2. En render.com, click "New" -> "Blueprint".
3. Conecta el repo. Render detecta `render.yaml` solo y configura todo.
4. Deploy. Te da una URL tipo `jala-el-foco.onrender.com`.

### Opcion B: Manual (sin blueprint)
1. Sube el repo a GitHub.
2. En render.com, "New" -> "Static Site".
3. Conecta el repo.
4. Build Command: deja `true` (no hay build).
5. Publish Directory: `.` (raiz).
6. Deploy.

## Archivos
- `index.html` - el juego completo (todo el HTML/CSS/JS en un solo archivo)
- `render.yaml` - configuracion de deploy para Render (blueprint)
- `manifest.json` + `sw.js` - hacen que sea instalable como PWA y funcione offline
- `icon-*.png` - iconos de la app (192, 512, maskable, apple-touch, favicon)
- `preview.png` - imagen que se muestra al compartir el link en redes/WhatsApp

## Notas
- Sitio 100% estatico, sin backend, sin build step real.
- El plan Free de Render "duerme" el sitio tras inactividad y tarda unos segundos en despertar en la primera visita del dia.
