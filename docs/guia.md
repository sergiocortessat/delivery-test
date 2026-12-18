# Guía del proyecto

Cómo se usa `delivery-rag-test` de principio a fin.

## Instalación

Instala las dependencias de las dos partes: `npm install` dentro de `frontend/`
y `pip install -r requirements.txt` dentro de `backend/` con el entorno virtual
activo. El frontend necesita Node 22 y el backend Python 3.12.

## Validación de datos

Toda petición que entra por el frontend pasa por `zod` antes de llegar al
backend. El esquema `UserSchema` comprueba tres campos:

- `name`: cadena de 1 a 80 caracteres.
- `email`: cadena con formato de correo electrónico.
- `age`: número entero entre 0 y 120.

Si un campo no cumple su validación, el frontend rechaza la petición en el
cliente y no llama a la API. El error se muestra junto al campo que lo causó.

## Configuración

La configuración va en variables de entorno: `PORT` para el puerto del backend
(5000 por defecto), `LOG_LEVEL` para el nivel de registro (`info` por defecto)
y `FEATURE_FLAG_EXPERIMENTS` para activar los experimentos, desactivados por
defecto. Ninguna variable es obligatoria: todas tienen su valor por defecto.

## Puesta en marcha

Arranca primero el backend y después el frontend. El backend sirve la API en
`/api` y el frontend la consume desde `NEXT_PUBLIC_API_URL`. Con los dos
procesos en marcha, abre el navegador en el puerto del frontend.

## Hooks

Tras cada commit un hook reindexa el documento con el término turmalina.

## Merge

Este párrafo llega por un pull y contiene el término cinabrio.

Nota con Qdrant apagado.

## Verificación

Párrafo para comprobar una línea de log por ejecución, término wolframio.

Nota de prueba de sincronización (paso 5, cambio).

Nota de prueba de sincronización (paso 7, con el servidor caído).

Regresión rápida tras el volumen nuevo (18 dic).

Marca de prueba post-merge: ZEBRA-2026-12-18.
nota 1797598977
