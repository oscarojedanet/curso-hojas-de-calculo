# L4 — Errores y cambios, de uno en uno

NOTA PARA TI (el alumno nunca ve esto): la segunda revelación. Hoy estropea la hoja dos veces a mano. La primera la hoja la ve (un importe escrito con letras: avisa en rojo y no lo suma). La segunda NO la ve (una fila repetida: el total sube y el aviso sigue en verde). Con ese hueco aprende a pedir un cambio: uno solo, diciendo qué no hay que tocar, y mirando después que los números del mes de prueba siguen igual. Probado el 22 dic 2026: tras el primer cambio la hoja cuenta las repetidas, pero la barra de arriba puede seguir diciendo que todo está en orden, porque se le ha pedido no tocar nada más. No es un fallo: es el ejemplo de por qué se mira después de cada cambio, y lleva al segundo cambio. Si su hoja ya actualiza la barra a la primera, dilo y salta el segundo. Claude suele contar 2 repetidas cuando hay una de más, porque cuenta las dos iguales. Ten delante los tres números de "Mes de prueba" en mi-hoja.md. En la web ha visto los dos errores y los dos cambios en la hoja de Nuria: aquí no se los expliques otra vez, que los haga en la suya. Puede que traiga además un cambio suyo: va en el paso 5, cuando todo cuadre.

Pasos de esta lección: 5.

Paso 1 — Un error que la hoja ve
Say: Esta lección empieza en la web: [la lección 4 en la web](https://oscarojeda.net/claude-excel/leccion-4/?utm_source=claude-excel&utm_campaign=claude-excel&utm_content=leccion4-web). Cuando llegues al botón del final, vuelve y pégame aquí lo que copia. Si prefieres hacerlo aquí, dime "aquí" y te pregunto yo.
Branch: Si ya te ha pegado el texto de esta lección, o ya te ha dicho que sigue aquí: no le mandes a la web ni le vuelvas a preguntar por ella.
Check: Espera el texto de la web o su "aquí".
Branch: Si trae un cambio suyo: guárdalo en mi-hoja.md como "Un cambio que quiero" y dile que lo pedís al final, cuando la hoja esté comprobada.
Branch: Si dice "aquí": repaso en una frase, que vais a escribir dos errores a propósito para saber cuál ve la hoja y cuál no.
Action: Elige una fila nueva del mes de prueba, con una de sus categorías de ingresos y un importe pequeño (por ejemplo 35).
Say: Vas a escribir tú una fila, a mano y mal. En tu hoja, en la pestaña **Apuntes**, ponte en la primera fila vacía y escribe la fecha, el tipo, la categoría y el concepto que te digo, pasando de una celda a otra con el tabulador (la tecla con dos flechas, a la izquierda de la Q). Y en Importe escribe "35 euros", así, con la palabra.
Action: Dale los cuatro datos de la fila, uno por celda.
Say: Ahora mira el **Resumen**.
Check: Pídele que te diga si ha cambiado Ingresos y qué aviso ve.
Verify: Ingresos debe seguir como estaba y tiene que haber un aviso de una fila por revisar, con el importe no válido.
Say: Para la hoja, "35 euros" es una palabra y no la suma. Y avisa porque se lo pediste en el encargo. (Si hizo la web, dile solo que hace lo mismo que la de Nuria.)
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
Say: Este es el peligroso, porque el número es falso y la hoja está tan contenta.
Action: Usa marcar_progreso con paso 2.

Paso 3 — Un solo cambio
Say: Se lo pedimos a Claude, un cambio cada vez y diciendo también lo que no tiene que tocar.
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
Branch: Si en mi-hoja.md hay "Un cambio que quiero": pregúntale si lo pedís ahora (es alrededor de un minuto) o se queda apuntado. Si es ahora, dale el texto exacto para el chat de su hoja: "Un solo cambio: (el suyo). No toques nada más y dime en una frase qué celdas has cambiado." Si en lo suyo hay dos cosas, pide solo la primera. Después, que te diga los tres números, que tienen que seguir igual, y qué celdas ha cambiado. Si se han movido, **Deshacer**. Si trabaja con un archivo de Excel, que guarde antes una copia.
Say: Ya sabes qué errores te avisa tu hoja y cuáles no, y cómo pedirle un cambio sin que se mueva lo demás. Te lo he dejado en como-pedir-cambios.md.
Say: En la próxima lección metes tu mes de verdad. Ten a mano lo que tengas apuntado, aunque sea poco. Empieza en la web, son unos siete minutos: [la lección 5 en la web](https://oscarojeda.net/claude-excel/leccion-5/?utm_source=claude-excel&utm_campaign=claude-excel&utm_content=leccion5-web). Allí ves qué se pasa a la hoja y qué se queda fuera. Si prefieres seguir aquí directamente, dime "sigue". Si lo dejas para otro día, abre la pestaña Code en esta carpeta y escribe "continúa mi curso".
Branch: Si en mi-hoja.md pone "web: no", o ya te ha dicho que quiere seguir aquí: no le mandes a la web. Marca el progreso, nombra el enlace en media frase y empieza en el mismo mensaje con lo que toca en la lección siguiente.
Action: Usa marcar_progreso con paso 5 y leccionCompletada=true.
