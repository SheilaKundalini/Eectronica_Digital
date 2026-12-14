---
tags: [puerta-logica]
---
# Puerta XNOR
NOR exclusiva: la salida es 1 si las entradas son **iguales**.

**Función:** $S = \overline{A \oplus B} = \overline{A}\,\overline{B} + AB$

## Tabla de verdad
| A | B | S |
|---|---|---|
| 0 | 0 | 1 |
| 0 | 1 | 0 |
| 1 | 0 | 0 |
| 1 | 1 | 1 |

## Para qué sirve
Detector de igualdad: base de los comparadores.

## Archivos
- Circuito: `[[nombre.circ]]` *(sustituir cuando exista el archivo)*
- Tabla de verdad: `![[nombre_tabla.pdf]]`
- Mapa de Karnaugh: `![[nombre_karnaugh.pdf]]`

## Relacionado
[[Puertas lógicas]] · [[XOR]], [[Comparador]]
