# ADR-001 Autenticacion multiusuario

- Estado: Aprobado
- Fecha: 2026-04-08

## Contexto

La aplicacion requiere bibliotecas aisladas por usuario y acceso controlado a datos.

## Opciones consideradas

1. Sin autenticacion.
2. Un solo proveedor de autenticacion.
3. Multiples proveedores (correo/contrasena y Google).

## Decision

Usar Firebase Authentication con correo/contrasena y Google.

## Consecuencias positivas

1. Mejor experiencia de acceso.
2. Base clara para aislamiento por usuario.

## Consecuencias negativas

1. Mayor complejidad inicial.

## Revision futura

Evaluar proveedores adicionales solo si hay necesidad real.

## Referencias

- Docs/tech_stack.md
- Docs/arquitectura_del_proyecto.md
- README.md
