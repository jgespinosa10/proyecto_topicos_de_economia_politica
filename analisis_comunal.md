# Análisis comunal y agrupaciones municipales

## 1. Propósito y alcance

Este documento consolida la caracterización y las agrupaciones comunales construidas en el notebook [`procesamiento_datos.ipynb`](./procesamiento_datos.ipynb). La finalidad es describir la heterogeneidad entre municipios y contar con tipologías comparables para orientar el análisis territorial de la propuesta sobre la Ley de Fomento al Reciclaje (Ley REP).

Los resultados son descriptivos y exploratorios: no miden el efecto causal de la Ley REP ni de los convenios con Sistemas de Gestión. Además, el análisis de residuos que se resume aquí abarca residuos municipales en general. Todavía no filtra envases y embalajes según la Lista Europea de Residuos (LER), por lo que sus porcentajes de valorización no son la variable de resultado definida en la propuesta.

## 2. Datos y unidad de análisis

- **Caracterización municipal:** 42 archivos de indicadores municipales procesados y combinados. Para caracterizar cada comuna se promediaron sus observaciones disponibles de 2022 a 2025. Los valores no numéricos —incluidos «Sin Servicio», «No Aplica» y «No Recepcionado»— se trataron como faltantes.
- **Residuos municipales:** 12 archivos SINADER procesados, correspondientes a 2014–2025. Para el análisis de gestión se excluyeron hojas resumen sin comuna y entradas a instalaciones que podrían duplicar toneladas. Se conservaron reportes de generación municipal con `tipo_recepcion` igual a 2 o sin información.
- **Cruce:** los nombres de comuna se normalizaron para retirar tildes y resolver alias entre fuentes. En 2025 se cruzaron 345 comunas. Las entradas «Antartica» y «Antártica» de SINADER no encontraron correspondencia municipal y quedaron fuera.
- **Unidad de análisis:** comuna/municipio. Los indicadores presupuestarios expresados en miles de pesos se mantienen en esa unidad; los porcentajes de residuos por grupo se ponderan por toneladas y no son promedios simples entre comunas.

### Cobertura observada de SINADER

| Año | Comunas con registros | Toneladas generadas (aprox.) |
|---:|---:|---:|
| 2014 | 288 | 6.799.080 |
| 2015 | 301 | 7.183.876 |
| 2016 | 301 | 7.213.891 |
| 2017 | 345 | 8.121.813 |
| 2018 | 345 | 8.177.448 |
| 2019 | 345 | 7.860.784 |
| 2020 | 345 | 7.895.810 |
| 2021 | 345 | 9.062.752 |
| 2022 | 345 | 8.669.104 |
| 2023 | 343 | 8.651.813 |
| 2024 | 345 | 8.600.411 |
| 2025 | 345 | 8.453.322 |

La cobertura no es constante en los primeros años y la disponibilidad de información de tratamiento varía entre periodos. Antes de interpretar cambios temporales de gestión conviene verificar en cada año la cobertura y el carácter estimado de los reportes.

## 3. Caracterización de comunas

Se calcularon los siguientes indicadores a partir de los códigos SINIM seleccionados en el notebook:

### Tamaño y recursos

- **Personal:** número de funcionarios (`IRH17`).
- **Ingresos totales:** `IADM01`, en miles de pesos. Se usó como aproximación de escala presupuestaria; no equivale al gasto ejecutado.
- **Ingresos propios permanentes:** ingresos totales multiplicados por el porcentaje correspondiente a `IADM02`.
- Para cada una de esas tres dimensiones se consideró «Grande» a una comuna en o sobre el percentil 75 de la distribución. La categoría de tamaño global es **Grande** si alcanza ese umbral en al menos dos dimensiones, **Mediano** si lo alcanza en una y **Pequeño** si no lo alcanza en ninguna. Cuando no hay indicadores disponibles se conserva «Sin datos».

### Ruralidad

Se utilizó el porcentaje de población rural (`ICAR008`): **Urbana** bajo 25%, **Mixta** desde 25% y bajo 50%, y **Rural** desde 50%.

### Vulnerabilidad

El índice de vulnerabilidad es el promedio de los percentiles comunales de pobreza CASEN (`ISOC001`) y del porcentaje de hogares en el tramo RSH 0–40%. La clasificación es **Muy vulnerable** desde el percentil 75 del índice, **Vulnerabilidad media** desde 0,40 y bajo 0,75, y **Baja vulnerabilidad** bajo 0,40. Los casos sin información se mantienen separados.

### Prioridad de gasto e inversión

La prioridad de gasto identifica el área con mayor porcentaje de gasto devengado entre los indicadores SINIM `IADM130`–`IADM135`. También se calcula la prioridad excluyendo gestión interna y el porcentaje de gasto de capital como `100 - IADM12`. En el perfil de grupos se presentan las medianas de gestión interna, servicios comunitarios, programas sociales y gasto de capital.

## 4. Construcción de las tipologías

Se aplicó **K-Means** a nueve variables de la caracterización:

1. Logaritmo de funcionarios.
2. Logaritmo de ingresos totales.
3. Logaritmo de ingresos propios permanentes.
4. Porcentaje de población rural.
5. Índice de vulnerabilidad.
6. Porcentaje de gasto en gestión interna.
7. Porcentaje de gasto en servicios comunitarios.
8. Porcentaje de gasto en programas sociales.
9. Porcentaje de gasto de capital.

Los faltantes se imputaron con la mediana de cada variable y las variables se estandarizaron antes de ajustar el modelo. Se compararon valores de *k* entre 2 y 8 mediante el coeficiente *silhouette*:

| Número de grupos (*k*) | *Silhouette* |
|---:|---:|
| 2 | 0,2982 |
| 3 | 0,2035 |
| 4 | 0,2096 |
| 5 | 0,2038 |
| 6 | 0,2058 |
| 7 | 0,2090 |
| 8 | 0,2081 |

Se retuvieron **cuatro grupos** por interpretabilidad, aunque el valor de *silhouette* no indica una separación nítida entre tipos de comuna. Por lo tanto, los grupos deben leerse como perfiles descriptivos, no como clases naturales o categorías administrativas. La estimación usa `n_init=20` y `random_state=0`. Para facilitar su lectura, la numeración se ordenó de mayor a menor ingreso total mediano.

## 5. Perfil de los grupos

Las cifras siguientes son medianas comunales dentro de cada grupo, salvo el número de comunas. Los ingresos y recursos propios están en miles de pesos; la vulnerabilidad es un índice entre 0 y 1.

| Grupo | Comunas | Funcionarios | Ingresos totales | Ingresos propios permanentes | Población rural (%) | Índice de vulnerabilidad | Pobreza CASEN (%) | Gestión interna (%) | Servicios comunitarios (%) | Programas sociales (%) | Gasto de capital (%) | Lectura sintética |
|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---|
| 1 | 25 | 344,50 | 56.362.979,25 | 18.663.869,39 | 1,44 | 0,22 | 7,14 | 36,34 | 58,56 | 3,00 | 53,89 | Ingresos altos, predominantemente urbano, baja vulnerabilidad, alta inversión y mayor peso de servicios comunitarios. |
| 2 | 88 | 287,88 | 29.876.967,75 | 11.609.207,38 | 5,22 | 0,23 | 7,02 | 62,01 | 27,51 | 5,70 | 21,61 | Ingresos altos, predominantemente urbano, baja vulnerabilidad y mayor peso de gestión interna. |
| 3 | 106 | 93,12 | 10.585.469,88 | 2.083.619,60 | 32,33 | 0,62 | 11,20 | 53,32 | 29,67 | 9,04 | 18,85 | Menores ingresos, perfil mixto y mayor peso de gestión interna. |
| 4 | 126 | 61,00 | 6.306.157,88 | 1.148.477,33 | 55,45 | 0,66 | 10,71 | 72,98 | 15,25 | 5,14 | 23,11 | Menores ingresos, ruralidad alta, vulnerabilidad elevada y mayor peso de gestión interna. |

### Composición por tamaño global

Número de comunas en cada categoría:

| Grupo | Grande | Mediano | Pequeño | Total |
|---:|---:|---:|---:|---:|
| 1 | 17 | 2 | 6 | 25 |
| 2 | 69 | 11 | 8 | 88 |
| 3 | 1 | 5 | 100 | 106 |
| 4 | 1 | 2 | 123 | 126 |

### Composición por vulnerabilidad

Número de comunas en cada categoría:

| Grupo | Baja vulnerabilidad | Vulnerabilidad media | Muy vulnerable | Total |
|---:|---:|---:|---:|---:|
| 1 | 19 | 5 | 1 | 25 |
| 2 | 70 | 18 | 0 | 88 |
| 3 | 15 | 57 | 34 | 106 |
| 4 | 28 | 49 | 49 | 126 |

La clasificación del índice y la descripción textual automática del perfil no usan exactamente el mismo umbral: para describir un grupo como «muy vulnerable» se usó un índice mediano de al menos 0,65. Por eso el Grupo 3, con mediana 0,62, se describe como mixto sin esa etiqueta, aunque contiene 34 comunas clasificadas como muy vulnerables.

## 6. Gestión de residuos por grupo: corte 2025

En 2025 se registraron **8.453.322 toneladas** en las 345 comunas cruzadas con SINIM. El resumen por grupo se calcula como la suma de toneladas de cada destino dividida por las toneladas generadas del grupo; la mediana de kg por habitante es, en cambio, la mediana entre comunas.

| Grupo | Comunas | Toneladas generadas | Mediana kg por habitante | Valorización (%) | Eliminación (%) | Recepción/almacenamiento (%) | Sin destino informado (%) | Toneladas estimadas (%) |
|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | 25 | 1.671.860,0 | 417,9 | 3,0 | 95,6 | 1,3 | 0,0 | 31,6 |
| 2 | 88 | 5.214.272,3 | 448,9 | 0,6 | 90,1 | 2,8 | 6,5 | 38,3 |
| 3 | 106 | 1.103.457,0 | 360,6 | 0,8 | 81,5 | 1,4 | 16,3 | 23,3 |
| 4 | 126 | 463.733,2 | 357,5 | 0,9 | 81,4 | 0,3 | 17,4 | 16,9 |

En este corte, la mayor proporción ponderada de valorización general corresponde al Grupo 1 (3,0%); en los Grupos 2–4 se ubica entre 0,6% y 0,9%. La proporción de toneladas estimadas y de casos sin destino informado muestra diferencias entre grupos, así que estos contrastes deben interpretarse junto con la calidad y cobertura de los reportes, y no como evidencia de un efecto de capacidad municipal.

Como observación de calidad de datos, el notebook detectó comunas con generación por habitante particularmente alta que deben revisarse antes de usarlas en estimaciones: Mejillones, Primavera, Pichilemu, El Tabo, Timaukel, Cabo de Hornos, Los Vilos, Algarrobo, El Quisco y Sierra Gorda. Por ejemplo, Mejillones registra 2.486,8 kg por habitante en 2025. Estos valores pueden reflejar actividad local, diferencias de declaración o errores y no se descartaron automáticamente.

## 7. Listado de comunas por grupo

El listado se presenta en mayúsculas y sin tildes para mantener una escritura uniforme con la normalización usada en el cruce. Las categorías reúnen a las 345 comunas con caracterización SINIM disponible; Antártica no forma parte de este cruce.

### Grupo 1 — escala alta, urbano y con mayor gasto en servicios comunitarios (25)

ANCUD; ANTOFAGASTA; CALERA DE TANGO; COLINA; CONCHALI; CURANILAHUE; LAMPA; MACUL; MARIA ELENA; MARIA PINTO; MELIPILLA; PANGUIPULLI; PENALOLEN; POZO ALMONTE; PUDAHUEL; QUELLON; QUILPUE; QUINTA NORMAL; RENCA; SAN BERNARDO; SAN JOAQUIN; SAN MIGUEL; VALPARAISO; VINA DEL MAR; NUNOA.

### Grupo 2 — escala alta, urbano y con mayor gasto en gestión interna (88)

ALGARROBO; ALTO HOSPICIO; ARICA; AYSEN; BUIN; CALAMA; CALDERA; CALERA; CASABLANCA; CASTRO; CERRILLOS; CERRO NAVIA; CHIGUAYANTE; CHILLAN; CONCEPCION; CONCON; COPIAPO; COQUIMBO; CORONEL; COYHAIQUE; CURICO; DIEGO DE ALMAGRO; EL BOSQUE; EL TABO; ESTACION CENTRAL; HUALPEN; HUECHURABA; INDEPENDENCIA; IQUIQUE; LA CISTERNA; LA FLORIDA; LA GRANJA; LA PINTANA; LA REINA; LA SERENA; LAS CONDES; LIMACHE; LINARES; LO BARNECHEA; LO ESPEJO; LO PRADO; LOS ANDES; LOS ANGELES; LOTA; MACHALI; MAIPU; MOSTAZAL; NATALES; OSORNO; OVALLE; PADRE HURTADO; PAINE; PEDRO AGUIRRE CERDA; PENCO; PENAFLOR; PIRQUE; PROVIDENCIA; PUCHUNCAVI; PUCON; PUENTE ALTO; PUERTO MONTT; PUERTO VARAS; PUNTA ARENAS; QUILICURA; QUILLOTA; QUINTERO; RANCAGUA; RECOLETA; RENGO; SAN ANTONIO; SAN FELIPE; SAN FERNANDO; SAN JOSE DE MAIPO; SAN PEDRO DE ATACAMA; SAN PEDRO DE LA PAZ; SAN RAMON; SANTIAGO; SANTO DOMINGO; TALAGANTE; TALCA; TALCAHUANO; TEMUCO; TOME; VALDIVIA; VILLA ALEMANA; VILLARRICA; VITACURA; ZAPALLAR.

### Grupo 3 — menores ingresos, perfil mixto y gasto principal en gestión interna (106)

ANDACOLLO; ANGOL; ARAUCO; BULNES; CABILDO; CABRERO; CALBUCO; CANELA; CARAHUE; CARTAGENA; CATEMU; CAUQUENES; CANETE; CHANARAL; CHILLAN VIEJO; CHIMBARONGO; CHOLCHOL; CHEPICA; CISNES; COCHRANE; COELEMU; COLLIPULLI; COLTAUCO; COMBARBALA; CONSTITUCION; CUNCO; CURACAUTIN; CURACAVI; DONIHUE; EL QUISCO; FREIRE; FRESIA; FRUTILLAR; GALVARINO; GORBEA; HUALQUI; HUARA; HUASCO; ILLAPEL; ISLA DE MAIPO; ISLA DE PASCUA; LA CRUZ; LA LIGUA; LA UNION; LAJA; LAS CABRAS; LAUTARO; LEBU; LICANTEN; LLAILLAY; LONCOCHE; LONGAVI; LOS MUERMOS; LOS SAUCES; LOS VILOS; LOS ALAMOS; MAULE; MEJILLONES; MELIPEUCO; MOLINA; MONTE PATRIA; MULCHEN; NACIMIENTO; NANCAGUA; NEGRETE; NINHUE; NOGALES; NUEVA IMPERIAL; PADRE LAS CASAS; PAILLACO; PARRAL; PERALILLO; PEUMO; PICA; PICHILEMU; PITRUFQUEN; PLACILLA; PUQUELDON; PURRANQUE; QUEILEN; QUEMCHI; QUILLON; RENAICO; REQUINOA; RETIRO; RINCONADA; RIO BUENO; SAAVEDRA; SALAMANCA; SAN CARLOS; SAN CLEMENTE; SAN JAVIER; SAN VICENTE; SANTA BARBARA; SANTA CRUZ; SANTA JUANA; TENO; TEODORO SCHMIDT; TOCOPILLA; TOLTEN; VALLENAR; VICTORIA; VICUNA; VILCUN; YUMBEL; YUNGAY.

### Grupo 4 — menores ingresos, rural y vulnerable (126)

ALHUE; ALTO BIOBIO; ALTO DEL CARMEN; ANTUCO; CABO DE HORNOS; CALLE LARGA; CAMARONES; CAMINA; CHAITEN; CHANCO; CHILE CHICO; CHONCHI; COBQUECURA; COCHAMO; CODEGUA; COIHUECO; COINCO; COLBUN; COLCHANE; CONTULMO; CORRAL; CURACO DE VELEZ; CURARREHUE; CUREPTO; DALCAHUE; EL CARMEN; EL MONTE; EMPEDRADO; ERCILLA; FLORIDA; FREIRINA; FUTALEUFU; FUTRONO; GENERAL LAGOS; GRANEROS; GUAITECAS; HIJUELAS; HUALAIHUE; HUALANE; JUAN FERNANDEZ; LA ESTRELLA; LA HIGUERA; LAGO RANCO; LAGO VERDE; LAGUNA BLANCA; LANCO; LITUECHE; LLANQUIHUE; LOLOL; LONQUIMAY; LOS LAGOS; LUMACO; MALLOA; MARCHIHUE; MARIQUINA; MAULLIN; MAFIL; NAVIDAD; OLIVAR; OLLAGUE; OLMUE; O HIGGINS; PAIGUANO; PALENA; PALMILLA; PANQUEHUE; PAPUDO; PAREDONES; PELARCO; PELLUHUE; PEMUCO; PENCAHUE; PERQUENCO; PETORCA; PICHIDEGUA; PINTO; PORTEZUELO; PORVENIR; PRIMAVERA; PUERTO OCTAY; PUMANQUE; PUNITAQUI; PUREN; PUTAENDO; PUTRE; PUYEHUE; QUILACO; QUILLECO; QUINCHAO; QUINTA DE TILCOCO; QUIRIHUE; RAUCO; ROMERAL; RANQUIL; RIO CLARO; RIO HURTADO; RIO IBANEZ; RIO NEGRO; RIO VERDE; SAGRADA FAMILIA; SAN ESTEBAN; SAN FABIAN; SAN GREGORIO; SAN IGNACIO; SAN JUAN DE LA COSTA; SAN NICOLAS; SAN PABLO; SAN PEDRO; SAN RAFAEL; SAN ROSENDO; SANTA MARIA; SIERRA GORDA; TALTAL; TIERRA AMARILLA; TILTIL; TIMAUKEL; TIRUA; TORRES DEL PAINE; TORTEL; TRAIGUEN; TREHUACO; TUCAPEL; VICHUQUEN; VILLA ALEGRE; YERBAS BUENAS; NIQUEN.

> **Nota de revisión del listado:** las membresías y conteos se reproducen de la ejecución del notebook. Antes de usar este apéndice en una entrega formal, conviene regenerar las tablas directamente desde el dataframe y revisar la acentuación editorial de los nombres.

## 8. Lectura para la propuesta de investigación

Las tipologías muestran una asociación descriptiva entre escala, ruralidad, vulnerabilidad y composición del gasto. En particular, los Grupos 3 y 4 reúnen 232 comunas de menor escala, y el Grupo 4 concentra la mayor ruralidad mediana y una alta proporción de comunas muy vulnerables. Esta heterogeneidad es pertinente para motivar el análisis de capacidad municipal y la distribución territorial de servicios REP.

Para integrarlo rigurosamente a la evaluación propuesta:

1. Usar estas categorías como una caracterización inicial o como estratos de heterogeneidad, no como medida directa de capacidad institucional ni de adopción de convenios.
2. Construir por comuna y año la variable de resultado específica para envases y embalajes, aplicando el filtro LER y las definiciones de valorización de la propuesta.
3. Verificar que tratamiento, resultados y controles compartan un panel temporal y una llave comunal consistente; resolver explícitamente las comunas no cruzadas y los cambios de nombre.
4. Contrastar las tendencias previas y el soporte común entre comunas tratadas y de comparación. La tipología no resuelve por sí sola la selección no aleatoria de los Sistemas de Gestión.
5. Evaluar si los indicadores continuos de capacidad fiscal/institucional del SINIM son más informativos que una categoría fija, y luego reportar heterogeneidad por grupo de manera transparente.
6. Separar claramente valorización total municipal de valorización de envases y embalajes. El corte de 2025 aquí presentado sirve para exploración de datos y calidad de reporte, no para concluir sobre el cumplimiento o impacto de la Ley REP.
