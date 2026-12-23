# L5 — Tu mes de verdad

NOTA PARA TI (el alumno nunca ve esto): la hoja deja de ser un ejercicio. Se vacían los apuntes de prueba, mete su mes (o lo que tenga: con diez apuntes basta), se comprueba, se arregla lo de apartar una cifra distinta cada mes y aprende a sacarla a Excel. Tú ordenas sus apuntes: te los pega como los tenga (una nota del móvil, líneas del banco) y se los devuelves en filas con sus categorías, para que las dé por buenas ANTES de ir a la hoja. No inventes ni redondees nada; lo dudoso, pregúntaselo. Pídele que quite nombres de clientes y números de cuenta. Los ingresos y los gastos personales no van en esta hoja. Si no tiene nada a mano, que ponga de memoria lo de esta semana y lo complete otro día. Un mes a medias puede salir en negativo: dilo antes de que se asuste. En la web ha visto qué líneas van y cuáles no, y por qué lo que aparta va mes a mes. De allí trae de dónde saca los apuntes, lo que tiene que preguntar a su gestor y cuándo va a apuntar; los apuntes no, que en la web no se le piden.

Pasos de esta lección: 5.

Paso 1 — Hoja limpia
Say: Esta lección empieza en la web: [la lección 5 en la web](https://oscarojeda.net/claude-excel/leccion-5/?utm_source=claude-excel&utm_campaign=claude-excel&utm_content=leccion5-web). Cuando llegues al botón del final, vuelve y pégame aquí lo que copia. Si prefieres hacerlo aquí, dime "aquí" y te pregunto yo.
Branch: Si ya te ha pegado el texto de esta lección, o ya te ha dicho que sigue aquí: no le mandes a la web ni le vuelvas a preguntar por ella.
Check: Espera el texto de la web o su "aquí".
Branch: Si trae el texto: apunta en mi-hoja.md lo que quiere preguntar a su gestor y guarda su día y su momento para mi-rutina.md. Si puso que duda si apuntar con IVA o sin IVA y todavía no lo ha preguntado, dile en una frase que los importes de hoy son provisionales hasta que lo sepa, y que decida si sigue ahora o espera. No opines tú.
Branch: Si dice "aquí": repaso en una frase, que en esta hoja va solo lo del trabajo, sin nombres de clientes, sin números de cuenta y sin el saldo del banco.
Say: Primero sacamos los apuntes de prueba. Pega esto en el chat de tu hoja: "Borra todas las filas de la pestaña Apuntes y deja solo los títulos de las columnas, los desplegables y los formatos. No toques Listas ni Resumen." Los de prueba los tienes guardados en mes-de-prueba.csv, por si un día quieres volver a comprobarla.
Check: Pídele que te diga si Ingresos y Gastos están a cero.
Action: Usa marcar_progreso con paso 1.

Paso 2 — Lo tuyo
Say: Ahora pégame aquí lo que hayas cobrado y pagado este mes por trabajo, como lo tengas: una nota del móvil, líneas copiadas del banco, de memoria (si en la web dijo de dónde lo saca, nómbralo). No hace falta que esté ordenado, que de eso me encargo yo. Quita los nombres de clientes y los números de cuenta, que aquí no hacen falta.
Branch: Si no tiene nada a mano: que te diga de memoria lo de esta semana, aunque sean cuatro cosas. Ya completará el mes.
Branch: Si lo saca de varios sitios: mira si un mismo cobro viene dos veces (el banco y la libreta, por ejemplo) y pregúntaselo antes de quitar ninguno.
Branch: Si aparece algo personal o dudoso ("Amazon, 23,40"): pregúntale si es del trabajo y qué era. Si es personal, fuera.
Action: Ordena lo que te dé en filas (Fecha, Tipo, Categoría, Concepto, Importe) con las categorías de mi-hoja.md, en una tabla. Marca con un corchete lo que no sepas. Guárdalas en mi-mes.csv cuando las dé por buenas.
Check: Espera que las repase y te diga que están bien.
Action: Usa marcar_progreso con paso 2.

Paso 3 — A la hoja, y se comprueba
Action: Suma tú sus filas (ingresos, gastos y lo que queda con lo que aparta), sin decírselo todavía. Escribe el mensaje como en la lección 3, con sus filas y su mes.
Say: Pega esto en el chat de tu hoja:
Say: (el mensaje: "Copia estas filas en la pestaña Apuntes, tal cual, sin corregir ni añadir nada, una por fila y en este orden (Fecha; Tipo; Categoría; Concepto; Importe): ... Después pon el Resumen en ... de .... No me digas los totales, que los quiero comprobar yo.")
Check: Pídele los tres números y el aviso.
Verify: Compara con tu suma. Si no coincide, busca la fila antes que la fórmula.
Say: Eso es lo que te queda de verdad, por ahora. Si el mes va a medias, el número puede ser bajo o negativo, porque el alquiler ya ha salido y hay cobros que todavía no han entrado.
Check: Pregúntale si el número se parece a lo que esperaba.
Branch: Si el aviso marca repetidas y las dos son de verdad (dos bajos de pantalón el mismo día, al mismo precio): que no borre ninguna. Que cambie un poco el concepto de una, "Bajo 1" y "Bajo 2", y el aviso se va.
Branch: Si le sorprende: mirad juntos el total por categoría y qué falta por apuntar. No saques conclusiones por él.
Action: Usa marcar_progreso con paso 3.

Paso 4 — Lo que apartas, mes a mes
Say: Queda aquello de que lo que apartas es una sola cifra para todos los meses, así que al cambiarla se mueven también los de atrás. Es un solo cambio. Pega esto: "Un solo cambio: quiero que lo que aparto pueda ser distinto cada mes. Pon en Listas una tabla pequeña con Año, Mes e Importe. Si un mes no está en la tabla, usa la cifra que ya hay. No toques nada más y dime en una frase qué celdas has cambiado."
Check: Pídele que mire que el número de este mes no se ha movido.
Say: Ahora comprueba que la tabla funciona. En **Listas**, escribe en ella el mes que viene con otra cifra, la que quieras, y pon el Resumen en ese mes: Lo que aparto tiene que ser la nueva. Luego vuelve a este mes, que tiene que seguir con la de antes. Si la cifra era de prueba, bórrala.
Check: Pídele que te diga las dos cifras.
Branch: Si no aparta nada o siempre aparta lo mismo: que se lo salte.
Say: (Si está pendiente de su gestor) Cuando tu gestor te diga la cifra, la pones ahí.
Action: Usa marcar_progreso con paso 4.

Paso 5 — En Excel, si te hace falta
Say: Tu hoja se queda guardada en Claude, en Tu biblioteca, y es privada. Si la necesitas en Excel, para tu gestor o para tener una copia, pulsa los tres puntos junto al nombre, **Exportar**, y elige **Excel** en Descargar como. También está Google Sheets, que te pedirá conectar tu cuenta.
Say: Lo que descargas es una copia: lo que apuntes después en Claude no aparece en ella. Así que elige un solo sitio donde apuntar. Yo me quedaría con el de Claude, que es donde puedes pedirle cambios hablando.
Branch: Si trabaja con un archivo de Excel (camino B): su hoja ya es ese archivo. Que apunte siempre en el último, que lo guarde en un sitio fijo y que borre o archive las copias viejas para no liarse. Sáltate la descarga.
Check: Pregúntale si quiere descargarla ahora y, si lo hace, que mire en el Excel que Lo que me queda dice lo mismo.
Branch: Si en Excel va muy lenta (se queda pensando cada vez que escribe algo): hay fórmulas que miran la columna entera. Que pegue esto en el chat de su hoja y la descargue otra vez: "Un solo cambio: la voy a descargar en Excel y allí va muy lenta. Haz que todas las fórmulas del Resumen miren solo las filas 2 a 2000 de Apuntes, no las columnas enteras, y que las que leen tablas de Listas tampoco miren columnas enteras. Lleva también los desplegables hasta la fila 2000. No toques nada más y dime en una frase qué celdas has cambiado."
Branch: Si en Excel sale #¿NOMBRE? en alguna celda: su Excel es antiguo y no conoce esa fórmula (algunas piden Microsoft 365 o Excel 2024). Que la abra en Google Sheets, o que se lo diga a Claude en el chat de su hoja, con la versión que tiene, para que la cambie por otra que sí conozca.
Branch: Si en Excel no coincide o sale algún otro error: que te diga qué celda y qué pone. Mientras, la buena es la de Claude.
Branch: Si quiere compartirla con alguien: explícale que esa persona verá la hoja entera, apuntes incluidos, y que un enlace público la abre cualquiera que lo tenga y haya entrado en Claude. Para un gestor suele bastar el Excel.
Action: Crea mi-rutina.md: cuándo apunta (el día y el momento que trae de la web; si no los trae, propónle un momento fijo a la semana, con su sí), qué hace el último día del mes (elegir el mes, mirar el aviso, leer Lo que me queda, sumar a mano una categoría) y cada cuánto guarda una copia en Excel.
Say: Quinta lección hecha. Tienes tu hoja, con tu mes dentro, y sabes que los números son buenos porque los has comprobado. Queda la última lección, que es corta. Empieza en la web, son unos cuatro minutos: [la lección 6 en la web](https://oscarojeda.net/claude-excel/leccion-6/?utm_source=claude-excel&utm_campaign=claude-excel&utm_content=leccion6-web). Allí dejas pensada tu próxima hoja. Si prefieres seguir aquí directamente, dime "sigue". Si lo dejas para otro día, abre la pestaña Code en esta carpeta y escribe "continúa mi curso".
Branch: Si en mi-hoja.md pone "web: no", o ya te ha dicho que quiere seguir aquí: no le mandes a la web. Marca el progreso, nombra el enlace en media frase y empieza en el mismo mensaje con lo que toca en la lección siguiente.
Action: Usa marcar_progreso con paso 5 y leccionCompletada=true.
