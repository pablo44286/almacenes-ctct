# Plan: sección "Control de inventario" en la app Almacenes CTCT

Propuesta para el plan maestro. 14/12/2026. Todavía no se modificó la app.

## Objetivo

Hacer un inventario general del almacén, conciliado con SAP, que sirva para el **traspaso
de gestión al nuevo responsable**. Debe terminar en un **acta de entrega y recepción firmada**
con lo contado, las diferencias valorizadas y lo que queda pendiente. Después, la misma
sección se usa para **conteos cíclicos**, y el inventario deja de depender de una campaña
anual.

## Alcance (datos de Stock SAP, carga W50)

| Concepto | Cantidad |
|---|---|
| Materiales en SAP (todos en centro TB01, almacén TB01) | 5.714 |
| Con stock (libre utilización > 0) | 4.280, por $ 2.339.723.563 |
| Con stock y ubicación válida | 3.666, en 268 posiciones y 91 estanterías |
| Con stock y sin ubicación válida (KPI 2) | 614 |
| Por zona (con ubicación válida) | 10: 3.103 · 41: 328 · 30: 179 · 50: 28 · 49: 13 · 42: 9 · 43: 5 · 47: 1 |
| Clase A (80 % del valor) | 136 materiales |
| Clase B (siguiente 15 %) | 308 |
| Clase C (último 5 %) | 3.836 |

Se cuentan **posiciones completas, no materiales sueltos**: todo lo que hay físicamente en
cada posición. Así aparecen los materiales que SAP da en cero, los que están en otra
ubicación y los que no tienen código.

## Qué ya tiene la app y se reutiliza

- **Escáner** (cámara, QR, código de barras y OCR): ya lee ubicación + SAP en el
  relevamiento de ubicaciones y guarda en el celular sin conexión.
- **Stock SAP semanal y Materiales**: dan la cantidad teórica, el valor y la ubicación.
- **Conteo físico**: hoy elige materiales al azar para imprimir una planilla. Pasaría a ser
  el conteo cíclico de la etapa 5.
- **Auditoría y movimientos**: registran quién hizo cada cambio.

## La sección nueva, paso a paso

1. **Abrir una campaña de inventario.** Se define:
   - nombre (ej. "Traspaso de gestión 2027");
   - fecha de corte;
   - alcance (zonas o estanterías);
   - quién entrega y quién recibe;
   - si el conteo es ciego.

   Al abrirla, la app guarda una **foto fija del stock teórico** de SAP. Contra esa foto se
   concilia, aunque la carga semanal siga actualizando la hoja "Stock SAP".
2. **Contar por posición desde el celular.**
   - Se escanea la ubicación y después cada material con su cantidad.
   - **Conteo ciego** (recomendado): el contador no ve la cantidad de SAP.
   - Se pueden registrar materiales sin código o sin etiqueta, con foto y descripción, para
     darlos de alta después.
   - Funciona sin señal: guarda en el celular y sincroniza al volver la conexión.
   - Cada posición se cierra como "contada", con quién y cuándo.
3. **Recontar las diferencias.** La app marca para recuento lo que difiere de la foto:
   - Clase A: cualquier diferencia.
   - Clase B y C: más de la tolerancia que se defina.

   El recuento lo hace otra persona; para el traspaso, conviene que sea el que recibe.
   Queda el primer y el segundo conteo.
4. **Seguir el avance.** Un tablero por zona y estantería muestra:
   - posiciones contadas sobre el total;
   - porcentaje del valor contado;
   - diferencias pendientes de recuento;
   - avance de cada contador.
5. **Conciliar.** La app compara la foto con lo contado y clasifica cada material:
   - coincide;
   - sobrante;
   - faltante;
   - mal ubicado (está, pero en otra posición);
   - no encontrado;
   - encontrado sin registro.

   Las diferencias se valorizan con el valor unitario de SAP (valor / libre utilización).
   Exportaciones:
   - **Diferencias para SAP**, para el documento de inventario físico (MI01 crear, MI04
     cargar recuento, MI07 contabilizar). La contabilización la aprueba quien corresponda;
     la app no ajusta SAP.
   - **Ubicaciones corregidas**, con el formato que ya exporta el relevamiento.
6. **Acta de traspaso.** Documento imprimible o PDF que no se puede modificar después de
   firmado. Incluye:
   - fecha de corte y alcance;
   - stock teórico y contado, en cantidad y valor;
   - diferencias valorizadas por tipo;
   - exactitud del inventario;
   - lista de pendientes con responsable;
   - firmas de quien entrega, quien recibe y el Jefe de Mantenimiento.

## Movimientos durante el inventario

- **Recomendado:** congelar el almacén los días de conteo de cada zona. No se registran
  salidas ni en SAP ni en la app. La campaña lo muestra como aviso.
- Si no se puede congelar, cada movimiento posterior al corte queda marcado. La conciliación
  lo descuenta de la foto, para no contarlo como diferencia.

## Datos y backend

Siguiendo el mismo esquema que `apps-script/historial-kpi.gs`, sería un archivo
`apps-script/inventario.gs` para pegar en el Apps Script, con:

- **Hojas nuevas:**
  - "Inventarios": una fila por campaña, con su estado.
  - "Inventario foto": la foto teórica de cada campaña.
  - "Inventario conteos": una fila por lectura (campaña, posición, SAP, cantidad, número de
    conteo, usuario, fecha y hora).
- **Acciones:** `crearInventario`, `getInventario`, `guardarConteos` (por lotes, para la
  sincronización sin conexión), `cerrarPosicion` y `cerrarInventario`.

## Etapas

| Etapa | Qué | Duración estimada |
|---|---|---|
| 0. Preparación | Fecha del traspaso, alcance, tolerancias, quién aprueba los ajustes en SAP. Ubicar o separar los 614 materiales con stock sin ubicación válida (también suma al KPI 1). Etiquetas QR en las 268 posiciones. | 1 a 2 semanas |
| 1. Desarrollo, parte 1 | Campaña, foto, conteo por posición con el escáner, sin conexión y avance. | 2 semanas |
| 2. Piloto | Zona 41 (328 materiales): ajustar el flujo, las tolerancias y medir cuánto se tarda por posición. | 1 semana |
| 1b. Desarrollo, parte 2 | Recuento, conciliación, exportación para SAP y acta. Se hace en paralelo al piloto. | 1 a 2 semanas |
| 3. Inventario general | Zonas 10 (3.103), 30, 50 y resto, más los materiales sin ubicación. Estimado inicial: 60 a 80 materiales por hora por pareja, unas 55 a 70 horas-pareja; se ajusta con el piloto. | 2 a 3 semanas |
| 4. Cierre | Recuentos, conciliación, ajustes en SAP aprobados y acta firmada. | 1 semana |
| 5. Conteo cíclico | Clase A trimestral, B semestral, C anual, con la misma sección. Nuevo indicador en Historial KPI: **exactitud de inventario** (materiales sin diferencia / contados). | Continuo |

Total hasta el acta: unas 7 a 9 semanas desde que se aprueba. Para llegar a tiempo, hay que
fijar primero la fecha del traspaso y contar hacia atrás.

## Decisiones (respondidas el 14/12/2026)

1. **Traspaso e inventario general:** el inventario general se hace a partir de principios de
   febrero de 2027. Hasta entonces se usa la versión simple (ver abajo), que ya está en la app:
   alcanza para probarla en alguna estantería y ajustar el flujo antes de empezar.
2. **Conteo ciego:** sí. Al contar no se ve la cantidad de SAP ni de la app. La comparación se
   hace en línea contra la cantidad que tenían la app y Stock SAP al momento de contar.
3. **No se congela el almacén:** tiene muy poco movimiento. Por eso cada línea guarda la foto
   de la app y de SAP del momento en que se contó.
4. **Sin tolerancias:** toda diferencia se informa, sea de la clase que sea.
5. **Aprueba los ajustes en SAP:** Pablo Schifani.
6. Nombre del nuevo responsable: pendiente.

## Versión simple ya implementada (14/12/2026)

Botón **Inventario** en la barra de la app (`index.html`, modal `#ov-inv`):

- Escanear la ubicación, después cada material; al leer un material el escáner se frena y pide
  la cantidad. Si el material ya estaba contado en esa ubicación, se puede reemplazar o sumar.
- Carga a mano o con lector de códigos USB/Bluetooth: ubicación, SAP y cantidad.
- **Diferencias vs SAP:** por material, la suma de lo contado en todas las ubicaciones contra
  la app y Stock SAP, con la diferencia en cantidad y en pesos. Marca también:
  - lo que SAP tiene en las estanterías ya contadas y no se contó;
  - lo contado que no tiene stock en SAP;
  - lo encontrado en otra ubicación que la de SAP.
- Exporta el conteo (línea por línea) y las diferencias en CSV, para preparar los ajustes en
  SAP que aprueba Pablo Schifani.
- El conteo se guarda en el dispositivo (localStorage `ctct_inventario_conteo`), no en la hoja.
  Hay que exportarlo al terminar cada jornada. Usar siempre el mismo dispositivo, o exportar
  y unir los CSV si cuentan dos personas.

Lo que queda del plan completo para después del traspaso: guardar los conteos en la hoja
(backend), recuento, acta y conteo cíclico.
