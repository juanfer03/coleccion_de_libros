# Coleccion de Libros

Aplicacion web para gestionar libros por usuario: por leer, leyendo y leido, con puntuacion en estrellas.

## Estado del proyecto

- Metodologia: Document Driven Development (DDD)
- Fase actual: Fase 1 - Documentacion y maquetacion HTML/CSS
- Stack objetivo: React + TypeScript + Firebase + CSS

## Decisiones recientes (resumen ejecutivo)

- 2026-04-08: Proyecto multiusuario; cada usuario ve solo su biblioteca.
  - Impacto: requiere autenticacion y aislamiento de datos por usuario.
  - Fuente: Docs/arquitectura_del_proyecto.md
- 2026-04-08: Login con correo/contrasena y Google.
  - Impacto: define flujo de sesion y proveedores de acceso.
  - Fuente: Docs/tech_stack.md
- 2026-04-08: Firebase incluye Firestore, Authentication, Storage y Hosting.
  - Impacto: cubre persistencia, login, imagenes y despliegue final.
  - Fuente: Docs/tech_stack.md
- 2026-04-08: La puntuacion solo se habilita si el estado del libro es Leido.
  - Impacto: regla de negocio y validacion de UI.
  - Fuente: Docs/casos_de_uso_y_reglas.md
- 2026-04-08: Objetivo de accesibilidad WCAG 2.2 AA.
  - Impacto: condiciona decisiones de diseno y pruebas.
  - Fuente: Docs/sistema_de_diseno.md

## Regla obligatoria DDD

Ninguna tarea se considera terminada si no cumple lo siguiente:

1. Actualizar el documento detallado en Docs.
2. Actualizar este README.md con resumen breve, fecha e impacto.
3. Registrar ADR en Docs/adrs cuando la decision sea estructural.
4. Verificar referencias cruzadas entre README y documento fuente.

## Checklist de cierre por tarea

1. Documento de detalle actualizado.
2. README actualizado.
3. ADR creado/actualizado cuando aplique.
4. Coherencia entre alcance, arquitectura, diseno y stack validada.

## Mapa rapido de documentacion

- Indice general: Docs/indice_documentacion.md
- Alcance: Docs/alcance_del_proyecto.md
- Diseno: Docs/sistema_de_diseno.md
- Stack: Docs/tech_stack.md
- Arquitectura: Docs/arquitectura_del_proyecto.md
- Fases: Docs/roadmap_y_fases.md
- Modelo de datos: Docs/modelo_de_datos.md
- Reglas de negocio: Docs/casos_de_uso_y_reglas.md
- Plan de pruebas: Docs/plan_de_pruebas.md
- Protocolo README: Docs/protocolo_actualizacion_readme.md
- Changelog documental: Docs/changelog_documental.md
- ADRs: Docs/adrs/README.md
