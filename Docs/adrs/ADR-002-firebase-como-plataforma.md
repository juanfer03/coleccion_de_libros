# ADR-002 Firebase como plataforma

- Estado: Aprobado
- Fecha: 2026-04-08

## Contexto

Se requiere una plataforma integrada para autenticacion, datos, almacenamiento y despliegue con bajo costo operativo inicial.

## Opciones consideradas

1. Backend propio completo.
2. Otra plataforma BaaS.
3. Firebase completo.

## Decision

Adoptar Firestore + Authentication + Storage + Hosting.

## Consecuencias positivas

1. Integracion rapida para MVP.
2. Menor carga de infraestructura.

## Consecuencias negativas

1. Dependencia del ecosistema Firebase.

## Revision futura

Revisar costos y limites de servicio segun crecimiento de usuarios.

## Referencias

- Docs/tech_stack.md
- Docs/arquitectura_del_proyecto.md
- README.md
