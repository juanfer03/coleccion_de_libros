# ADR-003 Regla de puntuacion condicionada

- Estado: Aprobado
- Fecha: 2026-04-08

## Contexto

Se requiere consistencia entre avance de lectura y valoracion de libros.

## Opciones consideradas

1. Permitir puntuar en cualquier estado.
2. Permitir puntuar solo cuando estado = Leido.

## Decision

La puntuacion solo se habilita cuando el libro esta en estado Leido.

## Consecuencias positivas

1. Datos de valoracion mas confiables.
2. Regla de negocio clara para UI y backend.

## Consecuencias negativas

1. Menor flexibilidad para usuarios que valoran antes de terminar.

## Revision futura

Considerar puntuacion provisional en fases posteriores si se justifica.

## Referencias

- Docs/casos_de_uso_y_reglas.md
- Docs/arquitectura_del_proyecto.md
- README.md
