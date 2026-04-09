# Plan de Pruebas

## 1. Objetivo

Asegurar que reglas de negocio, usabilidad y accesibilidad se cumplan por fase.

## 2. Estrategia por fase

### Fase 1 (HTML/CSS)

1. Pruebas manuales de flujo visual.
2. Revision de consistencia docs-maquetacion.
3. Checklist de accesibilidad basica (focus, contraste, labels).

### Fase 2 (React + TypeScript)

1. Pruebas unitarias de logica critica:
   - validacion de estado/puntuacion
   - filtros
   - busqueda
2. Pruebas de componentes clave:
   - formulario libro
   - tarjeta libro
   - rating

### Fase 3 (Firebase)

1. Pruebas de integracion:
   - autenticacion
   - CRUD en Firestore
   - upload en Storage
2. Pruebas de seguridad:
   - aislamiento por usuario
   - bloqueo de accesos cruzados
3. Pruebas end-to-end de flujo principal.

## 3. Casos criticos obligatorios

1. No permitir puntuar si estado != Leido.
2. Permitir puntuar en pasos de 0.5.
3. Asegurar que un usuario no vea libros de otro.
4. Importar/exportar sin romper estructura.

## 4. Criterios de salida por fase

1. Criterios funcionales cumplidos.
2. No errores bloqueantes abiertos.
3. Documentacion actualizada (Docs + README + ADR cuando aplique).

## EN Summary

Testing is phase-based: visual/manual first, then unit/component tests, then Firebase integration/security and E2E.
