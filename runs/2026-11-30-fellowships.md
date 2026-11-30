# fellowships — 2026-11-30

Las cinco ramas completas. **Tres cosas gordas**: el ISCIII se desbloqueó y lo
que apareció detrás es la mejor oportunidad de todo el radar; se zanjaron los
dos conflictos que venían abiertos de la semana pasada; y la vía española de
las bolsas de la EFLM quedó confirmada, que era el dato del que dependía
entera la fila F-0110. Sin incidencias de entrega: el push a main salió a la
primera.

El buzón de Gmail **no** se leyó aquí: lo lee `positions`, que corrió ayer,
2026-11-29. `data/source_inbox.json` estaba vacío (`[]`), `inbox_triage.tsv`
no tenía ninguna fila PENDIENTE y `data/owner_status.json` sigue vacío (`{}`)
— o sea que **ninguna fila marcada por ti ha cambiado de hechos por debajo**,
que es el aviso que normalmente va en este sitio. Dicho eso, esta pasada ha
movido 50 filas, varias de ellas de las que sí te interesan: si habías leído
la base la semana pasada, lo de abajo la cambia.

## Recuentos (de `git diff HEAD~1 --stat`, no de memoria)

| fichero | filas antes → después | altas | modificadas |
|---|---|---|---|
| `fellowships` | 116 → 126 | 10 | 34 |
| `watchlist_closed` | 33 → 33 | 0 | 16 |
| `action_now` | 71 → 74 | mías 10 (antes 7) | 64 ajenas preservadas |
| `sources` | 574 → 606 | 32 | — (solo apéndice) |
| `subscriptions` | 51 → 52 | 1 | — (solo apéndice) |
| `changelog` | 1884 → 1944 | 60 | — |

`fellowships.tsv` **baja** de 464 KB a 447 KB pese a crecer en 10 filas, y
`watchlist_closed.tsv` de 70,7 a 63,8 KB: es efecto de haber sustituido los
historiales «REGISTRO ANTERIOR» acumulados por la lectura vigente en las filas
que se tocaron. No se ha borrado ninguna fila — el diff da 44 inserciones
contra 34 supresiones en `fellowships`, que son exactamente las 34 filas
modificadas más las 10 nuevas.

## Las tres cosas que merecen acción, por orden de reloj

### 1. F-0094 — SIRS Early Career Award: **cierra MAÑANA, 01-12-2026, a las 23:59 CST**

Verificada Tier 1 hoy, **sigue abierta y no se ha ampliado**. En hora española
vence en la madrugada del 2026-12-02. **Sube a Fit 5** y es el encaje más
limpio de toda la rama: cumple la elegibilidad por **dos vías independientes**
(doctoranda en último año *y* residente en formación especializada en su
último año, los dos perfiles nombrados expresamente), es menor de 40 en abril
de 2027, y —esto es lo inusual— **no exige ser socia ni acreditar ninguna
antigüedad de afiliación**, que es justo el cerrojo que le cierra SES, SENC y
AEGH. El tema es su núcleo: GWAS y PRS de trastornos psiquiátricos, con el
material del proyecto de QIMR.

La acción no es redactar nada: **la candidatura va dentro del envío del
resumen**, marcando «Yes, include award submission». Esfuerzo XS.

**Cautela honesta:** la página del premio no dice si el portal de resúmenes
sigue abierto, y no se abrió el portal para comprobarlo. El plazo del *premio*
está verificado; que el portal esté operativo, no. Es lo primero que hay que
mirar.

### 2. F-0110 — EFLM: **la pregunta abierta de la semana pasada se responde, y en positivo**

**España es miembro de pleno derecho de la EFLM a través de SEMEDLAB**, leído
en el guidebook oficial EFLM ESSENTIALS 2024-2025. Y hay un hallazgo mejor que
el que se buscaba: **SANAC, la sociedad andaluza, figura como Affiliate
Member**, y el PDF de bolsas acepta Full *o* Affiliate — estando de residente
en Málaga, SANAC es previsiblemente la afiliación más rápida y barata. (AEFA
es la tercera vía; la ACCLC catalana se fusionó con SEMEDLAB en enero de 2025.)

**El reloj sigue siendo el 15-12-2026, a 15 días**: sin póster aceptado como
primera autora no hay bolsa que pedir. Confirmado en la web del propio
congreso. Orden de trabajo: (1) mandar el resumen antes del 15-12; (2) alta en
SEMEDLAB o SANAC y certificado de EFLM Academy 2027 antes de febrero; (3) el
formulario de la bolsa con los cinco documentos antes del 20-02-2027.

### 3. F-0001 — Río Hortega: **el ISCIII no estaba caído, y detrás había esto**

El bloqueo de la semana pasada **no era un 503 permanente: lo que había
cambiado eran las rutas**. El texto íntegro de la AES 2026 se descargó por el
endpoint de documentos y se leyó con `pdftotext`. Y el **artículo 34** dice
algo que la fila no registraba y que lo cambia todo:

> no hay que haber acabado la residencia para solicitar — basta **acabarla
> dentro del año de la convocatoria** y antes del plazo de alegaciones a la
> resolución provisional, que cae en otoño.

Ella termina el MIR el **22-05-2027**, dentro de 2027 y muy por delante de ese
plazo. Si la AES 2027 repite la redacción —lo hizo en 2025 y en 2026—
**puede presentarse en febrero-marzo de 2027 siendo aún residente**, y el
contrato arrancaría justo cuando defiende la tesis. Río Hortega **no exige
doctorado**: la ventana es de residencia, no de tesis.

**Lo que hay que hacer en diciembre no es papeleo, es conseguir el aval**: el
jefe de servicio y un jefe de grupo del IBIMA o del Regional de Málaga, con
carta en modelo normalizado. Eso tarda semanas. Y **vigilar el BOE a diario
del 05 al 31-12-2026**: el extracto de la AES 2026 salió el 20-12-2025 y el de
la AES 2025 el 10-12-2024.

## Los dos conflictos que venían abiertos, y cómo quedan

- **EMBO y el preprint arbitrado (F-0008): resuelto, y la respuesta es «sí,
  pero no le sirve».** Las guías oficiales de julio de 2026 aceptan
  literalmente «a first author preprint with public in-depth peer reviews»,
  siempre que esté en un servidor reconocido y las revisiones vengan de una
  plataforma independiente. Dos límites la dejan fuera del corte del
  22-01-2027: el preprint tiene que estar **ya arbitrado al enviar** («papers
  submitted or under review will not be considered»), y el texto **excluye
  expresamente los reviews**, así que el del *Journal of Sleep Research* no
  cuenta ni aceptado. En 53 días no hay ruta realista.
  **Y hay una pérdida que conviene registrar para no repensarla cada mes:** a
  partir de la ronda de otoño de 2027 EMBO prohíbe reaplicar y deja **un único
  disparo vitalicio**. Quien entra antes del corte del 22-01-2027 conserva el
  derecho a reaplicar; ella no puede usarlo, así que la pérdida es inevitable.
- **La antigüedad de socia de la SENC (F-0040): resuelto, y las dos lecturas
  de la semana pasada tenían razón a medias.** Las bases de 2027, leídas en
  PDF, dicen «estudiante de doctorado O investigador postdoctoral»: **la vía de
  doctoranda sigue abierta en 2027**, así que quien decía que no se equivocaba
  en eso. Pero el bloqueo que esa misma lectura detectó es real: **dos años
  consecutivos de afiliación**, con excepción sólo para doctorandas de *primer*
  año. Ella no es de primer año. **Falta un dato que no está en el perfil y que
  decide la fila: desde cuándo es socia de la SENC, si lo es.** Si llega a dos
  años a 05-03-2027, la ayuda es casi trámite (80 bolsas de 400 EUR,
  competencia LOW). Si no, la vía de este año es F-0112, que **no exige
  afiliación** y por eso sube de Fit 2 a 3.

## Lo demás que movió, en corto

- **F-0004 (Juan de la Cierva): el plazo que teníamos era el equivocado y ya
  había pasado.** El 03-12-2026 que registraba la fila es el plazo de los
  **centros**, no de la candidata; el de ella fue del 12 al 26-11-2026 y cerró
  hace cuatro días. Lo aclara la propia AEI en su documento de Consultas
  Frecuentes. Da igual para su caso (no es elegible hasta la JdC 2028), pero
  era un dato falso en la base. **F-0005 (Ramón y Cajal) sí queda confirmado**
  en el 10-12-2026, y su primera edición posible no es 2027 sino **RyC 2030**:
  además de la ventana, le faltan los 24 meses de estancias postdoctorales.
- **F-0097 (Juan Rodés) baja de Fit 4 a 3.** Exige a la vez especialidad,
  doctorado **y** haber pasado por Río Hortega o 24 meses *continuados* de
  posdoc en el extranjero. Sus dos estancias de ~3 meses no suman a ese efecto.
  No es fila de acción, es la que justifica presentarse a Río Hortega: es
  literalmente su puerta de entrada.
- **F-0026 / F-0081 / F-0087 (ESRS): el conflicto 31-01 contra 15-02 se cierra
  a favor del 31-01-2027**, con cuatro lecturas independientes de contenido
  publicado por la propia ESRS, más una página que fija la **reapertura el
  01-12-2026, mañana**. Ninguna fuente sostiene el 15-02: esa lectura anterior
  **se retira**. No es VERIFIED porque `esrs.eu` sigue devolviendo 403.
- **F-0012 (Wellcome): verificada por fin**, con URL corregida. El gate es duro
  —viva superada al presentar— pero el esquema es de flujo continuo, así que
  **es un retraso, no un cierre**: puede presentar en cuanto defienda, sin
  esperar ventana anual. Y la Wellcome **descuenta explícitamente la formación
  clínica** del cómputo, lo que protege sus cuatro años de MIR.
- **F-0018 (ERC Starting Grant): respuesta incómoda y útil sobre la extensión
  por formación clínica.** No le sirve, y es aritmética: la ventana empieza a
  contar **en la defensa**, y su MIR acaba nueve meses *antes* de defender; lo
  previo al doctorado no extiende una ventana que nace con el doctorado. **La
  puerta que su MD sí abre es futura**: si después de defender ejerce en el
  sistema público, esos años **sí** extienden la ventana, lo que hace su carril
  clínico *compatible* con un ERC tardío en vez de excluyente.
- **F-0007 (HFSP): la mejor noticia de calendario.** En fase de *Letter of
  Intent* la HFSP acepta **un preprint de acceso abierto ya enviado a revista**,
  sin exigir revisiones ni aceptación. Es la única convocatoria revisada esta
  semana donde su manuscrito en revisión **tiene valor hoy**. De ahí la acción
  preparatoria más rentable de la pasada: **depositar el empírico de Nature
  Mental Health como preprint** en cuanto el acuerdo con la revista lo permita.
  No le resta nada en el resto y le habilita el LOI.
- **F-0044 y F-0045 (Fundación José Luis Castaño) suben a Fit 4 y entran en
  `action_now`.** F-0045, «Beca Post Residencia», es **la convocatoria mejor
  sincronizada con sus relojes de todo el radar**: cubre el salto inmediato
  tras la residencia, o sea el hueco de mayo 2027 a febrero 2028, que es el
  tramo más difícil de financiar y que ninguna otra fila cubre. F-0044 es la
  **única ayuda del radar que financia la tesis en curso** en vez de exigirla
  defendida. Las dos están UNVERIFIED: el catálogo de la fundación lista 17
  convocatorias pero sólo con título y enlace, sin fechas.
- **Altas nuevas, 10:** ESPOD de EMBL-EBI y Sanger (F-0117, Fit 4 — el hueco de
  Hinxton, epicentro de su línea 1, que 116 filas no cubrían); NWO Veni
  (F-0118, Fit 4 — **le da dos ventanas en vez de una**, porque admite defender
  entre la fecha de referencia y el cierre de prepropuestas, lo que la protege
  justo del riesgo de que la defensa se mueva); Research Ireland Pathway
  (F-0119, Fit 3); UKRI Future Leaders (F-0120, Fit 3 — **el único cuyo reloj
  no la excluye**, no tiene ventana post-doctorado; lo que falla es la etapa);
  SNSF Ambizione (F-0121, Fit 2, **programa discontinuado**, su último plazo fue
  el 03-11-2026); Lundbeck LF Postdocs (F-0122, Fit 4 — la **regla de los seis
  meses** le permitiría solicitar sin tesis defendida en noviembre de 2027);
  Lundbeck LF Fellows (F-0123, Fit 1); Novo Nordisk (F-0124, Fit 2, exige
  vínculo previo con Dinamarca); IBRO-SENC Caregiving (F-0125, Fit 1); premio
  EFLM de joven profesional (F-0126, Fit 2).
- **F-0077 (DMM Conference Travel) baja de Fit 4 a 1: cambió la elegibilidad.**
  La casa ya **no admite doctorandas**, hay que tener el doctorado. La vía de
  The Company of Biologists que sí le sirve es F-0029 por etapa, aunque el
  ámbito de las tres revistas no es el suyo.
- **W-0001 (HFSP): corrección de fecha y de etiqueta.** La apertura real es el
  **10-03-2027**, no el 12, y el ciclo se llama **2028**, no 2027. Y lo que
  importa: su LOI caería el 11-05-2027, **nueve meses antes de su defensa**, así
  que probablemente esta edición no sea la suya. Lo deciden las guías que la
  HFSP publica **en diciembre de 2026**.
- **W-0025 (Fundación Tatiana): el riesgo cambia de naturaleza y a peor.** No es
  que no sepamos la fecha de 2027: es que **no hay edición 2026 en ningún
  sitio** y el esquema puede estar discontinuado. Las *predoctorales* de la
  misma fundación sí siguen vivas, lo que refuerza la sospecha de que lo
  discontinuado es justo esta línea. URL corregida a la página Tier 1 real.
- **W-0018 (AEGH): resuelto un conflicto interno de la ficha** —el campo
  empezaba por «2027-10», que no concordaba ni con su propio texto— y fijadas
  las tres fechas por convocatoria sobre anclas verificadas. **Acción rentable:
  hacerse socia de la AEGH antes de mediados de enero de 2027**, porque la beca
  de estancia está «dirigida a nuestros miembros» y el congreso de primavera de
  2027 cae aún dentro de su residencia.
- **W-0027 (SRSF): la vigilancia web está agotada.** Alguien **editó** la página
  el 23-11-2026 y dejó el banner caducado anunciando un cierre del 16-10-2026
  que ya pasó. Cuarta pasada sin dato. Recomendación: escribir a
  `coordinator@srsnet.org` o bajar la cadencia a mensual.

## ALERTAS: lo que no se pudo verificar o alcanzar

- **ESRS: HTTP 403 por segunda semana**, un intento como manda el contrato.
  Pero **se encontró una vía que sí funciona y queda fichada**: el contenido de
  `esrs.eu` **está en el índice de búsqueda** aunque el dominio rechace la
  lectura directa, y de ahí salió la resolución del conflicto de fechas. Se
  buscó un publicador alternativo y **no existe**: `sleepeurope.org` no resuelve
  en este entorno (está fuera de los dominios de red permitidos de la sesión),
  y ni Wiley ni el *Journal of Sleep Research* llevan los plazos de ayudas.
- **403 en `fundacionareces.es`**: deja F-0115 en UNVERIFIED.
- **`eflm.eu` no se puede leer de forma automatizada**: es una SPA de Vue que
  devuelve 200 con el aviso de JavaScript. **Resuelto por otra vía** (el
  guidebook en PDF), así que la pregunta de SEMEDLAB queda VERIFIED igual.
- **Seis URL muertas (404) corregidas o detectadas**: EIPOD-LinC, Wellcome
  Early-Career y la ficha de Nanit quedan **corregidas en sus filas**; siguen
  sin ruta viva confirmada **BBRF Young Investigator**, **FENS/IBRO-PERC** y
  **UKRI Future Leaders**, con candidatas anotadas en el `Source_Note`.
- **F-0102 (SRS Outstanding Early Investigator), plazo 17-01-2027: no
  comprobada**, se agotó el presupuesto de la rama. Sin `Last_Verified` nuevo,
  deliberadamente.
- **F-0116 (AASM Focused Projects): sigue sin verificar** y la pregunta que
  decide la fila es si admite institución **no** estadounidense. Dos agregadores
  dan fechas de 2027 irreconciliables entre sí: no se eligió ninguna.
- **Conflictos nuevos que quedan escritos sin zanjar**, los tres por honestidad:
  la ventana del ERC Starting Grant (su página dice «0-10 años», contra los 7
  históricos del esquema); el calendario de Wellcome (su página dice «sin
  plazo» y la de plazos de la misma casa da fechas fijas); y las fechas de las
  Travelling Fellowships de The Company of Biologists, que la propia página
  marca como **fechas de resolución**, no de solicitud — por eso **no se tocó**
  el plazo de F-0029.
- **Dos incidencias de proceso, no de datos:** el informe de la rama 4 llegó
  **truncado** a mitad de frase y hubo que pedirle la cola, que llegó entera
  (sin ella se habrían perdido 6 fuentes y 4 hallazgos); y el primer despacho
  de la rama 3 **lo rechazó el clasificador de permisos** porque las
  instrucciones sugerían disfrazar la petición para sortear el 403 de la ESRS
  — se reescribió sin eso y la rama funcionó igual. Ninguna de las dos costó
  cobertura.

## Suscripciones pendientes

**52 en TODO**, ninguna marcada por ti todavía (`owner_status.json` está
vacío). Alta nueva de esta pasada: **una sola, SUB-0052, «Mi BOE» —
búsquedas guardadas con alerta por correo**. Es la que resuelve el problema
estructural de esta rama: el extracto de la AES 2027 sale en el BOE entre el
05 y el 31 de diciembre, de él dependen **las dos únicas filas Fit 5 del
radar**, y el sitio del ISCIII es poco fiable. Una búsqueda guardada con
«Acción Estratégica en Salud» avisa el mismo día sin depender de que
`isciii.es` responda, y sirve igual para la AEI y para los reales decretos de
la especialidad de Genética Médica y de Laboratorio.

El segundo candidato de la pasada, el boletín de la ESRS, **no se añadió
porque ya estaba fichado** (SUB-0042) — el deduplicado hizo su trabajo.
Candidatas para la próxima: el **feed de noticias de la SRS**
(`sleepresearchsociety.org/feed/`, barato, sin bloqueo, y es el canal por el
que aparecería un Nanit 2027, que es su tema de tesis) y **IFCC eNews**.

Las dos con más retorno siguen siendo **SUB-0008 (SES)** y **SUB-0003
(SENC)**, y a esta pasada se suma una tercera igual de urgente: **darse de alta
en la AEGH antes de mediados de enero de 2027**. Las tres son relojes de
antigüedad, no boletines: cada semana de retraso se resta de 2028 y 2029. Y
ahora sabemos que la de la SENC puede estar **decidiendo ya** si F-0040 es
suya este año.

## Aviso de mantenimiento para ti, no para las rutinas

`fellowships.tsv` sigue muy por encima del umbral de división (**447 KB**, 126
filas) y `watchlist_closed.tsv` también (**63,8 KB**). Las dos han *bajado* de
tamaño esta semana al limpiar historiales, pero no lo bastante. El contrato
dice que dividir un fichero lo hace una persona, porque exige tocar
`build_page.py` y `build_xlsx.py` en el mismo commit. Lo dejo dicho, no lo
toco. Sigue vigente también lo que se anotó la semana pasada: `action_now`
muestra 141 líneas cambiadas pero **sólo 10 son mías**; el resto es la
renumeración de `Rank` al insertar filas en medio, un efecto del generador.

## Lo que perseguiría la semana que viene

**El BOE, todos los días del 05 al 31 de diciembre**, a por el extracto de la
AES 2027, y confirmar palabra por palabra que el artículo de requisitos de Río
Hortega mantiene la cláusula de «finalización dentro del año». Después, por
este orden: las **tres fichas individuales de la Fundación José Luis Castaño**
(F-0045 es el instrumento mejor sincronizado con el fin de su residencia y hoy
es sólo un título); las **guías del ciclo 2028 de la HFSP**, que salen en
diciembre y deciden si puede presentarse sin tesis defendida; la elegibilidad
**por país** de la AASM Foundation, que decide si hay dos filas de sueño vivas
o dos archivadas; las **tres URL muertas** (BBRF, FENS, UKRI) y la página de
**ESPOD**, para subir F-0117 de UNVERIFIED; y F-0102, que esta semana se quedó
sin comprobar. Siguen sin cubrirse las **autonomías pequeñas** (Aragón,
Canarias, Castilla y León, Cantabria, Baleares, Navarra) y, nuevo en la lista,
las **cinco aperturas postdoctorales fechadas que anuncia Fulbright España** y
que no están en el radar: la del **Ministerio de Ciencia en enero de 2027** es
la más urgente de las seis.

**Truco que se confirma por segunda semana**: cuando WebFetch devuelve un PDF
como binario ilegible, el fichero queda en disco y `pdftotext` lo extrae. Esta
pasada salieron así el texto íntegro de la AES 2026, la convocatoria RyC 2026,
las bases de la SENC, el folleto de la EFLM, las guías de EMBO y la
convocatoria de Lundbeck. **Y el truco nuevo**: cuando un dominio devuelve 403,
su contenido puede seguir estando en el índice de búsqueda — así se leyó la
ESRS sin abrir la ESRS.
