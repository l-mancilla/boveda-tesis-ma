# Planteamiento — versión ciberseguridad + lingüística matemática

> Idea general (dic 2026). Dominio principal propuesto, pensando en un laboratorio de ciberseguridad como posible receptor.

## Pregunta de investigación (borrador)

> ¿Puede un lenguaje de comunicación entre agentes, con gramática formal y reconocimiento decidible, junto con un servicio de conocimiento que resuelva las correspondencias de significado, reducir a la vez los errores de interpretación y la superficie de ataque semántica en sistemas multiagente de ciberseguridad?

## Dos motivaciones

### 1. Discrepancia semántica entre fuentes de seguridad
- Alias de grupos de atacantes entre proveedores (ver [[03-casos/alias-apt]]).
- Alertas de distintos SIEM/EDR con taxonomías diferentes.
- Indicadores STIX/TAXII mapeados a MITRE ATT&CK, CVE, CWE, CAPEC de forma inconsistente.
- Reglas de detección (Sigma, YARA) con supuestos distintos.
- En un SOC con agentes (triage, correlación, respuesta), un falso sinónimo lleva a correlacionar mal un incidente o a pasar por alto uno real.

### 2. La ambigüedad como superficie de ataque
- **LangSec (Language-theoretic Security):** muchas vulnerabilidades vienen de aceptar entradas cuyo lenguaje no está bien definido o cuyo reconocimiento es indecidible.
- Los agentes LLM se comunican en lenguaje natural sin restricciones, el peor caso según LangSec.
- La inyección de prompts es, en el fondo, un problema de ambigüedad: el receptor no distingue formalmente entre datos e instrucciones.

## Ejes

| Eje | Aporte |
|---|---|
| Lingüística matemática | Gramáticas formales, jerarquía de Chomsky, lenguajes controlados, alineación formal de significado |
| Agentes | Servicios de conocimiento para el entendimiento (tema original) |
| Ciberseguridad | Interoperabilidad en inteligencia de amenazas y resistencia a ataques semánticos |

## Notas

- Glosario de términos: [[02-estado-del-arte/glosario-ciberseguridad]].
- Se conserva la versión B2B como caso ilustrativo: [[planteamiento-b2b]].
- Posible codirección entre el laboratorio de lenguaje natural y el de ciberseguridad del CIC (verificar reglamento).
