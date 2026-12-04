# Ejemplo de actualización: REQ-001 v1.0 → v2.0

> El usuario decide que ya no quiere destacar los préstamos que superan el plazo. Sobre la spec de `example-spec.md` (v1.0, `Cerrado`):
> - Se retiran RF-04 y RN-02.
> - CA-03 solo cubría esos dos elementos, así que también se retira.
> - Es un **cambio mayor** porque cambia lo que el sistema debe hacer. La versión pasa a 2.0 y la spec vuelve a `Borrador` hasta que el usuario la apruebe.
>
> Solo se muestran los fragmentos que cambian; el resto de la spec queda igual. Los IDs retirados conservan su número y no se reutilizan: un RF nuevo sería RF-05.

```markdown
| Campo | Valor |
|---|---|
| **ID** | REQ-001 |
| **Estado** | Borrador |
| **Versión** | 2.0 |
| **Última actualización** | 2026-11-23 |
| **Depende de** | Ninguno |
```

```markdown
## 3. Requisitos Funcionales (Sintaxis EARS)

- **RF-01** (Evento): Cuando el usuario registra un préstamo, el sistema debe guardar el libro, la persona y la fecha del préstamo.
- **RF-02** (Evento): Cuando el usuario marca un préstamo como devuelto, el sistema debe guardar la fecha de devolución.
- **RF-03** (Ubicuo): El sistema debe mostrar la lista de préstamos activos ordenada del más antiguo al más reciente.
- ~~**RF-04** (Estado): Mientras un préstamo supere el plazo máximo, el sistema debe destacarlo en la lista de préstamos activos.~~ *(Retirado en v2.0)*

## 4. Reglas de Negocio

- **RN-01**: Un libro solo puede tener un préstamo activo a la vez.
- ~~**RN-02**: El plazo máximo de un préstamo es de 30 días naturales desde la fecha del préstamo.~~ *(Retirado en v2.0)*
```

```markdown
## 9. Criterios de Aceptación

- ~~**CA-03** → RF-04, RN-02~~ *(Retirado en v2.0)*
  - ~~**Dado** un préstamo activo con fecha de hace 31 días y otro con fecha de hace 30 días~~
  - ~~**Cuando** consulto la lista de préstamos activos~~
  - ~~**Entonces** solo aparece destacado el de hace 31 días~~
```

> Si un CA hubiera cubierto también algún elemento vigente (p. ej. `CA-03 → RF-03, RF-04, RN-02`), no se retiraría: se eliminarían las referencias retiradas (`CA-03 → RF-03`) y se ajustaría su Dado/Cuando/Entonces para que verifique solo RF-03.

```markdown
## Changelog

| Versión | Fecha | Cambio |
|---|---|---|
| 1.0 | 2026-10-12 | Versión inicial. |
| 2.0 | 2026-11-23 | Retirados RF-04, RN-02 y CA-03: se elimina el aviso de plazo superado (cambio mayor: cambia el comportamiento). |
```
