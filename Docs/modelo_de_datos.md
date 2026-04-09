# Modelo de Datos

## 1. Objetivo

Definir la estructura de datos funcional del dominio antes de implementarla en Firestore.

## 2. Entidad Libro

Campos:

1. id: string
2. userId: string
3. titulo: string (recomendado obligatorio)
4. autor: string (recomendado obligatorio)
5. genero: string opcional
6. anio: number opcional
7. paginas: number opcional
8. portadaUrl: string opcional
9. estado: enum {POR_LEER, LEYENDO, LEIDO}
10. puntuacion: number opcional (1.0 a 5.0, paso 0.5)
11. createdAt: timestamp
12. updatedAt: timestamp

## 3. Entidad Usuario

1. uid: string
2. email: string
3. displayName: string opcional
4. provider: enum {password, google}

## 4. Reglas de validacion

1. `puntuacion` solo permitida cuando `estado = LEIDO`.
2. `puntuacion` debe cumplir rango y paso de 0.5.
3. `userId` obligatorio para aislar datos por propietario.

## 5. Estructura Firestore propuesta

- users/{uid}
- users/{uid}/books/{bookId}

## 6. Reglas de evolucion

1. Todo cambio de esquema debe reflejarse en ADR si impacta arquitectura.
2. Toda modificacion debe registrarse en README (resumen ejecutivo).

## EN Summary

Core entities are User and Book, with strict per-user isolation and conditional rating validation.
