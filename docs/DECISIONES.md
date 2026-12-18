# Decisiones

Registro de qué se decidió y por qué. Lo más nuevo, arriba.

## 18-12-2026 — Corregir después "Actualizar el plan"

| Decisión | Razón |
|---|---|
| En la sesión guardada, "Actualizó el plan: Sí / No" se puede cambiar: actualizar el plan con esa sesión o deshacerlo | Pedido del dueño: marcar la casilla sin querer, u olvidarse de marcarla, no tenía arreglo |
| Antes de cambiar el plan se muestra qué números cambian, serie por serie | Es un cambio sobre el plan hecho días después: tiene que verse qué pisa antes de confirmarlo |
| Solo en la última sesión completada de ese día del plan | Es el caso real (se da cuenta al rato o en la sesión siguiente) y así nunca pisa lo que dejó una sesión más nueva |
| Deshacer vuelve a lo que el plan prescribía al empezar la sesión | Cada serie ya guardaba esa copia (`plan`), así que funciona también con sesiones guardadas antes de este cambio |
| Deshacer no toca los números que se cambiaron a mano en el editor después de la sesión | Si no, perdería un cambio hecho a propósito. Actualizar sí los pisa, y la vista previa lo muestra |
| La casilla al terminar sigue desmarcada por defecto | Que un mal día no cambie el plan sin querer. Con la corrección después, olvidarse ya no es un problema |
| La rotación de días no cambia al corregir | Corregir el plan no es hacer otra sesión |

## 06-12-2026 — Aviso al salir sin guardar y notas por ejercicio

| Decisión | Razón |
|---|---|
| Salir con datos sin guardar pregunta "Guardar / Salir sin guardar / Seguir editando" en todos lados, no solo en el editor de días | Pedido del dueño. Va en el formulario de ejercicio, otra actividad, la revisión al importar y las hojas de peso y medidas. Sin cambios, sale directo |
| "Terminar sesión" no pregunta: recuerda el esfuerzo, las notas, la duración y la casilla del plan si se vuelve a la sesión | Ahí "Guardar" sería terminar la sesión, y volver es justamente para seguir entrenando. Se olvida al guardar o descartar |
| Lo que se guarda solo (la sesión en curso, editar una sesión guardada, Ajustes) no pregunta | No hay nada que perder |
| Notas durante la sesión: van por ejercicio, quedan hasta que se borran y aparecen cada vez que toca ese ejercicio, sea del día que sea | Pedido del dueño ("va por ejercicio"). Sirven para lo que se repite: el asiento de una máquina, un agarre, una molestia |
| Es un campo aparte (`nota_propia`), no las notas del catálogo | 11 ejercicios de fábrica traen notas internas (siglas sin resolver, cómo se registra el cardio) que no deben mezclarse ni borrarse |
| Borrar la nota pide confirmación; dejarla vacía también la borra | Se borra con un toque en ✕ en plena sesión: un toque sin querer no debería perderla |
| No se pueden ajustar los factores de los músculos secundarios (siguen en media serie cada uno) | Consultado con el dueño: no vale la pena. "Series por grupo muscular" es una aproximación de todas formas |
| Al terminar, los bloques sin tildar siguen descartándose, sin un botón para marcarlos | Consultado con el dueño: queda como está. Solo se guarda lo tildado |

## 02-12-2026 — Recordatorio de copia, importar y pedido para la IA

| Decisión | Razón |
|---|---|
| El recordatorio de copia aparece cada 3 meses (antes: cada 4 sesiones sin copia) y "Recordámelo en 3 meses" lo corre otros 3 | Pedido del dueño: alcanza con eso. Si nunca hizo una copia, cuenta desde su primera sesión |
| Solo aparece si hay sesiones que todavía no están en una copia | Si en 3 meses no entrenó, no hay nada nuevo que guardar |
| Al importar, "Crear nuevo" confirma el ejercicio y pliega el nombre y el músculo en una línea que se puede reabrir | Pedido del dueño: como ya venía elegido, tocarlo no hacía nada visible. Confirmarlo no es obligatorio para importar |
| El pedido para que una IA arme un plan ya no le pide usar los ejercicios de la app "siempre que pueda" | Pedido del dueño: que elija los que crea mejores; la lista va igual, para que use el mismo nombre cuando coincidan, y los que falten se crean al importar |

## 27-11-2026 — Tabla de series, tilde y pantalla encendida

| Decisión | Razón |
|---|---|
| Al editar una sesión guardada, los bloques aparecen colapsados y se abren de a uno, como al entrenar | Pedido del dueño: se veían todos abiertos, uno abajo del otro, sin forma de cerrarlos |
| Al terminar, "Cambiar" en la duración deja ponerla a mano en minutos, y se muestra a qué hora terminó con ese valor | Pedido del dueño: se olvida de terminar la sesión y el reloj sigue. Antes solo se podía con más de 4 horas abiertas. Se pide la duración, como en las sesiones cargadas después y al editar; la hora de fin se ve como ayuda |
| Recuadros de la tabla de series de 38 a 32 px de alto (también en el editor de días, que tenía 34) | Pedido del dueño: menos altos. El editor va igual para que las dos tablas se vean parejas |
| Enter pasa al mismo campo de la serie de abajo; en la última serie cierra el teclado | Pedido del dueño, para cargar los pesos de todas las series seguidos. Al final no salta al ejercicio siguiente: ahí suele cambiar qué se carga |
| La tecla del teclado es ↵ (`enterKeyHint="enter"`), no "siguiente" | Con "siguiente", Android pasa solo al campo de al lado (de reps a kg) sin avisarle a la página, y no se puede llevar el foco hacia abajo |
| Al completar un bloque se cierra solo; si su encabezado quedó fuera de la vista, la pantalla vuelve a él | Pedido del dueño. Con tilde por ejercicio, se cierra al tildar el último que faltaba |
| Pantalla encendida: opción en Ajustes, activada por defecto, y se vuelve a pedir al volver a la app | Pedido del dueño. No funcionaba en su teléfono; lo más probable es que se perdiera al bloquearlo entre series y la app no la volviera a pedir |
| Vuelos laterales y frontales en polea, como ejercicios aparte de los de mancuernas | El dueño no los encontraba. El lateral se marca a un brazo (c/lado), que es como se hace en polea |

## 25-11-2026 — Movimientos de CrossFit

| Decisión | Razón |
|---|---|
| 42 movimientos de CrossFit en el catálogo: halterofilia, gimnasia, kettlebell y mancuerna, balón, soga, máquinas de cardio y trineo | Pedido del dueño. Solo los que faltaban: burpee, salto al cajón, swing y thruster con kettlebell, peso muerto, sentadilla frontal, split jerk, dominadas, fondos y hollow ya estaban |
| Nombre en castellano y el nombre en inglés como otro nombre ("Pies a la barra" / Toes to bar) | Se encuentran buscando de las dos formas y el importador reconoce los planes escritos en inglés, que es como suelen venir. Wall ball, muscle-up, push press, push jerk, thruster y devil press quedan en inglés porque así se dicen en los boxes |
| Remo, bicicleta de aire y esquí se registran por tiempo; metros y calorías van en las notas | La app no registra distancia ni calorías. Agregarlo cambia cómo se guarda una serie: solo si el dueño lo pide |
| Equipamientos nuevos: balón medicinal y soga | Wall ball, slam y saltar la soga no tenían dónde ir |
| Sin foto en la cargada de potencia y el muscle-up | En el banco de imágenes tienen el logo de CrossFit de fondo |

## 18-11-2026 — Unidad de peso

| Decisión | Razón |
|---|---|
| El historial nuevo se entrega como archivo de copia armado en la PC, no publicándolo | El dueño ofreció publicarlo y después borrarlo; armarlo localmente da el mismo resultado sin que nadie más lo vea |
| De las extracciones se carga solo lo que figura en la fuente | Los bloques que no aparecen (movilidad, "+2") no se inventan en el historial; mismo criterio que en la primera carga |
| "Rebote y freno" vuelve al catálogo | Se había borrado a pedido del dueño, pero el entrenador lo sigue usando; el dueño pidió volver a agregarlo |
| Los planes de la semana se cargan como un plan nuevo y activo, sin tocar el anterior | Elección del dueño entre tres opciones |
| La escala de esfuerzo del 1 al 10 va en dos filas de 5 | En una fila había que deslizar para ver todos los números. El dueño eligió esta opción entre tres (una fila apretada, barra deslizable) |
| Se sacó el cronómetro de descanso, con sus ajustes de vibrar, sonar y descanso por defecto | Solo arrancaba al tildar un ejercicio entero, no al terminar cada serie: servía poco. El dueño eligió sacarlo |
| La calculadora de discos por lado no se incluye nunca | Decisión del dueño (20-11-2026). No volver a proponerla |
| Músculos secundarios de fábrica para los ejercicios agregados, y elegibles en el formulario (media serie cada uno) | Los agregados sumaban solo a su músculo principal en "Series por grupo muscular" |
| Medidas del cuerpo (8 perímetros, en cm), optativas, con un texto de cómo medir cada una y sin fotos | Pedido del dueño. Un texto corto alcanza y no hay un juego de imágenes de dominio público confiable para esto |
| Los tramos de una serie con técnica se cargan en una ventana aparte, que se abre desde "objetivo" | En la tabla quedaban desprolijos; el dueño eligió esta opción entre dos |
| Peso corporal optativo, uno por día, con gráfico en Progreso | Pedido del dueño: cargarlo cuando quiera, sin obligación. Uno por día para que el gráfico no tenga saltos raros; cargar otro el mismo día lo reemplaza |
| En las técnicas se pueden agregar hasta 3 tramos más de lo prescripto y quitar de a uno | Pedido del dueño: se podían agregar sin límite y no se podían borrar |
| Seis ejercicios de antebrazo (curl y extensión de muñeca, curl invertido, rodillo, pinza de discos) | El grupo existía sin ejercicios; pedido del dueño |
| Vuelve el nombre "Plancha construyo" | Lo pidió el dueño |
| Técnicas por serie: myo-reps, rest-pause y drop set, como una serie principal con "tramos" | Las tres son una serie seguida de tramos casi sin descanso; solo cambia si el tramo lleva peso (drop) o no. Una sola estructura sirve para las tres y para otras que aparezcan |
| Progreso y series por grupo cuentan solo la serie principal | Así una serie con técnica se compara con una normal y el volumen no se infla |
| Al abrir un bloque, la pantalla lo deja arriba; abrir y cerrar tiene transición | Pedido del dueño: al abrir otro bloque, el anterior se cerraba y la pantalla quedaba en otra parte |
| Los pesos sumados del historial (curl con mancuernas 40 kg, caminata en puntas 52-56 kg) no se corrigen automáticamente | Se había publicado una corrección que los dividía por dos; el dueño pidió revertirla porque prefiere ajustarlos él a mano |
| En ejercicios con dos mancuernas o kettlebells se anota el peso de una sola y la tabla dice "kg c/u" | Había dudas de si cargar 12 o 24 con dos mancuernas de 12. El dueño ya cargaba por mancuerna; es la convención más común y el número que se ve en la pesa. Cada ejercicio lo indica con la casilla "Se hace con dos mancuernas o pesas" |
| Ajuste para ver y cargar los pesos en kg o en lb; por dentro se sigue guardando en gramos | Pedido del dueño. Guardar siempre igual hace que cambiar de unidad no toque ningún dato y que el historial se vea completo en cualquiera de las dos |
| El archivo de plan y la copia de seguridad siguen en kilos aunque se elija libras | Así un plan o una copia sirven para cualquiera. Con libras, el pedido para la IA le indica que convierta |
| Pasar por un campo de peso sin cambiarlo no reescribe el valor | En libras, el redondeo de la conversión movía el peso guardado en un gramo cada vez |

## 16-11-2026 — Grupos, editor de días y pedido para la IA

| Decisión | Razón |
|---|---|
| En el editor, el bloque cerrado muestra grupos y equipamiento en vez de los nombres de los ejercicios | Pedido del dueño: quiere ver lo mismo que ve al entrenar |
| Un ejercicio que el usuario modificó desde la app queda marcado y las revisiones del catálogo ya no le cambian el nombre ni los datos | Salió de la auditoría: sin esto, cada revisión pisaba los cambios hechos a mano |
| El enlace de un ejercicio solo se muestra si empieza con http o https | Salió de la auditoría: una copia de seguridad armada a mano podía traer otro tipo de enlace |
| Borrar un ejercicio borra también su video o imagen | Quedaba ocupando espacio |
| El editor de un día ya no guarda solo: botón "Guardar" arriba a la derecha y aviso al salir con cambios | Pedido del dueño. El aviso ofrece guardar, salir sin guardar o seguir editando, y también salta con el botón atrás del teléfono |
| "Rebote y frenado" se borra del todo, con sus 3 series registradas, y sale del plan | El dueño lo confirmó después de saber que tenía historial |
| La versión pública arranca sin planes: el plan Mesociclo B pasa a ser un archivo privado, igual que el historial | El dueño no quiere que a quien instala la app le aparezca su plan. En los teléfonos que ya lo tenían no se borra solo: no se puede distinguir el del dueño del de los demás |
| 15 grupos musculares en vez de 20: un solo "Movilidad", un solo "Hombros", "Espalda" (con trapecio), "Aductores y abductores" juntos; se agregan "Antebrazos" y "Lumbares" | Había cinco grupos de movilidad y tres de hombro para pocos ejercicios. Juntar aductores y abductores lo pidió el dueño |
| Un solo patrón "Core"; "Bisagra de cadera (peso muerto)" y "Acarreos y desplazamientos" como nombres; el patrón queda detrás de "Más opciones" | Es el dato más técnico y el que menos usa quien arma su plan |
| Equipamiento: "Disco / lastre", "Deslizadores", "Pelota (fitball)", y se agregan "Banco" y "TRX / anillas" | Nombres más claros y dos equipos comunes que faltaban |
| El editor de un día del plan funciona como la sesión: bloques colapsados, uno abierto por vez, tabla compacta | Pedido del dueño: era muy largo y quería poder abrir y cerrar bloques igual que al entrenar |
| El pedido para que una IA arme un plan lleva un cuestionario de 22 preguntas, con reglas de salud | El dueño pasó un cuestionario de 28. Se sacaron las que la app no puede usar (días y horarios fijos, qué tan lleno está el gimnasio, alimentación, cardio, qué medir) y se sumaron tres que sí cambian el plan en esta app: cuántas semanas dura, si quiere movilidad y core en cada sesión, y en qué deporte quiere rendir |
| En iPhone todos los campos van con letra de 16px | Con menos, iOS agranda la pantalla al tocarlos (pasaba en "Pegar el plan") |

## 15-11-2026 — Revisión del catálogo

| Decisión | Razón |
|---|---|
| Los ejercicios pasan a tener nombres claros; el nombre del entrenador queda como alias | Los nombres venían con la codificación de la otra app. El dueño revisó uno por uno en un Excel: donde puso "Nombre Final" va ese (con la ortografía corregida); donde no, el sugerido |
| Cada ejercicio lleva una lista de otros nombres, en español y en inglés | Para que al importar un plan "bench press" o "press de banca" se reconozcan como el mismo ejercicio |
| Cuatro ejercicios se fusionaron con otro que era el mismo | Lo indicó el dueño en el Excel. El historial y los planes del que desaparece pasan al que queda |
| Un ejercicio que el dueño pidió eliminar pero tiene historial se archiva en vez de borrarse | Borrarlo sacaría series de sesiones ya guardadas, y eso no se puede deshacer. Queda pendiente su confirmación |
| Se agregaron 61 ejercicios clásicos (camilla de cuádriceps, prensa, gemelos en máquina, press inclinado y declinado…) | Pedido del dueño: la app la usan otras personas y el catálogo solo tenía lo de su entrenador |
| Ya no vienen ejercicios archivados de fábrica; archivar queda como opción del usuario | Pedido del dueño: para quien recién instala no tenía sentido |
| Se quitó "Salto mínimo de carga" del formulario | No tenía efecto desde que se sacaron los botones +/− de peso |
| El catálogo de las apps ya instaladas se actualiza solo, por revisión | La carga inicial corría una sola vez; sin esto los cambios no llegaban al teléfono del dueño ni a los de quienes ya la instalaron |
| "Plancha CONSTRUYO" pasa a "Plancha sube y baja con disco" | El dueño explicó el movimiento (de manos a codos y de vuelta) y dejó el nombre a criterio; "construyo" queda como alias |

## 15-11-2026 — Paletas de color y ajustes tras usarla en el teléfono

| Decisión | Razón |
|---|---|
| Se desactivó "deslizar hacia abajo para recargar" | En el teléfono recargaba la app y lo devolvía a Hoy |
| El recuadro "Sin video ni imagen" de la ficha abre el selector de archivos ahí mismo | Pedido del dueño: antes mandaba a la pantalla de edición |
| El encabezado del bloque ya no muestra "0/6 series" | Pedido del dueño |
| "Últ. vez (dd/mm)" y sin cortar el texto | Con RIR o RPE la línea no entraba en el móvil. El dueño propuso acortar el rótulo; además se dejó que ocupe más de una línea para que siempre se lea completa |
| Importar plan arranca con dos opciones: "Ya tengo un plan" y "Quiero que una IA me arme un plan" | Pedido del dueño. Quien ya tiene su plan en una foto, PDF o en otra app necesita un pedido distinto: que la IA lo pase tal cual, sin cambiarlo ni inventar |
| Grupos, equipamiento y patrones con mayúscula inicial | Pedido del dueño |
| Importador: "Crear nuevo" ya no borra lo editado; crear con un nombre existente usa ese ejercicio; el selector de "Vincular" no da de alta; el archivo puede traer el músculo principal | El dueño notó que crear y vincular no andaban bien. Se reprodujo: tocar "Crear nuevo" reiniciaba el nombre y el grupo, y los ejercicios nuevos quedaban todos como "cuerpo completo" |
| Formas más redondas: botones, chips y controles tipo píldora, tarjetas más curvas. La letra no cambia | El dueño pidió "rounded style" y, consultado, eligió formas más redondas y no una letra redondeada |
| Imágenes de ejercicios incluidas en la app, tomadas de Free Exercise DB (dominio público, Unlicense) | Pedido del dueño, empezando con 5 de prueba. Van dentro de la app para que funcionen sin conexión y las vea cualquiera que la instale. La foto o video que cargue el usuario tiene prioridad |
| Las dos fotos (inicio y fin del movimiento) van una arriba de la otra | Lado a lado quedaban muy chicas en el ancho del teléfono |
| La app se llama GymBro, con ícono nuevo: mancuerna en diagonal con degradé verde → azul → violeta sobre fondo oscuro | Pedido del dueño. El degradé usa los colores de las tres paletas. La base y el formato de copia conservan el nombre viejo para no romper los datos guardados |
| Chevrón a la izquierda, un poco más grande, en todo lo que se despliega | Pedido del dueño: le gusta más que el triángulo y lo quiere del mismo lado en toda la app |
| Barra inferior de Android en un neutro oscuro fijo | Android la pinta con el color del manifiesto, que era el verde de la marca y no puede seguir al tema ni a la paleta. Un neutro oscuro no desentona con ninguno |
| Flecha en las filas de "Progreso por ejercicio" | No se notaba que al tocarlas se abría el gráfico |
| Tres paletas: verde (la original), azul y violeta, cada una con claro y oscuro | Pedido del dueño: la de ahora más dos. Se evitó naranja y rojo como color principal porque ya significan "otras actividades" y "error" |
| El tema y la paleta se recuerdan también fuera de la base | Para pintar con los colores elegidos desde el primer instante al abrir, sin destello verde |

## 14-11-2026 — Primera prueba en el teléfono y pendientes de la revisión

| Decisión | Razón |
|---|---|
| Repositorio público en GitHub Pages, sin el historial personal | Pages gratis exige repo público. El dueño no quiso su historial ni su mail a la vista; el historial se carga restaurando una copia |
| Al terminar el descanso suena además de vibrar; sin notificaciones | Pedido del dueño. Con el teléfono en silencio Android bloquea la vibración; el sonido usa el volumen de multimedia. Rechazó la notificación para el segundo plano |
| La pantalla se apaga durante la sesión y queda así | El bloqueo de pantalla encendida no funcionó en su teléfono; dijo que no le molesta |
| El botón atrás cierra primero hojas y diálogos | Con una hoja abierta, atrás sacaba de la sesión. También quedaban pasos "muertos" después de guardar |
| Editar una sesión guardada reusa la tarjeta de la sesión | Un peso mal tipeado arruinaba el gráfico y solo se podía borrar la sesión entera. Reusar la tarjeta evita una segunda interfaz |
| Las sesiones de días pasados se cargan desde el calendario con la pantalla de sesión normal | Mismo flujo que ya conoce; solo cambia que no hay reloj y la duración se carga a mano |
| Una sesión pasada avanza la rotación solo si es la más nueva | Cargar una sesión vieja no debe mover el "te toca" |
| Si una sesión queda abierta más de 4 horas, al cerrar se pide la duración | Una sesión olvidada quedaba con 20 horas |
| Progreso mira también las reps: a igual peso compara las reps; sin peso sigue reps o tiempo | Con solo el peso máximo, pasar de 80×6 a 80×8 figuraba "igual" y los ejercicios sin carga no tenían seguimiento. Son marcas reales, no fuerza estimada |
| "Series por grupo muscular" siempre visible en Progreso | Pedido del dueño: no quiere tocar para desplegarla (reemplaza la decisión anterior de dejarla colapsada) |
| Etiquetas con acento (bíceps, glúteo, máquina…) solo al mostrar | Las claves guardadas siguen sin acento; los nombres de ejercicios del entrenador no se tocan |
| Sin botón de descanso manual | El dueño lo descartó |
| Recordatorio de copia cada 4 sesiones propias, con "Más tarde" | Todo vive en un solo dispositivo y nada avisaba. Cuatro es más o menos una semana de entrenamiento |
| La copia se sigue descargando al teléfono; sin botón de compartir ni subida automática a Drive | El dueño lo descartó. Lo automático exigiría cuenta de Google y registrar la app |
| Importar plan: botón que copia el pedido para Claude, con el catálogo de quien usa la app | El dueño compartió la app con otras personas que no tienen los archivos del proyecto para pedirle un plan a Claude |

## 14-11-2026 — Ronda de comentarios del dueño sobre la app completa

| Decisión | Razón |
|---|---|
| Bloques colapsados; abrir uno cierra el anterior | Pedido del dueño: menos scroll, foco en un bloque |
| Tilde por bloque, con ajuste para pasarlo a por ejercicio | Pidió por bloque; al notar que eso dejaba sin disparador al cronómetro de descanso, pidió que fuera configurable |
| Cronómetro de descanso solo en modo por ejercicio | Por bloque no hay un momento que lo dispare |
| Reps y peso se escriben a mano, en tabla compacta | Pedido: igual que el editor de planes; los botones +/− ocupaban demasiado |
| RIR, RPE, fallo y calentamiento no se editan en la sesión | Pedido: son parte de la configuración del plan |
| Etiquetas de grupo/equipo en el encabezado del bloque | Pedido: repetidas en cada ejercicio eran ruido |
| Historial por ejercicio en una hoja, sin enlaces | Pedido: es informativo; navegar hacía perder el lugar en la sesión |
| El plan no cambia por lo hecho en la sesión; "actualizar el plan" queda como casilla opcional, desmarcada | El dueño eligió "los del plan, con opción de actualizar" |
| Solo se guardan las series tildadas | Consecuencia del tilde por bloque: lo no tildado se considera no hecho |
| Catálogo agrupado por categoría; filtro detrás de un ícono | Pedido |
| Video/imagen por ejercicio, cargados solo desde Ejercicios | Pedido. Se guardan como Blob local; no entran en la copia de seguridad (JSON) |
| Se quitó la fuerza estimada (e1RM) de toda la app | Necesita RIR o RPE en cada serie y la mayoría no lo tiene: mostraba "+0,0" casi siempre, y con lastre daba números sin sentido. Se reemplazó por el peso máximo real por sesión |
| Progreso: wellness por semana en vez de promedio de 30 días | Un promedio mensual esconde la tendencia, que es lo accionable |
| "Series por grupo muscular" queda colapsada y en enteros | Es una aproximación (factores estimados); se conserva por si sirve al armar planes propios |
| No se agregó carga de entrenamiento (esfuerzo × minutos) | Solo tendría datos de sesiones nuevas y no cambia ninguna decisión hoy |

## 14-11-2026 — Construcción de la app completa

| Decisión | Razón |
|---|---|
| RPE = lo que la app del entrenador llama "nivel de intensidad" (1-10); un solo campo | Confirmado por el dueño y por la vista "See Summary" de la app del entrenador |
| RIR y RPE excluyentes por serie | Así los usa el entrenador: RIR en peso corporal/lastre, RPE en el resto |
| Rotación a demanda, sin fechas | El dueño entrena 4 veces por semana pero los días varían mucho; un calendario fijo quedaba siempre desfasado |
| Wellness antes de cada sesión, 5 preguntas | Pedido; replica lo que ya respondía en la app del entrenador |
| Import por archivo JSON `plan-gym/v1` | El plan es un árbol de 4 niveles; en CSV se aplana mal. Claude lo genera sin ambigüedad |
| El importador nunca crea ejercicios en silencio | Evita que el catálogo se fragmente en variantes del mismo ejercicio |
| Al vincular, el nombre del archivo se guarda como alias | La próxima importación lo reconoce sola |
| Historial previo importado y marcado `importado` / confianza media | Da calendario y progreso desde el día uno, sin esconder que los pesos se leyeron de capturas |
| Tema claro por defecto, con oscuro | Elegido por el dueño |
| CSS a mano, sin Tailwind; sin librería de gráficos | Pocas pantallas con controles propios; menos dependencias, menos fallas |
| Dexie en vez de SQLite WASM | ~10-20 mil filas por año: sobra con IndexedDB y pesa mucho menos |
| Diálogos y descargas propios | La app también corre como artifact de Claude, que bloquea `confirm()` y las descargas directas |

## 10-11-2026 — Diseño inicial

| Decisión | Razón |
|---|---|
| PWA en vez de app nativa | Uso personal, se comparte con un enlace, sin Play Store |
| Datos locales, sin backend | Un usuario; cero infraestructura y cero costo |
| Pesos como entero en gramos | Evita errores de punto flotante (mismo criterio que el dinero en otro proyecto) |
| Plan y registro separados | Permite comparar lo prescripto con lo hecho sin que editar un plan altere el historial |
| Movilidad y activación no suman volumen (`vol: false`) | Si no, el bloque 1 infla las series de cadera e isquios |
| Siglas del entrenador conservadas en los nombres | Son las que el dueño ve en el gimnasio; las seis sin descifrar (I/V, BA, CD, PDB, RR, CC) quedaron así por decisión suya |

El documento de diseño original está en `docs/historico/plan-diseno-v0.5.md`. Lo que contradiga a este archivo o a
`CLAUDE.md` está superado.
