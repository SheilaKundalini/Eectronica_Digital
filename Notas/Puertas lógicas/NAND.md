---
tags: [puerta-logica]
---
# Puerta NAND
AND negada: la salida es 0 solo si todas las entradas son 1.

**Función:** $S = \overline{A \cdot B}$

## Tabla de verdad
| A | B | S |
|---|---|---|
| 0 | 0 | 1 |
| 0 | 1 | 1 |
| 1 | 0 | 1 |
| 1 | 1 | 0 |

## Para qué sirve
Es una **puerta universal**: con NAND se puede construir cualquier otra función. Base de los biestables RS.

## Archivos
- Circuito: `[[nombre.circ]]` *(sustituir cuando exista el archivo)*
- Tabla de verdad: `![[nombre_tabla.pdf]]`
- Mapa de Karnaugh: `![[nombre_karnaugh.pdf]]`

## Relacionado
[[Puertas lógicas]] · [[AND]], [[NOR]], [[Biestable RS]]
