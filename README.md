# Discord Bot Studio — página de descarga Android

Página estática para desplegar en Vercel. Al abrirla intenta iniciar la descarga del APK; si el navegador bloquea la descarga automática, queda el botón **Descargar APK**.

## APK publicado

El APK `discord-bot-studio-1.0.2.apk` está adjunto como activo de la versión `v1.0.2` en GitHub Releases. El botón de la página usa el enlace directo de descarga de ese activo. Se mantiene fuera del código fuente para evitar el límite de tamaño de archivos de la API de GitHub.

## Desplegar en Vercel

1. Importa este repositorio desde GitHub en Vercel.
2. Despliega como sitio estático: sin comando de build ni directorio de salida personalizado.
3. Al terminar, la raíz del dominio de Vercel mostrará la página de descarga.

## Archivos

- `index.html`: página de descarga con intento de descarga automática.
- `vercel.json`: configuración básica del sitio.
