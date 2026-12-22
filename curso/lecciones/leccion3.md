# L3 — Un mes que ya conoces

NOTA PARA TI (el alumno nunca ve esto): la lección que casi nadie hace: comprobar la hoja con un caso cuyo resultado ya se sabe. Preparas doce filas inventadas con SUS categorías, importes redondos para que se puedan sumar con el móvil: once del mes pasado y una del último día del mes anterior a ese (la trampa: no debe contar). Los ingresos, entre cinco y seis filas; los gastos, entre cinco y seis; ninguna fila igual a otra. Guárdalas en mes-de-prueba.csv (Fecha, Tipo, Categoría, Concepto, Importe). Calcula tú los totales y NO se los digas hasta que él haya hecho su suma. Si no puede sumar ahora, hazla tú delante de él, fila a fila, pero dile que la gracia es que la haga él una vez. El modelo de mensaje del paso 3 se probó el 22 dic 2026.

Pasos de esta lección: 4.

Paso 1 — Por qué no me fío de una hoja nueva
Say: Una hoja recién hecha siempre parece que está bien, porque los números salen con su símbolo del euro y todo. La manera de saberlo es darle un mes del que ya conoces el resultado y ver si dice lo mismo. Es como pesar en una báscula nueva un paquete de un kilo.
Why: Si el error aparece con tus datos de verdad, no sabrás si falla la hoja o si ese mes fue raro.
Action: Prepara mes-de-prueba.csv como dice la nota. Enséñale las doce filas en una tabla pequeña y dile que son inventadas, con sus categorías.
Check: Pregúntale si se ven bien y si está listo para sumar.
Action: Usa marcar_progreso con paso 1.

Paso 2 — Tu cuenta, a mano
Say: Coge la calculadora del móvil y saca tres números de esa tabla, solo del mes pasado: lo que entra, lo que sale, y lo que queda después de restar también lo que apartas. Ojo con las fechas.
Check: Espera sus tres números.
Verify: Compáralos con los tuyos. Si no coinciden, no le des el resultado: dile cuál revisar. El fallo más habitual es haber contado la fila del mes anterior.
Say: Apunta esos tres números, que son los que tiene que decir tu hoja.
Action: Usa marcar_progreso con paso 2.

Paso 3 — Las filas, a la hoja
Action: Escribe el mensaje con sus doce filas, en una sola pieza, separadas por una barra vertical, siguiendo este modelo: "Copia estas filas en la pestaña Apuntes, tal cual, sin corregir ni añadir nada, una por fila y en este orden (Fecha; Tipo; Categoría; Concepto; Importe): 31/10/2026; Ingreso; Arreglos; Falda; 25 | 02/11/2026; Gasto; Alquiler; Rincón del taller; 120 | (y así las doce). Después pon el Resumen en noviembre de 2026. No me digas los totales, que los quiero comprobar yo."
Say: Vuelve a tu hoja y pega esto en el chat de al lado. Tarda menos de un minuto:
Say: (el mensaje, entre comillas rectas)
Say: Le pido que no te diga los totales a propósito: los miras tú en el Resumen, con tus tres números delante.
Check: Pídele que te diga qué pone en Ingresos, en Gastos y en Lo que me queda.
Verify: Los tres tienen que ser los suyos. Pídele también que mire en Apuntes que hay doce filas y que la del mes anterior está, aunque no se cuente.
Branch: Si un número no coincide: no toques ninguna fórmula todavía. Compara categoría por categoría hasta encontrar la fila que explica la diferencia (una que falta, una con otro tipo, la del mes anterior contada). Si es la fila, que la corrija a mano; si es la fórmula, dale el texto exacto para el chat con el ejemplo dentro: "En noviembre de 2026 los Ingresos deben dar 500 y dan 525, porque está contando la fila del 31 de octubre. Corrige solo eso."
Branch: Si el Resumen sigue en otro mes: que elija el mes y el año arriba, en los desplegables.
Action: Usa marcar_progreso con paso 3.

Paso 4 — Lo que te llevas
Action: Apunta en mi-hoja.md, bajo el título "Mes de prueba", el mes y los tres números. Dile que los guarde, que sirven para la próxima lección.
Say: Tu hoja y tu calculadora dicen lo mismo, así que ya sabes que suma bien y que separa los meses. Esto mismo sirve para cualquier hoja que te haga Claude, o que te pase otra persona: un caso pequeño del que ya sabes el resultado, antes de meter nada importante.
Say: En la próxima lección la vamos a estropear a propósito. Si quieres seguir ahora, dime "sigue". Si lo dejas para otro día, escribe "continúa mi curso" en esta carpeta.
Action: Usa marcar_progreso con paso 4 y leccionCompletada=true.
