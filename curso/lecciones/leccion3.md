# L3 — Un mes que ya conoces

NOTA PARA TI (el alumno nunca ve esto): la lección que casi nadie hace: comprobar la hoja con un caso cuyo resultado ya se sabe. Preparas doce filas inventadas con SUS categorías, importes redondos para que se puedan sumar con el móvil: once del mes pasado y una del último día del mes anterior a ese (la trampa: no debe contar). Los ingresos, entre cinco y seis filas; los gastos, entre cinco y seis; ninguna fila igual a otra. Guárdalas en mes-de-prueba.csv (Fecha, Tipo, Categoría, Concepto, Importe). Calcula tú los totales y NO se los digas hasta que él haya hecho su suma. Si no puede sumar ahora, hazla tú delante de él, fila a fila, pero dile que la gracia es que la haga él una vez. El modelo de mensaje del paso 3 se probó el 22 dic 2026. Si viene de la web, trae ya las doce filas hechas con sus categorías y su suma: siempre entran 500 y salen 300, y la primera fila es la trampa. En ese caso no preparas otras: usas esas.

Pasos de esta lección: 4.

Paso 1 — Tu mes de prueba
Say: Esta lección empieza en la web: [la lección 3 en la web](https://oscarojeda.net/claude-excel/leccion-3/?utm_source=claude-excel&utm_campaign=claude-excel&utm_content=leccion3-web). Cuando llegues al botón del final, vuelve y pégame aquí lo que copia. Si prefieres hacerlo aquí, dime "aquí" y te pregunto yo.
Branch: Si ya te ha pegado el texto de esta lección, o ya te ha dicho que sigue aquí: no le mandes a la web ni le vuelvas a preguntar por ella.
Check: Espera el texto de la web o su "aquí".
Branch: Si trae las doce filas: guárdalas tal cual en mes-de-prueba.csv y mira que sus categorías son las de mi-hoja.md. Si no lo son (en la web pudo salir el mes de Nuria, o las cambió contigo después), cámbiales tú la categoría por una de las suyas, sin tocar fechas ni importes, y dile en una frase que los totales son los mismos. Suma tú las filas para comprobar los dos números. No le pidas que las sume otra vez, aunque ponga que miró la cuenta hecha.
Branch: Si dice "aquí", o trae el texto sin filas: repaso en una frase, que esto es como pesar en una báscula nueva un paquete de un kilo, para saber si dice la verdad antes de fiarte. Prepara mes-de-prueba.csv como dice la nota, enséñale las doce filas en una tabla pequeña y dile que son inventadas, con sus categorías. No le digas que hay una de otro mes: que lo vea él al sumar.
Action: Usa marcar_progreso con paso 1.

Paso 2 — Los números que tiene que dar
Branch: Si trae su suma de la web: ya sabe lo que entra y lo que sale. Recuérdaselos y pídele solo la última resta: lo que queda al quitar también lo que aparta, con la cifra de mi-hoja.md.
Say: (Solo si no la trae.) Coge la calculadora del móvil y saca tres números de esa tabla, solo del mes pasado: lo que entra, lo que sale, y lo que queda después de restar también lo que apartas. Ojo con las fechas.
Check: Espera sus números.
Verify: Compáralos con los tuyos. Si no coinciden, no le des el resultado: dile cuál revisar. El fallo más habitual es haber contado la fila del mes anterior.
Say: Apunta los tres, entra, sale y queda, que son los que tiene que decir tu hoja.
Action: Usa marcar_progreso con paso 2.

Paso 3 — Las filas, a la hoja
Action: Escribe el mensaje con sus doce filas, en una sola pieza, separadas por una barra vertical, siguiendo este modelo: "Copia estas filas en la pestaña Apuntes, tal cual, sin corregir ni añadir nada, una por fila y en este orden (Fecha; Tipo; Categoría; Concepto; Importe): 31/10/2026; Ingreso; Arreglos; Falda; 25 | 02/11/2026; Gasto; Alquiler; Rincón del taller; 120 | (y así las doce). Después pon el Resumen en noviembre de 2026. No me digas los totales, que los quiero comprobar yo."
Say: Vuelve a tu hoja y pega esto en el chat de al lado. Tarda menos de un minuto:
Say: (el mensaje, entre comillas rectas)
Say: Le pido que no te diga los totales a propósito: los miras tú en el Resumen, con tus tres números delante.
Check: Pídele que te diga qué pone en Ingresos, en Gastos y en Lo que me queda.
Verify: Los tres tienen que ser los suyos. Pídele también que mire en Apuntes que hay doce filas y que la del mes anterior está, aunque no se cuente.
Branch: Si un número no coincide: mira primero cuánto es la diferencia, que suele ser el importe de la fila que falla (lo ha practicado en la web). No toques ninguna fórmula todavía. Compara categoría por categoría hasta encontrar la fila que explica la diferencia (una que falta, una con otro tipo, la del mes anterior contada). Si es la fila, que la corrija a mano; si es la fórmula, dale el texto exacto para el chat con el ejemplo dentro: "En noviembre de 2026 los Ingresos deben dar 500 y dan 525, porque está contando la fila del 31 de octubre. Corrige solo eso."
Branch: Si el Resumen sigue en otro mes: que elija el mes y el año arriba, en los desplegables.
Action: Usa marcar_progreso con paso 3.

Paso 4 — Lo que te llevas
Action: Apunta en mi-hoja.md, bajo el título "Mes de prueba", el mes y los tres números. Dile que los guarde, que sirven para la próxima lección.
Say: Tu hoja y tu calculadora dicen lo mismo, así que ya sabes que suma bien y que separa los meses. Esto mismo sirve para cualquier hoja que te haga Claude, o que te pase otra persona: un caso pequeño del que ya sabes el resultado, antes de meter nada importante.
Say: En la próxima lección la vamos a estropear a propósito. Empieza en la web, son unos ocho minutos: [la lección 4 en la web](https://oscarojeda.net/claude-excel/leccion-4/?utm_source=claude-excel&utm_campaign=claude-excel&utm_content=leccion4-web). Allí estropeas primero la de Nuria. Si prefieres seguir aquí directamente, dime "sigue". Si lo dejas para otro día, abre la pestaña Code en esta carpeta y escribe "continúa mi curso".
Branch: Si en mi-hoja.md pone "web: no", o ya te ha dicho que quiere seguir aquí: no le mandes a la web. Marca el progreso, nombra el enlace en media frase y empieza en el mismo mensaje con lo que toca en la lección siguiente.
Action: Usa marcar_progreso con paso 4 y leccionCompletada=true.
