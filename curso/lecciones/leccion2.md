# L2 — Los apuntes por un lado, las cuentas por otro

NOTA PARA TI (el alumno nunca ve esto): la primera revelación: un mensaje bien explicado y Claude hace la hoja entera, con sus fórmulas y sus avisos. La idea que se enseña: separar los apuntes (lo que pasó, una fila por cobro o pago) de las cuentas (lo que sale de sumarlos). El mensaje lo escribes TÚ con mi-hoja.md, en una sola pieza y sin saltos de línea; en el paso 2 tienes el modelo, que se probó el 22 dic 2026 y dio a la primera. Con la hoja vacía, "Lo que me queda" sale en negativo (lo que aparta): es correcto, avísale antes. La última frase del mensaje, la de la fila 2000, no la quites: sin ella Claude hizo fórmulas de columna entera y, ya en Excel, cada cambio dejaba el programa parado de 6 a 9 segundos (probado el 22 dic 2026). Si trabaja con un archivo de Excel (camino B de tu presentación), los pasos son los mismos.

Pasos de esta lección: 4.

Paso 1 — Una libreta y una calculadora
Say: Tu hoja va a tener tres pestañas, que son como tres páginas de la misma libreta. En Apuntes escribes lo que pasa: hoy he cobrado un arreglo, hoy he pagado la tela. En Listas están tus categorías y lo que apartas. Y en Resumen no escribes nada más que el mes, porque ahí salen las cuentas.
Why: Cuando los apuntes y las sumas están mezclados, basta con insertar una fila en mal sitio para que un total deje de contarla, y no te enteras.
Check: Pregúntale si se entiende o si quiere un ejemplo con lo suyo.
Action: Usa marcar_progreso con paso 1.

Paso 2 — El encargo
Action: Lee mi-hoja.md y escribe el mensaje, en una sola pieza, siguiendo este modelo y cambiando solo lo suyo (oficio, categorías, cifra): "Hazme una hoja de cálculo que responda a esta pregunta: ¿cuánto me queda de verdad este mes? Trabajo sola, arreglo ropa y hago vestidos a medida, y la voy a mirar yo el último día de cada mes. Quiero tres pestañas. Pestaña Apuntes: una fila por cada cobro o pago, con estas columnas y en este orden: Fecha, Tipo (Ingreso o Gasto), Categoría, Concepto e Importe. El importe va siempre en positivo y en euros. Aquí no quiero ninguna cuenta y la quiero vacía, sin filas de ejemplo. Pestaña Listas: las categorías de ingresos (Arreglos, Vestidos a medida, Clases), las de gastos (Telas e hilos, Alquiler, Cuota de autónomos, Programas, Otros) y la cifra que aparto cada mes para impuestos, 150 euros, para poder cambiarla yo. Pestaña Resumen: arriba elijo el año y el mes, y debajo veo Ingresos, Gastos, Lo que aparto y Lo que me queda, que es Ingresos menos Gastos menos Lo que aparto. Debajo, el total de cada categoría. Todos los números del Resumen salen de fórmulas que leen Apuntes y Listas, ninguno escrito a mano. Si en Apuntes hay una fila sin fecha, sin tipo, sin categoría o con un importe que no es un número, avísame en el Resumen de cuántas hay. Que las fórmulas y los desplegables lleguen hasta la fila 2000 de Apuntes y ninguna fórmula mire una columna entera, para que también vaya rápida si la descargo en Excel."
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
Say: En la pestaña **Resumen**, pulsa una vez encima del número de Ingresos y mira la línea de arriba. Lo que empieza por un signo igual es una fórmula, que es una instrucción para la hoja: suma los importes de Apuntes que sean Ingreso y del mes elegido. Los nombres salen en inglés y no hace falta que los entiendas.
Say: Lo que sí te sirve es reconocerla: si al pulsar un total arriba ves una fórmula, la hoja está calculando. Si solo ves un número suelto, alguien lo ha escrito a mano y no cambiará nunca.
Check: Pídele que pulse también Gastos y Lo que me queda, y que te diga si los dos empiezan por el signo igual.
Branch: Si uno es un número suelto: dale este texto para el chat de la hoja: "En el Resumen, este número está escrito a mano: (cuál). Cámbialo por una fórmula que lea Apuntes. No toques nada más."
Action: Usa marcar_progreso con paso 3.

Paso 4 — Lo que Claude te ha avisado
Say: En el chat, al terminar, Claude suele dejar una o dos cosas que conviene saber. Casi nadie las lee.
Check: Pídele que te las copie aquí, o que te diga que no hay ninguna.
Action: Explícale cada una con sus palabras y apunta en mi-hoja.md las que le afecten. Las dos más habituales: que una categoría nueva hay que añadirla en Listas y también en el desplegable de Apuntes (un desplegable es la lista que se abre al pulsar la celda, para elegir en vez de escribir), y que lo que aparta es una sola cifra para todos los meses. Dile que lo segundo lo arregláis en la lección 5.
Say: Ya tienes tu hoja. Pero de momento es una hoja que parece estar bien, y en la próxima lección vamos a comprobarlo con un mes que ya sabemos cuánto da. Si quieres seguir ahora, dime "sigue". Si lo dejas para otro día, escribe "continúa mi curso" en esta carpeta.
Action: Usa marcar_progreso con paso 4 y leccionCompletada=true.
