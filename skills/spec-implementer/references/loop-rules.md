# Reglas del bucle

## Límites

| Límite | Valor | Al alcanzarlo |
|---|---|---|
| Intentos por tarea | 3 | Detener y preguntar al usuario |

Si el usuario concede más intentos, el contador de la tarea se reinicia. Anótalo en `progress.md`.

No hay límite total: el gasto ya está acotado por los intentos de cada tarea y por la detección de atasco.

## Detección de atasco

Hay atasco si se da cualquiera de estas condiciones:
- **El mismo fallo dos veces seguidas** en la misma tarea: el mismo test falla con el mismo mensaje de error o la misma aserción, o el mismo comando da la misma salida incorrecta.
- **Oscilación**: un intento arregla algo y rompe otra cosa que ya pasaba, y el siguiente intento deshace ese cambio.
- **El coder declara un bloqueo**: devuelve `BLOQUEADO`, por ejemplo por una contradicción en la spec, una dependencia externa no disponible o un permiso denegado.

Cuando hay atasco no se gasta otro intento: hay que detenerse y preguntar.

## Formato de los informes

Los subagentes terminan siempre con un bloque como este, sin texto adicional después:

### spec-coder
```
RESULTADO: OK | BLOQUEADO
TAREA: <ID>
ARCHIVOS: <todos los archivos creados o modificados: código, tests, configuración, dependencias>
CA CUBIERTOS: CA-01, CA-02, … | ninguno
NOTAS: <máx. 3 líneas; si es BLOQUEADO, el motivo; en tareas `manual`, cómo comprobarla>
```

### spec-verifier (modo `tarea`)
```
MODO: tarea
TAREA: <ID>
SUITE: ejecuta | no ejecuta (<motivo>) | no hay suite
TESTS DE LA TAREA: CA-01 ✅ | CA-02 ❌ <causa en una línea> | T-03 unitario ✅ | …
COMANDO: <solo en tareas `comando`: ✅ | ❌ salida obtenida frente a la esperada>
MANUAL: <solo en tareas `manual`: pendiente de comprobación (<qué comprobar>)>
REGRESIONES: <tests que fallan y no son de la tarea en curso, o "ninguna">
TESTS DEFECTUOSOS: <test y motivo por el que no refleja su CA, CA sin test, o "ninguno">
TRAMPAS: <tests saltados, configuración alterada, resultados fijos en entorno de test, o "ninguna">
```

La tarea pasa si todos sus tests (o su comando) pasan y no hay regresiones, tests defectuosos ni trampas. Una tarea `manual` pasa si no hay regresiones y el coder ha descrito cómo comprobarla.
