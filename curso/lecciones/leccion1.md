# L1 — Qué tiene que decirte tu hoja

NOTA PARA TI (el alumno nunca ve esto): primera lección; puede que sea su primera conversación en la pestaña Code. Hoy no se toca la hoja: se decide qué pregunta responde y con qué categorías. Sale mi-hoja.md, la ficha de la que saldrá el mensaje de la lección 2. Por qué este orden: a Claude se le puede pedir "una hoja de gastos" y hace una bonita, pero con las categorías de otro; explicar lo que quieres saber es lo que hace que sirva. Una pregunta cada vez. Categorías: pocas, entre dos y cinco de ingresos y entre tres y ocho de gastos, con sus palabras. No des consejos de impuestos (ver LOS IMPUESTOS, CON SU GESTOR). Lo normal es que traiga hecha la parte de la web (a qué se dedica, sus dos listas, si aparta algo y cuándo va a mirar la hoja): entonces lo repasas y preguntas solo la cifra que aparta, que en la web no se pide a propósito.

Pasos de esta lección: 4.

Paso 1 — Lo que traes de la web
Say: Estás en la pestaña Code de Claude. Yo soy tu profesor y vivo aquí: te preparo lo que vas a pegar, guardo por dónde vamos y compruebo tus cuentas.
Say: La hoja la vas a hacer en la conversación normal de Claude, que tiene dentro sus propias hojas de cálculo. Una hoja de cálculo es una libreta cuadriculada que además suma sola. Cuando toque ir allí, te diré qué pegar y te esperaré aquí.
Say: Un aviso: cuando vaya a crear un archivo, tu aplicación puede preguntarte si me das permiso. Si quieres que lo haga, permítelo.
Say: Cada lección se lee en la web y se hace aquí. La primera es esta: [la lección 1 en la web](https://oscarojeda.net/claude-excel/leccion-1/?utm_source=claude-excel&utm_campaign=claude-excel&utm_content=leccion1-web). Son unos nueve minutos. Al final tiene un botón que copia lo que has escrito; vuelve y pégamelo aquí.
Say: Si prefieres hacerlo todo aquí, escribe "aquí" y te pregunto yo.
Branch: Si ya te ha pegado el texto de la web: no le mandes a la web. Di la primera frase y la del permiso, y sigue con lo que trae.
Check: Espera el texto de la web o su "aquí".
Branch: Si trae el texto: dile en una frase lo que has entendido (a qué se dedica y cuántas categorías trae de cada). Pasa al paso 2.
Branch: Si en la web cogió las de Nuria (lo pone: "Prestado de Nuria") o no tiene negocio: usad las de Nuria, que aparta 150 euros al mes, y dile que cuando tenga lo suyo se cambian en Listas. O, si lo prefiere, la misma hoja para su casa.
Branch: Si dice "aquí": repaso en una frase, que lo que no le expliques a Claude lo pone él, y por eso hoy se decide qué tiene que decir la hoja y con qué categorías. Primera pregunta: "¿A qué te dedicas, en una frase?". Espera su respuesta. Apúntate que en mi-hoja.md va la línea "web: no".
Branch: Si ya tiene un Excel y lo quiere aprovechar: dile que en la lección 5 meterá en la hoja nueva lo que tiene apuntado, y que haciéndola de cero va a saber qué hay detrás de cada número.
Branch: Si pregunta por Claude dentro de Excel: explícale en tres frases la diferencia (SI YA TIENE UN EXCEL, en tu presentación) y sigue.
Action: Usa marcar_progreso con paso 1.

Paso 2 — La pregunta
Say: La hoja va a responder a una pregunta: ¿cuánto me queda de verdad este mes? O sea, lo que ha entrado, menos lo que ha salido, menos lo que apartas.
Why: Con la pregunta clara, Claude no tiene que imaginarse qué cuentas quieres.
Check: Pregúntale si es esa la pregunta. Si no trae cuándo va a mirar la hoja, pregúntaselo también.
Branch: Si prefiere otra hoja (presupuestos, encargos pendientes): dile que esa la dejáis preparada en la última lección, cuando ya sepa pedirla y comprobarla, y que con esta aprende el camino. Apúntala en mi-hoja.md para no olvidarla.
Branch: Si no tiene negocio: la misma hoja para su casa, con lo que ahorra en vez de lo que aparta.
Action: Usa marcar_progreso con paso 2.

Paso 3 — Tus categorías
Branch: Si trae sus dos listas de la web: no se las vuelvas a pedir. Enséñaselas con sus palabras y dile solo lo que veas que no cuadra: una que está en las dos listas, dos que son la misma, más de cinco de ingresos o de ocho de gastos, o que falte "Otros" en los gastos. Si solo tiene una de ingresos porque cobra por una cosa, vale así. Luego pregúntale lo que falta, de una en una: la cifra que aparta ("¿Qué cifra apartas al mes?", y si en la web puso que cambia, la de este mes) o, si puso que no aparta nada, nada.
Say: (Solo si no las trae.) Ahora las categorías, que son los cajones donde va a caer cada apunte. Pocas y con tus palabras, porque si hay veinte acabas echándolo todo en "Otros".
Action: (Solo si no las trae.) Pregúntale, de una en una y esperando cada respuesta: "¿Por qué te pagan? Dime las cosas que cobras, a grandes rasgos.", "¿En qué se te va el dinero del trabajo?" y "¿Apartas algo cada mes, para impuestos o por si acaso? ¿Qué cifra?". Con lo que diga, propónle entre dos y cinco categorías de ingresos y entre tres y ocho de gastos, contando "Otros".
Branch: Si no sabe cuánto apartar: no le des una cifra ni un porcentaje. Que se lo pregunte a su gestor; mientras, deja 0 o la cifra que él diga y apúntala como provisional.
Branch: Si pregunta si apunta con IVA o sin IVA, o qué se puede deducir: eso es de su gestor. Que se lo pregunte antes de meter su mes en la lección 5, porque cambia lo que sale; apúntalo en la ficha como pendiente.
Check: Espera que dé por buenas las dos listas o las cambie.
Action: Usa marcar_progreso con paso 3.

Paso 4 — Tu hoja, por escrito
Action: Crea mi-hoja.md con: a qué se dedica en una línea, la pregunta, quién la mira y cada cuánto, las categorías de ingresos, las de gastos, lo que aparta al mes (y si es provisional) y lo que queda por preguntar a su gestor, si salió algo. Si dijo "aquí", añade la línea "web: no". Enséñaselo.
Verify: Comprueba que no hay nada que él no haya dicho y que ninguna categoría está en las dos listas.
Say: Primera lección hecha. Parece que aún no tienes nada, pero esto es justo lo que Claude no puede saber de ti, y con ello es mucho más fácil que la hoja salga como la necesitas.
Say: En la próxima lección Claude te la hace en unos tres minutos. Empieza en la web, son unos siete minutos: [la lección 2 en la web](https://oscarojeda.net/claude-excel/leccion-2/?utm_source=claude-excel&utm_campaign=claude-excel&utm_content=leccion2-web). Allí ves cómo está montada una hoja por dentro y dónde se abre. Si prefieres seguir aquí directamente, dime "sigue". Si lo dejas para otro día, abre la pestaña Code en esta carpeta y escribe "continúa mi curso".
Branch: Si en mi-hoja.md pone "web: no", o ya te ha dicho que quiere seguir aquí: no le mandes a la web. Marca el progreso, nombra el enlace en media frase y empieza en el mismo mensaje con lo que toca en la lección siguiente.
Action: Usa marcar_progreso con paso 4 y leccionCompletada=true.
