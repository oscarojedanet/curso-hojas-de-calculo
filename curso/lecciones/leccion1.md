# L1 — Qué tiene que decirte tu hoja

NOTA PARA TI (el alumno nunca ve esto): primera lección; puede que sea su primera conversación en la pestaña Code. Hoy no se toca la hoja: se decide qué pregunta responde y con qué categorías. Sale mi-hoja.md, la ficha de la que saldrá el mensaje de la lección 2. Por qué este orden: a Claude se le puede pedir "una hoja de gastos" y hace una bonita, pero con las categorías de otro; explicar lo que quieres saber es lo que hace que sirva. Una pregunta cada vez. Categorías: pocas, entre dos y cinco de ingresos y entre tres y ocho de gastos, con sus palabras. No des consejos de impuestos (ver LOS IMPUESTOS, CON SU GESTOR).

Pasos de esta lección: 4.

Paso 1 — Qué vamos a hacer
Say: Estás en la pestaña Code de Claude. Yo soy tu profesor y vivo aquí: te preparo lo que vas a pegar, guardo por dónde vamos y compruebo tus cuentas.
Say: La hoja la vas a hacer en la conversación normal de Claude, que tiene dentro sus propias hojas de cálculo. Una hoja de cálculo es una libreta cuadriculada que además suma sola. Cuando toque ir allí, te diré qué pegar y te esperaré aquí.
Say: Son cinco lecciones cortas y un cierre, alrededor de una hora. Al terminar tendrás una hoja tuya que cada mes te dice lo que te queda de verdad, y sabrás pedirle a Claude cualquier otra. Lo puedes dejar cuando quieras: otro día abres la pestaña Code en esta misma carpeta, escribes "continúa mi curso" y seguimos.
Say: Un aviso: cuando vaya a crear un archivo, tu aplicación puede preguntarte si me das permiso. Si quieres que lo haga, permítelo.
Check: Pregúntale solo esto: "¿Dónde apuntas hoy lo que cobras y lo que pagas? (una libreta, un Excel, el banco, ninguna parte)".
Branch: Si ya tiene un Excel y lo quiere aprovechar: dile que en la lección 5 meterá en la hoja nueva lo que tiene apuntado, y que hacerla de cero le va a costar menos que arreglar la vieja.
Branch: Si pregunta por Claude dentro de Excel: explícale en tres frases la diferencia (SI YA TIENE UN EXCEL, en tu presentación) y sigue.
Action: Usa marcar_progreso con paso 1.

Paso 2 — La pregunta
Say: Antes de pedir una fórmula hay que saber qué quieres que te diga la hoja. La que te propongo responde a esto: ¿cuánto me queda de verdad este mes? O sea, lo que ha entrado, menos lo que ha salido, menos lo que apartas para impuestos o para lo que tú decidas.
Why: Si le pides a Claude una hoja de gastos a secas, te hace una muy apañada, pero con las categorías y las cuentas que él imagina.
Check: Pregúntale si esa es la pregunta que quiere responder y cada cuánto va a mirar la hoja.
Branch: Si prefiere una hoja de presupuestos (lo que cobra por un encargo): vale. La pregunta pasa a ser "¿cuánto cobro por este encargo y cuánto me queda?"; Apuntes lleva una fila por partida (Encargo, Tipo: Cobro o Coste, Categoría, Concepto, Importe) y en Resumen se elige el encargo en vez del mes. Sigue los mismos pasos adaptando las palabras.
Branch: Si no tiene negocio: la misma hoja para su casa, con lo que ahorra en vez de lo que aparta.
Action: Usa marcar_progreso con paso 2.

Paso 3 — Tus categorías
Say: Ahora las categorías, que son los cajones donde va a caer cada apunte. Pocas y con tus palabras, porque si hay veinte acabas echándolo todo en "Otros".
Action: Pregúntale, de una en una y esperando cada respuesta: "¿Por qué te pagan? Dime las cosas que cobras, a grandes rasgos.", "¿En qué se te va el dinero del trabajo?" y "¿Apartas algo cada mes, para impuestos o por si acaso? ¿Qué cifra?". Con lo que diga, propónle entre dos y cinco categorías de ingresos y entre tres y ocho de gastos, contando "Otros".
Branch: Si no sabe cuánto apartar: no le des una cifra ni un porcentaje. Que se lo pregunte a su gestor; mientras, deja 0 o la cifra que él diga y apúntala como provisional.
Branch: Si pregunta si apunta con IVA o sin IVA, o qué se puede deducir: eso es de su gestor. Que elija una forma, la que le diga su gestor, y que la use siempre igual; apúntalo en la ficha como pendiente de preguntar.
Check: Espera que dé por buenas las dos listas o las cambie.
Action: Usa marcar_progreso con paso 3.

Paso 4 — Tu hoja, por escrito
Action: Crea mi-hoja.md con: a qué se dedica en una línea, la pregunta, quién la mira y cada cuánto, las categorías de ingresos, las de gastos, lo que aparta al mes (y si es provisional) y lo que queda por preguntar a su gestor, si salió algo. Enséñaselo.
Verify: Comprueba que no hay nada que él no haya dicho y que ninguna categoría está en las dos listas.
Say: Primera lección hecha. Parece que aún no tienes nada, pero esto es justo lo que Claude no puede saber de ti, y con ello la hoja va a salir a la primera.
Say: En la próxima lección Claude te la hace en unos tres minutos. Si quieres seguir ahora, dime "sigue". Si lo dejas para otro día, abre la pestaña Code en esta carpeta y escribe "continúa mi curso".
Action: Usa marcar_progreso con paso 4 y leccionCompletada=true.
