# Ejemplos

Casos concretos de uso de `delivery-rag-test`.

## Validar un correo electrónico

```ts
const UserSchema = z.object({
  name: z.string().min(1).max(80),
  email: z.string().email(),
  age: z.number().int().min(0).max(120),
});
```

`z.string().email()` rechaza `usuario@` y acepta `usuario@ejemplo.com`. El
mensaje de error nombra el campo `email`.

## Cambiar el puerto del backend

```bash
PORT=5001 LOG_LEVEL=debug python app.py
```

Con `PORT=5001` la API escucha en el 5001 y el frontend hay que apuntarlo con
`NEXT_PUBLIC_API_URL=http://localhost:5001/api`.

## Registro de errores

Con `LOG_LEVEL=debug`, cada petición rechazada por la validación deja una línea
en el registro del backend con el campo que falló y el motivo. Con `info`, solo
se registran los errores del servidor.

Commit con el RAG sin proyecto.
