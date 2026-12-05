# Discord Bot Studio — página de descarga Android

Repositorio estático para desplegar en Vercel. La página intenta iniciar la descarga del APK al abrirse y siempre muestra un botón alternativo. Algunos navegadores bloquean las descargas automáticas; en ese caso el visitante toca **Descargar APK**.

## Añadir el APK

Copia el archivo APK final en `public/` y nómbralo exactamente:

`discord-bot-studio.apk`

La ruta pública resultante será `/discord-bot-studio.apk`. No se incluye un APK porque todavía no se proporcionó el archivo ni el proyecto Android para compilarlo.

## Desplegar en Vercel

1. Sube este repositorio a GitHub.
2. En Vercel, importa el repositorio.
3. Déjalo como sitio estático (sin comando de build ni directorio de salida personalizado).
4. Despliega. La URL raíz mostrará la página de descarga.

## Estructura

- `index.html`: página de descarga con intento de descarga automática.
- `vercel.json`: sirve el APK como archivo descargable.
- `public/`: aquí va el APK final.
