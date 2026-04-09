# Roadmap y Fases

## Fase 1: Documentacion y maquetacion HTML/CSS

Objetivo: definir completamente el producto y validar experiencia visual sin integracion de framework/backend.

### Subfase 1.1 - Descubrimiento

1. Alcance final y reglas de negocio.
2. Casos de uso principales.
3. Base de decisiones iniciales (ADRs).

### Subfase 1.2 - Sistema de diseno

1. Guia visual base.
2. Componentes y estados definidos.
3. Criterios AA incorporados.

### Subfase 1.3 - Maquetacion

1. Galeria de libros (grid).
2. Formulario alta/edicion.
3. Filtros y buscador.
4. Interaccion visual de puntuacion.

### Subfase 1.4 - Validacion

1. Reglas de negocio verificadas en flujo visual.
2. Coherencia docs-maquetacion.
3. Cierre documental de fase.

## Fase 2: Integracion React + TypeScript

Objetivo: convertir la maquetacion en aplicacion funcional con tipado y estructura modular.

### Subfase 2.1 - Setup y estructura

1. Base del proyecto React + TS.
2. Tipos del dominio.
3. Modulos de app.

### Subfase 2.2 - Funcionalidad core

1. CRUD de libros.
2. Cambio de estado.
3. Puntuacion condicionada.
4. Busqueda y filtros.

### Subfase 2.3 - Calidad

1. Validaciones de formularios.
2. Manejo de errores.
3. Pruebas de logica critica.

## Fase 3: Integracion Firebase

Objetivo: persistencia real, autenticacion completa y despliegue en produccion.

### Subfase 3.1 - Firestore

1. Modelo persistente de libros por usuario.
2. Reglas base de acceso.

### Subfase 3.2 - Authentication

1. Correo/contrasena.
2. Google Sign-In.
3. Proteccion de rutas por sesion.

### Subfase 3.3 - Storage

1. Carga de portadas.
2. Vinculacion de portada con libro.

### Subfase 3.4 - Hosting y cierre

1. Despliegue en Firebase Hosting.
2. Verificacion final de seguridad y flujo completo.
3. Cierre documental final.

## EN Summary

Three learning phases: docs+markup, React+TypeScript integration, and Firebase production integration.
