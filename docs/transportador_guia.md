# Transportador

`transportador_base.png`: 16x16, fijo. `transportador_brazo.png`: fotogramas de 64x64, 18 columnas y 4 filas, centrados en la casilla del transportador.

Filas (origen -> destino): 0 = izda -> dcha, 1 = dcha -> izda, 2 = arriba -> abajo, 3 = abajo -> arriba.

Punto de agarre: donde va el centro del objeto, en pixeles desde el centro de la casilla (x a la derecha, y hacia abajo). Lleva objeto del fotograma 2 al 10; en el 11 lo suelta.

| Fotograma | Accion | Fila 0 | Fila 1 | Fila 2 | Fila 3 |
|---|---|---|---|---|---|
| 0 | espera | (-16, -5) | (16, -5) | (0, -21) | (0, 11) |
| 1 | baja | (-16, 0) | (16, 0) | (0, -16) | (0, 16) |
| 2 | agarra | (-16, 0) | (16, 0) | (0, -16) | (0, 16) |
| 3 | sube | (-16, -5) | (16, -5) | (0, -21) | (0, 11) |
| 4 | gira | (-14, -13) | (14, -13) | (8, -19) | (8, 9) |
| 5 | gira | (-8, -19) | (8, -19) | (14, -13) | (14, 3) |
| 6 | gira | (0, -21) | (0, -21) | (16, -5) | (16, -5) |
| 7 | gira | (8, -19) | (-8, -19) | (14, 3) | (14, -13) |
| 8 | gira | (14, -13) | (-14, -13) | (8, 9) | (8, -19) |
| 9 | llega | (16, -5) | (-16, -5) | (0, 11) | (0, -21) |
| 10 | baja | (16, 0) | (-16, 0) | (0, 16) | (0, -16) |
| 11 | suelta | (16, 0) | (-16, 0) | (0, 16) | (0, -16) |
| 12 | sube | (16, -5) | (-16, -5) | (0, 11) | (0, -21) |
| 13 | vuelve | (14, -13) | (-14, -13) | (8, 9) | (8, -19) |
| 14 | vuelve | (8, -19) | (-8, -19) | (14, 3) | (14, -13) |
| 15 | vuelve | (0, -21) | (0, -21) | (16, -5) | (16, -5) |
| 16 | vuelve | (-8, -19) | (8, -19) | (14, -13) | (14, 3) |
| 17 | vuelve | (-14, -13) | (14, -13) | (8, -19) | (8, 9) |
