# FTV - Configuración y Descargas

Repositorio de configuración remota y versiones compiladas (**APK**) de **FTV**, una aplicación liviana para ver canales en vivo en Android TV y Chromecast con Google TV.

## ¿Qué incluye?
* `canales.json`: Lista de canales actualizada de forma remota por categoría (`youtube`, `web`, `m3u8` y `facebook`).
* **Ticker de noticias**: Barra inferior con titulares RSS de Cooperativa (20 titulares sin duplicados, refresco cada 20 minutos y caché local).
* **Navegación por control remoto**: Menú lateral desplegable con D-Pad (`↑` `↓` para canales, `←` `→` para categorías, `OK` para sintonizar).
* **Resolución de enlaces Facebook Live**: Soporte para enlaces cortos (`/share/v/`, `/share/r/`, `fb.watch/`) y reproductor embebido.

## Descargas (APKs)

| Versión | Fecha | Archivo / Enlace | Cambios principales |
| :--- | :--- | :--- | :--- |
| **v1.10** | 2026-12-24 | [FTV-v1.10.apk](../../releases/latest) | Menú D-Pad, caché local, categoría Facebook Live y ticker RSS de Cooperativa (20 titulares). |

> **Nota de instalación:** En Android TV / Chromecast con Google TV, activa la opción de instalar aplicaciones desde fuentes desconocidas para tu explorador de archivos o usa **ADB** (`adb install -r FTV-v1.10.apk`).

## Uso de `canales.json`
La aplicación consume automáticamente este archivo desde GitHub Pages:
```text
[https://franconorambuena.github.io/ftv-config/canales.json](https://franconorambuena.github.io/ftv-config/canales.json)
