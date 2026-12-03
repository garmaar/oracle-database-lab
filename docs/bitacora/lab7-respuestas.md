# Laboratorio 7 · Respuestas · E028

<!--
CÓMO SE RELLENA
- Copia este archivo como docs/bitacora/lab7-respuestas.md y pon tu código en el título.
- Responde con TUS números: cada respuesta cita el archivo de evidencia de donde sale (docs/bitacora/lab7/evidencia/...).
  Una cifra sin evidencia no puntúa. Las cifras del PPTX son de referencia: las tuyas serán parecidas, no iguales.
- 3 a 6 líneas por pregunta. No pegues salidas enteras: el archivo de evidencia ya las tiene.
- No borres los títulos: scripts/lab7/09-verificacion-final.sh comprueba que están todos.
-->

## Parte B · C01 · Más sesiones no es más rendimiento
1. ¿Cuántas llamadas por segundo y qué p95 tuviste con 1, 2 y 8 sesiones? ¿Qué número de sesiones recomiendas y por qué? Con 1 sesion hace 3,8 llamadas por segundo, el p95 es de 293,7ms, con 2 sesiones tuve 7,3 llamadas por segundo, y un p95 de 338ms y con 8 sesiones tuve unas 6,7 llamadas por segundo y un p95 de 1560,6ms. Recomendaria 2 sesiones porque coincide con 'CPU_COUNT=2', entrega mas throughput que con 8 sesiones y además evita que el tiempo de la cola dispare el p95 unas 5 veces. Evidencias: docs/bitacora/lab7/evidencia/casos/20261202T103424Z_C01_entender.txt, 20261202T103425Z_C01_diagnosticar.txt, 20261202T103544Z_C01_validar.txt
2. ¿Qué evento domina con 8 sesiones y qué significa en Oracle Free? El evento que domina es resmgr:cpu quantum, significa que las sesiones hacen cola esperando un turno de la CPU, por que hay un limite de 2 CPU que impone el Resource Manager de Oracle Free. Evidencias: docs/bitacora/lab7/evidencia/casos/20261202T103425Z_C01_diagnosticar.txt
3. Comprueba la ley de Little (N = X · R) con tus tres medidas. La  ley de Little se cumple con mis 3 medidas: C01:N1: 3,8*0,2526 = 1,0 = 1 sesión. C01_N2: 7,3*0,2720 = 2,0 = 2 sesiones, y 6,7 * 1,1590 = 7,8, que es aproximadamente 8 sesiones. Evidencias: docs/bitacora/lab7/evidencia/casos/20261202T103545Z_C01_observar.txt

## Parte C · C03 · Literales y análisis completos
1. Análisis completos y tiempo con literales, con variables de enlace y con CURSOR_SHARING = FORCE (tus cifras). Mis cifras en estos parámetros son: 5047 hard parses, 5440ms, 1,088ms/ficha, y 88% analizado. En BIND: 28 hard parses, 280ms, 0,056 ms/ficha y 1 cursor. Con CURSOR_SHARIGN = FORCE tengo 28 hard parses, 440 ms y 0,088ms/ficha. Evidencias: 20261202T103736Z_C03_diagnosticar.txt, 20261202T103739Z_C03_validar.txt, 20261202T103742Z_C03_observar.txt
2. ¿Por qué FORCE es un puente y no la solución? ¿Qué ve el DBA en V$SQL que lo delata (FORCE_MATCHING_SIGNATURE)? Porque FORCE sustituye los literales por SYS_B_0, todos, hasta los que ayudan al optimizador, ademas añade sobrecoste, de 440  frente a los 280 ms de las variables de enlace y oculta los defectos del código. El DBA ve en V$SQL ve 1085 SQL_IDs distintos con una sola ejecución compartiendo la misma FORCE_MATCHING_SIGNATURE: 14573098645096361820. Evidencias: 20261202T103736Z_C03_diagnosticar.txt, 20261202T103742Z_C03_observar.txt

## Parte C · C04 · El informe que se desborda a TEMP
1. Bloques de TEMP, tipo de pasada y tiempo del informe antes y después. ¿Qué hacía el disparador de logon? Antes (LEGADO) el informe escribía y leía 5456 bloques en TEMP (42,6 MB), ordenaba en 1 PASS y tardaba 4730 ms. Después, AUTO_COMPLETO no tocó TEMP, ordenó en OPTIMAL y tardó 1280 ms, y AUTO_TOP100 también fue OPTIMAL y tardó 160 ms. El disparador T6.C04_LEGADO (AFTER LOGON en t6_inf) ponía workarea_size_policy = MANUAL y sort_area_size = 1048576 (1 MB) al conectar, con lo que la sesión no podía usar la PGA automática. Evidencias: 20261202T103908Z_C04_diagnosticar.txt, 20261202T103915Z_C04_solucionar.txt, 20261202T103919Z_C04_observar.txt 
2. ¿Por qué el TOP 100 cabe en memoria y el informe completo no? Porque para ordenar el millón de filas hay que tenerlas todas, y eso son entre 48 y 64 MB. Con FETCH FIRST 100 ROWS ONLY (SORT ORDER BY STOPKEY) Oracle solo guarda las 100 mejores, que ocupan unos pocos KB. Evidencias: 20261202T103919Z_C04_observar.txt

## Parte D · C07 · EXPLAIN PLAN frente al plan real
1. Copia el predicado que delata el problema en el plan real y explica de dónde sale. 2 - filter(TO_NUMBER("CODIGO_POSTAL")=:B1). La columna es VARCHAR2 y la V1 pasa el código postal como NUMBER, así que Oracle convierte la columna y no puede usar el índice (TABLE ACCESS FULL). Evidencias: 20261202T104041Z_C07_diagnosticar.txt
2. Lecturas y p95 de V1 y V2. ¿Por qué EXPLAIN PLAN no lo vio? De V1: 5227 lecturas y p95 de 99,0 ms. De V2: 95 lecturas y 0,9 ms con IX_T6_PED_CP. EXPLAIN PLAN no ejecuta la consulta ni mira el tipo real de la variable, la toma como texto y no ve la conversión. Evidencias: 20261202T104040Z_C07_entender.txt, 20261202T104044Z_C07_validar.txt

## Parte D · C08 · E-Rows frente a A-Rows
1. Estimación y filas reales antes y después del grupo de columnas. ¿En qué línea del plan se separan por primera vez? Antes se estimaba 3 filas y salían 56, después estimamos 50 y salen 56. Se separan en la línea 3, el acceso a CLIENTE se hace con el filtro COMUNIDAD = 'COM09'. Evidencias: 20261202T104050Z_C08_diagnosticar.txt, 20261202T104053Z_C08_validar.txt
2. ¿Por qué el optimizador multiplicaba mal las dos selectividades? Porque suponía que CIUDAD, con 2000 valores y COMUNIDAD, con 18 eran independientes y salía 100000 / 2000 /18 = 2,9 aproximaadamente. Pero cada ciudad está en una sola comunidad, y el grupo de columnas le enseña las 2000 combinaciones reales. Evidencias: 20261202T104049Z_C08_entender.txt, 20261202T104055Z_C08_observar.txt

## Parte E · C12 · Estadísticas obsoletas
1. Filas según las estadísticas y reales; método de unión y lecturas antes y después. Las estadísticas decían 100 filas en CARRITO y había 200100. Antes usaba NESTED LOOPS con 212110 lecturas; después, HASH JOIN con 5907. Evidencias: 20261202T104153Z_C12_entender.txt, 20261202T104154Z_C12_diagnosticar.txt, 20261202T104158Z_C12_validar.txt.
2. ¿Por qué la tarea automática no lo habría arreglado a tiempo? ¿Quién debe recoger y cuándo? Porque la tarea automática corre por la noche (ventana de las 22:00, y si la carga llega de madrugada los informes de la mañana van con estadísticas viejas. Debería recogerlas el propio job de carga al terminar, con GATHER_TABLE_STATS. Evidencias: 20261202T104159Z_C12_observar.txt

## Parte E · C13 · El ciclo de estadísticas con red
1. Describe el ciclo que seguiste (pendientes, probar, publicar, restaurar, bloquear) con la vista que comprueba cada paso. Primero recogí con PUBLISH = FALSE y las vi en DBA_TAB_PENDING_STATS. Las probé en mi sesión con optimizer_use_pending_statistics = TRUE y, miré la estimación en PLAN_TABLE. Al publicarlas, DBA_TAB_STATISTICS pasó a STALE = NO; al restaurarlas, el histograma de ESTADO volvió a NONE en DBA_TAB_COL_STATISTICS, y al bloquearlas salió STATTYPE_LOCKED = ALL. Evidencias: 20261202T104230Z_C13_solucionar.txt, 20261202T104246Z_C13_observar.txt
2. ¿Qué error obtuviste al recoger sobre estadísticas bloqueadas y cómo se recoge si de verdad hace falta? Obtuve el error: ORA-20005: object statistics are locked. Si hace falta, se recoge con force => TRUE o desbloqueando antes con UNLOCK_TABLE_STATS. Evidencias: 20261202T104246Z_C13_observar.txt

## Parte E · C14 · El índice invisible
1. Lecturas por apertura del panel antes y después. ¿Cómo probaste el índice sin que lo viera nadie más? Pasé de 5261 a 118 lecturas por apertura. Para probar el índice sin que nadie más lo viera creé el índice INVISIBLE ONLINE y lo probé solo en mi sesión con optimizer_use_invisible_indexes = TRUE antes de hacerlo visible. Evidencias: 20261202T104315Z_C14_solucionar.txt, 20261202T104316Z_C14_validar.txt
2. Redo con el índice INVISIBLE y VISIBLE: ¿qué demuestra? Lo que se demuestra es que sin índice, 9007 KB de redo; invisible, 10403 KB; visible, 10402 KB. O sea, un índice invisible se mantiene igual en cada escritura pero el optimizador no lo usa. Evidencias: 20261202T104333Z_C14_observar.txt

## Parte F · C17 · INC-604 con AWR, ASH y ADDM
1. SLI y SLO; p95 antes y después; instantáneas AWR que usaste. El SLI: p95 de la búsqueda por código postal. El SLO: menos de 20 ms, la p95 bajó de 395,9 ms a 0,48 ms. Usé las instantáneas AWR 35 y AWR 36. Evidencias: 20261202T104811Z_C17_entender.txt, 20261202T105020Z_C17_validar.txt, 20261202T105021Z_C17_observar.txt
2. ¿Qué dijeron ASH, AWR y ADDM, y qué no podían decirte? ¿Cuál fue el ÚNICO cambio? Los tres apuntaban al SQL_ID (0dbx7196jdajy) (mucha CPU, 5258 gets por ejecución, 87,1 % de impacto en ADDM), pero ninguno decía por qué no usaba el índice, lo vi en el plan real con el TO_NUMBER. El único cambio al final fue desplegar la V2 con P_CP como VARCHAR2. Evidencias: 20261202T104814Z_C17_diagnosticar.txt, 20261202T104816Z_C17_solucionar.txt

## Parte F · C18 · SQL Plan Management
1. PLAN_HASH_VALUE y lecturas del lunes, del martes y con la línea base. Lecturas y PLAN_HASH_VALUE: Lunes: 1767728868 con 194 lecturas. Martes: 2571571058 con 5227. Con la línea base vuelve el 1767728868 con 190 lecturas. Evidencias: 20261202T105057Z_C18_entender.txt, 20261202T105103Z_C18_validar.txt
2. ¿Qué hizo la evolución con el plan nuevo y por qué? ¿Qué queda pendiente para que no vuelva a pasar? La evolución probaba el plan nuevo y lo dejó en ACCEPTED = NO, porque iba peor que el de la línea base. Lo que falta es arreglar las estadísticas para que no se pierda el histograma de ESTADO (METHOD_OPT, runbook RB-2). Evidencias: 20261202T105106Z_C18_observar.txt

## Parte G · Incidente 1 · INC-605
- **Síntoma (con números):** CESTA tenía 178100 filas y las estadísticas decían 100, y la unión iba por NESTED LOOPS (20261202T105651Z_INC-605_verificar.txt)
- **Playbook y pasos seguidos (herramientas y vistas):** PB-3 / RB-2, t6 estad CESTA. Vista: DBA_TAB_STATISTICS
- **Causa raíz:** las estadísticas estaban bloqueadas y además la tarea automática no las actualizaba.
- **Arreglo aplicado (órdenes exactas) y por qué ese:** puse los comandos: UNLOCK_TABLE_STATS('T6', 'CESTA') y GATHER_TABLE_STATS('T6', 'CESTA', no_invalidate => FALSE)
- **Verificación (archivo de evidencia con todo OK):** docs/bitacora/lab7/evidencia/incidentes/20261202T105858Z_INC-605_verificar.txt (3 OK, HASH JOIN).
- **Prevención (qué evitaría que se repita):** para evitar que ocurra de nuevo recogería las estadísticas al acabar la carga nocturna.

## Parte G · Incidente 2 · INC-606
- **Síntoma (con números):** la búsqueda V2 volvía a 5310 lecturas con TABLE ACCESS FULL sin ningún despliegue (20261202T105958Z_INC-606_verificar.txt).	 
- **Playbook y pasos seguidos (herramientas y vistas):** PB-2 / RB-3, t6 indices PEDIDO. Vista: DBA_INDEXES
- **Causa raíz:** IX_T6_PED_CP estaba UNUSABLE y Oracle lo ignoraba sin avisar
- **Arreglo aplicado (órdenes exactas) y por qué ese:** ALTER INDEX t6.ix_t6_ped_cp REBUILD ONLINE
- **Verificación (archivo de evidencia con todo OK):** docs/bitacora/lab7/evidencia/incidentes/20261202T110234Z_INC-606_verificar.txt (4 OK, 95 lecturas)
- **Prevención (qué evitaría que se repita):** se evitaría vigilando los índices UNUSABLE y usando UPDATE INDEXES cuando movamos tablas.

## Parte G · Incidente 3 · INC-607
- **Síntoma (con números):** el historial del cliente 3716 hacía 6190 lecturas con TABLE ACCESS FULL aunque el índice estaba bien (20261202T110306Z_INC-607_verificar.txt)
- **Playbook y pasos seguidos (herramientas y vistas):** PB-3 / RB-4,herramientas:  t6 spm lista inc607. Vista: DBA_SQL_PLAN_BASELINES
- **Causa raíz:** la causa raíz era una línea base SPM con FIXED = YES, que obligaba al recorrido completo
- **Arreglo aplicado (órdenes exactas) y por qué ese:** borrarla con DBMS_SPM.DROP_SQL_PLAN_BASELINE(sql_handle => 'SQL_68ec219200df8fe9', plan_name => 'SQL_PLAN_6jv11k80dz3z995a18d93')
- **Verificación (archivo de evidencia con todo OK):** docs/bitacora/lab7/evidencia/incidentes/20261202T110611Z_INC-607_verificar.txt (4 OK, 12 lecturas).
- **Prevención (qué evitaría que se repita):** Lo evitaría si revisamos las líneas base FIXED detenidamente y quitando también las temporales cuando arreglamos la causa del incidente.

## Parte H · Reflexión
1. De todo el laboratorio, ¿qué cambio dio más mejora por menos riesgo? Justifícalo con tus números. En mi opinión, lo que más mejora dió por menos riesgo fue cambiar el parámetro de la búsqueda de NUMBER a VARCHAR2. Porque una sola línea de código hizo que la p95 pasara de 395,9 ms a 0,48 ms, una mejora del 99,879%, 825 veces menor.
2. Un caso no evaluable (sin ★) que hayas hecho y qué aprendiste de él (opcional, cuenta para la certificación). No realizado(opcional). 
