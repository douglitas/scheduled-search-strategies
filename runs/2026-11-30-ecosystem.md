# ecosystem — 2026-11-30

**ALERTA (capacidad, no entrega): `esrs.eu` queda definitivamente fuera de
alcance.** El dominio da 403 a la lectura directa y el rodeo que funcionaba
—su indice de busqueda via `curl` con User-Agent de navegador— fue **denegado
por el clasificador de auto mode del entorno** en esta pasada. La rama 3 no lo
forzo, que es lo correcto, pero mientras no se autorice ese tipo de `curl`
**T-0030 (ESRS) y toda la via de sueno europeo son inverificables**. Es lo
unico que esta pasada no ha podido hacer por motivos de entorno.

Por lo demas la pasada esta completa: remoto correcto, las cuatro ramas
entregaron, el push fue directo a `main` sin rechazo y los dos buzones de
respaldo acaban la semana vacios. El `HEAD` llego **desprendido de `main`**
por tercera vez (09-11, 23-11 y hoy): corregido con `checkout main` antes de
escribir nada, pero ya es patron, no casualidad.

## Lo que cambio, contado desde `git diff --stat HEAD~1`

| Pestana | Antes | Despues | Altas | Actualizadas |
|---|---|---|---|---|
| groups | 137 | 161 | 24 | 6 |
| events | 42 | 43 | 1 | 8 |
| training | 44 | 46 | 2 | 3 |
| sources | 606 | 624 | 18 | — |
| subscriptions | 52 | 52 | 0 | — |
| action_now | 74 | 79 | 67 mias, 12 ajenas preservadas | — |

44 apuntes de changelog = 27 altas + 17 actualizaciones. Las 53 bajas del diff
cuadran una a una: 17 son las filas actualizadas (6+8+3) y 36 son la
reescritura completa de `action_now`, que es por diseno. **No se borro nada.**

## Las tres cosas que merece la pena hacer esta semana

**1. EuroMedLab 2027 (E-0040): resumenes el 15-12-2026 a las 18:00 CET —
quince dias — y es de su via clinica.** Web oficial alcanzada por fin y
VERIFIED: notificacion antes del 15-02-2027, reducida el 15-03, y existe
categoria de cuota **"young registration" valida para autor presentador** (la
"daily" NO permite presentar). **Hay una condicion que cruza con su situacion
real: el texto no puede estar en revision por pares**, y ella tiene
precisamente dos manuscritos de primera autora bajo revision — asi que un
resumen aqui tendria que ser material distinto, no un adelanto de esos dos. Es
el reloj mas corto de toda la pestana.

**2. Bonn, dos fichas Fit 5 VERIFIED que se abren con un solo correo.**
**L-0138 Eva C. Schulte** (UKB Bonn) es la mejor alta de la pasada: la lista de
metodos de su propia seccion empieza literalmente por *"Statistical genetics
(association studies, polygenic risk scores)"*, los fenotipos son bipolar,
depresion, esquizofrenia y transdiagnostico, **no hay neuroimagen ni
electrofisiologia en ninguna parte** —o sea que ninguna de sus competencias de
nivel supervisado queda expuesta—, **6 de 13 miembros son medicos** (ella es
MD+PhD, igual que Schulte) y la pagina **invita por escrito a candidaturas
espontaneas**. Alemania, sin visado. No publica correo: la via es
**L-0140 Andreas J. Forstner**, `forstner@uni-bonn.de` confirmado dos veces en
Tier 1, mismo campus, Fit 5 VERIFIED por PRS y exoma en familias multiplex de
bipolar. **Un correo a Forstner abre las dos.**

**3. L-0139 Eske Derks (QIMR Berghofer): no es puerta frIa, es reingreso.**
Ya paso ~3 meses en QIMR y su manuscrito de Nature Mental Health sale de esa
estancia. Y es la unica ficha de toda la pasada **cuya pagina nombra el
dinero**: NHMRC Investigator Grant L1 para la PI y EL1 para un postdoc, que es
la mejor senal de pista de financiacion que ha dado ningun grupo este run.
Correo `eske.derks@qimrb.edu.au` confirmado en la pagina del PGC. Australia
exige patrocinio de visado: consignado, no es bloqueo.

Detras, dos mas que valen: **E-0043 GRC Quantitative Genetics and Genomics
2027** (Ventura, California, 14-19 feb, con Gordon Research Seminar junior los
dias 13-14) es **el foro que faltaba para su linea 1** y es **solicitud
evaluada, no inscripcion libre, con plazo 17-01-2027**; tiene ayuda via Carl
Storm Opportunity Fellowships. Ojo al choque de agenda: **acaba el 19 de
febrero en California y el ASCS empieza el 19 en Austin.** Y **L-0127
Rabinowitz pasa de "no escribirle" a "escribirle ya"** (abajo).

## AVISO ESTRUCTURAL: los dos relojes mas cortos de la semana NO salen en `action_now`

La regla de seleccion es Fit 4-5 a 90 dias, mas indatados con 5, mas
`Competition_Level = LOW` con Fit >= 3. **E-0040 EuroMedLab (15-12, Fit 3,
competencia UNKNOWN) y E-0029 ASCS (13-12, Fit 3, MEDIUM) quedan los dos
fuera**, y son los vencimientos mas inmediatos de la pestana. No es un fallo
del generador: es la regla funcionando. Pero significa que **esta semana
`action_now` no basta y hay que leer este informe**. Si quiere que los relojes
cortos de la via clinica afloren solos, la regla necesita una clausula de
urgencia (algo como: cualquier cosa con Fit >= 3 a menos de 21 dias), y eso es
cambio de `tools/`, no de datos.

## Qué cerró y qué se verificó en negativo

- **E-0026 ICHG 2027: conflicto CERRADO a la tercera semana.** `ifhgs.org`
  respondio al reintento unico y llevo a la web oficial `ic.relagh.org` (nunca
  abierta antes). Tier 1 doble: **1-5 de marzo de 2027, Guadalajara**. La fecha
  de octubre de 2026 del PDF de `eshg.org` **se descarta**. Pero el plazo de
  resumenes **cerro el 24-09-2026** y no hay late-breaking: solo podria ir de
  oyente, por eso **baja de Fit 4 a Fit 3**. Cuota suya 293 USD hasta el 31-01.
- **E-0039 HGM 2027 VERIFIED**: Khalifa University, Abu Dhabi, **21-24 de marzo
  (no 21-25: correccion)**, envio abierto desde el 23-11 y **cierre 10-01-2027**.
  Fit 3 con programa leido: terapias genicas y pangenomas, no GWAS/PRS.
- **E-0014 SES 2027 sube a VERIFIED**: 4-6 de marzo y reducida el 15-01-2027.
  Las cuotas siguen inalcanzables (`/info-general/cuotas-de-inscripcion` → 404).
- **E-0041 LABCLIN 2027: negativo verificado.** `labclin.org` esta vivo y es
  oficial, pero su pagina de congreso actual esta vacia y no hay nada de 2027.
  Queda la secretaria tecnica como via humana.
- **E-0029 ASCS: late-breaking CONFIRMADO ABIERTO** hasta el 13-12, y ratificado
  que esa via **no opta a beca de viaje**. Cuotas: **cuarta semana sin publicar**.
- **E-0003 ESHG 2027**: el envio sigue en "coming soon", abre en diciembre,
  plazo 04-02-2027 intacto. UNCHANGED con `Last_Verified` nuevo.
- **T-0043 CAJAL baja de Fit 3 a Fit 2 y la recomendacion es NO solicitar.** La
  ficha buena dice que es microscopia optica de banco humedo (STORM, STED,
  DNA-PAINT, calcio de dos fotones) sobre neuronas disociadas y modelos
  animales: **no es neuroimagen ni analisis de datos**, no toca ninguna de sus
  lineas. **4.500 EUR** con alojamiento, y la unica ayuda (becas BIF) exige
  proyecto experimental de biomedicina basica y techo de 132 meses desde el
  acceso a la universidad, **asi que probablemente no es elegible por los dos
  motivos** (el calculo de meses supone acceso a Medicina hacia 2013: supuesto
  declarado, no confirmado). **El reloj del 20-12 deja de ser urgente**, y de
  paso: la pagina dice "Apply by December 20" **sin anio**.
- **T-0041 CSHL Neural Data Science queda tarifado**, que era la deuda: **4.935
  USD con alojamiento y manutencion, pagaderos solo tras la admision**, y **si
  hay ayuda economica** por necesidad que se pide en el propio formulario y
  **pedirla no afecta a la seleccion**. Sigue Fit 4; el visado de EEUU y el
  coste son lo que le impide ser 5. URL corregida al ficha individual.
- **Negativos de descubrimiento, comprobados y no "no mirados"**: ningun taller
  de analistas del PGC ni curso de metodos avanzados de PRS (PRS-CS, LDpred2)
  anunciado para 2027. **Oxford Statistical Genomics Summer School esta apagada**
  (sin edicion desde junio de 2023, ficha oficial en 404): se ficha en Fit 2
  solo para no redescubrirla. **T-0024 SISG** sin 2027 por cuarta semana.
  **L-0130 Musliner** sin vacante publicada en su Tier 1.

## Filas cuyos hechos cambiaron bajo ella

`owner_status.json` sigue siendo `{}` —no ha marcado nada desde la pagina, asi
que los `Owner_Status = NEW` son el valor por omision y no lectura suya—, pero
si ya habia leido estas fichas, **cinco se le han movido**:

1. **L-0127 Rabinowitz: cambia de institucion y el conflicto mas antiguo de la
   pestana queda cerrado.** NIH RePORTER la situa como Contact PI de dos R01 en
   **Rutgers** (Robert Wood Johnson Medical School, Psiquiatria) en 2024, 2025 y
   2026, y sus 10 articulos de 2026 dicen todos Rutgers. **Washington
   University queda descartado** (16 proyectos y 10 articulos contra una sola
   mencion: no es empate). Correo VERIFICADO `jr1919@rwjms.rutgers.edu`. **Con
   un aviso de reloj consignado en la fila**: sus dos R01 vencen el 31-07-2027
   y el 31-05-2027, **los dos antes de la defensa prevista de febrero de 2028**.
2. **L-0130 Musliner sube de Fit 4 a Fit 5.** Su ficha PURE de Aarhus confirma
   uso central de PRS (primera autora, JAMA Psychiatry, 01-11-2026) y dice en su
   propio texto que supervisa doctorandos **y postdocs**. Dinamarca sin visado +
   beca Lundbeck hasta ~2029: **uno de los pocos casos en que el reloj de
   febrero de 2028 no mata la oportunidad.**
3. **E-0026 ICHG baja de Fit 4 a Fit 3** (resumenes cerrados: solo oyente).
4. **E-0039 HGM: la fecha que constaba era incorrecta**, 21-24 y no 21-25.
5. **T-0043 CAJAL baja de Fit 3 a Fit 2** con recomendacion de no solicitar.

Menor pero util: **L-0128 van Loo** ya tiene correo verificado
(`h.van.loo@umcg.nl`, leido como "Electronic address" en seis bloques de
afiliacion), **L-0132 Ruigrok** tambien (`IJ.M.Ruigrok@umcutrecht.nl`; el "IJ"
es el digrafo neerlandes de Ynte, no errata) y **L-0008 Saxena** queda resuelta
de homonimia por ORCID (0000-0003-2233-1065). **Las tres deudas de correo de la
semana pasada quedan cerradas.** **E-0015 AEGH ha empeorado como fuente**: el
detalle de jornadas esta ahora restringido a socios.

## Cautelas de honestidad que no pienso tapar

- **El correo de Musliner (`klm@clin.au.dk`) es un reensamblado**, no una
  lectura literal: la pagina lo muestra ofuscado como "klm clin.au dk". Un paso
  de inferencia, consignado como tal en la ficha.
- **Las instituciones de las fichas que salen del PGC son inferencia.** Las
  paginas de working group **no publican afiliacion, solo correo**, asi que toda
  institucion derivada de un dominio esta marcada en fila como inferida.
  Afecta sobre todo a Di Florio y McQuillin, con Cardiff y UCL en 403.
- **Una pista NO escrita**: aparecio `anders@biomed.au.dk` en un lote de PubMed
  y encajaria con **L-0023 Anders Borglum** (sin correo nominal), pero no se
  pudo re-localizar el registro para atribuirlo, **asi que no se ha escrito en
  ninguna fila**. Tarea de la semana que viene: atribuirlo o descartarlo.

## Conflictos que dejo abiertos en vez de elegir en silencio

1. **Heather Whalley (Edimburgo)**: PRS de depresion adolescente es su linea 2,
   pero el grupo es genetica de imagen y Edimburgo ya aparece tres veces
   (McIntosh, Kwong, Adams). Puede que corresponda como contacto en la ficha de
   McIntosh y no como grupo nuevo. Fit 3 por la dependencia de MRI.
2. **Jonathan Coleman (KCL SGDP)**: no se pudo establecer si dirige grupo propio
   o esta dentro del de Breen, que ya figura en la ficha de Cathryn Lewis. Si se
   le escribe, directamente a el, no via Breen.
3. **Segunda afiliacion de Cynthia Bulik en el Karolinska**: es conocimiento
   previo sin verificar, y **cambiaria su ficha de EEUU-con-visado a UE-sin-visado**.
   Marcado como pista, no afirmado.
4. **Zachary Gerring (WEHI)**: no se pudo confirmar que dirija laboratorio (solo
   aparecio una beca honoraria en Melbourne). Fichado como contacto y puente a
   Derks, UNVERIFIED, Fit 3 por eso.
5. **T-0015 Bristol: la contradiccion queda CONFIRMADA, no resuelta.**
   `/study/short-courses/...` es un alias 302 de la pagina ya conocida: no hay
   segunda via. Indicio nuevo (inferencia, no verificacion): la pagina hermana
   T-0002, misma plantilla, tiene el horario sin fechas, lo que apunta a que el
   bloque de enero-febrero de 2026 es un resto y la tabla de enero de 2027 es la
   viva. **Fila sin tocar.**
6. **T-0035 UCL D79: fila intacta a proposito**, como estaba previsto. El curso
   no aparece ni en el indice restringido a `ucl.ac.uk`; la tienda mantiene el
   producto a 950/475 GBP **sin fechas ni plazo**, asi que el 01-03-2027 no
   asciende a plazo general y la celda sigue vacia. Dato nuevo util: en la
   categoria D79 **ya solo hay tres productos y Molecular Epidemiology ha
   desaparecido**, asi que la ficha del 18-05-2027 que chocaba era la vieja.
7. Pendientes sin tocar por presupuesto: **L-0098 Kocevska**, **L-0103 Knopik**
   (sigue en pie la regla de no invocar la editoria de *Behavior Genetics*),
   **Corvin**, **Karyotaki**, y si **van Loo** ejerce como psiquiatra (su pagina
   de la RUG no contiene "psychiatrist").

## Lo que no se pudo verificar ni alcanzar

- **ERC-2026-COG: NO publicada hoy tampoco.** Un intento por `curl` a cada
  ruta: `erc-2026-cog-results_ls.pdf` → 404 y la nota
  `erc-2026-consolidator-grants-results` → 404; la pagina de estadisticas dio
  **429**. No se gasto nada mas. El precedente (03-12 en 2024, 09-12 en 2025)
  sigue apuntando a la primera quincena de diciembre: **es el objetivo numero
  uno de la semana que viene** y la via de menor competencia que existe.
- **El muro 502 del PGC esta confirmado, no es mala suerte**: se abrieron 5
  working groups (OCD y Tourette, Bipolar, Cross-Disorder, Trastornos
  Alimentarios, Ansiedad) de dos en dos, y Functional Genomics dio 502 a la
  cuarta peticion seguida. **Quedan 11 sin abrir.** Rendimiento: OCD/TS y
  Bipolar dieron 11 de las 24 altas con correos institucionales literales;
  **Cross-Disorder y Ansiedad dieron CERO nombres nuevos** —todos estaban ya en
  la tabla—, que es una buena comprobacion independiente de la cobertura.
- **Bloqueos**: `cardiff.ac.uk` **y** `events.cardiff.ac.uk` dan los dos 403
  (la Summer School de Cardiff queda al menos fichada, UNVERIFIED y sin
  inventarle fechas ni cuota de 2027); `ucl.ac.uk` 403; **nuevo:
  `pure.au.dk/portal/en/persons/?search=` da 403 pero la ficha por slug directo
  responde 200** —filon para las seis fichas de Aarhus—; `esrs.eu` (ver ALERTA).
- **El hueco sistematico de la pestana de eventos son las cuotas**: Registration
  del HGM, del EuroMedLab y la inscripcion del ASCS, esta ultima cuatro semanas
  sin publicar con `Cost_EUR = 735` todavia sin confirmar.
- **Saltados a proposito** segun el handoff de la semana pasada: E-0022 WCPG
  2027 (no volver antes de febrero-marzo), E-0004 BGA 2027, E-0030 IGES y
  E-0017 GAW, y `ki.varbi.com`, que bajo a cadencia mensual.

## Fuentes nunca usadas antes, una por rama

Rama 1: **la pagina de seccion del UKB Bonn** (`ukbonn.de`, cero apariciones en
`sources.tsv`), que salio de rebote al verificar a Forstner en Tier 1 — y el
patron **"verifica un nombre del PGC en Tier 1 y recoge el grupo vecino"** ha
sido el de mayor rendimiento de la pasada. Rama 2: **`labclin.org`**, que era
el que quedaba sin quemar, y por el camino `ic.relagh.org`. Rama 3: **las
fichas individuales de CSHL (`courses.aspx?course=...`) y de CAJAL
(`/on-site/<slug>/`)** — el fichero solo tenia los indices de ambos dominios y
**los indices no publican ni cuota ni becas**; tambien `lifelong-learning.ox.ac.uk`.
Rama 4: **`research.rug.nl`**, unica entrada viva para personal del UMCG, que
da 403 en `umcg.nl`.

**Tres hallazgos metodologicos que ahorran llamadas en adelante:** en NIH
RePORTER, `pi_names` con `any_name` devuelve total=0 —es la causa de los dos
fallos previos con Rabinowitz— mientras `last_name`+`first_name` devuelve 16
proyectos (el control con "Kendler" si funciono con `any_name`, asi que falla
de forma selectiva). Europe PMC por `curl` funciona, pero **`format=json`
devuelve el HTML de error del portal del EBI: hay que usar `format=xml`**. Y
para comprobar duplicados en `sources.tsv` hay que hacer
`cut -f4 | grep -cxF`, porque un `grep -c` a pelo da falsos positivos con el
texto de la columna Notes.

## Suscripciones pendientes: 52, y esta pasada anade cero

`owner_status.json` esta vacio, asi que ninguna tiene marca suya y las **52**
cuentan como pendientes por la definicion del contrato (eran 51; la nueva la
anadio otra rutina esta manana). **Las cuatro ramas justifican el cero en
negativo, no por no haber mirado**: ninguna vio una URL de alta real y la regla
prohibe inventarla ni tirar de memoria. Con reloj siguen **SUB-0009 y SUB-0022**
(alta de socia de SEMEDLAB).

## Mantenimiento — duodecimo aviso, y un defecto nuevo que si conviene arreglar

**Defecto de datos, no de contenido: la serie de IDs de `sources.tsv` se
partio en dos la semana pasada.** La pasada del 23-11 abrio una serie paralela
**`S-0001`…`S-0022`** en lugar de continuar la dominante `SRC-####`, que ya iba
por 584 filas. Hoy he continuado por **`SRC-0585`…`SRC-0624`**, que es la
convencion mayoritaria. El fichero es de solo apendice, asi que **esas 22 filas
se quedan como estan** y no las toco: la deduplicacion va por URL y no se rompe
nada, pero conviene que lo sepa, porque un `SRC-0009` y un `S-0009` son filas
distintas y eso despista al leer el historico a mano.

Tamanos tras el push: `changelog.tsv` **657 KB** (+49 en una semana, y sigue
siendo el unico fichero que nadie consulta nunca a mano), `groups.tsv` **550 KB**,
`sources.tsv` 501 KB, `events.tsv` 94 KB, `training.tsv` 88 KB. El troceo sigue
siendo trabajo de una persona y sigue sin ser urgente, **salvo `changelog.tsv`,
que es el unico que crece sin freno y sin lectora**.

La observacion estructural empeora y ya es el aviso serio: **con 161 filas, la
rama 4 cerro 6**. A este ritmo una ficha se revisa **cada veintisiete semanas**,
cuando hace tres semanas eran once. La rama 1 produce mas rapido de lo que la
rama 4 puede mantener, y eso tiene dos salidas: subir el cupo de la rama 4 a
costa de la rama 1, o aceptar que la mitad baja de `groups` es archivo muerto y
no vigilancia. **Recomiendo lo primero**: a partir de la semana que viene, la
rama 1 con techo de 10 altas y la rama 4 con el presupuesto que sobre.

## Respaldo: los dos buzones quedan limpios

`source_inbox.json` llego vacio (`[]`) y sigue vacio. `inbox_triage.tsv` llego
con sus 12 filas en DONE y **cero PENDING**, comprobado con `awk` sobre la
columna 9 antes y despues del push. Nada que hacer de respaldo esta semana. El
buzon lo leyo `positions` el 29-11; esta rutina no toco Gmail, como manda el
contrato.

## Qué perseguiría la semana que viene

1. **Los resultados del ERC-2026-COG**, que por precedente caen en la primera
   quincena de diciembre: ~328 ayudas sin cribar, PIs con dinero recien
   concedido y la via de menor competencia que existe.
2. **Los 11 working groups del PGC que quedan**, de dos en dos y empezando por
   Esquizofrenia, MDD, TDAH, Suicidio y Alzheimer, que son los grandes.
3. **Atribuir o descartar `anders@biomed.au.dk` para L-0023 Borglum**, y leer
   una pagina institucional de Rutgers por si el laboratorio nuevo de
   Rabinowitz ya anuncia plaza.
4. **Las cuotas que faltan**: Registration del HGM y del EuroMedLab, e
   inscripcion del ASCS, que lleva cuatro semanas sin publicarse.
5. **Decidir la clausula de urgencia de `action_now`** (Fit >= 3 a menos de 21
   dias), porque esta semana ha escondido los dos vencimientos mas proximos.
