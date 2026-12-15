# Delivery Rag Test

Repositorio de prueba para `/setup-docs-rag`. No es un proyecto real: mezcla un
frontend de Node y un backend de Python para comprobar cómo `docs-rag` inventaría
sus dependencias, sus runtimes y la documentación del propio proyecto.

## Qué hay

- `frontend/`: una app de Node con `zod` para validar datos de entrada.
- `backend/`: una API de Python con Flask que expone los endpoints.
- `docs/`: la documentación del proyecto, en Markdown.

## Instalación

Clona el repositorio y arranca las dos partes:

```bash
cd frontend && npm install
cd ../backend && python -m venv .venv && source .venv/bin/activate && pip install -r requirements.txt
```

## Uso

Arranca el backend en el puerto 5000 y el frontend en desarrollo con su
servidor de Node. La API valida las peticiones con `zod` antes de enviarlas al
backend, y el backend responde en JSON.

## Estructura

La documentación de detalle está en `docs/`: la guía de uso con la validación de
datos y los ejemplos de configuración.
