# Arquitectura del Proyecto

## 1. Objetivo

Definir una arquitectura modular, mantenible y orientada a reglas de negocio para una biblioteca personal multiusuario.

## 2. Vista general

- Frontend: React + TypeScript + CSS
- Servicios: Firebase (Authentication, Firestore, Storage, Hosting)

## 3. Modulos funcionales

1. Autenticacion
   - Registro e inicio de sesion (correo/contrasena y Google)
   - Cierre de sesion
2. Biblioteca
   - Galeria en grid
   - Busqueda y filtros
3. Libros
   - Crear, editar, eliminar
   - Cambio de estado
   - Puntuacion
4. Importacion/exportacion
   - Carga y descarga de biblioteca
5. Portadas
   - Subida y recuperacion desde Storage

## 4. Reglas de dominio

1. Cada usuario ve solo su biblioteca.
2. Estados validos: Por leer, Leyendo, Leido.
3. Puntuacion solo si estado = Leido.
4. Escala de puntuacion: 1.0 a 5.0, paso 0.5.

## 5. Modelo conceptual

Entidad `Libro`:

- id
- userId
- titulo
- autor
- genero (opcional)
- anio (opcional)
- paginas (opcional)
- portadaUrl (opcional)
- estado
- puntuacion (opcional)
- createdAt
- updatedAt

Entidad `Usuario`:

- uid
- email
- displayName (opcional)
- provider

## 6. Seguridad

1. Firestore con reglas por `userId`.
2. Storage por rutas de usuario.
3. No lectura/escritura cruzada entre usuarios.

## 7. Manejo de errores

1. Validaciones de formulario.
2. Errores de red/servicio.
3. Errores de permisos.
4. Mensajes de error accionables para usuario.

## 8. Trazabilidad

Toda decision estructural se registra en `Docs/adrs` y se resume en `README.md`.

## EN Summary

A modular architecture with strict user isolation, business-rule validation, and Firebase integration.
