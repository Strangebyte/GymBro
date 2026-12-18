# GymBro

La app se llama **GymBro** (antes "Gym Log"). Por compatibilidad con datos ya guardados, siguen con el nombre
viejo y **no se cambian**: la base `gym-log-v2`, el formato de copia `gym-log-backup/v2` y la clave `gl-aspecto`.

App de entrenamiento personal: planes por día, registro de series, wellness, otras actividades,
calendario y progreso. PWA en React que guarda todo en el dispositivo (IndexedDB). Sin backend ni cuentas.
La usa él en Android; a lo sumo la comparte con alguien más. No es un producto para vender.

Estado y pendientes: `PROJECT_STATUS.md`. Por qué cada cosa es como es: `docs/DECISIONES.md`.

## Comandos

```bash
npm install
npm run dev          # desarrollo en http://localhost:5173
npm run build        # typecheck + compila a dist/
npm run typecheck
npm run seed         # regenera src/seed.json, src/seed-historial.json y data/*.json (solo en la PC del dueño)
npm run test:e2e     # requiere dist/ y: pip install playwright && playwright install chromium
```

Antes de dar algo por terminado: `npm run build && npm run test:e2e`. Las 212 verificaciones tienen que pasar
y no puede haber errores de consola. Si cambiás un flujo, actualizá `tests/e2e.py` en el mismo cambio.

## Cómo trabajar

- Español rioplatense, directo y conciso. Toda la interfaz está en español (voseo: "elegí", "tocá").
- Explicar las decisiones por su efecto, no por su mecánica.
- **Ante una duda sobre qué se pide, preguntar antes de construir.** Lo que es criterio técnico, decidirlo y avisar.
- Separar lo verificado de lo inferido y decir qué no se probó.
- Ser crítico con lo que se agrega: si algo no aporta, no hacerlo y decir por qué.
- **El repositorio es público y no lleva datos personales** (nombre, apodo, mail, usuario, ciudades, otras personas, otros
  proyectos). En la documentación, quien usa y decide sobre la app es "el dueño". No escribir esos datos en archivos
  ni en mensajes de commit.

## Mapa del código

```
src/
  db.ts        Esquema Dexie, tipos, ajustes, carga inicial (seed), copia de seguridad
  seed.json    Generado (catálogo). NO editar a mano: sale de tools/seed/gen.py
  seed-plan.json, seed-historial.json  Generados. Plan e historial del dueño, opcionales y fuera del repo (ver abajo)
  lib.ts       Formato de series y fechas, búsqueda, categorías, consultas de historial, guardarArchivo
  actions.ts   Ciclo de vida de la sesión, operaciones sobre planes, alta de ejercicios
  plan.ts      Formato plan-gym/v1: leer, validar, mapear ejercicios, guardar, exportar
  ui.tsx       Navegación (NavCtx), diálogos, Sheet, Stepper, Chips, Catalogo, Picker, HistorialLista, MediaView
  App.tsx      Pila de pantallas, pestañas, tema, botón atrás, restauración de scroll
  screens/
    Today.tsx      Hoy + preguntas de wellness
    Session.tsx    Sesión en curso + cierre
    Calendar.tsx   Calendario, formulario de actividad, detalle de sesión
    Plans.tsx      Lista de planes, detalle, editor de día, importador
    Exercises.tsx  Catálogo, ficha, formulario (incluye video/imagen)
    Progress.tsx   Progreso + GraficoPesos
    More.tsx       Ajustes
tools/seed/    Generador de datos iniciales (Python, privado), catálogo base y armar_copia.py (copia completa del dueño)
tools/imagenes/  gen.py baja y arma las imágenes incluidas de ejercicios (requiere Pillow y conexión)
tools/nombres/  gen.py arma privado/nombres-ejercicios.xlsx (propuesta de nombres y alias); aplicar.py convierte la revisión
               del dueño en tools/seed/catalogo-cambios.json (requieren openpyxl)
tools/logo/    gen.py dibuja el ícono (public/icon-*.png); requiere Pillow
tests/         e2e.py (Playwright, Python) y fixtures
data/          Catálogo en JSON legible (generado)
docs/          Decisiones, formato de plan, deploy, fuentes, histórico
```

## Modelo de datos (IndexedDB vía Dexie, base `gym-log-v2`)

| Tabla | Qué guarda |
|---|---|
| `exercises` | Catálogo. `vol:false` = movilidad/activación. `lastre` = el peso es el agregado. `alias[]` para reconocer nombres al importar. `nota_propia`: la nota que el usuario deja en la sesión |
| `plans` | Plan. `activo` (uno solo) y `cursor` (índice del próximo día de la rotación) |
| `planDays` | Día de un plan. `bloques[]` anidados: bloque → ejercicios → series prescriptas (`PSet`) |
| `sessions` | Sesión de gym. `estado`, `wellness` (5 ítems 1-5), `srpe`, `origen: app \| importado` |
| `setLogs` | Una fila por serie de una sesión. `hecha`, `plan` (copia de lo prescripto), `confianza` |
| `activities` | Otras actividades físicas (pádel, correr…) |
| `media` | Video o imagen por ejercicio (Blob). No entra en la copia de seguridad |
| `pesoCorporal` | Peso corporal, optativo, uno por día (`&fecha`). Va en la copia; las copias viejas sin esta tabla se restauran igual |
| `medidas` | Perímetros del cuerpo de un día (`mm`: medida → milímetros), cada uno optativo, uno por día. Misma regla de copia |
| `meta` | `settings`, `seeded` |

## Reglas del dominio — no romper

- **Pesos en gramos enteros** (`peso_g`). Convertir solo al mostrar o al leer un campo, siempre con las funciones de
  lib.ts (`pesoTxt`, `pesoDesdeTexto`, `fmtPeso`, `enUnidad`, `unidadPeso`): respetan el ajuste `unidad` (kg o lb). Nunca
  escribir "kg" ni dividir por 1000 en una pantalla. El formato de plan (`peso_kg`) y la copia de seguridad van en kg/gramos
  siempre, sin importar la unidad elegida.
- **Dos pesas** (`dos_pesas`): en los ejercicios con dos mancuernas o kettlebells se anota el peso de una sola y se
  muestra "kg c/u" (`rotuloPeso`). No convierte nada: es solo el rótulo, para que todos carguen igual.
- **Técnicas por serie** (`tec`: myo-reps, rest-pause o drop set) se configuran en el plan, no en la sesión. En la sesión
  se cargan los "tramos" (`tramos`: reps de cada mini-serie o pausa; peso y reps de cada bajada) en una ventana aparte
  que se abre desde "objetivo" (pedido del dueño: en la tabla quedaba desprolijo). Hasta 3 más de lo prescripto
  (máximo 10) y se puede quitar cualquiera; `tramos` sin definir = sin cargar todavía.
  Progreso y "series por grupo" cuentan solo la serie principal (reps/peso_g): así una serie con técnica se compara con
  una normal y no infla el volumen.
- **El plan y el registro son tablas separadas.** Nada de lo que pasa en una sesión modifica el plan, salvo dos
  acciones explícitas: la casilla "Actualizar el plan con los pesos y reps de hoy" al cerrar (desmarcada por defecto),
  y corregirla después desde la sesión guardada ("Actualizó el plan: Sí / No", `planDeSesion` y `cambiarPlan` en
  actions.ts). Las dos solo tocan peso/reps/segundos de series que coinciden por ejercicio, bloque, orden y serie, y
  nunca la rotación. Corregir después: solo en la última sesión completada de ese día, con una vista previa de lo que
  cambia. Deshacer vuelve a lo que el plan prescribía al empezar (la copia `plan` de cada serie) y no toca los números
  que se cambiaron a mano en el editor después.
- **Prescripción serie por serie.** No colapsar a "3×8": las series ascendentes son normales.
- **RIR y RPE son excluyentes** en una misma serie. RIR 0 = fallo; RPE 10 = fallo. El RPE es lo que la app del entrenador
  mostraba como "nivel de intensidad".
- **Toda serie tiene al menos una variable**: reps, tiempo, peso, RIR o RPE (`setValido`).
- **Solo se guardan las series tildadas.** Al cerrar, las no tildadas se descartan.
- **Rotación sin fechas.** La app sugiere `plan.cursor`; el usuario puede elegir otro día. El cursor avanza al
  guardar una sesión. No hay calendario de sesiones futuras.
- **Sesiones cargadas después** (`retro: true`, desde el calendario): usan la misma pantalla de sesión, sin reloj;
  la duración se carga a mano al cerrar.
- **Duración a mano al cerrar:** si el reloj siguió corriendo (se olvidó de terminarla), "Cambiar" en la duración deja
  ponerla en minutos; con más de 4 horas abierta se pide sola. El fin se guarda como inicio + duración. La rotación solo avanza si no hay sesiones completadas con fecha posterior.
- **Editar una sesión guardada** (detalle → Editar) cambia fecha, duración, esfuerzo, notas y series. Nunca toca
  el plan ni la rotación. Al salir se descartan las series sin datos. Los bloques se ven como en la sesión:
  colapsados, con el mismo encabezado (`EncabezadoBloque` en Session.tsx) y uno abierto por vez.
- **Datos importados** (`origen: 'importado'`, `confianza: 'media'`): pesos leídos de capturas. Avisarlo donde
  se muestren.
- **Al entrenar solo se ven nombres del catálogo.** El importador obliga a crear o vincular lo desconocido.
  Crear con un nombre que ya existe usa ese ejercicio en vez de duplicarlo. El selector de "Vincular" no da de
  alta ejercicios. El archivo puede traer `grupo` (opcional) para los ejercicios que no están en el catálogo.

## Reglas de interfaz acordadas con el dueño

- Sesión: bloques colapsados al entrar; abrir uno cierra el anterior. El bloque abierto y el scroll se
  conservan al ir y volver de otra pantalla. Al completar un bloque con el tilde (el del bloque o el del último
  ejercicio que le faltaba) se cierra solo.
- Tilde de "hecho" por bloque (por defecto) o por ejercicio (ajuste `tilde`). **No hay cronómetro de descanso**: se
  sacó el 20-11-2026 porque solo arrancaba al terminar un ejercicio entero. El encabezado del bloque no lleva
  contador de series (lo pidió sacar).
- En la sesión, reps y peso se escriben a mano en una tabla compacta (recuadros de 32 px de alto, pedido del dueño).
  RIR, RPE, fallo y calentamiento **no** se editan ahí: se configuran en el plan y se ven como "objetivo".
- Nota propia por ejercicio (`nota_propia`, `<NotaPropia>` en Session.tsx): se escribe en la sesión con "+ Nota", queda en
  el ejercicio (no en el plan ni en la sesión) y aparece cada vez que toca, hasta que se borra (✕, con confirmación).
  Tocarla la corrige; también se ve en la ficha. Es aparte de `notas` porque 11 ejercicios de fábrica traen notas
  internas del catálogo. En la tarjeta, la nota del día del plan se rotula "Nota del plan".
- Salir de algo con datos sin guardar pregunta "Guardar / Salir sin guardar / Seguir editando" (pedido del dueño, en todos
  lados): editor de días, formulario de ejercicio, otra actividad, revisión al importar ("¿Importar el plan?") y las hojas
  de peso y medidas. Sin cambios, sale sin preguntar. "Terminar sesión" no pregunta: recuerda lo cargado si se vuelve a
  la sesión (ahí "Guardar" sería terminarla). Lo que se guarda solo (sesión, editar una sesión, ajustes) no necesita.
- Enter en una tabla de series (sesión y editor de días) pasa al mismo campo de la serie de abajo; en la última, cierra
  el teclado (`bajarConEnter` en ui.tsx). Los campos llevan `enterKeyHint="enter"`: con "siguiente", Android salta
  solo al campo de al lado y la página no se entera.
- Pantalla siempre encendida durante la sesión (`mantenerPantalla` en lib.ts, ajuste `pantalla`, activado por
  defecto). El teléfono la suelta al bloquearse o al salir de la app: se vuelve a pedir al volver.
- Las etiquetas de grupo y equipo van en el encabezado del bloque, no en cada ejercicio.
- Historial de un ejercicio: lista informativa, sin enlaces.
- Catálogo agrupado por categoría (`categoria()` en lib.ts), con filtro detrás de un ícono junto al buscador.
- Imágenes incluidas: `src/ejercicios-img/<slug>.webp` (las arma `tools/imagenes/gen.py` desde Free Exercise DB,
  dominio público). Se muestran si el usuario no cargó una propia; la propia siempre tiene prioridad. Hay 109 de
  215; los candidatos dudosos están anotados en ese mismo archivo, sin incluir. No bajar imágenes de otras fuentes
  sin revisar la licencia.
- Estilo de formas redondas (pedido por el dueño): botones, chips y controles tipo píldora; tarjetas con
  `--radius: 22px`. Mantenerlo en lo nuevo.
- Video/imagen: se cargan desde la ficha del ejercicio (tocando el recuadro vacío) o al crear o editarlo. En la
  sesión solo se ven (botón ▶).
- Recordatorio de copia en Hoy cada 3 meses: desde la última copia (`settings.ultima_copia`; si nunca hizo una, desde
  su primera sesión), y solo si hay sesiones propias que no están en una copia (`settings.copia_hasta`).
  "Recordámelo en 3 meses" lo corre otros 3 meses (`settings.copia_aviso`).
- Importar plan: primero se elige "Ya tengo un plan" o "Quiero que una IA me arme un plan". En las dos se puede
  subir el archivo .json o copiar un pedido para la IA y pegar la respuesta; cambia el pedido (`pedidoParaIA` en
  plan.ts, modos `convertir` y `crear`: los dos llevan formato + reglas + catálogo de esa persona). En `crear`, la IA
  elige los ejercicios que quiera: la lista es solo para que use el mismo nombre (pedido del dueño). Al revisar los
  ejercicios que no están, "Crear nuevo" confirma y pliega el nombre y el músculo en una línea que se puede reabrir. Si cambia el
  formato, actualizar ese texto, `EJEMPLO_PLAN` y `docs/formato-plan-gym.md` juntos.
- Grupos, equipamiento y patrones se muestran con `etiqueta()` (lib.ts): con acento y mayúscula inicial. Las listas
  (`GRUPOS`, `EQUIPOS`, `PATRONES`) son las acordadas con el dueño el 16-11-2026: 15 grupos (un solo "Movilidad", un solo
  "Hombros", "Espalda" con trapecio, "Aductores y abductores" juntos, más "Antebrazos" y "Lumbares"), un solo patrón
  "Core", y el patrón escondido en el formulario detrás de "Más opciones". Las claves viejas se convierten con
  `GRUPO_NUEVO` y `PATRON_NUEVO` (db.ts).
- Editor de un día del plan: igual que la sesión. Bloques colapsados (con grupos y equipamiento en el
  encabezado, lo mismo que se ve al entrenar), abrir uno cierra el otro, tabla compacta y acciones como enlaces. La nota del ejercicio aparece
  solo si tiene una o si se toca "+ Nota". Los cambios quedan en un borrador: se guardan con el botón "Guardar"
  (arriba a la derecha), y salir con cambios sin guardar pregunta "Guardar / Salir sin guardar / Seguir editando".
- Apariencia: tema claro/oscuro y paleta (`verde`, `azul`, `violeta`). Una paleta nueva son dos bloques en
  styles.css (`[data-paleta]` claro y oscuro) y una opción en Ajustes; el naranja queda reservado para "otras
  actividades" y el rojo para errores.
- Músculos secundarios: los de fábrica están en el catálogo (revisión 8); en el formulario se eligen en "Más
  opciones" y cada uno suma media serie.
- Progreso: peso corporal y medidas del cuerpo (optativos, uno por día, con gráfico; las medidas en cm con una
  explicación de cómo tomar cada una). "Series por grupo muscular" va siempre visible. El progreso por ejercicio usa `progresoDe` (lib.ts):
  peso más alto y sus reps; a igual peso compara reps; sin peso, reps o tiempo.
- Bloques de la sesión y del editor de días: se abren y cierran con transición (`<Desplegable>`). Al abrir uno tocándolo,
  la pantalla lo deja arriba, debajo de la barra (`alinearArriba`); el que estaba abierto se cierra sin animar.
- Todo lo que se despliega lleva `<Chevron>` (ui.tsx) **a la izquierda**: bloques de la sesión, filas de Progreso,
  ayudas. No usar triángulos ▸ ▾.
- Escalas de esfuerzo del 1 al 10 (cierre de sesión, editar sesión, otras actividades): `<Escala10>` (ui.tsx), dos filas
  de 5 que entran en la pantalla. No usar una fila que haya que deslizar.
- Fechas `dd/mm/yyyy`. Decimales con coma. Excepción pedida por el dueño: "Últ. vez (dd/mm)" en la tarjeta de la
  sesión, que además no se corta: ocupa las líneas que necesite.

## Trampas técnicas

- **Inputs de texto ligados a la base: no controlados.** Usar `defaultValue` + `onBlur` (con `key` para
  forzar el remonte). Un input controlado cuyo valor viene de `useLiveQuery` pierde caracteres al tipear,
  porque el valor vuelve asíncrono. Ver `PlanDayScreen` y `Tarjeta` en Session.
- **Sin `alert`, `confirm` ni `prompt`.** Usar `useDialogos()` (`confirmar`, `avisar`).
- **Descargas solo con `guardarArchivo()`** (lib.ts): dentro de Claude usa la capacidad `downloads`; fuera,
  una descarga normal.
- **La app también corre como artifact de Claude** (iframe aislado): ahí no hay service worker, ni historial
  del navegador, ni garantía de almacenamiento, y no se cargan recursos remotos. Por eso: nada de CDNs ni
  fuentes externas, y el historial (`pushState`) solo se usa fuera de un iframe (`CON_HISTORIAL` en ui.tsx).
- **Cambios en el catálogo de fábrica** (nombres, alias, ejercicios nuevos, fusionados o retirados): van en
  `tools/seed/catalogo-cambios.json` subiendo `rev`, y después `npm run seed`. La app los aplica una vez por
  revisión en los teléfonos ya instalados (`actualizarCatalogo` en db.ts), reconociendo cada ejercicio por su
  `slug`, que **nunca se cambia** aunque cambie el nombre. El nombre viejo siempre queda como alias. Un ejercicio
  retirado que tiene historial se archiva, no se borra, salvo que el dueño pida borrarlo del todo (`eliminar`: se va con
  sus series y sale de los planes). Los ejercicios que el usuario creó (`custom`) o modificó desde la app (`editado`)
  no se pisan: solo reciben los alias nuevos.
- **Cambios de esquema:** agregar `this.version(N+1).stores(...)` en db.ts, con `.upgrade()` si hay que
  transformar datos. Nunca editar una versión ya publicada: el usuario tiene datos reales.
- **iPhone agranda la pantalla** al tocar un campo con letra de menos de 16px. Por eso styles.css fuerza 16px en
  todos los campos solo en iOS (`@supports (-webkit-touch-callout: none)`). No sacarlo.
- **Hooks antes de cualquier `return`** condicional (las pantallas devuelven "Cargando…" temprano).
- **Pantallas con cambios sin guardar:** `useGuardarAlSalir(sucio, guardar, texto)` (ui.tsx, sobre `useGuardiaSalida`)
  intercepta la flecha de volver y el botón atrás del teléfono y hace la pregunta. `guardar` tiene que llamar a
  `sinGuardia()` antes de `nav.volver()` (lo mismo cualquier salida por botón, como "Borrar"). Para saber si hay cambios,
  comparar contra una foto tomada al cargar (no marcar "sucio" al pasar por un campo). `useDialogos().elegir()` es el
  diálogo de dos acciones más cancelar.
- **Hojas con datos para guardar:** `<Sheet sucio onGuardar>` pregunta al cerrarla con ✕, tocando afuera o con el botón
  atrás (`useCapa` recibe `seguirAbierta` para no cerrarla mientras pregunta).
- **Hojas y diálogos** fijan el fondo (`useFondoFijo`) y se registran para el botón atrás (`useCapa`). Si se
  agrega otro overlay, usar los dos.
- **Botón atrás** (`atras` en ui.tsx): cada pantalla apilada y cada overlay abierto es una entrada del historial
  del navegador. Lo que la app cierra por su cuenta se descuenta con `atras.quitar()`, y ese `popstate` se
  ignora. No llamar a `history.back()` ni `pushState` directamente desde las pantallas.
- **Ni el plan ni el historial del dueño están en el repositorio** (que es público): `src/seed-plan.json`,
  `src/seed-historial.json`, `tools/seed/gen.py`, `docs/fuentes/*.md` y `privado/` están en `.gitignore` y existen solo
  en la PC del dueño. `db.ts` los carga con `import.meta.glob`, así que compila con o sin ellos. La versión publicada
  arranca sin planes ni sesiones (el dueño lo pidió: no quiere que a otros les aparezca su plan); lo de él se carga
  restaurando una copia. Las pruebas e2e necesitan los dos archivos: solo pasan en esta PC. Nunca sacarlos del
  `.gitignore`.
- **Cargar historial nuevo del dueño** (extracciones de la app del entrenador): las fuentes van a `docs/fuentes/`
  (privado), las sesiones a `HIST_NUEVAS` y los planes a `PLAN_SEMANA` en `tools/seed/gen.py` (privado), los ejercicios
  nuevos al catálogo (`tools/nombres/aplicar.py`, nueva revisión). `npm run seed` y después
  `python tools/seed/armar_copia.py privado/plan-….json`: arma `privado/gymbro-copia-AAAA-MM-DD.json` sin publicar nada,
  y el dueño la restaura en el teléfono (reemplaza todo). `src/seed-historial.json` es solo el de las pruebas (hasta el
  11-11); el completo está en `privado/seed-historial-completo.json`. Solo se carga lo que figura en la fuente.
- `tests/e2e.py` fija la fecha en 14-11-2026 porque el historial sembrado es relativo a esa fecha.
- `tsconfig` tiene `noUnusedLocals` y `noUnusedParameters`: el build falla con imports sin usar.

## Qué no hacer

- No agregar backend, cuentas ni sincronización sin que el dueño lo pida.
- No sumar dependencias para algo que se resuelve en pocas líneas (hoy: react, react-dom, dexie,
  dexie-react-hooks; sin framework de CSS ni librería de gráficos).
- No reintroducir la "fuerza estimada" (e1RM): se sacó a propósito. Ver `docs/DECISIONES.md`.
