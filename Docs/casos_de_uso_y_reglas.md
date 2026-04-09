# Casos de Uso y Reglas de Negocio

## 1. Crear libro

- Actor: usuario autenticado.
- Resultado: libro agregado a su biblioteca.
- Validaciones:
  - Decision actual: campos opcionales.
  - Recomendacion operativa: `titulo` y `autor` obligatorios para evitar registros vacios.

## 2. Editar libro

- Actor: usuario propietario del libro.
- Resultado: datos actualizados.
- Restriccion: solo puede editar sus propios libros.

## 3. Eliminar libro

- Actor: usuario propietario del libro.
- Resultado: libro eliminado de su biblioteca.
- Restriccion: confirmacion previa recomendada en UI.

## 4. Cambiar estado

- Estados permitidos: Por leer, Leyendo, Leido.
- Resultado: actualizacion de estado y persistencia.

## 5. Puntuar libro

- Escala: 1.0 a 5.0 con incrementos de 0.5.
- Regla obligatoria: solo habilitado cuando estado = Leido.

## 6. Buscar y filtrar

- Busqueda: por titulo y autor.
- Filtros: por estado y por puntuacion.

## 7. Importar/Exportar biblioteca

- Importar: carga de libros desde formato definido (pendiente de especificar CSV/JSON).
- Exportar: descarga de biblioteca del usuario.
- Restriccion: solo opera sobre datos del usuario autenticado.

## 8. Seguridad y sesion

- Login requerido para operar.
- Cada usuario ve solo su biblioteca.
- No se permite acceso cruzado a datos.

## EN Summary

Core use cases include CRUD, reading status transitions, conditional rating, search/filtering, and import/export under strict per-user data isolation.
