# SoundGrab

Descargador de audio de YouTube a **WAV** o **MP3** con reproductor propio, para **Windows** y **Android**.

- Descarga vídeos sueltos o playlists enteras (WAV sin pérdidas o MP3 hasta 320 kbps)
- Biblioteca con portadas y **listas de reproducción** (pasa canciones de una lista a otra)
- **Reproductor**: aleatorio, repetir, mini‑reproductor y teclas multimedia
- **Letra sincronizada** que avanza con la canción (LRCLIB)
- Búsqueda de **tablaturas de guitarra** (Songsterr, Ultimate Guitar)
- Guarda las canciones en **Google Drive**

## Descargas

Pulsa el archivo y luego el botón de descarga (↓) arriba a la derecha:

| Archivo | Para |
|---|---|
| [SoundGrab-Setup-1.2.2.exe](descargas/SoundGrab-Setup-1.2.2.exe) | Instalador para Windows 10/11 (64 bits). Incluye el manual. |
| [SoundGrab-Manual-1.2.2.pdf](descargas/SoundGrab-Manual-1.2.2.pdf) | Manual de uso con capturas |
| [SoundGrab-1.2.0.apk](descargas/SoundGrab-1.2.0.apk) | Android |

Enlace directo al instalador: https://github.com/nativedu2/SoundGrab/raw/main/descargas/SoundGrab-Setup-1.2.2.exe

### Instalar en Windows

1. Descarga y abre `SoundGrab-Setup-1.2.2.exe`.
2. Si Windows muestra «Windows protegió su PC», pulsa **Más información** › **Ejecutar de todas formas** (el programa no está firmado con un certificado de pago).
3. Sigue el asistente. No necesita permisos de administrador.

La primera vez descarga sus componentes (yt-dlp, ffmpeg y deno, unos 200 MB).

### Instalar en Android

Descarga el APK en el móvil, ábrelo y permite instalar aplicaciones de origen desconocido si te lo pide.

## Manual

[descargas/SoundGrab-Manual-1.2.2.pdf](descargas/SoundGrab-Manual-1.2.2.pdf)

## Aviso

Pensado para uso personal. Descarga solo contenido que tengas derecho a guardar.

## Licencias de terceros

raylib (zlib), cJSON (MIT), Inter (SIL OFL 1.1), yt-dlp (Unlicense), FFmpeg (GPL), Deno (MIT), NewPipeExtractor (GPL‑3.0), Media3/ExoPlayer (Apache 2.0). yt-dlp, FFmpeg y Deno no se incluyen: la app de Windows los descarga en el primer uso.
