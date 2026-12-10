# Laboratorio 8 · Respuestas · E028

## Parte B · C01 · La sesión bloqueadora
1. El bloqueo lo estaba provocando la sesión 48 (serial 4921, usuario U8, pantalla-ana). Llevaba 15 segundos en estado INACTIVE, pero había dejado una transacción abierta desde las 18:36:52 sobre la cuenta 1 de Ana. Por culpa de eso había 3 sesiones esperando detrás: los SID 38, 62 y 227 (transferencia-1, 2 y 3). Las tres estaban ACTIVE en enq: TX - row lock contention pidiendo el TX en modo exclusivo y llevaban entre 9 y 12 segundos paradas.
Evidencia: docs/bitacora/lab8/evidencia/casos/20261209T183708Z_C01_diagnosticar.txt
2. Subir el aislamiento no resuelve esto porque el escritor va a seguir reteniendo el bloqueo de fila hasta hacer commit o rollback. Reiniciar la instancia tampoco tiene sentido, tiras la base entera para todos por una sesión que alguien se dejó abierta. Lo que sí sirve es MAX_IDLE_BLOCKER_TIME: le indicas a Oracle cuántos minutos puede aguantar una sesión inactiva con un bloqueo antes de matarla sola. Lo dejé configurado en 5 minutos.
Evidencia: docs/bitacora/lab8/evidencia/casos/20261209T183711Z_C01_solucionar.txt y docs/bitacora/lab8/evidencia/casos/20261209T183712Z_C01_validar.txt

## Parte B · C02 · El interbloqueo (ORA-00060)
1. En la traza FREE_ora_3731.trc salen estas dos filas del deadlock graph:
   TX-0003001C-0000033F-CE1992F3-00000000         84      62     X        41270      85     227           X  54725
   TX-00080013-00000371-CE1992F3-00000000         85     227     X        54725      84      62           X  41270
   La sesión 62 (serial 41270) tenía el primer TX en modo X y estaba pidiendo el segundo. La 227 (serial 54725) hacía justo lo contrario, tenía el segundo y esperaba el primero.
Evidencia: docs/bitacora/lab8/evidencia/casos/20261209T183808Z_C02_diagnosticar.txt
2. Oracle deshace solamente la sentencia que provoca el ciclo y le lanza ORA-00060 a esa sesión, pero la transacción sigue abierta con los cambios anteriores sin confirmar. Si en el código obligas a bloquear siempre las filas en el mismo orden con ORDER BY id_cuenta FOR UPDATE, ya no se puede dar el cruce porque ninguna sesión pide las cuentas al revés que otra. Al validar salieron 0 errores, la 201 quedó en 1010 y la 202 en 990.
Evidencia: docs/bitacora/lab8/evidencia/casos/20261209T183814Z_C02_validar.txt

## Parte B · C03 · La clave ajena sin índice
1. La sesión 227 (bajas) estaba parada en el evento enq: TX - row lock contention pidiendo REQUEST S(4) sobre el TX de la sesión 62 (cafeteria). Lo que llama la atención es que ROW_WAIT_OBJ# señalaba a MOVIMIENTO cuando la cuenta 10003 ni siquiera tenía filas en esa tabla.
Evidencia: docs/bitacora/lab8/evidencia/casos/20261209T183904Z_C03_entender.txt y docs/bitacora/lab8/evidencia/casos/20261209T183906Z_C03_diagnosticar.txt
2. Sin el índice el DELETE no acababa nunca: llevaba 4 segundos colgado esperando a cafeteria inactiva y hubo que matar las sesiones. Al crear IX_MOV_CUENTA (tardó 1,37 segundos) el mismo DELETE pasó a ejecutarse en 0,01 segundos. Lo creé con ONLINE para no bloquear los inserts ni updates que estuvieran entrando en MOVIMIENTO mientras se montaba el índice.
Evidencia: docs/bitacora/lab8/evidencia/casos/20261209T183910Z_C03_solucionar.txt y docs/bitacora/lab8/evidencia/casos/20261209T183918Z_C03_validar.txt

## Parte B · C04 · La actualización perdida
1. Al lanzar tres ingresos de 100 a la vez en la cuenta 400 debería haber quedado un saldo de 1300, pero se quedó en 1100. Se perdieron dos ingresos sin que saltara ningún error. Lo que pasa es esto: I1, I2 e I3 leen 1000 los tres; I1 escribe 1100 y hace commit; I2 escribe 1100 pisando a I1 y hace commit; I3 vuelve a escribir 1100 encima y confirma. Después del arreglo ya da 1300.
Evidencia: docs/bitacora/lab8/evidencia/casos/20261209T184105Z_C04_entender.txt y docs/bitacora/lab8/evidencia/casos/20261209T184110Z_C04_validar.txt
2. Con SELECT FOR UPDATE bloqueas la fila desde la lectura: no pierdes nada y puedes hacer cálculos en la aplicación, pero retienes el bloqueo mientras la transacción siga viva. El UPDATE atómico (saldo = saldo + x) es lo más directo y corto, aunque solo te vale si el cálculo se puede escribir en SQL. Con control optimista usando una columna de versión no bloqueas mientras el usuario edita, a cambio de comprobar si el update modificó 0 filas y reintentar.

## Parte B · C09 · ORA-00054 y la cola de pagos
1. La tabla PAGO_PENDIENTE estaba bloqueada en modo RX(3) por la sesión 37 (module L8-C09, action cobros), que llevaba 4 segundos inactiva. El parámetro ddl_lock_timeout estaba en 0, así que en cuanto se lanzó el ALTER TABLE falló al instante con ORA-00054.
Evidencia: docs/bitacora/lab8/evidencia/casos/20261209T184509Z_C09_entender.txt y docs/bitacora/lab8/evidencia/casos/20261209T184510Z_C09_diagnosticar.txt
2. Al usar SKIP LOCKED el segundo cobrador pasó de las filas ocupadas y cogió los pagos 3, 4, 5 y 6. Luego, subiendo DDL_LOCK_TIMEOUT a 60, el ALTER TABLE esperó 5,26 segundos hasta que acabó el cobro y pudo modificar la tabla. La diferencia entre las opciones es clara: NOWAIT falla en seco si encuentra bloqueo y WAIT n aguanta hasta n segundos antes de lanzar ORA-30006. SKIP LOCKED en cambio ignora las filas pilladas y te devuelve solo las libres, que es justo lo que necesitas para una cola.
Evidencia: docs/bitacora/lab8/evidencia/casos/20261209T184517Z_C09_solucionar.txt y docs/bitacora/lab8/evidencia/casos/20261209T184518Z_C09_validar.txt

## Parte B · C13 · SAVEPOINT y LOCK TABLE
1. Antes de tocar el código las cuentas 501 y 502 se quedaban en 1000 las dos y la 503 en 0, porque al fallar el check de saldo no negativo en la comisión se deshacía el pago entero. Al meter SAVEPOINT el pago sí entró: 501 bajó a 900 y 502 subió a 1100, dejando la 503 en 0 con una comisión pendiente apuntada. ROLLBACK TO SAVEPOINT solo echa atrás lo que hayas hecho después de la marca y conserva lo anterior. Como no cierra la transacción (seguía abierta con el id 2.24.1659), todavía hace falta un commit o rollback final.
Evidencia: docs/bitacora/lab8/evidencia/casos/20261209T183455Z_C13_entender.txt, docs/bitacora/lab8/evidencia/casos/20261209T183510Z_C13_diagnosticar.txt y docs/bitacora/lab8/evidencia/casos/20261209T183513Z_C13_validar.txt
2. S2 (SID 47) ya se había puesto a esperar la transacción entera de S1 (SID 175), así que no se libera hasta que S1 termine del todo. S3 llegó más tarde, después del ROLLBACK TO, cuando el bloqueo de la fila 502 ya estaba suelto y pudo cogerla sin esperar. Sobre el LOCK TABLE: el UPDATE de S1 tenía CUENTA en modo TM RX(3). SHARE NOWAIT pide modo S(4) que es incompatible con RX(3) y por eso soltó ORA-00054; ROW SHARE pide RS(2), que sí convive con RX(3).

## Parte B · C14 · Lectura consistente del cuadre
1. En READ COMMITTED el cuadre dio DIFERENCIA=500. Tanto con SERIALIZABLE como con READ ONLY salió DIFERENCIA=0. Pasa porque en READ COMMITTED cada SELECT ve lo que está confirmado en el momento en que arranca esa consulta concreta, así que el segundo SELECT ya ve el ingreso de 500. En los otros dos modos toda la transacción usa la misma foto del principio.
Evidencia: docs/bitacora/lab8/evidencia/casos/20261209T184839Z_C14_entender.txt, docs/bitacora/lab8/evidencia/casos/20261209T184843Z_C14_diagnosticar.txt y docs/bitacora/lab8/evidencia/casos/20261209T184848Z_C14_validar.txt
2. Al intentar hacer un UPDATE dentro de READ ONLY saltó ORA-01456 porque en ese modo no puedes escribir nada. Si dejas abierta mucho tiempo una transacción de solo lectura, Oracle tiene que tirar del undo durante más rato para reconstruir los bloques antiguos, y si los escritores acaban pisando ese undo antes de que acabes te salta ORA-01555.

## Parte C · C05 · ORA-01555
1. El tablespace UNDO_L8 tenía solo 10 MB sin autoextensión (AUTOEXTENSIBLE = NO). La retención estaba en 900 segundos. El informe petó con ORA-01555 en el segundo 23,3 (22,95 segundos de elapsed, habiendo leído solo una fila). En V$UNDOSTAT apareció SSOLDERRCNT = 1 y MAXQUERYLEN = 0 porque la consulta fallida no llegó a cerrar medición. Al pasarlo a 200 MB autoextensible y subir la retención a 1800, leyó las 200000 filas del tirón.
Evidencia: docs/bitacora/lab8/evidencia/casos/20261209T185026Z_C05_provocar.txt, docs/bitacora/lab8/evidencia/casos/20261209T185049Z_C05_entender.txt, docs/bitacora/lab8/evidencia/casos/20261209T185050Z_C05_diagnosticar.txt y docs/bitacora/lab8/evidencia/casos/20261209T185114Z_C05_validar.txt
2. El que sufre el error es el lector que lleva una consulta larga, pero el problema lo provocan los escritores que confirman cambios y dejan ese undo listo para reutilizarse. Activar RETENTION GUARANTEE no sale gratis: al prohibir que se sobrescriba undo unexpired, si te quedas sin espacio salvas al lector pero empiezas a tirar ORA-30036 a las sesiones que escriben.

## Parte C · C06 · ORA-30036
1. Cuando falló el UPDATE masivo, UNDO_L8 era de 10 MB fijos sin autoextend y en V$UNDOSTAT quedó registrado NOSPACEERRCNT = 1. Al ampliarlo a 200 MB autoextensible se pudo medir que actualizar las 200000 filas consumía 5651 bloques de undo, alrededor de 44,1 MB.
Evidencia: docs/bitacora/lab8/evidencia/casos/20261209T185358Z_C06_entender.txt, docs/bitacora/lab8/evidencia/casos/20261209T185358Z_C06_diagnosticar.txt y docs/bitacora/lab8/evidencia/casos/20261209T185420Z_C06_validar.txt
2. Si divides la carga en varios lotes haciendo COMMIT entre medias te cargas la atomicidad. Si algo falla por el camino te queda media tabla modificada y tienes que programar cómo reanudar o deshacer, además de liberar undo antes y aumentar las papeletas de ORA-01555. Solo lo aceptaría si el proceso está diseñado para ser idempotente por lotes y al negocio no le importa ver cambios a medias.

## Parte C · C12 · Recuperación de la instancia
1. Al levantar la base después del SHUTDOWN ABORT, la cuenta 1 seguía en 1111 porque tenía commit y su redo ya estaba escrito en disco. La cuenta 2 volvió a 1000 porque el update a 2222 no estaba confirmado y se echó atrás. En el alert log quedaron estas líneas:
   18:55:21 Crash Recovery excluding pdb 2 which was cleanly closed.
   18:55:22 Started redo application at
   18:55:23 Completed redo application of 51.66MB
   18:55:23 Completed crash recovery at
Evidencia: docs/bitacora/lab8/evidencia/casos/20261209T185530Z_C12_solucionar.txt y docs/bitacora/lab8/evidencia/casos/20261209T185531Z_C12_validar.txt
2. Primero SMON hace el roll forward aplicando los redo logs en línea, rehaciendo tanto las transacciones confirmadas como los bloques de undo de las abiertas. Después se abre la base y se hace rollback de lo que no tenía commit tirando de ese undo. No hubo que restaurar ningún backup porque los datafiles y los redo estaban intactos, fue una recuperación de instancia y no de medio.

## Parte C · C15 · Flashback, undo temporal y cambio de undo
1. Apunté el SCN 13618079 antes de borrar. La cuenta 77 tenía 20 movimientos, tras el DELETE quedó en 0, y consultando AS OF SCN 13618079 recuperé las 20 filas. Se podrían haber recuperado mientras el undo de ese borrado no se hubiera sobrescrito, algo que depende de UNDO_RETENTION (900 s) y del espacio libre disponible; si ya se pisó, da ORA-01555.
Evidencia: docs/bitacora/lab8/evidencia/casos/20261209T185606Z_C15_provocar.txt y docs/bitacora/lab8/evidencia/casos/20261209T185618Z_C15_solucionar.txt
2. Cargar 20000 filas en la tabla temporal U8.L8_TMP generó 124776 bytes de redo con TEMP_UNDO_ENABLED en FALSE, y bajó a 280 bytes al ponerlo en TRUE. Al cambiar el tablespace de undo a UNDO_L8B, sus 10 segmentos pasaron a ONLINE mientras los 10 de UNDOTBS1 quedaron en OFFLINE (si alguno hubiera tenido transacciones activas se habría quedado en PENDING OFFLINE).
Evidencia: docs/bitacora/lab8/evidencia/casos/20261209T185617Z_C15_diagnosticar.txt

## Parte D · Incidente 1 · INC-802
- **Síntoma (con números):** El lote nocturno (U8.TRANSFERIR_LOTE) falló a los 7 segundos con ORA-00060 cuando se cruzaron transferencias entre las cuentas 2056 y 2057. Evidencia: docs/bitacora/lab8/evidencia/incidentes/20261210T172510Z_INC-802_romper.txt.
- **Pasos del PB-8 seguidos (herramientas y vistas):** Revisé el alert log con t8 alert 30 ORA-00060 y saqué la traza FREE_ora_871.trc de las 17:25:09. Con t8 interbloqueo vi el ciclo en modo X entre la sesión 64 (serial 47334) y la 66 (serial 8095), y luego miré el código del procedimiento en DBA_SOURCE.
- **Causa raíz:** El procedimiento actualizaba primero p_origen, hacía un DBMS_SESSION.SLEEP(2) y después actualizaba p_destino. Al lanzarse a la vez 2056 hacia 2057 y 2057 hacia 2056, cada sesión bloqueaba antes la fila que la otra necesitaba luego.
- **Arreglo aplicado (órdenes exactas) y por qué ese:** Reescribí el procedimiento con CREATE OR REPLACE PROCEDURE u8.transferir_lote metiendo al inicio el cursor SELECT id_cuenta FROM u8.cuenta WHERE id_cuenta IN (p_origen, p_destino) ORDER BY id_cuenta FOR UPDATE; antes de los dos UPDATE. Así todas las ejecuciones bloquean primero el id más bajo y se corta el ciclo de raíz en vez de meter reintentos a ciegas.
- **Verificación (archivo de evidencia con todo OK):** docs/bitacora/lab8/evidencia/incidentes/20261210T172622Z_INC-802_verificar.txt (4 OK, 0 ORA-00060, 0 otros errores y saldo final de la 2056 en 1010).
- **Prevención (qué evitaría que se repita) y qué precio aceptas:** En las revisiones de código obligar a bloquear antes y por orden de clave siempre que una operación toque varias filas de la misma tabla. El precio es que si dos sesiones coinciden justo en las mismas dos cuentas, una tiene que esperar a la otra.

## Parte D · Incidente 2 · INC-805
- **Síntoma (con números):** La carga masiva (UPDATE movimiento SET relleno = REVERSE(relleno) dentro de una única transacción) fallaba nada más arrancar con ORA-30036 en UNDO_L8. Evidencia: docs/bitacora/lab8/evidencia/incidentes/20261210T172654Z_INC-805_romper.txt.
- **Pasos del PB-8 seguidos (herramientas y vistas):** Ejecuté t8 undo (consulta V$PARAMETER, DBA_DATA_FILES, DBA_UNDO_EXTENTS y V$UNDOSTAT) y vi que la PDB apuntaba a UNDO_L8 con 10 MB fijos y sin autoextend, cuando actualizar toda la tabla MOVIMIENTO gasta unos 44,1 MB (5651 bloques).
- **Causa raíz:** UNDO_L8 se había quedado demasiado pequeño (10 MB) y no podía crecer automáticamente, así que no cabía la transacción más grande.
- **Arreglo aplicado (órdenes exactas) y por qué ese:** Ejecuté ALTER DATABASE DATAFILE '/opt/oracle/product/26ai/dbhomeFree/dbs/undo_l8_01.dbf' RESIZE 200M; y ALTER DATABASE DATAFILE '/opt/oracle/product/26ai/dbhomeFree/dbs/undo_l8_01.dbf' AUTOEXTEND ON NEXT 50M MAXSIZE 2G;. Elegí ampliar el undo antes que partir la carga en varios COMMIT porque partirla rompe la atomicidad (si falla a mitad deja la tabla a medias) y sube el riesgo de ORA-01555 para lectores concurrentes.
- **Verificación (archivo de evidencia con todo OK):** docs/bitacora/lab8/evidencia/incidentes/20261210T172739Z_INC-805_verificar.txt (3 OK, la carga cabe en el undo y ya está en AUTOEXTENSIBLE).
- **Prevención (qué evitaría que se repita) y qué precio aceptas:** Dimensionar el undo mirando USED_UBLK en V$TRANSACTION para la carga más pesada con margen, dejar AUTOEXTEND con un techo controlado y vigilar NOSPACEERRCNT en V$UNDOSTAT. A cambio acepto reservar más disco para el undo, hasta 2 GB.

## Parte E · Reflexión
1. Me parece que los mas importantes son C03 y C04, que son dos fallos fáciles de sin darse uno cuenta, implementar en una aplicación real, leer, calcular en código y guardar sin necesidad de usar el FOR UPDATE, es lo primero que sale y además no da ningún error, simplemente pierde cambios. Con las claves ajenas pasa lo mismo, se da por hecho que llevan índice y luego con un DELETE se queda bloqueado respecto a la tabla hija. Ahora los saldos o contadores los haría con UPDATE atómico o con FOR UPDATE ordenado, y pondría índice a cada FK al crear la tabla para no volver a tener los mismos problemas.
2. No hice ningún caso opcional.
