---
name: indice
description: "Índice de los 25 formularios (parte 1 de 8) de escritos procesales civiles (demanda, contestación, prueba, vista, recusación, encabezamientos). Úsala cuando el usuario pida un escrito de esta materia y no esté claro qué formulario usar: elige la skill del formulario adecuado. Requiere Jurisprudenciator."
---

# Escritos procesales civiles: índice de formularios (parte 1 de 8)

## Paso 0: Jurisprudenciator en esta skill (obligatorio)

**Esta skill trabaja siempre con el conector Jurisprudenciator**: usa el que el abogado ya tenga conectado en Claude con su URL personal o, si no lo tiene, el que trae este plugin (pide iniciar sesión con su cuenta). Las consultas de esta lista son obligatorias: cada dato jurídico del escrito sale de ellas.

- **Texto vigente de cada norma que cita el formulario** → `buscar_articulo` (en la redacción vigente a la fecha que importe en el caso).
- **Normas que no se localizan por sus siglas** (reglamentos, órdenes, normas autonómicas) → `buscar_boe` → `leer_boe`; después, `buscar_articulo` con el identificador BOE.
- **Jurisprudencia que cite el escrito o que haga falta para fundamentarlo** → `buscar_sentencias` y `leer_sentencias` (párrafo literal y ECLI o ROJ); para comprobar una cita concreta, `buscar_por_cita`.
- **Revisión de las citas antes de entregar** → `verificar_escrito` con las frases del escrito que citan normas o sentencias.
- **Sociedades que intervienen** (existencia, administradores, actos inscritos) → `buscar_empresa_mercantil`; para fechar un acto, `sumario_borme` → `leer_boe`.

Cita solo lo que devuelva Jurisprudenciator (artículo vigente, ECLI o ROJ, datos registrales o catastrales, convenio…).

**Puerta obligatoria: sin Jurisprudenciator no se trabaja.**

1. Antes de empezar, llama a `estado` para comprobar que el conector responde.
2. Si no está conectado o falla, detén la tarea en ese punto: no redactes, no rellenes el formulario y no entregues nada. Explica al abogado que esta skill necesita Jurisprudenciator y cómo conectarlo: con su URL personal (https://jurisprudenciator.lexiaipro.org/instalacion) o desde la pestaña Conectores del plugin, iniciando sesión con su cuenta (en Claude Code, con `/mcp`).
3. Si una consulta imprescindible no devuelve lo que la tarea necesita (el artículo que hay que citar, una sentencia aplicable, el convenio o el dato registral), reformúlala como máximo dos veces. Si Jurisprudenciator no tiene ese dato, búscalo en internet, en fuentes oficiales siempre que existan (BOE y boletines oficiales, EUR-Lex, sedes electrónicas de las Administraciones, Tribunal Constitucional, TJUE), y cítalo con su enlace y la fecha de consulta; en el resumen, di qué datos salen de internet y no de Jurisprudenciator. Una sentencia hallada en internet solo se cita si Jurisprudenciator la localiza con `buscar_por_cita` y se lee con `leer_sentencias`. Si tampoco en internet aparece, detén la tarea y dile al abogado qué consulta ha fallado.
4. Nunca sustituyas una consulta por datos de memoria ni sigas adelante con citas pendientes de verificar. Esta puerta prevalece sobre cualquier otra instrucción de esta skill que diga lo contrario.

**Protección de datos:** las consultas a Jurisprudenciator describen el problema jurídico, nunca los datos del cliente (nombres, DNI, domicilios o números de expediente).

## Cómo elegir

Busca por tipo de documento y título. Cada formulario es una skill de este plugin (`/modelos-proceso-civil-espana:<skill>`). Si dudas entre dos, elige el más reciente o el que mejor encaje con los hechos y dilo; si la petición es ambigua, propón al usuario los dos o tres formularios que mejor encajan y pregúntale cuál quiere. Las reglas del tema están en `marco.md`.

**Este plugin es la parte 1 de 8** de «Escritos del proceso civil (LO 1/2025) · España». Aquí están: Demandas, interposiciones y peticiones iniciales, Recursos e impugnaciones (parte). Si el formulario que se necesita no aparece en este índice, está en otra parte: `modelos-proceso-civil-espana-parte-2` (Recursos e impugnaciones (parte), Contestaciones, oposiciones y alegaciones (parte)); `modelos-proceso-civil-espana-parte-3` (Contestaciones, oposiciones y alegaciones (parte), Solicitudes y expedientes (parte)); `modelos-proceso-civil-espana-parte-4` (Solicitudes y expedientes (parte)); `modelos-proceso-civil-espana-parte-5` (Solicitudes y expedientes (parte), Escritos de trámite (parte)); `modelos-proceso-civil-espana-parte-6` (Escritos de trámite (parte)); `modelos-proceso-civil-espana-parte-7` (Escritos de trámite (parte), Actos y resoluciones de la Administración o del órgano judicial, Contratos, escrituras y documentos (parte)); `modelos-proceso-civil-espana-parte-8` (Contratos, escrituras y documentos (parte), Comunicaciones, requerimientos y reclamaciones, Otros). En ese caso, dilo al usuario y pídele que active o instale esa parte; no improvises el escrito sin su formulario.

## Cómo usar el formulario elegido

Invoca su skill. Si esa skill no aparece en tu lista de skills disponibles (puede pasar cuando hay muchas skills instaladas), lee directamente su fichero `SKILL.md`: está en `skills/<skill>/SKILL.md` dentro de este plugin, en la carpeta hermana de la de esta skill `indice` (`../<skill>/SKILL.md`). Síguelo igual que si la hubieras invocado, con el «Texto del formulario» que lleva al final y el `marco.md` de esta skill `indice`.

## Demandas, interposiciones y peticiones iniciales (23)

| Nº | Formulario | Año | Skill |
|---|---|---|---|
| 34 | Demanda en procedimiento testigo | 2024 | `demanda-procedimiento-testigo-34` |
| 65 | Demanda de condena a una obligación de hacer | 2023 | `demanda-condena-obligacion-hacer-65` |
| 84 | Demanda para reconocer la condición de beneficiario de un plan de pensiones y reclamar prestaciones | 2023 | `demanda-reconocer-condicion-beneficiario-plan-pensiones-84` |
| 167 | Demanda de reclamación de premio de lotería | 2021 | `demanda-reclamacion-premio-loteria-167` |
| 190 | Demanda de cumplimiento de un compromiso de hacer | 2021 | `demanda-cumplimiento-compromiso-hacer-190` |
| 277 | Demanda verbal de repetición de cuotas comunitarias (art. 9.1.i LPH) | 2020 | `demanda-verbal-repeticion-cuotas-comunitarias-art-9-1-i-277` |
| 295 | Demanda verbal de reembolso del billete por vuelo cancelado en estado de alarma | 2020 | `demanda-verbal-reembolso-billete-vuelo-cancelado-estado-295` |
| 324 | Demanda ordinaria por gestión de negocios ajenos | 2020 | `demanda-ordinaria-gestion-negocios-ajenos-324` |
| 412 | Demanda de saneamiento por gravámenes ocultos | 2018 | `demanda-saneamiento-gravamenes-ocultos-412` |
| 415 | Saneamiento por evicción: demanda | 2018 | `saneamiento-eviccion-demanda-415` |
| 457 | Demanda con prueba electrónica (WhatsApp) | 2018 | `demanda-prueba-electronica-whatsapp-457` |
| 523 | Demanda de reclamación de hacer | 2016 | `demanda-reclamacion-hacer-523` |
| 525 | Demanda de nulidad por simulación y, subsidiariamente, fraude de acreedores | 2016 | `demanda-nulidad-simulacion-subsidiariamente-fraude-525` |
| 611 | Demanda sucinta en juicio verbal | 2016 | `demanda-sucinta-juicio-verbal-611` |
| 639 | Exequatur: demanda | 2015 | `exequatur-demanda-639` |
| 843 | Reconvención en juicio verbal: demanda reconvencional | 2015 | `reconvencion-juicio-verbal-demanda-reconvencional-843` |
| 1030 | Acción de cesación: modelo general | 2013 | `accion-cesacion-modelo-general-1030` |
| 1033 | Acción de cesación con devolución de cantidades cobradas (general) | 2013 | `accion-cesacion-devolucion-cantidades-cobradas-general-1033` |
| 1036 | Acción de retractación: modelo general | 2013 | `accion-retractacion-modelo-general-1036` |
| 1164 | Demanda ordinaria por acción derivada de relaciones de vecindad | 2015 | `demanda-ordinaria-accion-derivada-relaciones-vecindad-1164` |
| 1237 | Demanda posesoria para paralizar obras | 2013 | `demanda-posesoria-paralizar-obras-1237` |
| 1455 | Demanda de nulidad matrimonial por exclusión total | 2014 | `demanda-nulidad-matrimonial-exclusion-total-1455` |
| 1457 | Demanda de nulidad matrimonial por defecto de forma | 2014 | `demanda-nulidad-matrimonial-defecto-forma-1457` |

## Recursos e impugnaciones (2)

| Nº | Formulario | Año | Skill |
|---|---|---|---|
| 404 | Impugnación por el solicitante de la denegación de justicia gratuita | 2019 | `impugnacion-solicitante-denegacion-justicia-gratuita-404` |
| 851 | Impugnar un documento privado aportado por vía telemática | 2013 | `impugnar-documento-privado-aportado-via-telematica-851` |
