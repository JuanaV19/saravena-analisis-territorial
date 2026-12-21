# Análisis territorial agropecuario de Saravena, Arauca

Automatización de geoprocesamiento, control de calidad espacial y cartografía temática con ArcGIS Pro, ModelBuilder y Python (ArcPy).

**Juana Valentina Rincón Prieto** · Ingeniera Agrónoma | Especialista en Sistemas de Información Geográfica  
Proyecto académico grupal: 2025 · Optimización, automatización y rediseño individual: diciembre de 2026

**Resultados de la intervención:** tres pruebas integrales con 629/629 controles aprobados en cada una, 0 fallos y 4 advertencias documentadas; 9 capas y 9 tablas regeneradas en pruebas independientes; 10 diseños cartográficos exportados.

[Consultar el resumen técnico (PDF)](documentacion/Resumen_Tecnico_Saravena.pdf) · [Ver ejemplos de Python/ArcPy](scripts/Ejemplos_ArcPy.md)

## Contexto

El proyecto estudia la distribución espacial de las condiciones que favorecen o limitan las actividades agropecuarias en Saravena, Arauca, Colombia. Integra información territorial y cinco sistemas productivos para caracterizar el municipio mediante mapas y estadísticas de superficie.

La revisión de 2026 se enfocó en hacer reproducible el procesamiento existente: reducir la dependencia de rutas fijas, parametrizar los modelos, automatizar su ejecución y comprobar la coherencia de los resultados sin alterar los datos operativos. No se realizó una nueva evaluación de aptitud ni se actualizaron las fuentes: se trabajó con las categorías originales.

## Qué existía y qué aporté

El trabajo de 2025 se apoyaba en modelos de ModelBuilder ejecutados de forma manual. En mi intervención individual de 2026 implementé la automatización integral con Python/ArcPy, parametricé los modelos y sistematicé los controles de calidad. Utilicé asistencia de IA para elaborar y depurar el código, y verifiqué los resultados en ArcGIS Pro.

| | Proyecto académico 2025 (grupal) | Intervención 2026 (individual) |
|---|---|---|
| Procesamiento | Modelos de ModelBuilder ejecutados por componente, con rutas fijas y un denominador de superficie constante | Modelos parametrizados y superficie municipal calculada a partir de la geometría |
| Control de calidad | Capas de prueba y topologías con destinos dispersos | QA separado del análisis, con copias, reglas, diagnósticos y evidencias persistentes |
| Automatización | ModelBuilder, sin orquestación integral mediante Python/ArcPy | Tres Script Tools en Python/ArcPy: inicializador de estructura, orquestador de ejecución y limpieza controlada de QA |
| Cartografía | Mapas del estudio con nombres genéricos y dos capas con rutas externas al proyecto | Once mapas identificables, bases locales, rediseño de diez layouts y exportación automatizada |
| Trazabilidad | Resultados históricos usados directamente en los diseños | Huellas SHA-256, informes, respaldos y conservación de la línea base |

## Decisiones de diseño

- **Conservar ModelBuilder y coordinarlo con código.** Decidí mantener la lógica temática existente. El orquestador controla cuándo y dónde se ejecutan los modelos, valida sus interfaces y resultados y registra las decisiones. Así se puede corregir un ramal sin reconstruir la cadena.
- **Tomar los resultados académicos como línea base.** Contrasté los resultados regenerados con los históricos y conservé las categorías y los nombres de campos y productos para no romper mapas ni comparaciones.
- **No promover resultados automáticamente.** Opté por aislar cada ejecución en una carpeta nueva e independiente, sin sustituir las geodatabases operativas.
- **Documentar los hallazgos.** Registré los problemas identificados en las fuentes como advertencias y evité correcciones sin respaldo.

## Intervención técnica

- Reestructuración de las geodatabases y parametrización de los modelos de ModelBuilder del trabajo base.
- Cálculo dinámico de la superficie municipal y sustitución del denominador fijo de los porcentajes.
- Separación de la validación geométrica y topológica del procesamiento temático, con conservación de evidencias.
- Orquestador en Python/ArcPy que coordina los modelos y registra controles de integridad, geometría, balance de superficies, categorías y estadísticas.
- Script Tool de inicialización de la estructura del proyecto, que no sobrescribe ni reproyecta datos.
- Script Tool de limpieza controlada de evidencias QA, con modo de simulación, confirmación explícita y respaldo previo.
- Organización de las conexiones cartográficas, revisión de portabilidad local y rediseño de diez layouts mediante ArcPy y definiciones CIM.

## Flujo de procesamiento

```mermaid
flowchart TD
    A[Insumos y toolbox de referencia] --> B[Carpeta de ejecución independiente]
    B --> C[Verificación de insumos y superficie municipal]
    C --> D[Control geométrico y topológico sobre copias]
    D --> E[Preparación de insumos validados]
    E --> F[Modelos territoriales y productivos]
    F --> G[Capas y estadísticas regeneradas]
    G --> H[Comparación con la línea base]
    H --> I[Informe de validación y evidencias]
    A --> J[Resultados operativos históricos]
    J --> K[Rediseño y revisión cartográfica]
    K --> L[10 layouts y exportaciones PDF/PNG]
```

El análisis utiliza operaciones como Identity, Dissolve, Calculate Field, Summary Statistics y Check Geometry. El orquestador coordina las herramientas de ModelBuilder, aísla las ejecuciones del proyecto operativo y comprueba el resultado antes de cerrar cada prueba. La rama cartográfica utiliza las capas operativas conservadas.

## Resultados de la validación

| Indicador | Resultado |
|---|---:|
| Controles integrales aprobados por ejecución (tres pruebas) | 629/629 |
| Controles fallidos por ejecución | 0 |
| Advertencias documentadas por ejecución | 4 |
| Duración observada de las pruebas integrales | 4 min 41 s – 6 min 4 s |
| Validación de la estructura operativa | 29/29 |
| Portabilidad cartográfica local | 22/22 |
| Mapas / layouts / marcos cartográficos | 11 / 10 / 20 |
| Fuentes cartográficas rotas en el cierre | 0 |
| Exportaciones a 300 dpi | 10 PDF + 10 PNG |

Las cuatro advertencias corresponden a polígonos sin aptitud clasificada, de menos de 1 m² cada uno, conservados para evitar asignarles categorías sin respaldo. Su presencia no se oculta ni implica una reclasificación automática. Los tiempos varían entre corridas y no constituyen una medida de mejora de rendimiento. Las pruebas no constituyen una certificación oficial de calidad.

**Prueba de sensibilidad del denominador.** Para comprobar que el parámetro de superficie interviene en la fórmula, se duplicó el área municipal: los porcentajes se redujeron a la mitad (por ejemplo, agricultura familiar pasó de 7,33 % a 3,67 %) y las hectáreas no cambiaron. Es una prueba de la fórmula, no un resultado temático.

## Hallazgos sobre las fuentes

- **Superposición entre resguardos:** 13 polígonos de superposición, atribuidos a un único par de resguardos (14,6 ha, cerca del 0,016 % del municipio). Estaban en el insumo original y no fueron introducidos por el procesamiento. La unión de geometrías evita el doble conteo en la estadística de presencia, sin reasignar límites.
- **Frontera agrícola:** 2,03 % del municipio queda sin cobertura en la fuente y se conserva como «Sin información».
- **Geometrías con problemas:** ocho autointersecciones en los insumos productivos, presentes tanto en los resultados históricos como en la primera reproducción. La reparación se limitó a copias de trabajo, sin tocar los datos originales.
- **Persistencia de evidencias:** en una prueba, cinco tablas de control no persistían (25 de 30 objetos esperados). Se corrigió la causa en el modelo y el orquestador ahora verifica su existencia y conteo.

## Resultados temáticos

La superficie municipal de referencia utilizada en la validación fue de aproximadamente 94.117,20 ha.

### Sistemas productivos (aptitud)

| Sistema productivo | Aptitud alta | Aptitud media | Aptitud baja | Exclusión legal | No apta |
|---|---:|---:|---:|---:|---:|
| Maíz tecnificado | 39,47 % | 4,45 % | — | 15,84 % | 40,24 % |
| Apicultura | 46,61 % | 6,82 % | 1,03 % | 14,32 % | 31,22 % |
| Maracuyá | 44,65 % | 1,21 % | 2,45 % | 15,84 % | 35,84 % |
| Carne bovina | 48,21 % | 5,00 % | 0,45 % | 15,84 % | 30,49 % |
| Leche bovina | 44,48 % | 8,31 % | 0,53 % | 15,84 % | 30,83 % |

*El guion indica que la categoría no está presente en el conjunto de maíz. Las categorías sin clasificación y el redondeo pueden afectar la suma. Una aptitud alta no implica disponibilidad efectiva del suelo ni sustituye el análisis de restricciones.*

La carne bovina presenta la mayor proporción de aptitud alta de los cinco sistemas estudiados.

### Componente territorial

| Tema | Categoría | % del municipio |
|---|---|---:|
| Frontera agrícola | Condicionada | 43,05 % |
| | No condicionada | 18,25 % |
| | Restricción legal | 36,68 % |
| | Sin información | 2,03 % |
| Agricultura familiar | Agricultura familiar | 7,33 % |
| | No agricultura familiar | 92,67 % |
| Resguardos indígenas | Resguardo indígena | 11,28 % |
| | Sin información | 88,72 % |
| Mercado de tierras | Incluida | 53,01 % |
| | Condicionada | 22,80 % |
| | Excluida | 24,18 % |

*Porcentajes de la superficie municipal calculados en la validación del orquestador V1.1, según las categorías de cada fuente. Describen potencial y restricciones, no el uso actual ni la disponibilidad de predios.*

## Cartografía

![Mapa de aptitud para producción apícola en Saravena](cartografia/06_apicola.png)

*Cartografía revisada en 2026 a partir de los datos del estudio académico; escala de representación 1:330.000.*

| Mapa | Consulta |
|---|---|
| Delimitación municipal | [PDF](cartografia/01_delimitacion_saravena.pdf) |
| Agricultura familiar | [PDF](cartografia/02_agricultura_familiar.pdf) |
| Frontera agrícola | [PDF](cartografia/03_frontera_agricola.pdf) |
| Mercado de tierras | [PDF](cartografia/04_mercado_de_tierras.pdf) |
| Resguardos indígenas | [PDF](cartografia/05_resguardos_indigenas.pdf) |
| Aptitud apícola | [PDF](cartografia/06_apicola.pdf) |
| Aptitud de maíz tecnificado | [PDF](cartografia/07_maiz_tecnificado.pdf) |
| Aptitud de maracuyá | [PDF](cartografia/08_maracuya.pdf) |
| Aptitud de carne bovina | [PDF](cartografia/09_carne_bovina.pdf) |
| Aptitud de leche bovina | [PDF](cartografia/10_leche_bovina.pdf) |

Sistema de referencia: MAGNA-SIRGAS 2018 / Origen Nacional (EPSG:9377). Fuentes temáticas: SIPRA, UPRA (frontera agrícola, junio de 2025), SIAC y Agencia Nacional de Tierras, según los créditos de cada mapa.

## Documentación y muestra de código

- [Resumen técnico (PDF)](documentacion/Resumen_Tecnico_Saravena.pdf): metodología, controles y resultados.
- [Fragmentos de Python y ArcPy](scripts/Ejemplos_ArcPy.md): ejemplos del orquestador, parametrización, control de calidad, integridad y automatización cartográfica, con su contexto y los resultados registrados.

El orquestador completo se conserva en privado: depende de la toolbox operativa, las geodatabases y los insumos originales, que no se incluyen en el repositorio y están sujetos a las condiciones de uso de sus fuentes. También contiene referencias específicas del proyecto.

## Tecnologías y competencias

ArcGIS Pro · ModelBuilder · ArcPy · Python · File Geodatabase · Validación topológica · Automatización geoespacial · Diseño cartográfico · Análisis territorial agropecuario.

## Alcance y reproducibilidad

Este portafolio documenta la intervención técnica y sus resultados; no es un paquete autónomo de ejecución. Para reproducir el flujo completo se requieren ArcGIS Pro, las licencias correspondientes, la toolbox operativa y los insumos originales. El flujo está configurado para Saravena: la portabilidad cartográfica se comprobó trasladando una copia dentro del mismo equipo, y no se ha validado la ejecución en otros equipos ni en otros municipios.

Las salidas regeneradas se conservaron en entornos independientes de prueba. No se sustituyeron las geodatabases operativas ni se actualizaron las fuentes de información; el cambio consolidado corresponde a la cartografía. Los archivos de trabajo, los datos originales y los documentos con rutas personales se mantienen fuera de la publicación.

## Créditos

Antecedente académico: trabajo grupal de cuatro integrantes de la Especialización en Sistemas de Información Geográfica de la Universidad Pedagógica y Tecnológica de Colombia (UPTC), presentado en octubre de 2025. Ese trabajo aportó los modelos base de ModelBuilder y los productos cartográficos que sirvieron de línea base.

La parametrización, la automatización con Python/ArcPy, los controles de calidad, la documentación y el rediseño cartográfico de 2026 son de **Juana Valentina Rincón Prieto**. Se utilizó asistencia de IA para proponer y depurar código, con ejecución, revisión de resultados y validación visual en ArcGIS Pro.

Los créditos de las fuentes y del trabajo académico deben conservarse. Los fragmentos de código se ofrecen bajo MIT y la documentación original bajo CC BY-NC 4.0, con las exclusiones detalladas en [LICENSE](LICENSE). La consulta de este portafolio no concede por sí misma autorización para redistribuir los datos o productos de terceros.
