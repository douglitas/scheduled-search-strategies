# positions — 2026-11-29

**ALERTA, y este año la lista cambia: a las tres averías de siempre se suma una
pérdida de capacidad nueva.** (1) **El buscador de `jobs.ac.uk` ha muerto.** Seis
variantes (`?keywords=` con frase entre comillas, `employer=`, ruta directa,
`format=rss`, `/api/search`) devuelven byte a byte el mismo cascarón de 204.068
bytes con un listado genérico de «Latest jobs 1853 jobs»; el sitio se rehízo en
Next.js y no hay endpoint JSON público. Las fichas `/job/<REF>` siguen vivas, así
que `jobs.ac.uk` queda **degradado a verificar, no a buscar**, y la rama 2 pierde
su herramienta principal para el Reino Unido. (2) El **etiquetado de Gmail** sigue
averiado por falta de permiso de modificación en el conector; no se gastó ningún
intento. **Hilos sin etiquetar: uno, `1a213fd7f45b783b`.** (3) El buzón sigue
vacío de alertas **por la misma causa corregible: ninguna de las 51 suscripciones
propuestas está dada de alta.** Pasada A, 0 hilos; pasada B, 1 hilo útil. (4) Lo
que más pesa: `data/owner_status.json` sigue siendo `{}`. **Octava semana sin una
sola marca en la página**, ahora con 127 postdocs y 41 empleos dentro.

Perfil completo (sin `PROFILE-INCOMPLETE` ni `[TODO]`). Remoto correcto, checkout
en `main`, árbol limpio y `git pull --rebase` ya al día. No existía informe de hoy
ni commit ajeno de `positions` fechado hoy: no fue re-disparo. `data/source_inbox.json`
estaba vacío (`[]`): nada que encolar. Las cinco ramas entregaron. Push directo a
`main`, sin rechazo y sin rama de desvío.

## Recuento, tomado de `git diff --stat HEAD~1`

| fichero | cambio |
|---|---|
| `data/postdocs.tsv` | 13 altas (P-0115…P-0127), 24 filas actualizadas (61 líneas + / 24 −) |
| `data/jobs.tsv` | 2 altas (J-0040, J-0041), 10 filas actualizadas (22 + / 10 −) |
| `data/sources.tsv` | 7 fuentes nuevas (SRC-0546…SRC-0552) |
| `data/subscriptions.tsv` | 0 altas |
| `data/inbox_triage.tsv` | 1 fila |
| `data/changelog.tsv` | 49 apuntes |
| `data/action_now.tsv` | sin cambios: mis 2 filas (J-0003, J-0038) y los 69 ajenos idénticos |

**15 altas y 34 filas actualizadas.** Presupuesto de las ramas: 18 + 18 + 22 + 20 +
21 = **99 llamadas** (techo 125), ninguna rama pasó de 25.

## Las tres cosas que merecen acción

1. **P-0122, Associate Bioinformatician — Statistical Genetics, en el Windreich
   Department de Mount Sinai (req. 3044755, Fit 4, VERIFIED), y lo que lo hace
   distinto de todo lo demás de la semana: NO exige doctorado terminado.** GWAS,
   PRS y multiómica sobre el biobanco hospitalario, es decir su línea 1 con su
   línea 2 al lado, y el MD cuenta porque los fenotipos salen de historia
   clínica. Encaja con su disponibilidad real de mediados de 2027, no con la de
   2028. Queda por resolver salario (no publicado) y visado. **No está en
   `action_now`, y eso es la regla del contrato, no un fallo:** al no tener plazo
   publicado, el selector sólo admite Fit 5, y su competencia es HIGH. Si esta
   semana se mira una sola fila, es ésta.
2. **La Comunitat Valenciana estaba mal diagnosticada y con eso se cierra el mapa
   administrativo español completo: 17 CCAA más el INGESA.** No era un 404 de
   ruta: `san.gva.es` **sin `www` tiene el certificado TLS caducado**, y con `www`
   responde 200 — la misma lección que el INGESA pero al revés. Alta **J-0040**
   (Fit 4, VERIFIED), con el mecanismo leído en Tier 1: listas abiertas y
   permanentes por ediciones (vigente la 25), inscripción permanente que alimenta
   la «Edición futura» y listas de reserva sólo para quien se inscribe por
   primera vez y sólo en categorías **deficitarias**. Sube SRC-0053 de LIKELY a
   VERIFIED. Lo que falta sólo lo resuelve ella: entrar con certificado o Cl@ve y
   ver si «Laboratorio Clínico» ya figura como categoría y si es deficitaria.
3. **P-0119, Functional Epidemiology Lab de Magdalena Janecka en NYU Langone
   (Fit 4): el mejor encaje intelectual del mes y no es candidatura, es contacto.**
   Epidemiología psiquiátrica y perinatal sobre más de 13 millones de nacimientos
   enlazados, pidiendo expresamente *polygenic scores*, diseños familiares y
   *Mendelian randomization* en R o Python: cruza sus líneas 2 y 3 y su MD pesa
   por los registros de medicación. **Exige doctorado defendido**, así que queda
   fuera de `action_now` por la regla de elegibilidad y lo que corresponde es
   escribir a la PI para 2028. Conflicto de fechas declarado en su fila: el portal
   dice 19-01-2027 y el cuerpo del anuncio «by January 1».

## Lo que cerró: seis cierres, todos con evidencia dura

- **P-0111, P-0103 y P-0089** (Queen Mary ×2 y UCL): HTTP 404 en `jobs.ac.uk` con
  el texto «The job you were looking for may also have closed».
- **P-0036** (KCL, Maternal Sleep): 404 en la **propia página de KCL**, Tier 1, por
  eso Confidence VERIFIED. Resuelto el choque con la rama 3, que lo cerraba con
  evidencia más débil (el buscador propio sin resultados).
- **P-0087** (St. Jude): cartel literal «This job has expired».
- **P-0035 y P-0080** (Broad): 404 en las fichas de Avature. **P-0010** (CRG): se
  encontró la ruta viva y el puesto ya no está.

**Hallazgo de método que vale más que los seis cierres**: `jobs.ac.uk` ya no deja
cartel de expirado, **borra la ficha**, así que un 404 en `/job/<REF>` ES la prueba
de cierre y no un bloqueo. Conviene no volver a leerlo como fallo.

Siguen abiertas y confirmadas: **P-0112** (UEA) y **P-0083** (IDIS Santiago), las
dos **vencen mañana 30-11**; **P-0099** y **P-0098** (Southampton, 3 y 4-12), y
**P-0069** (Dana-Farber, 8-12). **J-0033** (VHIR) no ha cerrado y vence mañana.

## Tres choques entre ramas, resueltos a la vista

- **P-0112**: ramas 1 y 2 la verificaron por separado con el mismo `validThrough`.
  Gana la rama 1 porque además fija Confidence.
- **P-0036**: gana la rama 2 por tener Tier 1 (el 404 de `kcl.ac.uk`) frente al
  buscador vacío de la rama 3.
- **P-0083**: gana la rama 5, que es la única con evidencia de hoy — la oferta
  **sigue publicada en el tablón de la ESHG**. Pero la Tier 1 (`aegh.org`) no se
  pudo reabrir, así que **Status OPEN con Confidence LIKELY, no VERIFIED**, y el
  plazo del 30-11 sigue siendo el leído en la AEGH el 19-10. Escrito así en su
  `Source_Note`.

## EURAXESS: el barrido de ids funcionó, y midió su propio rendimiento

Ejecutado el plan que dejó la pasada anterior, con **tres correcciones que lo
habrían dejado en cero otra vez**: (a) el `<title>` de toda ficha es el genérico
«Jobs and Career Opportunities in Europe» — **el título real está en
`<meta property=og:title>`**; (b) hay límite de ritmo, a 1 petición/0,35 s el 93%
cae en HTTP 429 y a 1 cada 2 s con `--retry 2 --retry-delay 9` pasa el 90%; (c) el
rótulo **«STATUS: EXPIRED» sale en las 145 fichas leídas, también en las de plazo
en 2027: NO es señal de caducidad**, y SRC-0304 y SRC-0430 lo dan por bueno — hay
que corregir esas dos notas.
Cobertura: ids 482217 → 483854, unos 1.637 nuevos, 145 fichas leídas. **Rendimiento
medido: 1 fila de Fit 3 y ninguna de Fit 4-5.** La única alta de interés es P-0115,
una *Faculty Position in Genetic Epidemiology and Statistical Genetics* en la
Universidad de Tsukuba, contrato permanente y su línea 1 clavada, pero **cierra
mañana** y presupone doctorado defendido: vale como grupo al que escribir en
2027-28, con el gancho de que ya estuvo tres meses en Japón. Queda la decisión
consciente para la semana que viene: **si EURAXESS merece 3 de las 20 llamadas
dado ese rendimiento.**

## Birmingham: el encargo estructural, confirmado y descartado

La hipótesis de la semana pasada era buena y resultó **inútil**. «A PhD (or near
completion)» es plantilla literal de las *person specifications* de Grade 7 de
Birmingham, idéntica en purificación de proteínas, cromatina y criminología. Y el
detalle que la mata: un anuncio añade que **«Candidates nearing completion must
have completed their PhD viva/defence before starting the position»**. En
Birmingham el doctorado inminente no le abre la puerta. De lo abierto hoy, nada es
genética estadística. **Cerrado como ángulo.** El subproducto sí sirve: la **REST de
Oracle Recruiting de Birmingham** (`edzz.fa.em3.oraclecloud.com`, `siteNumber=CX_1`),
Tier 1, con el anuncio íntegro en `ExternalDescriptionStr` y el plazo en
`ExternalPostedEndDate`, que es el camino a replicar en el resto de universidades
británicas ahora que el buscador murió.

## El BOE, octava semana en blanco, y una idea nueva refutada

Los seis sumarios del 23 al 28-11 leídos por la API de datos abiertos (HTTP 200):
**cero «genética», cero «Laboratorio Clínico», cero «programa formativo»**. Ni
DG/91/26 ni DG/90/26: **no hay vía transitoria**. J-0003 sigue PENDING con
`Deadline` vacía a propósito. Y una idea nueva probada y refutada que **agota
definitivamente Asturias (J-0017) y Cantabria (J-0028)**: el BOE **no sirve de
rodeo a los boletines autonómicos** — `/ccaa/`, `/ccaa/bopa/` y `/ccaa/boc/` dan
403 y no hay API autonómica. Las dos pasan a ser tarea de navegador para ella.

## Lo que no se pudo verificar o alcanzar, con el error exacto

- **La vía australiana sigue cerrada por tablero, sexta semana.** Estrenada la API
  de Seek: `seek.com.au/api/chalice-search/v4/search` → **403** con 50.450 bytes de
  página antirrobot. Se suma a `unijobs.com.au` y al listado Australasia.
- **Tableros académicos caídos de un intento**: `findapostdoc.com/search/` → 403
  (5.739 B); `academicpositions.com/find-jobs` → 403 (5.731 B); `higheredjobs.com/
  search/default.cfm` → 200 pero **212 bytes vacíos**; `api.academictransfer.com`
  → **401**, la API existe y la descubre su propio HTML pero exige OAuth (su HTML
  `?q=` sí sirve).
- **deCODE, conflicto declarado**: `decode.com/careers` da connection reset y **la
  API de Workday de Amgen no publica ninguna vacante de deCODE**, así que P-0020 y
  P-0066 bajan a UNKNOWN/UNVERIFIED en vez de darse por vivas.
- **El `/SearchJobs/<término>` de Avature del Broad ya NO lista** (36,5 KB de
  cascarón sin un solo enlace); las fichas `JobDetail` individuales sí discriminan
  200 de 404. El patrón del informe anterior queda corregido.
- **P-0011 (Einstein)** pasa a UNKNOWN/UNVERIFIED, como propuso la rama 3 anterior:
  el portal sigue en JavaScript y sólo se cierra con navegador.
- **Cardiff, cuarto intento**: `vacancy-detail.aspx`, `vacancy.aspx` y
  `vacancy-view.aspx?VacancyID=` → 404; sólo `vacancy-apply.aspx` responde y es un
  formulario JavaScript sin título; `?Keywords=` se ignora. P-0125 queda UNVERIFIED
  sin poder decir ni a qué escuela pertenece.
- **KCL no es un bloqueo, es que no hay nada**: `?term=SGDP` y `?term=sleep` dan 200
  con cero resultados (`?term=genetics` sí devuelve 10 enlaces).
- **ELIXIR**, puerta nueva estrenada: 403 de Cloudflare («Just a moment…»).
- **Greenhouse no es el ATS de las empresas de genómica**: los cinco *slugs*
  probados en una sola llamada (invitae, congenica, colorhealth, genomicsengland,
  23andme) dan 404. El tenant adivinado de Regeneron, también 404.
- **`neurojobs.sfn.org`** → HTTP 202 con 0 bytes, tercera semana.
- **Fichas 167, 168 y 170 del tablón de la ESHG** → 200 con ficha **vacía**: las
  entradas retiradas se borran del plugin y no son recuperables.
- **El sector 3 del perfil (MSL, medical writing, MedComms) no se tocó** por
  presupuesto de la rama 4: el único sondeo fue «medical writer» contra Illumina y
  falló porque su `searchText` es difuso. Queda dicho, no disimulado.

## El conflicto de la ESHG: cerrado como no reconstruible, que no es lo mismo que pendiente

El tablón tenía 5 entradas el 25-10 y 4 el 22-11. Hoy tiene **6: 166, 169, 171,
172, 176 y 177**. Los cuatro ids del 22-11 siguen todos ahí, así que la retirada
estaba en un hueco igual o anterior a 172; probados 167, 168 y 170, los tres dan
ficha vacía. **Título y empleador son irrecuperables: el conflicto queda declarado
no reconstruible y se cierra.** El arreglo, ya anotado para los lunes siguientes:
**apuntar título + id, no sólo el id**. Del tablón salió además J-0041, el médico
especialista en medicina genética del LNS de Luxemburgo (Réf 686, CDD de 2 años),
verificado en Tier 1 y **no elegible** (exige título de genética médica y francés o
alemán clínico).

## Filas suyas cuyos hechos cambiaron bajo ella

**Ninguna**, y por la misma razón que las siete semanas anteriores:
`data/owner_status.json` es `{}`. Ninguna de las 34 actualizaciones de hoy pisa una
decisión suya, porque todavía no hay decisiones.

## Suscripciones

**51 filas, las 51 PENDING** por la definición del contrato (TSV en TODO y sin marca
en `owner_status.json`). **Cero altas esta semana, y a propósito**: las cinco ramas
buscaron y ninguna leyó una URL de alta nueva. La Schizophrenia Research Society es
legible y tiene seis ofertas, pero **no ofrece alerta ni boletín**; el LNS tampoco.
No se inventan URLs. **Sigue pendiente, cuarta semana**: la alerta de **SfN
NeuroJobs**, que probablemente sólo se dé de alta a mano o escribiendo a
`profdev@sfn.org`. Lo más rentable que podría activar ella sola en cinco minutos:
las **alertas de empleo por correo de LinkedIn**, que es hoy el único canal vivo
del buzón — la única fila de `inbox_triage` de esta semana salió de un resumen de
notificaciones de LinkedIn.

## Dos cosas de higiene de datos

1. **La regla del tamaño, otra vez, y no es trabajo de la rutina**: `postdocs.tsv`
   va por **286 KB** y `jobs.tsv` por **149 KB**, casi cinco y dos veces y media el
   umbral de ~60 KB. Partir un fichero exige cambiar `tools/build_page.py` y
   `tools/build_xlsx.py` en el mismo commit, y el contrato prohíbe hacerlo
   desatendido al final de una pasada. **Es trabajo de la dueña y lleva semanas
   pendiente.**
2. **`Competition_Level` se mantuvo limpio**: las 15 altas de hoy traen sólo
   LOW/MEDIUM/HIGH/UNKNOWN y el Fit como entero desnudo. La normalización de la
   semana pasada no se ha vuelto a romper.

## Qué perseguiría la semana que viene con más presupuesto

Por orden de rentabilidad: **replicar el patrón Oracle REST** en las universidades
británicas e instituciones diana, que es lo que sustituye al buscador muerto de
`jobs.ac.uk`; **cribar los 19 PDRA vivos de Edimburgo y las fichas opacas
`Postdoctoral Fellow-MSH-*` de Mount Sinai**, las dos cosechas a medias de la rama
3; **estrenar EURES** (`ec.europa.eu/eures`, con API propia y los 27 estados), la
puerta de la UE más prometedora sin probar; **abrir las dos fichas de EURAXESS ya
identificadas**, 483470 (Italia, diagnóstico molecular descentralizado, de verdad
adyacente a su Medicina de Laboratorio, plazo 24-12) y 483810 (Chequia, plazo
3-1-2027); **corregir las notas de SRC-0304 y SRC-0430** por el falso «STATUS:
EXPIRED»; **tocar por fin el sector 3**, comunicación científica, que lleva dos
semanas cayéndose del presupuesto; **Erasmus MC, VU/NTR, QIMR y España**, que la
rama 3 no alcanzó; y **pasar a CLOSED P-0083, P-0112 y J-0033 sin gastar una
llamada**, que vencen mañana.
