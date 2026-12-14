# CONTEXTO — Almacenes CTCT

Notas de estado del proyecto. Última actualización: 11/12/2026.

## Cómo se carga la hoja "Stock SAP"

La hoja "Stock SAP" no se edita a mano. Se reemplaza entera desde la app con la acción
`reemplazarStockSAP` del backend (Apps Script; `Code.gs` no está en este repo). Hay dos
caminos en `index.html`:

1. **Botón "Carga semanal SAP"** (`abrirCargaSemanal` → `parsearCSVSemanal` → `procesarCargaSemanal`).
   Lee el CSV del export MB52, muestra una vista previa y luego:
   1. reemplaza la hoja "Stock SAP" con las filas crudas del CSV (`reemplazarStockSAP`);
   2. sincroniza cantidad (libre utilización) y ubicación en Materiales. Los números se
      parsean en el navegador con `parseNumeroSAP`; una ubicación vacía, "0" o "N/A" no pisa
      la de la app;
   3. da de alta en Materiales (acción `altaMasiva`) los códigos de SAP que todavía no existen,
      con código SAP, descripción, ubicación (vacía si SAP no trae una válida), cantidad y la
      observación "Alta automática desde Stock SAP (carga semanal dd/mm/aaaa)". Casilla
      "Dar de alta materiales nuevos", marcada por defecto. Agregado el 11/12/2026: ese día se
      dieron de alta 28 (1000040369 a 1000040641) y no quedó ningún código de SAP sin Materiales;
   4. relee "Stock SAP" (`getStockSAP`) y guarda los KPI de la semana en "Historial KPI"
      (`guardarSnapshotKPI`, ver `apps-script/historial-kpi.gs`).
2. **"Actualizar masivo" → "Desde el listado de Stock SAP descargado"** (`parsearCSVStockSAP`,
   `submitReemplazarStockSAP`): hace lo mismo de forma manual, con una casilla de confirmación.

`getStockSAP()` (backend) busca el encabezado en las primeras 15 filas y detecta las columnas
por nombre. En el front lo replica `mapearStockSAPCrudo` con `CANDIDATOS_STOCKSAP`.

### Automatización semanal (ya en marcha, tareas programadas de Claude)

| Miércoles (hora AR) | Tarea | Qué hace |
|---|---|---|
| 12:08 | "Stock SAP semanal a Drive" | Copia `stock.XLSX` de la PC (`...\KPIs\Almacen`) a `G:\Mi unidad\Stock SAP semanal (KPI almacén)\stock_AAAA-MM-DD.xlsx`. Si `stock.XLSX` tiene más de 7 días, no copia y avisa. |
| 12:50 | "Carga semanal stock SAP – Almacenes CTCT" | Toma el xlsx más nuevo de esa carpeta de Drive, lo convierte con `scripts/xlsx-a-csv.py`, simula y carga con `scripts/carga-semanal.mjs`. |
| 12:00 | "KPIs Maestro Almacén — actualización semanal" | Es aparte: usa `stock_dd_mm_aa.XLSX` para el artifact y el mail del tablero. No toca la app. |

Historial KPI cargado: 2026-W44 a 2026-W49. La W50 (09/12) no se cargó porque `stock.XLSX`
seguía siendo el del 02/12. **El único paso manual es bajar el MB52 y guardarlo como
`stock.XLSX` antes de las 12:08 del miércoles.**

## Revisión de los bugs de importación de agosto (11/12/2026)

Datos leídos en vivo (solo lectura) de `getStockSAP`, `getTodos` y `getHojaCruda('Stock SAP')`:

- **Decimales que se cargaban como 0 (eran 43): resuelto en Materiales.** Los 21 materiales de
  "Stock SAP" con cantidad decimal tienen la misma cantidad en Materiales (ej. 1000018914 = 19,28).
  Materiales coincide con Stock SAP en todos los códigos. Las únicas diferencias son 170 vacíos
  contra 0.
- **Con stock en SAP y sin estar en la app (eran 66): resuelto.** Quedan 27 códigos de SAP sin
  fila en Materiales; solo uno tiene stock: 1000040369 "VALVULA DILUVIO 6” WEFLO" (1 UN).
- **Bug nuevo, pendiente: la hoja "Stock SAP" convierte números decimales en fechas.**
  `reemplazarStockSAP` escribe los valores del CSV como texto ("23.5", "9872.07"), y la hoja
  (configuración regional es-AR) interpreta algunos como fechas:
  - Libre utilización: 22 celdas quedaron como fecha (ej. 1000001496: 23.5 → 23/05/2026). `getStockSAP`
    devuelve el timestamp (≈1,78e12) como cantidad. Otras 21 quedaron como texto ("19.28").
  - Valor libre util.: 196 fechas y 2.983 celdas de texto.
  - Efecto: en "Historial KPI", `valor_libre_util_ars` (~1,2e16) y `kpi2_valor_ars` (~1,8e15) son
    erróneos. KPI 3 y KPI 4 se calculan sobre la hoja releída, así que también pueden diferir de la
    vista previa de la carga (la del 09/12 daba KPI3 0 y KPI4 2; el historial dice 1 y 28).
    Materiales no se ve afectado, porque se sincroniza desde el CSV parseado en el navegador.
  - **Arreglo aplicado (11/12/2026, en `main`):**
    `filasStockSAPParaHoja()` en `index.html` convierte con `parseNumeroSAP` las columnas de
    cantidad y valor (Libre utilización, Valor…, Trans./Trasl., Bloqueado, Devoluciones, etc.)
    antes de `reemplazarStockSAP`, en la carga semanal y en el reemplazo manual. Sheets no
    reinterpreta un número. No requiere redesplegar el Apps Script.
  - `scripts/xlsx-a-csv.py` ahora escribe los decimales con coma ("1,234"). Antes escribía
    "1.234", que `parseNumeroSAP` lee como 1234 (separador de miles es-AR).
  - **Carga W50 (11/12/2026, `stock_2026-12-09.xlsx`): el arreglo no alcanzó.** Los valores ya
    llegan como número (desaparecieron las celdas de texto), pero las mismas 22 celdas de cantidad
    y 196 de valor siguen leyéndose como fecha: `reemplazarStockSAP` borra el contenido y no el
    formato, así que esas celdas conservan el formato fecha de cargas anteriores (23,5 se lee como
    23/01/1900 → `getStockSAP` devuelve ≈ -2,2e12). La fila W50 de "Historial KPI" quedó mal
    (valor ≈ -3,7e14; KPI 2 598 contra 614 de la vista previa; con stock 4.258 contra 4.280).
    Materiales quedó bien (1 cantidad y 1 ubicación actualizadas).
  - **Resuelto (11/12/2026):** Pablo puso en formato Automático las columnas F a R de
    "Stock SAP" y se volvió a correr la carga de W50. Cantidad y valor ya no tienen fechas, y la
    fila W50 del historial coincide con la vista previa: KPI1 73,1 %, KPI2 614 ($ 597.039.003),
    KPI3 0, KPI4 2, 4.280 con stock, valor libre util. $ 2.339.723.563. Esa fila dice 0/0 en
    "cantidades/ubicaciones actualizadas" porque la primera corrida ya había aplicado 1 y 1.
  - Si vuelve a pasar, la alternativa en `Code.gs` es usar `sheet.clear()` en lugar de
    `clearContents()` en `reemplazarStockSAP`.
  - Quedan sin corregir las filas W44 a W49 del historial (valor en pesos erróneo) y 2 números de
    pieza que la hoja toma como fecha ("12 4121" en 1000021516 y "1809 08 13" en 1000036271,
    columna S). No afectan los KPI.

## clasificarUbicacion

`String(ubicRaw || '').trim().toUpperCase()` ya está aplicado en `index.html` (commit 5fe15a6),
alineado con el BI y con `calc.js` del tablero (regex `^(10|20|30|4[1-9]|50)[A-Z]{2}\d{2}-\d{2,3}$`).

## Control de inventario (traspaso de gestión, principios de febrero 2027)

Implementado el 14/12/2026 en su versión simple: botón **Inventario** en la barra de la app.
Se escanea la ubicación, luego el material y se carga la cantidad (conteo ciego). La pestaña
*Diferencias vs SAP* compara contra la app y Stock SAP del momento del conteo, sin tolerancias.
El conteo vive en el dispositivo (localStorage `ctct_inventario_conteo`) y se exporta en CSV.
Los ajustes en SAP los aprueba Pablo Schifani. Plan completo y decisiones:
`docs/plan-control-inventario.md`.
