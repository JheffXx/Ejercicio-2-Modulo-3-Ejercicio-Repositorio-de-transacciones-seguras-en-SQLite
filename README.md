# Repositorio de Transacciones Seguras en SQLite (ACID)

Este repositorio implementa un sistema de control de transacciones en SQLite mediante Python (`sqlite3` y `pandas`) en Google Colab, demostrando cómo proteger la integridad de los datos en entornos productivos frente a errores humanos y fallos lógicos.

## Estructura de la Base de Datos (`practica_dml.db`)
- **`productos`:** Almacena `id`, `nombre` y `stock` (con restricción `NOT NULL`).
- **`ventas_log`:** Tabla de auditoría que registra `id_log`, `id_producto`, `cantidad_reducida`, `fecha_evento` y `detalle`.

## Escenarios Implementados (`transacciones_sqlite.ipynb`)
1. **Caso 1 — Transacción Exitosa (`COMMIT`):** Reduce el stock de un producto y registra el evento en `ventas_log` dentro de un bloque `BEGIN ... COMMIT`, protegiendo la **Atomicidad, Consistencia y Durabilidad**.
2. **Caso 2 — El Botón de Pánico (`ROLLBACK`):** Simula un `DELETE` accidental sin cláusula `WHERE` dentro de una transacción y revierte el daño mediante `ROLLBACK`, validando la recuperación con `SELECT` antes y después.
3. **Caso 3 — Atomicidad ante Fallos Lógicos:** Simula una transferencia de stock entre dos almacenes donde el primer `UPDATE` es válido y el segundo fuerza un `IntegrityError` (`stock = NULL`). El bloque `except` ejecuta un `ROLLBACK` automático que deshace el primer paso, garantizando la **Atomicidad** (*todo o nada*).

## Ejecución
Abrir el notebook en Google Colab y seleccionar `Entorno de ejecución > Reiniciar y ejecutar todo`. La conexión utiliza `isolation_level=None` para ejecutar transacciones explícitas de SQLite sin interferencia del driver.
