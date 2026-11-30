# ReelsBlocker · reglas

Reglas de selectores que usan las apps **ReelsBlocker** (Android e iPhone) para reconocer las pantallas de Instagram.
Las apps descargan estos archivos para adaptarse cuando Instagram cambia su interfaz, sin esperar a una versión nueva.

| Archivo | Lo usa |
|---|---|
| [`rules/instagram-android.json`](rules/instagram-android.json) | App Android (servicio de accesibilidad) |
| [`rules/instagram-web.json`](rules/instagram-web.json) | App de iPhone (navegador interno) y extensión de Safari |

- **Solo datos**: identificadores de vistas, selectores CSS, rutas, tiempos e interruptores de funciones. No hay
  código ejecutable ni datos de ningún usuario.
- Las apps **validan** cada archivo antes de usarlo (formato, revisión, tamaño y versión mínima de la app). Si no es
  válido o no se puede descargar, siguen usando la copia que traen incluida.
- Este repositorio se **genera automáticamente** desde el proyecto principal: los cambios hechos aquí a mano se
  sobrescriben en la siguiente publicación.

ReelsBlocker no está afiliada, asociada ni respaldada por Instagram ni por Meta Platforms, Inc.

---

## English

Selector rules used by the **ReelsBlocker** apps (Android and iPhone) to recognise Instagram's screens. The apps
download these files so they can adapt when Instagram changes its interface, without waiting for an app update.

- **Data only** (JSON): view ids, CSS selectors, routes, timings and feature switches. No executable code and no user
  data.
- The apps **validate** every file before using it (format, revision, size and minimum app version) and fall back to
  their bundled copy when a file is invalid or unreachable.
- This repository is **generated** from the main project: manual edits made here are overwritten by the next
  publication.

ReelsBlocker is not affiliated with, associated with or endorsed by Instagram or Meta Platforms, Inc.
