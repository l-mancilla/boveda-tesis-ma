# Planteamiento reconstruido — versión B2B

> Borrador de trabajo (dic 2026). Sirve de caso ilustrativo y de puente con el planteamiento original.

## Problema

En sistemas multiagente heterogéneos, como el comercio B2B entre organizaciones con vocabularios, regiones y catálogos distintos, los agentes intercambian mensajes sintácticamente válidos pero semánticamente ambiguos. Los protocolos actuales (MCP, A2A, ACP, ANP) no tienen un mecanismo explícito para detectar y resolver discrepancias de significado. Los agentes basados en LLM las resuelven de forma implícita, no verificable y no persistente: dos agentes pueden "entenderse" de forma distinta sin que ninguno lo note.

## Hipótesis

Un servicio de conocimiento que:

1. detecte posibles discrepancias semánticas,
2. proponga correspondencias con su nivel de confianza (equivalencia, subsunción, falsa sinonimia), y
3. registre el acuerdo alcanzado entre los agentes,

reduce los errores de interpretación en transacciones multiagente, frente a la resolución implícita por LLM, con un costo computacional aceptable.

## Contribuciones posibles

1. Tipología de discrepancias semánticas entre agentes: sinonimia, sinonimia regional, falsos sinónimos, homonimia, diferencias de granularidad.
2. Arquitectura del servicio de conocimiento como capa sobre los protocolos actuales (ontologías ligeras + LLM).
3. Protocolo de negociación y compromiso del significado entre agentes.
4. Benchmark B2B de casos ambiguos y evaluación contra líneas base.

## Representación del conocimiento

- OWL como antecedente y opción formal.
- SKOS como opción ligera: etiquetas por región (`prefLabel`/`altLabel` con idioma y variante) y relaciones `exactMatch` / `closeMatch` / `broadMatch`.
- Estándares de clasificación de productos: UNSPSC, GS1 GPC, eCl@ss.

## Validación propuesta

- Reimplementar el servicio como servidor MCP o agente A2A.
- Línea base: agentes LLM que se "entienden" solo con prompt.
- Métricas: malentendidos detectados/no detectados, transacciones erróneas, handoffs fallidos, tokens/latencia.

Ver caso: [[03-casos/chabacano-melocoton]]
