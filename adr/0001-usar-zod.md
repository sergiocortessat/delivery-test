# ADR-0001: Usar zod para validar

## Contexto

El frontend recibe datos de formularios y hay que rechazar los inválidos antes
de llamar al backend.

## Decisión

Se usa `zod` para declarar los esquemas de validación en el cliente.

## Consecuencias

Los esquemas se comparten con los tipos de TypeScript. Cambiar un campo exige
actualizar el esquema y la guía de validación de datos.
