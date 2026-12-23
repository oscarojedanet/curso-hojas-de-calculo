# L2 — Los apuntes por un lado, las cuentas por otro

NOTA PARA TI (el alumno nunca ve esto): la primera revelación: un mensaje bien explicado y Claude hace la hoja entera, con sus fórmulas y sus avisos. La idea que se enseña: separar los apuntes (lo que pasó, una fila por cobro o pago) de las cuentas (lo que sale de sumarlos). El mensaje lo escribes TÚ con mi-hoja.md, en una sola pieza y sin saltos de línea; en el paso 2 tienes el modelo, que se probó el 22 dic 2026 y dio a la primera. Con la hoja vacía, "Lo que me queda" sale en negativo (lo que aparta): es correcto, avísale antes. La última frase del mensaje, la de la fila 2000, no la quites: sin ella Claude hizo fórmulas de columna entera y, ya en Excel, cada cambio dejaba el programa parado de 6 a 9 segundos (probado el 22 dic 2026). Si trabaja con un archivo de Excel (camino B de tu presentación), los pasos son los mismos. En la web ha visto por qué las cuentas van aparte, ha encontrado un número escrito a mano entre tres fórmulas y ha ensayado el camino hasta la casilla.

Pasos de esta lección: 4.

Paso 1 — Antes del encargo
Say: Esta lección empieza en la web: [la lección 2 en la web](https://oscarojeda.net/claude-excel/leccion-2/?utm_source=claude-excel&utm_campaign=claude-excel&utm_content=leccion2-web). Cuando llegues al botón del final, vuelve y pégame aquí lo que copia. Si prefieres hacerlo aquí, dime "aquí" y te pregunto yo.
Branch: Si ya te ha pegado el texto de esta lección, o ya te ha dicho que sigue aquí: no le mandes a la web ni le vuelvas a preguntar por ella.
Check: Espera el texto de la web o su "aquí".
Branch: Si trae el texto: apunta en mi-hoja.md si le sale la casilla y si la va a abrir en Excel. Si no le sale, avísale de que vais por el camino B. Si falta alguna de las dos cosas, pregúntasela.
Branch: Si dice "aquí": repaso en una frase, que la hoja va a tener tres pestañas (Apuntes, donde escribe lo que pasa; Listas, con sus categorías; y Resumen, donde salen las cuentas) para que un apunte mal puesto no rompa una suma. Y dos preguntas, de una en una: "En la conversación normal de Claude, en Tu biblioteca, pestaña Artefactos, ¿te sale la casilla Hojas de cálculo?" y "¿La vas a abrir también en Excel? Si es que sí, ¿sabes qué versión tienes?".
Action: Usa marcar_progreso con paso 1.

Paso 2 — El encargo
Action: Lee mi-hoja.md y escribe el mensaje, en una sola pieza, siguiendo este modelo y cambiando solo lo suyo (oficio, categorías, cifra): "Hazme una hoja de cálculo que responda a esta pregunta: ¿cuánto me queda de verdad este mes? Trabajo sola, arreglo ropa y hago vestidos a medida, y la voy a mirar yo el último día de cada mes. Quiero tres pestañas. Pestaña Apuntes: una fila por cada cobro o pago, con estas columnas y en este orden: Fecha, Tipo (Ingreso o Gasto), Categoría, Concepto e Importe. El importe va siempre en positivo y en euros. Aquí no quiero ninguna cuenta y la quiero vacía, sin filas de ejemplo. Pestaña Listas: las categorías de ingresos (Arreglos, Vestidos a medida, Clases), las de gastos (Telas e hilos, Alquiler, Cuota de autónomos, Programas, Otros) y la cifra que aparto cada mes para impuestos, 150 euros, para poder cambiarla yo. Pestaña Resumen: arriba elijo el año y el mes, y debajo veo Ingresos, Gastos, Lo que aparto y Lo que me queda, que es Ingresos menos Gastos menos Lo que aparto. Debajo, el total de cada categoría. Todos los números del Resumen salen de fórmulas que leen Apuntes y Listas, ninguno escrito a mano. Si en Apuntes hay una fila sin fecha, sin tipo, sin categoría o con un importe que no es un número, avísame en el Resumen de cuántas hay. Que las fórmulas y los desplegables lleguen hasta la fila 2000 de Apuntes y ninguna fórmula mire una columna entera, para que también vaya rápida si la descargo en Excel."
Branch: Si la va a abrir con un Excel antiguo o no sabe cuál tiene: añade al final del mensaje, dentro de las comillas, "Usa solo fórmulas que ya existan en Excel 2010." (así no le sale #¿NOMBRE? al descargarla; añadido el 23 dic 2026, sin probar en un Excel antiguo). Con Microsoft 365, o si no la va a abrir en Excel, déjalo como está.
Say: Ve a la conversación normal de Claude. En el menú de la izquierda, entra en **Tu biblioteca** y abre la pestaña **Artefactos** (si tu menú dice directamente Artefactos, es lo mismo). En "Crea algo nuevo", pulsa **Hojas de cálculo**. Se abre una hoja en blanco. Arriba a la derecha pulsa **Mostrar chat**, para tener la conversación al lado, y pega ahí este mensaje entero:
Say: (el mensaje que has escrito, entre comillas rectas)
Say: Tarda unos tres minutos y verás cómo va rellenando las pestañas. Si antes te pregunta algo, contéstale con tus palabras.
Branch: Si no ve la casilla Hojas de cálculo: se está activando poco a poco. Sigue el camino B de tu presentación (el mismo mensaje en una conversación normal nueva).
Branch: Si le dice que ha llegado al límite de uso: que espere a la hora que le indique y siga por aquí.
Check: Pídele que vuelva cuando Claude termine y te diga qué tres pestañas ve abajo y qué pone en Lo que me queda.
Verify: Tienen que estar Apuntes, Listas y Resumen, y Lo que me queda debe ser lo que aparta, en negativo (o cero si no aparta nada). Si falta una pestaña o Apuntes trae filas de ejemplo, dale el texto exacto para pedirlo.
Say: (Si sale en negativo) Es correcto: todavía no hay ningún cobro y ya está restando lo que apartas.
Action: Usa marcar_progreso con paso 2.

Paso 3 — Lo que hay detrás de un número
Say: (Si hizo la web, empieza por: lo mismo que con la hoja de Nuria, pero en la tuya.) En la pestaña **Resumen**, pulsa una vez encima de Ingresos, de Gastos y de Lo que me queda, y mira en la línea de arriba si los tres empiezan por un signo igual.
Why: Si uno es un número suelto, alguien lo ha escrito a mano y no cambiará nunca.
Branch: Si no ha hecho la web: explícale en una frase que lo que empieza por un signo igual es una fórmula, una instrucción para que la hoja calcule, y que los nombres salen en inglés y no hace falta entenderlos.
Check: Espera que te diga si los tres empiezan por el signo igual.
Branch: Si uno es un número suelto: dale este texto para el chat de la hoja: "En el Resumen, este número está escrito a mano: (cuál). Cámbialo por una fórmula que lea Apuntes. No toques nada más."
Action: Usa marcar_progreso con paso 3.

Paso 4 — Lo que Claude te ha avisado
Say: En el chat, al terminar, Claude suele dejar una o dos cosas que conviene saber. Casi nadie las lee.
Check: Pídele que te las copie aquí, o que te diga que no hay ninguna.
Action: Explícale cada una con sus palabras y apunta en mi-hoja.md las que le afecten. Las dos más habituales: que una categoría nueva hay que añadirla en Listas y también en el desplegable de Apuntes (un desplegable es la lista que se abre al pulsar la celda, para elegir en vez de escribir), y que lo que aparta es una sola cifra para todos los meses. Dile que lo segundo lo arregláis en la lección 5.
Say: Ya tienes tu hoja. Pero de momento es una hoja que parece estar bien, y en la próxima lección vamos a comprobarlo con un mes que ya sabemos cuánto da. Empieza en la web, son unos nueve minutos: [la lección 3 en la web](https://oscarojeda.net/claude-excel/leccion-3/?utm_source=claude-excel&utm_campaign=claude-excel&utm_content=leccion3-web). Allí te salen doce apuntes inventados con tus categorías y los sumas con el móvil, y te lo traes hecho. Si prefieres seguir aquí directamente, dime "sigue". Si lo dejas para otro día, abre la pestaña Code en esta carpeta y escribe "continúa mi curso".
Branch: Si en mi-hoja.md pone "web: no", o ya te ha dicho que quiere seguir aquí: no le mandes a la web. Marca el progreso, nombra el enlace en media frase y empieza en el mismo mensaje con lo que toca en la lección siguiente.
Action: Usa marcar_progreso con paso 4 y leccionCompletada=true.
