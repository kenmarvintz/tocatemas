# Tocatemas

Reproductor personal con interfaz de tocadiscos. Buscas cualquier artista y la canción suena en el reproductor oficial de YouTube mientras el disco gira y el brazo avanza.

**Abrir:** https://kenmarvintz.github.io/tocatemas/

## Cómo funciona

- La búsqueda usa la YouTube Data API v3 con una clave gratuita.
- La reproducción usa el reproductor oficial de YouTube (IFrame Player API), que se mantiene visible como pide YouTube.
- La clave se pega en el ícono de la llave y se guarda solo en el navegador. No está en este repositorio.
- Cola, favoritos, aleatorio y repetir se guardan en el navegador.

## Crear la clave

1. Entra a https://console.cloud.google.com/ y crea un proyecto.
2. En "APIs y servicios", activa **YouTube Data API v3**.
3. En "Credenciales", crea una **clave de API**.
4. Restríngela a sitios web `https://kenmarvintz.github.io/*` y a la API YouTube Data API v3.
5. Pégala en Tocatemas con el ícono de la llave.
