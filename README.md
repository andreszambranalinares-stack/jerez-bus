# Jerez Bus

Aplicación web para consultar las líneas de autobús de Jerez de la Frontera, encontrar paradas cercanas y preparar trayectos.

Aplicación: https://jerez-bus-facil.andreszambranalinare.chatgpt.site

No requiere registro. Se puede usar desde el navegador o añadirla a la pantalla de inicio del móvil.

Los horarios son programados y no se corresponden con la posición del autobús por GPS. La aplicación consulta fuentes oficiales, pero no puede garantizar que un autobús llegue a la hora indicada.

## Funciones

| Función | Descripción |
| --- | --- |
| Líneas y paradas | Autobuses que pasan por una parada y sus horarios. |
| Cómo llegar | Origen y destino, con opciones de viaje y paradas de subida y bajada. |
| Ubicación | Paradas cercanas a partir de la ubicación del dispositivo, con permiso del usuario. |
| Fecha y hora | Preparación de viajes para otro momento. |
| Rutas favoritas | Trayectos guardados, accesibles desde la pantalla de Líneas. |
| Último tramo a pie | Parada desde la que caminar hasta el destino y recorrido en Google Maps. |
| Próxima salida | Tiempo restante hasta una salida según el horario publicado. |

Los favoritos se guardan en el navegador del dispositivo y no se sincronizan entre dispositivos.

## Instalación en iPhone

1. Abrir la aplicación en Safari.
2. Pulsar Compartir.
3. Elegir Añadir a la pantalla de inicio y confirmar.

Para usar la ubicación hay que permitir el acceso cuando el dispositivo lo solicite. La consulta de horarios y direcciones necesita conexión a internet.

## Origen de los datos

- Autobuses urbanos: horarios publicados por COMUJESA.
- Autobuses metropolitanos: Consorcio de Transportes Bahía de Cádiz.
- Direcciones: búsquedas con Photon sobre datos de OpenStreetMap.
- Recorrido a pie: enlace a Google Maps desde las coordenadas de la parada hasta el destino.

Si el servicio de horarios urbanos no responde y hay una consulta guardada, la aplicación la muestra con un aviso. Esa consulta puede estar desactualizada.

### Interpretación de los tiempos

- "Sale en X minutos" indica el tiempo hasta una salida programada, no la posición del autobús.
- Los minutos a pie son aproximados.
- No se calcula la duración total del viaje en autobús sin datos fiables.
- Las opciones de viaje no garantizan transbordos ni tienen en cuenta incidencias, desvíos o retrasos.

Es un proyecto independiente y no representa al Ayuntamiento, a COMUJESA ni al Consorcio. Para un viaje importante conviene contrastar el horario con el operador.

## Desarrollo

El código corresponde a la versión 16, publicada el 1 de octubre de 2026. La web enlazada puede incluir actualizaciones posteriores.

Requisitos: Node.js 22.13.0 o posterior y pnpm 11.25.0, según `package.json`.

```sh
pnpm install
pnpm dev
pnpm exec tsc --noEmit
pnpm build
```

Tecnologías: React, TypeScript, Vinext, Vite, Tailwind CSS y Cloudflare Workers.

| Carpeta | Contenido |
| --- | --- |
| `app/` | Pantallas y rutas. |
| `app/api/` | Consultas del servidor para horarios y direcciones. |
| `components/` | Componentes de la interfaz. |
| `lib/` | Lógica de trayectos, favoritos, horarios y datos de consulta. |
| `public/` | Iconos y recursos públicos. |

El repositorio no incluye dependencias instaladas, credenciales, archivos de compilación ni la configuración que vincula el proyecto con su alojamiento actual. Para desplegarlo en otro servicio hace falta un entorno compatible con las rutas del servidor, porque publicar solo archivos estáticos no cubre todas las funciones.

## Incidencias

Para informar de una parada incorrecta, una ruta absurda o un fallo, abre una issue e indica la línea y la parada afectadas, la fecha y la hora consultadas, lo que esperabas y lo que apareció. Si adjuntas una captura, oculta direcciones personales y tu ubicación exacta.

## Autor

Andrés Zambrana Linares.
