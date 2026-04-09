# Alcance del Proyecto

## 1. Vision

Construir una aplicacion web de biblioteca personal para registrar, organizar y evaluar libros por usuario autenticado.

## 2. Problema

Las lecturas suelen estar dispersas y sin seguimiento estructurado. Se necesita una app simple, visual y ordenada para gestionar el progreso de lectura.

## 3. Objetivos

1. Centralizar biblioteca por usuario.
2. Gestionar estados de lectura de forma clara.
3. Permitir puntuacion coherente con el avance.
4. Mantener trazabilidad documental continua (DDD).

## 4. No objetivos del MVP

1. Estadisticas avanzadas.
2. Modo offline robusto.
3. Fechas de inicio/fin de lectura.
4. Funciones sociales.

## 5. Publico objetivo

Lectores que desean organizar su biblioteca personal y su progreso de lectura.

## 6. Funcionalidades MVP

1. Registro e inicio de sesion (correo/contrasena y Google).
2. Crear, editar y eliminar libros.
3. Estados: Por leer, Leyendo, Leido.
4. Puntuacion de 1.0 a 5.0 con incrementos de 0.5.
5. Puntuacion solo cuando estado = Leido.
6. Galeria tipo grid.
7. Busqueda por titulo/autor.
8. Filtros por estado y puntuacion.
9. Importacion y exportacion.
10. Portadas con Firebase Storage.

## 7. Campos del libro (decision actual)

- Decision del usuario: campos opcionales.
- Regla operativa recomendada para calidad de catalogo: hacer obligatorios `titulo` y `autor`; el resto opcional.
- Estado por defecto sugerido: `Por leer`.

## 8. Riesgos y mitigacion

1. Alcance creciente sin control.
   - Mitigacion: ADR y control por fases.
2. Diferencias entre docs y codigo.
   - Mitigacion: checklist DDD obligatorio.
3. Complejidad Firebase temprana.
   - Mitigacion: integracion por subfases.

## 9. Criterios de exito

1. Flujo de autenticacion y biblioteca funcionando.
2. Reglas de negocio implementadas sin contradicciones.
3. README y Docs actualizados en cada entrega.
4. Despliegue final en Firebase Hosting.

## EN Summary

A multi-user personal library app with clear reading states, controlled rating rules, and documentation-first execution.
