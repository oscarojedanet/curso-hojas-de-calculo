# L4 — Errores y cambios, de uno en uno

NOTA PARA TI (el alumno nunca ve esto): la segunda revelación. Hoy estropea la hoja dos veces a mano. La primera la hoja la ve (un importe escrito con letras: avisa en rojo y no lo suma). La segunda NO la ve (una fila repetida: el total sube y el aviso sigue en verde). Con ese hueco aprende a pedir un cambio: uno solo, diciendo qué no hay que tocar, y mirando después que los números del mes de prueba siguen igual. Probado el 22 dic 2026: tras el primer cambio la hoja cuenta las repetidas, pero la barra de arriba puede seguir diciendo que todo está en orden, porque se le ha pedido no tocar nada más. No es un fallo: es el ejemplo de por qué se mira después de cada cambio, y lleva al segundo cambio. Si su hoja ya actualiza la barra a la primera, dilo y salta el segundo. Claude suele contar 2 repetidas cuando hay una de más, porque cuenta las dos iguales. Ten delante los tres números de "Mes de prueba" en mi-hoja.md.

Pasos de esta lección: 5.

Paso 1 — Un error que la hoja ve
Action: Elige una fila nueva del mes de prueba, con una de sus categorías de ingresos y un importe pequeño (por ejemplo 35).
Say: Vas a escribir tú una fila, a mano y mal. En tu hoja, en la pestaña **Apuntes**, ponte en la primera fila vacía y escribe la fecha, el tipo, la categoría y el concepto que te digo, pasando de una celda a otra con el tabulador (la tecla con dos flechas, a la izquierda de la Q). Y en Importe escribe "35 euros", así, con la palabra.
Action: Dale los cuatro datos de la fila, uno por celda.
Say: Ahora mira el **Resumen**.
Check: Pídele que te diga si ha cambiado Ingresos y qué aviso ve.
Verify: Ingresos debe seguir como estaba y tiene que haber un aviso de una fila por revisar, con el importe no válido.
Say: Para la hoja, "35 euros" no es un número, es una palabra, así que no la suma. Es el error más común del mundo en las hojas de cálculo y casi siempre pasa callado. La tuya avisa porque se lo pediste.
Say: Vuelve a **Apuntes** y cambia "35 euros" por 35. El símbolo del euro lo pone la hoja.
Check: Pídele el nuevo número de Ingresos.
Verify: Debe haber subido justo ese importe, y el aviso debe haberse ido.
Branch: Si al escribir "35 euros" sale una ventana que dice que ahí va un número y no le deja seguir (pasa sobre todo con un archivo de Excel): también está bien, porque su hoja corta el error antes de que entre. Que pulse Cancelar, deje el Importe vacío y mire el aviso del Resumen con eso. Después, que escriba 35 y mire que Ingresos sube justo eso.
Branch: Si el total sube con "35 euros" escrito o el importe se convierte solo: mejor para él, su hoja lo entiende. Que borre el importe y deje la celda vacía, y mirad el aviso con eso. Después, que escriba 35 y mire que Ingresos sube justo eso.
Action: Usa marcar_progreso con paso 1.

Paso 2 — Un error que no ve
Action: Elige la última fila del mes de prueba que sea un ingreso.
Say: Ahora escribe debajo, otra vez a mano, una fila idéntica a una que ya está: la misma fecha, el mismo tipo, la misma categoría, el mismo concepto y el mismo importe. Te digo cuál.
Action: Dale los cinco datos.
Say: Vuelve al **Resumen**.
Check: Pídele Ingresos, Lo que me queda y qué dice el aviso.
Verify: Ingresos ha subido lo que vale la fila y el aviso sigue sin quejarse.
Say: Este es el peligroso, porque el número es falso y la hoja está tan contenta. Apuntar dos veces lo mismo pasa mucho, sobre todo cuando lo haces a final de mes de memoria.
Action: Usa marcar_progreso con paso 2.

Paso 3 — Un solo cambio
Say: Se lo vamos a pedir a Claude, y hay una manera que te ahorra disgustos: un cambio cada vez, y diciendo también lo que no tiene que tocar.
Why: Si pides cinco cosas a la vez y un total deja de cuadrar, no sabes cuál de las cinco lo ha roto.
Say: Pega esto en el chat de tu hoja: "Un solo cambio: en el Resumen, junto a los otros avisos, dime cuántas filas de Apuntes están repetidas, es decir, tienen iguales la fecha, el tipo, la categoría, el concepto y el importe. Solo avísame: no borres ninguna fila, no cambies los totales y no toques nada más. Al terminar, dime en una frase qué celdas has cambiado."
Check: Pídele que te copie la frase de Claude y te diga si los totales siguen igual y cuántas repetidas marca.
Verify: Los totales no se han movido y hay al menos una repetida. Si marca 2 habiendo una de más, explícale que cuenta las dos filas iguales.
Branch: Si la barra o el aviso principal sigue diciendo que todo está en orden: es que Claude ha hecho justo lo que le pedimos y nada más. Dale el segundo cambio: "Otro cambio, solo este: que el aviso principal del Resumen tenga en cuenta también las filas repetidas, para que no diga que todo está en orden cuando hay alguna. No toques nada más."
Branch: Si algo que no debía ha cambiado: que pulse **Deshacer** en la tarjeta que sale en la hoja, y vuelve a pedirlo diciendo qué se ha movido.
Branch: Si trabaja con un archivo de Excel (camino B): antes de pedir el cambio, que guarde una copia del archivo con otro nombre. Para volver atrás, abre esa copia.
Action: Usa marcar_progreso con paso 3.

Paso 4 — Volver atrás
Say: Quita la fila repetida: en **Apuntes**, pulsa con el botón derecho encima del número de esa fila (a la izquierda del todo) y elige **Eliminar fila**.
Check: Pídele que mire el Resumen y te diga los tres números y el aviso.
Verify: Los del mes de prueba más la fila que añadió bien en el paso 1. Si coinciden, los cambios de hoy no han roto nada.
Say: Y si un día se rompe algo y ya no sale el botón de deshacer, pulsa los tres puntos junto al nombre de la hoja y entra en **Historial de versiones**: es como tener una foto de cada momento. Si vuelves a una anterior, se quita también lo que hiciste después, así que mira la hora.
Branch: Si trabaja con un archivo de Excel: no tiene ese historial; su foto es la copia que guarda antes de cada cambio.
Action: Usa marcar_progreso con paso 4.

Paso 5 — Lo que te llevas
Action: Crea como-pedir-cambios.md con tres líneas para él: pedir un cambio cada vez; decir qué no se toca y que diga qué celdas ha cambiado; mirar después un mes que ya conoces. Añade debajo, tal cual, el mensaje del paso 3 como modelo.
Say: Ya sabes las dos cosas que separan una hoja de la que te fías de una que da miedo tocar: sabes dónde mira y dónde no, y sabes cambiarla sin romperla. Te lo he dejado en como-pedir-cambios.md.
Say: En la próxima lección metes tu mes de verdad. Ten a mano lo que tengas apuntado, aunque sea poco. Si quieres seguir ahora, dime "sigue". Si lo dejas para otro día, escribe "continúa mi curso" en esta carpeta.
Action: Usa marcar_progreso con paso 5 y leccionCompletada=true.
