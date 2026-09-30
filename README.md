# Swan — sitio web

Web del proyecto musical Swan, antes conocido como Polette. Incluye enlaces a SoundCloud e Instagram, una sesión en video, una presentación breve de Impermanencia y contacto directo.

## Ver y editar

Abre `index.html` en un navegador. No requiere instalación, compilación ni carpeta `src`.

| Archivo | Contenido |
| --- | --- |
| `index.html` | Textos, enlaces y secciones |
| `styles.css` | Diseño y adaptación a móviles |
| `script.js` | Menú y navegación |
| `assets/` | Imágenes y video originales |
| `vercel.json` | Configuración de despliegue estático |

## Subir a GitHub

El repositorio local usa la rama `main`.

1. Crea un repositorio vacío llamado `swan-web` en tu cuenta de GitHub. No añadas README, licencia ni `.gitignore` desde GitHub: estos archivos ya están aquí.
2. Desde esta carpeta, sustituye `TU_USUARIO` por tu usuario real y ejecuta:

```sh
git remote add origin https://github.com/TU_USUARIO/swan-web.git
git push -u origin main
```

Si prefieres una interfaz gráfica, añade esta carpeta como repositorio local en GitHub Desktop y utiliza «Publish repository».

## Publicar en Vercel

Importa el repositorio desde Vercel. Usa la raíz del repositorio como directorio del proyecto y selecciona «Other» como framework. El sitio es estático y no necesita comando de compilación. La configuración está en `vercel.json`.

Crear un repositorio Git local no publica automáticamente el código en GitHub ni la web en internet.

## Enlaces

- SoundCloud: https://soundcloud.com/polette-h
- Instagram: https://www.instagram.com/ambivalenttia/
- Contacto: h.alarconpolette@gmail.com

La configuración local de alojamiento y los archivos de entorno se excluyen mediante `.gitignore`. Las imágenes y el video sí forman parte del repositorio.
