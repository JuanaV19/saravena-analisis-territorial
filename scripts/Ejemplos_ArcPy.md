# Automatización geoespacial con Python y ArcPy

**Juana Valentina Rincón Prieto**  
Ingeniera Agrónoma | Especialista en Sistemas de Información Geográfica  
Saravena, Arauca — actualización técnica de 2026

**Resultados registrados:** 629/629 controles integrales aprobados, cuatro advertencias documentadas, 9 capas y 9 tablas regeneradas en pruebas independientes y 10 layouts profesionales.

## El reto

El análisis académico grupal de 2025 ya producía cartografía y estadísticas de aptitud agropecuaria, apoyado en modelos de ModelBuilder. Todo el código Python/ArcPy de esta muestra es de autoría propia. En la revisión de 2026 trabajé en la parametrización de los modelos de ModelBuilder, su ejecución coordinada y la validación de los resultados frente a la referencia histórica. Las pruebas se realizaron en carpetas independientes para conservar el proyecto operativo.

| Entrada | Procesamiento | Resultado |
|---|---|---|
| 10 capas poligonales, referencia EPSG:9377 | Inicialización, dos modelos de topología y cinco modelos temáticos | 9 capas finales y 9 tablas estadísticas en la ejecución experimental |
| Capas históricas conservadas y cartografía base | Reorganización de enlaces, diseño y exportación automatizada | 10 layouts profesionales en PDF y PNG |

Los cuatro modelos territoriales procesan frontera agrícola, agricultura familiar, resguardos indígenas y mercado de tierras. Un quinto modelo integra los cinco sistemas productivos: maíz cálido, apicultura, maracuyá, carne y leche bovina.

## 1. Coordinar los modelos desde una sola herramienta

El orquestador V1.1 recibe dos carpetas, comprueba la estructura de trabajo, prepara una copia independiente e importa una copia de la toolbox. Antes de ejecutar los modelos verifica sus parámetros y salidas derivadas. La secuencia general es:

```mermaid
flowchart TD
    A[Proyecto original] --> B[Carpeta experimental y copia de insumos]
    B --> C[Control geométrico y topológico]
    C --> D[Insumos productivos validados]
    D --> E[Modelos territoriales y productivos]
    E --> F[9 capas y 9 tablas]
    F --> G[Validación y comparación histórica]
    G --> H[Informe y evidencias]
```

El siguiente fragmento de `execute()` invoca los dos modelos de topología y comprueba sus productos antes de continuar.


```python
call_tool(topo_t, [str(ins), str(evi)], "Topologia territorial", report)
validate_qa(ins, evi, diag, QA_TERR, TERR, TERRITORIAL, report)
call_tool(topo_p, [str(ins), str(evi)], "Topologia productiva", report)
validate_qa(ins, evi, diag, QA_PROD, PROD, PRODUCTIVO, report)
```

Una función compartida ejecuta los modelos, registra los mensajes y mide su duración. El bloque `try/except` conserva el diagnóstico de ArcPy si ocurre un error y lo propaga al manejador de la ejecución.


```python
def call_tool(tool, args, label, report):
    report.section("EJECUCION - " + label)
    start = time.perf_counter()
    try:
        result = tool(*args)
    except Exception:
        report.log(arcpy.GetMessages())
        raise
    report.log(result.getMessages())
    report.log(f"Duracion: {time.perf_counter()-start:.2f} s")
    return result
```

En la etapa temática, el código recorre los cuatro modelos territoriales y llama después al modelo productivo unificado. Cada llamada recibe las geodatabases de entrada, intermediarios y resultados, además de la superficie municipal calculada. Se comprueba que las salidas derivadas correspondan a los archivos esperados.


```python
report.section("5. CINCO MODELOS TEMATICOS - NUEVOS RESULTADOS")
for name, spec in zip(T_MODELS, T_PRODUCTS):
    result = call_tool(themes[name], [str(ins), str(inter), str(final), denominator], name, report)
    output_paths(result, [final / p for p in spec[1:3]], report)
    del result
result = call_tool(model_p, [str(valid), str(inter), str(final), denominator],
                   "Model1 - Sistemas productivos", report)
output_paths(result, [final / name for spec in P_PRODUCTS for name in spec[1:3]], report)
```

**Qué demuestra:** integración de ModelBuilder y ArcPy, parametrización, reutilización de funciones, gestión de excepciones y verificación de salidas.

## 2. Calcular superficies y porcentajes sin una constante fija

Antes de la revisión, el área municipal estaba escrita directamente en las expresiones de porcentaje. Se incorporó el parámetro `Area_Municipal_Ha` de tipo Double. El flujo obtiene su valor de la geometría municipal copiada.


```python
def area_ha(path):
    with arcpy.da.SearchCursor(str(path), ["SHAPE@AREA"]) as cur:
        return math.fsum(row[0] for row in cur) / 10000.0
```

```python
denominator = area_ha(muni)
report.check(math.isfinite(denominator) and denominator > 0, "Denominador positivo", True)
```

`SHAPE@AREA` representa el área geométrica en las unidades cuadradas del sistema proyectado utilizado. Como el sistema del estudio trabaja en metros, se divide por 10.000 para expresarla en hectáreas. Para Saravena se obtuvo aproximadamente **94.117,20 ha**.

Los modelos conservan la lógica temática del estudio: superposición con el municipio mediante Identity, agrupación por categoría con Dissolve, cálculo de hectáreas y generación de tablas con Summary Statistics. El orquestador compara las tablas con las entidades de salida:


```python
report.check(n == len(areas[key]), f"Frecuencia correcta: {key[-1]!r}")
report.check(abs(ha - math.fsum(areas[key])) <= AREA_TOL_HA,
             f"Suma de hectareas correcta: {key[-1]!r}")
report.check(abs(pct - ha / denominator * 100) <= PCT_TOL,
             f"Porcentaje con denominador calculado: {key[-1]!r}")
```

La comprobación usa la frecuencia, la suma de superficies y el porcentaje calculado con la superficie municipal. También se contrasta el atributo de área de cada entidad con su geometría. La parametrización facilita la adaptación del flujo; esta versión aún contiene referencias específicas de Saravena y no se ha validado en otros municipios.

**Qué demuestra:** cálculos geoespaciales, lectura con cursores, validación de atributos y coherencia de estadísticas agropecuarias.

## 3. Control de calidad antes del procesamiento temático

Se revisaron la referencia espacial, el número de entidades, las categorías productivas y la persistencia de las salidas de control. Se conservaron las evidencias de los modelos de topología y se ejecutó una comprobación geométrica posterior sobre cada copia QA.


```python
report.check(count(qa) == count(ins / component / source_name),
             "Sin perdida de entidades QA: " + suffix, True)
report.check(count(check) == 0, "Check Geometry del modelo: " + suffix, True)
post = diag / ("Post_QA_" + suffix)
arcpy.management.CheckGeometry(str(qa), str(post))
report.check(count(post) == 0, "Check Geometry posterior: " + suffix, True)
measured = tuple(count(p) for p in errors)
report.log(f"{suffix} | Errores punto/linea/poligono = {measured}")
report.check(measured == EXPECTED_ERRORS[suffix],
             "Perfil topologico coincide con diagnostico previo: " + suffix, True)
```

`CheckGeometry` detecta problemas en geometrías individuales. Las reglas topológicas evalúan relaciones espaciales entre entidades. Se compararon los recuentos de errores de punto, línea y polígono con los del diagnóstico previo, sin ocultarlos ni convertirlos automáticamente en excepciones. Los recuentos coincidentes no demuestran por sí solos que los errores tengan idénticas ubicaciones.

**Qué demuestra:** diferenciación entre geometría y topología, control de pérdida de entidades y trazabilidad del diagnóstico.

## 4. Distinguir un dato sin clasificación de una categoría de aptitud

La prueba integral registró cuatro polígonos sin aptitud clasificada, de aproximadamente 0,090–0,251 m² cada uno. La decisión fue conservarlos y registrar advertencias, ya que una categoría vacía no permite concluir que el área sea «No apta».

El siguiente fragmento contrasta los grupos de la tabla regenerada con la referencia histórica. Una categoría histórica que desaparece produce un control fallido. Solo se admite como advertencia un grupo productivo nuevo que corresponda a un único polígono sin clase, de hasta 1 m². Este límite fue definido para el diagnóstico del caso, no como norma cartográfica.


```python
BLANK_LIMIT_M2 = 1.0  # umbral diagnostico local, no norma oficial
```

```python
extras = set(stats) - set(baseline)
missing = set(baseline) - set(stats)
report.check(not missing, f"Sin categorias historicas perdidas: {missing!r}")
for key in extras:
    n, ha, pct = stats[key]
    if product and blank(key[-1]) and n == 1 and ha*10000 <= BLANK_LIMIT_M2:
        report.warning(f"Poligono sin aptitud clasificada conservado: {key!r}, {ha*10000:.9f} m2")
    else:
        report.check(False, f"Grupo nuevo no previsto: {key!r}")
```

**Qué demuestra:** manejo de valores vacíos, reglas de validación, criterio agronómico y tratamiento explícito de casos excepcionales.

## 5. Proteger los datos y registrar resultados verificables

El orquestador calcula huellas de archivos y conjuntos de datos antes de iniciar los modelos. Para las capas y tablas, la función interna considera el esquema, los atributos, las geometrías en formato WKB y la cantidad de registros. Las compara al finalizar la prueba para detectar modificaciones en los elementos controlados.

Antes y después de los modelos topológicos:


```python
run_baseline = {p: dataset_hash(p) for p in run_inputs}
```

```python
for path, signature in run_baseline.items():
    report.check(dataset_hash(path) == signature,
                 "Insumo de ejecucion sin reparacion directa: " + path.name, True)
```

El cálculo SHA-256 de los archivos APRX y ATBX permite comprobar su contenido a nivel de bytes. Además, el informe distingue controles aprobados, fallidos y advertencias. El orquestador conserva las salidas experimentales y no las promueve automáticamente al proyecto operativo.

**Qué demuestra:** diseño de ejecuciones seguras, integridad de datos, comprobación de regresiones y documentación de auditoría.

## 6. Automatizar la presentación cartográfica

La organización y el rediseño de los layouts se ejecutaron en una etapa posterior, con una plantilla piloto y revisión visual. Mediante ArcPy se adaptaron títulos, leyendas, simbología, elementos del layout y conexiones cartográficas. Las figuras finales conservan las fuentes del estudio.

El siguiente ejemplo es una versión abreviada de la exportación por lotes, elaborada para ilustrar esa etapa. Recibe un objeto ArcGISProject y una carpeta de destino nueva:

```python
from pathlib import Path

def exportar_coleccion(proyecto, destino):
    layouts = sorted(proyecto.listLayouts(), key=lambda x: x.name)
    if len(layouts) != 10 or proyecto.listBrokenDataSources():
        raise RuntimeError("Revisar la colección antes de exportar")

    carpeta = Path(destino)
    carpeta.mkdir(parents=True, exist_ok=False)
    for numero, layout in enumerate(layouts, 1):
        nombre = f"{numero:02d}_{layout.name}"
        layout.exportToPDF(str(carpeta / (nombre + ".pdf")), resolution=300)
        layout.exportToPNG(str(carpeta / (nombre + ".png")), resolution=300)
```

**Qué demuestra:** automatización de productos gráficos, estructura consistente de archivos y exportación de salidas para informes y portafolios.

## Evidencia de ejecución

| Control | Resultado registrado |
|---|---|
| Validación integral | 629/629 controles aprobados; cero fallidos; cuatro advertencias |
| Productos de geoprocesamiento | 9 capas y 9 tablas; 9 capas finales sin problemas en Check Geometry |
| Estructura operativa | 29/29 controles aprobados |
| Portabilidad cartográfica local | 22/22 controles aprobados; sin fuentes rotas ni externas |
| Colección cartográfica profesional | 11 mapas, 10 layouts y 20 marcos; 10 PDF + 10 PNG a 300 dpi |

Los 629 controles se registraron en tres pruebas integrales, con tiempos observados de aproximadamente 4 min 41 s a 6 min 4 s. No se realizó una comparación controlada de tiempos con el procedimiento anterior. La portabilidad se verificó en otra carpeta del mismo equipo.

Como resultado agronómico ilustrativo, la carne bovina concentra el mayor porcentaje de aptitud alta de los cinco sistemas evaluados (48,21 %). El valor expresa aptitud espacial según los insumos del estudio; no equivale a disponibilidad efectiva de tierras.

## Alcance de esta muestra

Los fragmentos de los apartados 1 a 5 se tomaron del orquestador V1.1. Las variables como `report`, `ins`, `stats` y `baseline` pertenecen a su contexto de ejecución. El apartado 6 es un ejemplo adaptado. En la revisión de esta muestra se verificó la sintaxis de los fragmentos y se realizaron diez comprobaciones locales de lógica con objetos simulados, incluidas llamadas de exportación. No se volvió a ejecutar ArcGIS Pro ni se comprobaron las exportaciones reales con ese ejemplo abreviado. Se mantiene privada la implementación completa, las geodatabases y la toolbox. Los resultados de la validación corresponden a las pruebas reales de la versión operativa, no a la ejecución aislada de los ejemplos.

La actualización de 2026 fue realizada por Juana Valentina Rincón Prieto, con asistencia de IA para proponer y depurar código, ejecución en ArcGIS Pro y revisión de resultados. Los créditos del trabajo académico colectivo de 2025 y las fuentes de información figuran en el [README](../README.md).

[Consultar la metodología, los resultados y la colección cartográfica](../README.md)

## Licencia

Los fragmentos de código se publican bajo licencia MIT y el texto de este documento bajo CC BY-NC 4.0, según se detalla en el archivo [LICENSE](../LICENSE).
