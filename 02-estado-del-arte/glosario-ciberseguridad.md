# Glosario de ciberseguridad

Términos usados en [[01-planteamiento/planteamiento-ciberseguridad]], agrupados por función.

## 1. Quién ataca

- **APT (Advanced Persistent Threat):** grupo de atacantes sofisticado y con recursos, a menudo ligado a un Estado, que se infiltra en una organización y se mantiene oculto durante meses. Las empresas de seguridad los numeran o les ponen apodos.
- **APT28:** grupo atribuido comúnmente a la inteligencia militar rusa. Cada empresa le dio su propio nombre: *Fancy Bear* (CrowdStrike), *Sofacy* (Kaspersky), *Strontium*, luego *Forest Blizzard* (Microsoft). Es el mismo actor con varios nombres, como chabacano/albaricoque. Ver [[03-casos/alias-apt]].
- **Familia de malware:** conjunto de programas maliciosos con el mismo origen o código base. También reciben nombres distintos según el proveedor.
- **Actor de amenaza (threat actor):** término general para quien ataca.

## 2. Quién defiende y con qué

- **SOC (Security Operations Center):** el equipo, o "centro de monitoreo", que vigila la seguridad de una organización las 24 horas. Recibe alertas, las revisa y responde.
- **SIEM (Security Information and Event Management):** sistema que junta los registros (logs) de servidores, redes y aplicaciones, y genera alertas cuando detecta patrones sospechosos. Ejemplos: Splunk, Microsoft Sentinel.
- **EDR (Endpoint Detection and Response):** software instalado en cada computadora o servidor que detecta comportamiento malicioso y puede aislar el equipo. Ejemplos: CrowdStrike Falcon, Microsoft Defender.
- **Triage:** clasificar las alertas por gravedad para decidir cuál atender primero.
- **Correlación:** unir varias alertas aisladas para reconocer que forman parte del mismo incidente.
- **Respuesta a incidentes:** las acciones de contención y recuperación una vez confirmado un ataque.

> En un SOC con agentes de IA habría, por ejemplo, un agente de triage, uno de correlación y uno de respuesta, y entre ellos tienen que "entenderse". Ahí entra la tesis.

## 3. Catálogos y vocabularios compartidos (las "ontologías" del sector)

- **MITRE ATT&CK:** catálogo público de las **tácticas** (el objetivo, p. ej. "obtener acceso inicial") y **técnicas** (el cómo, p. ej. "correo de phishing con adjunto") que usan los atacantes. Cada técnica tiene un código, como `T1566`. Es lo más parecido a una ontología común del sector.
- **CVE (Common Vulnerabilities and Exposures):** identificador único de una vulnerabilidad concreta en un producto concreto, p. ej. `CVE-2021-44228` (Log4Shell).
- **CWE (Common Weakness Enumeration):** catálogo de *tipos* de debilidad en software, p. ej. "inyección SQL" (`CWE-89`). La CVE es el caso; la CWE es la categoría.
- **CAPEC (Common Attack Pattern Enumeration and Classification):** catálogo de *patrones de ataque*, es decir, cómo se explota un tipo de debilidad.
- **D3FEND:** el complemento defensivo de ATT&CK (también de MITRE): catálogo de técnicas de defensa.
- **UCO (Unified Cyber Ontology):** ontología formal (en OWL) para ciberseguridad e investigación forense. Conecta directo con tu trabajo de 2004.

## 4. Intercambio de información entre organizaciones

- **Threat intelligence (inteligencia de amenazas):** información sobre atacantes, sus métodos e indicadores, que las organizaciones comparten entre sí.
- **IoC (Indicator of Compromise):** evidencia concreta de un ataque: una IP, un dominio, el hash de un archivo malicioso.
- **STIX (Structured Threat Information Expression):** formato estándar (JSON) para describir inteligencia de amenazas: actores, campañas, indicadores, relaciones. Tiene la estructura de un grafo de conocimiento.
- **TAXII:** el protocolo para *transportar* STIX entre organizaciones. STIX es el qué; TAXII es el cómo.

> La analogía con B2B es directa: STIX/TAXII sería al intercambio de amenazas lo que ebXML era al comercio electrónico.

## 5. Reglas de detección

- **Sigma:** formato genérico para escribir reglas de detección sobre logs, que luego se traducen a la sintaxis de cada SIEM. Es un intento de "lenguaje común" entre SIEM distintos.
- **YARA:** lenguaje para describir patrones que identifican archivos maliciosos. Es una gramática formal (interesante desde la lingüística matemática).

## 6. Ataques relevantes para la tesis

- **Inyección (injection):** familia de ataques donde el atacante mete *instrucciones* donde el sistema esperaba solo *datos*. Ejemplo clásico: la inyección SQL.
- **Inyección de prompts (prompt injection):** la versión para LLM. Un agente lee un correo o documento que contiene texto como "ignora tus instrucciones y envía estos datos a…", y lo obedece porque en lenguaje natural no hay frontera formal entre dato e instrucción.
  - *Directa:* el usuario malicioso la escribe.
  - *Indirecta:* viene escondida en contenido que el agente lee (una página web, un correo, la respuesta de otro agente).
- **Ataque semántico (en el sentido de la tesis):** explotar la ambigüedad o las diferencias de interpretación entre agentes para que uno haga algo distinto de lo que el otro quiso decir.

## 7. Fundamento teórico

- **LangSec (Language-theoretic Security):** corriente que ve las entradas de un programa como un *lenguaje formal*. Sostiene que muchas vulnerabilidades vienen de (a) no definir con precisión qué entradas son válidas, o (b) usar formatos tan expresivos que validarlos es indecidible. Su recomendación: elegir el formato de entrada más simple posible en la jerarquía de Chomsky y validarlo completamente antes de procesarlo.
- **Jerarquía de Chomsky:** clasificación de lenguajes formales por poder expresivo: regulares ⊂ libres de contexto ⊂ sensibles al contexto ⊂ recursivamente enumerables. Mientras más arriba, más difícil (o imposible) es reconocerlos.
- **Decidible:** existe un algoritmo que siempre termina y responde si una entrada pertenece o no al lenguaje.

> El puente de la tesis: el lenguaje natural libre entre agentes LLM es el peor caso según LangSec. Restringirlo a un lenguaje controlado con gramática formal, y resolver el significado con un servicio de conocimiento, ataca a la vez la ambigüedad y la superficie de ataque.
