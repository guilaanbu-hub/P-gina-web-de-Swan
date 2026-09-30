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

El destino ya está configurado como `origin`:
https://github.com/guilaanbu-hub/P-gina-web-de-Swan

Para subir la versión local, abre una terminal en esta carpeta y ejecuta:

```sh
git push -u origin main
```

GitHub puede solicitar iniciar sesión. Si el repositorio remoto contiene cambios, intégralos antes de subir; no uses una subida forzada.

## Publicar en Vercel

Importa el repositorio desde Vercel. Usa la raíz del repositorio como directorio del proyecto y selecciona «Other» como framework. El sitio es estático y no necesita comando de compilación. La configuración está en `vercel.json`.

Crear un repositorio Git local no publica automáticamente el código en GitHub ni la web en internet.

## Enlaces

- SoundCloud: https://soundcloud.com/polette-h
- Instagram: https://www.instagram.com/ambivalenttia/
- Contacto: h.alarconpolette@gmail.com

La configuración local de alojamiento y los archivos de entorno se excluyen mediante `.gitignore`. Las imágenes y el video sí forman parte del repositorio.
