---
name: indice
description: "Índice de los 23 formularios de Alquileres y desahucios — Contratos y pactos II. Úsala cuando el usuario pida un documento de esta materia y no esté claro qué formulario usar: propone el adecuado y lo abre. Requiere Jurisprudenciator."
---

# Alquileres y desahucios — Contratos y pactos II: índice de formularios

> Plugin `formularios-alquileres-y-desahucios-contratos-2` · 23 formularios · normativa revisada el 25-11-2026.

## Qué es

Para los arrendamientos urbanos y rústicos: contratos de vivienda y de local, cesión y subarriendo, actualización de renta, obras, fianza, requerimientos y burofaxes, desahucio por impago, por expiración del plazo y por precario, y reclamación de rentas.

## Instrucciones para Claude

### Paso 0: Jurisprudenciator en esta skill (obligatorio)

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

### Cómo elegir

Busca por tipo de documento y por nombre. Cada formulario es una skill de este plugin (`/formularios-alquileres-y-desahucios-contratos-2:<skill>`). Si dudas entre dos, elige el que mejor encaje con los hechos y dilo; si la petición es ambigua, propón al usuario los dos o tres formularios que mejor encajan y pregúntale cuál quiere. Las reglas del tema están en `marco.md` y el procedimiento obligatorio de todos los formularios, en `procedimiento.md` (ambos en esta carpeta).

### Cómo usar el formulario elegido

Invoca su skill. Si no aparece en tu lista de skills disponibles, lee directamente `../<skill>/SKILL.md` y síguelo igual: el formulario está en `../<skill>/assets/formulario.md`.

### Otras partes de esta colección

Si el formulario que se pide no está en esta lista, puede estar en otra parte (plugin aparte, también con Jurisprudenciator):

- `formularios-alquileres-y-desahucios`: Demandas y solicitudes I
- `formularios-alquileres-y-desahucios-demandas-2`: Demandas y solicitudes II
- `formularios-alquileres-y-desahucios-demandas-3`: Demandas y solicitudes III
- `formularios-alquileres-y-desahucios-contestaciones-y-tramite`: Contestaciones y oposiciones y Escritos de trámite
- `formularios-alquileres-y-desahucios-comunicaciones`: Comunicaciones y cartas
- `formularios-alquileres-y-desahucios-contratos-1`: Contratos y pactos I

### Contratos, pactos y cláusulas (23)

| Código | Formulario | Skill |
|---|---|---|
| CIV-0496 | Contrato de traspaso de local de negocio | `contrato-traspaso-local-negocio-civ-0496` |
| CIV-0505 | Contrato de arrendamiento de vivienda sin prórroga por necesidad del arrendador y con indemnización | `contrato-arrendamiento-vivienda-sin-prorroga-necesidad-civ-0505` |
| CIV-0506 | Contrato de arrendamiento de vivienda con avalista o cláusula de garantía del inquilino | `contrato-arrendamiento-vivienda-avalista-clausula-civ-0506` |
| CIV-0507 | Contrato de arrendamiento de vivienda que autoriza el subarriendo parcial | `contrato-arrendamiento-vivienda-autoriza-subarriendo-civ-0507` |
| CIV-0508 | Contrato de arrendamiento de vivienda del usufructuario con consentimiento del nudo propietario | `contrato-arrendamiento-vivienda-usufructuario-civ-0508` |
| CIV-0511 | Contrato privado de arrendamiento rústico según el Derecho civil catalán | `contrato-privado-arrendamiento-rustico-segun-derecho-civ-0511` |
| CIV-0513 | Contrato de arrendamiento de vivienda amueblada con inventario del mobiliario | `contrato-arrendamiento-vivienda-amueblada-inventario-civ-0513` |
| CIV-0515 | Contrato de arrendamiento para uso distinto de vivienda de una finca destinada a actividad docente | `contrato-arrendamiento-uso-distinto-vivienda-finca-civ-0515` |
| CIV-0538 | Contrato de arrendamiento de vivienda habitual | `contrato-arrendamiento-vivienda-habitual-civ-0538` |
| CIV-0544 | Contrato de cesión de un arrendamiento rústico | `contrato-cesion-arrendamiento-rustico-civ-0544` |
| CIV-0546 | Contrato de subarriendo de finca rústica | `contrato-subarriendo-finca-rustica-civ-0546` |
| CIV-0548 | Contrato de arrendamiento rústico ad meliorandum | `contrato-arrendamiento-rustico-ad-meliorandum-civ-0548` |
| CIV-0549 | Contrato de arrendamiento de una habitación | `contrato-arrendamiento-habitacion-civ-0549` |
| CIV-0550 | Contrato de cesión de un arrendamiento de vivienda urbana | `contrato-cesion-arrendamiento-vivienda-urbana-civ-0550` |
| CIV-0551 | Contrato por el que se subarrienda una vivienda | `contrato-subarrienda-vivienda-civ-0551` |
| CIV-0575 | Contrato de opción de compra a favor del inquilino sobre el inmueble arrendado | `contrato-opcion-compra-favor-inquilino-sobre-inmueble-civ-0575` |
| CIV-0583 | Contrato de cesión de arrendamiento para uso distinto de vivienda, con o sin existencias | `contrato-cesion-arrendamiento-uso-distinto-vivienda-civ-0583` |
| CIV-0588 | Contrato de arrendamiento de uso distinto de vivienda con pactos sobre cesión y subarriendo | `contrato-arrendamiento-uso-distinto-vivienda-pactos-civ-0588` |
| CIV-0589 | Contrato de arrendamiento de vivienda por temporada | `contrato-arrendamiento-vivienda-temporada-civ-0589` |
| CIV-2405 | Contrato de transacción extrajudicial sobre un arrendamiento de vivienda | `contrato-transaccion-extrajudicial-sobre-arrendamiento-civ-2405` |
| CIV-2466 | Contrato de subarriendo de un local de negocio | `contrato-subarriendo-local-negocio-civ-2466` |
| CIV-2469 | Contrato de traspaso de un local de negocio, con o sin existencias | `contrato-traspaso-local-negocio-sin-existencias-civ-2469` |
| CIV-2515 | Contrato de subarriendo parcial de vivienda con intervención del propietario | `contrato-subarriendo-parcial-vivienda-intervencion-civ-2515` |
