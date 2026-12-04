# Guía rápida para dividir requisitos

Cada parte tiene que ser una **rebanada vertical**: aporta valor a un actor por sí sola y se puede verificar con sus propios criterios de aceptación. Las demás partes amplían algo que ya funciona.

## Formas de cortar que funcionan

| Corte | Cuándo usarlo | Ejemplo |
|---|---|---|
| **Por flujo** | Hay varios flujos principales independientes. | "Gestión de reservas" → REQ-A *Reservar mesa* · REQ-B *Cancelar o modificar una reserva* · REQ-C *Recordatorio antes de la reserva*. |
| **Por actor** | Distintos actores tienen recorridos distintos. | "Biblioteca" → REQ-A *El socio solicita un préstamo* · REQ-B *El bibliotecario gestiona las devoluciones*. |
| **Caso simple primero** | Hay muchas variantes o reglas sobre el mismo flujo. | "Pago" → REQ-A *Pago con un único método* · REQ-B *Pago dividido entre varios métodos*. |
| **Camino feliz y excepciones** | El tratamiento de errores es extenso y tiene valor propio. | "Importar clientes" → REQ-A *Importar un fichero válido* · REQ-B *Informe y corrección de filas con errores*. |

## Formas de cortar que no funcionan

| ❌ Corte | Problema |
|---|---|
| Por capas: "REQ-A guardar los datos, REQ-B mostrarlos en pantalla". | Ninguna parte aporta valor sola, y además introduce tecnología en la spec. |
| Por pasos de un mismo flujo: "REQ-A rellenar el formulario, REQ-B confirmarlo". | Ninguna parte se puede verificar de principio a fin. |
| Una parte "común" o "base" sin comportamiento observable. | No tiene criterios de aceptación propios. |

## Orden

Primero las partes de las que dependen las demás (normalmente el camino feliz del flujo principal). Cada parte declara sus dependencias en *Depende de*, y lo que cubren las otras partes va a su *Fuera de Alcance* con la forma "Cubierto en REQ-XXX: …".
