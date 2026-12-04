# Reglas del bucle

## Límites

| Límite | Valor | Al alcanzarlo |
|---|---|---|
| Intentos por lote | 3 | Detener y preguntar al usuario |
| Iteraciones totales (suma de todos los lotes) | 15 | Detener y preguntar al usuario |
| Vueltas de corrección de tests en la fase roja | 2 | Detener y preguntar al usuario |

Si el usuario concede más intentos, el contador del lote se reinicia y el total se amplía en la misma cantidad. Anótalo en `progress.md`.

## Detección de atasco

Hay atasco si se da cualquiera de estas condiciones:
- **El mismo fallo dos veces seguidas** en el mismo lote: el mismo test falla con el mismo mensaje de error o la misma aserción.
- **Oscilación**: un intento arregla un CA y rompe otro que ya pasaba, y el siguiente intento deshace ese cambio.
- **El coder declara un bloqueo**: devuelve `BLOQUEADO`, por ejemplo por una contradicción en la spec, una dependencia externa no disponible o un permiso denegado.

Cuando hay atasco no se gasta otro intento: hay que detenerse y preguntar.

## Formato de los informes

Los subagentes terminan siempre con un bloque como este, sin texto adicional después:

### spec-planner
```
RESULTADO: OK | BLOQUEADO
PLAN: <ruta de plan.md>
LOTES: <n> · CA: <n> · DEPENDENCIAS NUEVAS: <lista o "ninguna">
NOTAS: <máx. 3 líneas>
```

### spec-test-writer
```
RESULTADO: OK | BLOQUEADO
TESTS: <lista de archivos de test creados o modificados>
CA CUBIERTOS: CA-01, CA-02, …
NOTAS: <máx. 3 líneas>
```

### spec-coder
```
RESULTADO: OK | BLOQUEADO
LOTE: <ID>
ARCHIVOS: <lista de archivos creados o modificados>
NOTAS: <máx. 3 líneas; si es BLOQUEADO, el motivo>
```

### spec-verifier
```
MODO: rojo | verde | final
SUITE: ejecuta | no ejecuta (<motivo>)
CA: CA-01 ✅ | CA-02 ❌ <causa en una línea> | …
REGRESIONES: <lista de CA de lotes anteriores que ahora fallan o "ninguna">
TESTS CONGELADOS: intactos | modificados (<archivos>)
TESTS DEFECTUOSOS: <CA cuyo test no refleja la spec, con el motivo, o "ninguno">
TRAZABILIDAD: <solo en modo final: % de RF/RN/CB/RNF cubiertos y huecos>
```

En el modo `rojo`, ❌ es lo esperado. Si el test de un CA pasa sin que exista la implementación, se marca con ⚠️ como test defectuoso.
