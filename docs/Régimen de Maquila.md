# FUNCIONAL — Régimen de Maquila

## 0 · Módulos que componen

- l10n_py_maquila_base
- l10n_py_maquila_mrp
- l10n_py_maquila_ops
- l10n_py_maquila_report

## 1 · Resumen

Funcionalidad de localización paraguaya (Ley 7547/2025) que gestiona el ciclo completo
del régimen de maquila: registro de programas biministeriales, certificados INTN, listas
de materiales con coeficientes técnicos y origen de insumos, admisión temporaria con
garantías aduaneras, producción, residuos, exportaciones, cálculos fiscales (VAN, TUM
1%, crédito IVA) y reportes periódicos CNIME. Orientada a maquiladoras (y su matriz
extranjera) que operan en Odoo 19.0 enterprise con la localización paraguaya, abarcando
los cuatro módulos de la sección 0.

## 2 · Reglas de negocio

### Programa de Maquila

- [base] El programa es el registro maestro: nombre, código de resolución biministerial
  (`code`, help: "e.g. RES-BIM-2026-001"), estado (`draft/active/suspended/closed`,
  default `draft`), tipo de maquila (7 modalidades: pura, servicio, ociosidad,
  sub_maquila, shelter, coexistencia, abrigo — `abrigo` se mantiene "for the
  textile/garment rubro"), régimen legal (`ley_7547` default / `ley_1064` legacy) y
  matriz extranjera (`matriz_partner_id`, requerida).
- [base] El código de resolución es único por compañía (`_code_company_uniq`:
  `unique(code, company_id)`).
- [base] Las transiciones de estado son manuales por botones: Activate
  (`draft`→`active`), Suspend (`active`→`suspended`), Close
  (`active/suspended`→`closed`), Reset to Draft (cualquier estado ≠ `draft` → `draft`).
  Ningún proceso automático cambia el estado del programa (el cron solo crea actividades
  de aviso).
- [base] Multi-compañía: `ir.rule` restringe programas a `company_id` vacío o dentro de
  las compañías del usuario (`domain_force` sobre `company_ids`).
- [base] El flag `res.company.l10n_py_is_maquiladora` marca a la compañía como
  maquiladora, pero no es validado por ninguna lógica (solo se setea en demo y se expone
  en el modelo).

### Vigencia y vencimientos

- [base] `benefit_expiry` = `cnime_resolution_date` + `benefit_duration_years` (default
  20 años; help cita Ley 7547/2025 Art. 13 renovable).
- [base] El cron diario `_cron_check_expiry` solo programa actividades de aviso (no
  bloquea ni cambia estados): programas `active` con `cnime_resolution_expiry` dentro de
  los próximos 90 días; contratos con `agreement_id.end_date` dentro de 120 días;
  certificados INTN (`intn_expiry_date` de líneas de producto) dentro de 60 días.
- [base] La programación de actividades es idempotente: no crea una actividad warning
  con el mismo `summary` si ya existe una abierta en el mismo programa.

### Certificados INTN

- [base] Cada línea de producto del programa (`product_line_ids`) registra certificado
  INTN, fecha de certificación y vencimiento (help: "typically 2 years").
- [mrp] El BoM puede marcarse como certificado INTN (`l10n_py_intn_certified`) con
  número y fecha (`l10n_py_intn_certificate`, `l10n_py_intn_date`).

### Lista de materiales y coeficientes técnicos

- [mrp] Cada línea de BoM declara cantidad bruta (`product_qty`), cantidad neta
  (`product_qty_net`) y % de pérdida (`loss_percentage`); la neta teórica =
  `(1 − loss/100) × product_qty`; la diferencia `diff_product_qty_gross_net` = neta −
  teórica, redondeada a 2.
- [mrp] Botones de línea: `set_product_qty_net` calcula la neta teórica desde la bruta;
  `set_product_qty_gross` calcula la bruta desde la neta (error explícito si
  `loss_percentage == 100`).
- [mrp] El `onchange` de `product_qty` iguala `product_qty_net = product_qty` (al
  cambiar la bruta la neta se resetea hasta recalcular).
- [mrp] Cada línea declara el origen del insumo (`l10n_py_origin_type`:
  `temporary_admission`, `national_py`, `national_mercosul`, `imported`) con país de
  origen opcional (`l10n_py_origin_country`).

### Producción

- [mrp] La orden de producción hereda el programa del BoM (`compute` sobre
  `bom_id.l10n_py_maquila_program_id`, almacenado, `readonly=False` y `precompute=True`
  para poder setearlo a mano en producciones sin BoM).

### Residuos y desperdicios

- [mrp] Registro de residuo con tipo (`scrap/byproduct/defective`), destino
  (`destruction/nationalization/reexport`) y estado (`pending/in_process/completed`,
  default `pending`).
- [mrp] Al completar un residuo con destino `destruction` se crea un `stock.scrap` en
  borrador si no existía (producto, cantidad, uom del producto, compañía, `origin` =
  nombre del registro) para que la baja física quede trazable.
- [mrp] `nationalization` y `reexport` no generan documentos automáticos: solo
  referencias manuales (`nationalization_move_id` para nacionalización; la reexportación
  no tiene campo de referencia).
- [mrp] Certificados regulatorios manuales: `destruction_certificate` (INTN) y
  `seam_approval` (dictamen MADES, ex-SEAM según Ley 6123/2018).

### VAN (Valor Agregado Nacional)

- [mrp] `_maquila_van_for_period` (método compartido entre wizard y reporte CNIME):
  `total_cost` = Σ|amount| de las líneas analíticas de la cuenta analítica del programa
  en el período.
- [mrp] El split de origen se calcula sobre movimientos de materia prima `done` de
  producciones `done` del programa en el período: el origen se toma de la línea de BoM
  (`l10n_py_origin_type`); si la línea no existe o no se encuentra, el origen es
  `imported`.
- [mrp] `national_py` → `national_cost`; `national_mercosul` → `mercosul_cost`; el resto
  (`imported` y `temporary_admission`) → `imported_cost`. VAN =
  `total_cost − mercosul_cost − imported_cost`.
- [mrp] Requiere cuenta analítica configurada en el programa y al menos una producción
  `done` en el período; si no, lanza `UserError`.
- [mrp] Wizard VAN: programa activo + período; `currency_id` default USD (sin conversión
  de montos); `van_percentage` = VAN/total × 100; `mercosul_content` = (VAN +
  mercosul)/total × 100; con `total_cost == 0` ambos porcentajes son 0.

### Admisión temporaria

- [ops] Requiere programa activo (domain `state = active`), número de despacho (help:
  "DI-2026-00123"), certificado CNIME (validado al admitir) y tipo de mercadería:
  `raw_material_input` (default), `container_box`, `capital_good`.
- [ops] Vencimiento por tipo (Ley 7547/2025 Art. 14): materias primas = fecha de
  importación + 12 meses; contenedores/cajas de tráiler = fecha de declaración de
  llegada + 12 meses (fecha requerida para admitir); otros bienes
  (maquinaria/herramientas) = `benefit_expiry` del programa.
- [ops] Extensión (`action_extend`): solo `raw_material_input`, solo estados
  `admitted/in_production`, una única vez (+12 meses sobre `date_deadline`, guardado en
  `date_extended`). `container_box` y `capital_good` lanzan `UserError` explícito.
- [ops] `action_admit` valida: certificado CNIME presente; fecha de llegada para
  `container_box`; si hay garantía: estado `active`, `date_start ≤` fecha de admisión
  `≤ date_end`, y `amount_available ≥` CIF convertido a la moneda de la garantía
  (Decreto 5714/2026 Art. 28).
- [ops] Una garantía de alcance `operation` no puede cubrir más de una admisión
  (validado doblemente: constrain en `l10n_py.maquila.admission._check_guarantee_scope`
  y constrain en `l10n_py.maquila.guarantee._check_scope_admissions`; ambas usan
  `_scope_admissions()`, que ignora admisiones `closed/expired`).

### Consumo de mercadería admitida

- [ops] `qty_consumed` de cada línea = porción de la salida real de la ubicación
  "Admision Temporaria" (stock moves `done` con `location_id` = esa ubicación, agrupados
  por producto y compañía), asignada FIFO por `date_admission` entre las líneas del
  mismo producto y compañía en estados `admitted/in_production/closed`.
  `qty_remaining = quantity − qty_consumed` (con conversión a la uom de referencia del
  producto).

### Garantías aduaneras

- [ops] Tipos: `bank/insurance/deposit/mortgage`; alcance: `operation` (default) /
  `global`; estado: `active` (default) / `expired` / `released`; emisor
  (banco/aseguradora) en texto libre.
- [ops] `amount_used` = Σ CIF convertido de las admisiones vinculadas en estado
  `admitted/in_production`; `amount_available = amount − amount_used` (si la admisión no
  tiene moneda, se usa el CIF sin convertir).
- [ops] Cron diario `_cron_expire_guarantees`: garantías `active` con `date_end <` hoy
  pasan a `expired`.
- [ops] Cerrar o expirar una admisión libera una garantía `operation` (queda disponible
  para otra operación).

### Exportaciones / despachos

- [ops] Despacho de exportación con incoterm, certificado de origen, admisiones fuente
  (M2M de trazabilidad) y líneas FOB; estados `draft/confirmed/dispatched`.
- [ops] `action_confirm` exige al menos una admisión vinculada ("Export must be linked
  to at least one source admission for traceability").

### Ventas y cupo de venta doméstica (Art. 18)

- [ops] El cupo aplica solo a programas tipo `pura` y solo si el cliente es de Paraguay
  (`partner_id.country_id == base.py`); se evalúa en `action_confirm` (programa y
  exportaciones leídos con `sudo`).
- [ops] Cupo = `internal_sale_pct` del programa (o 10.0 si no está informado) × FOB de
  las líneas de exportación del programa del año calendario anterior, convertido a
  moneda de la compañía.
- [ops] Se comparan las ventas domésticas ya confirmadas (`state = sale`, cliente PY) +
  la orden actual contra el cupo; exceder bloquea la confirmación con `UserError`.
- [ops] Sin exportaciones en el año anterior el cupo es 0 y toda venta doméstica queda
  bloqueada; la única salida es el override explícito.
- [ops] Override (`l10n_py_maquila_cap_override` + razón): solo el grupo Maquila Manager
  puede aplicarlo; exige razón; queda registrado en el chatter al confirmar ("Art. 18
  domestic sales cap overridden by …"). Los campos son `tracking=True` y `copy=False`.
- [ops] `l10n_py_is_maquila_export` en `sale.order` es `bool(programa)` — no depende del
  país del cliente (se marca "export" también en ventas domésticas).

### Compras

- [ops] Al seleccionar programa en la OC, el `onchange` asigna la posición fiscal
  "Maquila - Admision Temporaria" (no se limpia si se quita el programa).
- [ops] Las líneas nuevas de una OC con programa toman
  `l10n_py_origin_type = temporary_admission` por defecto (`default_get` con
  `default_order_id`).

### Fiscal: TUM y crédito IVA

- [ops] Las posiciones fiscales de maquila (`fiscal_position_maquila_admission`,
  `fiscal_position_maquila_export`) son `noupdate=1`, sin mapeo de impuestos — solo
  notas descriptivas.
- [ops] TUM: `tum_base = max(van_amount, export_invoice_amount)`;
  `tum_amount = base × tum_rate / 100` (rate default 1.0 = 1%). `export_invoice_amount`
  = Σ `amount_total` de facturas `out_invoice` `posted` del programa con `invoice_date`
  en el período. El VAN es un dato de entrada manual (help: cuando está instalado
  l10n_py_maquila_mrp, su wizard lo computa — sin vínculo de código).
- [ops] TUM `action_generate_move`: genera asiento `entry` en el primer diario tipo
  "general" de la compañía (gasto TUM / pasivo TUM), con `l10n_py_maquila_program_id`,
  fecha `period_end`, ref "TUM 1% - {programa} - {period_end}", convirtiendo a moneda de
  la compañía (con `amount_currency` si la moneda difiere).
- [ops] Crédito IVA `action_execute`: modalidad `compensate` (default) o `transfer`
  (exige partner); genera asiento `entry` en diario "general" con programa, convirtiendo
  a moneda de la compañía; ref "IVA Credit {acción} - {programa} - {fecha}".
- [ops] Pagos: `l10n_py_remittance_type` (`dividends/royalties/interest`) y
  `l10n_py_is_maquila_exempt` = hay programa y su estado es `active` (compute,
  informativo).

### Reporte periódico CNIME

- [report] El reporte compila snapshots JSON en campos Text (`import_data`,
  `export_data`, `production_data`, `waste_data`, `stock_balance`) más `van_total` y
  `employment_count` (manual). Solo `action_generate` escribe los snapshots; un reporte
  `submitted` no puede regenerarse ni volver a draft.
- [report] Import/export: registros con fecha en el período (admisión: `date_admission`;
  export: `date_export`); producción: órdenes `done` con `date_start` en el período;
  residuos: registros con `date` en el período.
- [report] Stock balance: saldo histórico al cierre = entradas − salidas de
  `stock.move.line` `done` con `date <` período_end + 1 día, hacia/desde el árbol de la
  ubicación "Maquila" (`child_of`), agrupado por producto y compañía del programa.
- [report] `van_total` usa el mismo método del wizard
  (`program._maquila_van_for_period`); si lanza `UserError` (sin cuenta analítica o sin
  producción terminada) queda en 0.
- [report] Estados `draft/generated/validated/submitted` con botones; `action_submit`
  setea `submission_date = now`; el protocolo es manual (`submission_protocol`).

### SIFEN y SIMEX

- [report] En facturas con programa, `_prepare_edi_document_data` agrega la observación
  "Producto Maquila - Ley 7547/2025 - {code}" (concatenada con `|` si ya existía
  observación).
- [report] SIMEX: stub offline (`action_generate_simex_payload`): arma un payload
  interno (no validado contra el formato oficial SIMEX, "must not be filed as is"), lo
  loguea en el chatter y muestra notificación; botón visible solo en
  `validated/submitted`.

## 3 · Funcionalidades / flujos

```mermaid
flowchart LR
    A[Programa de Maquila<br/>l10n_py_maquila_base] --> B[Líneas de producto<br/>+ certificados INTN]
    B --> C[BOM con coeficientes<br/>y origen de insumos<br/>l10n_py_maquila_mrp]
    C --> D[Producción MRP]
    D --> E[Residuos / desperdicios<br/>scrap, nacionalización, reexport]
    A --> F[Garantía aduanera<br/>l10n_py_maquila_ops]
    F --> G[Admisión temporaria<br/>+ vencimientos y extensión]
    G --> H[Consumo FIFO desde<br/>ubicación Admisión Temporaria]
    D --> I[Exportación / despacho<br/>+ trazabilidad de admisiones]
    I --> J[Factura de exportación<br/>programa en account.move]
    J --> K[TUM 1% y Crédito IVA<br/>asientos con programa]
    J --> L[SIFEN: leyenda<br/>Producto Maquila]
    D & G & I --> M[Reporte CNIME<br/>l10n_py_maquila_report]
    M --> N[Payload SIMEX (stub)]
```

### Crones

| Cron                               | Módulo | Código                            | Frecuencia | Estado                                                      |
| ---------------------------------- | ------ | --------------------------------- | ---------- | ----------------------------------------------------------- |
| Maquila: Check Expiry Dates        | base   | `model._cron_check_expiry()`      | 1 día      | `active=True` explícito en XML                              |
| Maquila: expire customs guarantees | ops    | `model._cron_expire_guarantees()` | 1 día      | `active` no declarado (default True); data con `noupdate=1` |

### Wizards / controllers / botones

- [mrp] Wizard **VAN** (`l10n_py.maquila.van.wizard`): `action_compute` →
  `program._maquila_van_for_period(period_start, period_end)`.
- [ops] Wizard **TUM 1%** (`l10n_py.maquila.tum.wizard`): `action_compute` (suma
  facturas posted del período) y `action_generate_move` (asiento de gasto/pasivo TUM).
- [ops] Wizard **Crédito IVA** (`l10n_py.maquila.tax.credit.wizard`): `action_execute`
  (asiento de compensación o transferencia a tercero).
- [base] Botones de programa: `action_activate`, `action_suspend`, `action_close`,
  `action_draft`.
- [ops] Botones de admisión: `action_admit` (validaciones CNIME/garantía/fecha llegada),
  `action_extend` (+12 meses, una vez, solo materias primas), `action_in_production`,
  `action_close`, `action_draft`.
- [ops] Botones de exportación: `action_confirm` (exige admisión fuente),
  `action_dispatch`, `action_draft`.
- [ops] Botón de venta: `action_confirm` extendido con el cupo Art. 18 (con override de
  manager).
- [mrp] Botones de residuo: `action_process`, `action_complete` (crea `stock.scrap` si
  destrucción), `action_pending`.
- [mrp] Botones de línea de BoM: `set_product_qty_net`, `set_product_qty_gross`.
- [report] Botones de reporte CNIME: `action_generate`, `action_validate`,
  `action_submit`, `action_draft`, `action_generate_simex_payload`.
- Controllers: ninguno en los cuatro módulos (no hay carpeta `controllers/`).

## 4 · Modelos principales

| Modelo                                   | Módulo | Tipo (nuevo/heredado) | Qué representa                                                                                                    |
| ---------------------------------------- | ------ | --------------------- | ----------------------------------------------------------------------------------------------------------------- |
| `l10n_py.maquila.program`                | base   | nuevo                 | Programa de maquila: resolución biministerial, tipo, régimen legal, matriz, vigencia, cuenta analítica, contratos |
| `l10n_py.maquila.program.product`        | base   | nuevo                 | Producto habilitado del programa + certificado INTN (número, fechas, vencimiento)                                 |
| `res.company`                            | base   | heredado              | Compañía maquiladora (`l10n_py_is_maquiladora`)                                                                   |
| `l10n_py.maquila.program`                | mrp    | heredado              | Vínculos a BoMs/producciones/residuos + `_maquila_van_for_period`                                                 |
| `l10n_py.maquila.program.product`        | mrp    | heredado              | `bom_id` en la línea de producto                                                                                  |
| `mrp.bom`                                | mrp    | heredado              | BoM con programa y certificación INTN                                                                             |
| `mrp.bom.line`                           | mrp    | heredado              | Coeficientes técnicos (bruta/neta/pérdida) y origen del insumo                                                    |
| `mrp.production`                         | mrp    | heredado              | Producción vinculada al programa (desde el BoM, editable)                                                         |
| `l10n_py.maquila.waste`                  | mrp    | nuevo                 | Residuo: tipo, destino, certificados, scrap y estado                                                              |
| `l10n_py.maquila.van.wizard`             | mrp    | nuevo (transient)     | Cálculo de VAN por período                                                                                        |
| `l10n_py.maquila.program`                | ops    | heredado              | Contadores y acciones de admisiones/exportaciones/garantías                                                       |
| `l10n_py.maquila.admission`              | ops    | nuevo                 | Admisión temporaria: despacho, CNIME, tipo de bien, vencimiento, garantía                                         |
| `l10n_py.maquila.admission.line`         | ops    | nuevo                 | Línea de admisión (NCM, FOB) con consumo FIFO                                                                     |
| `l10n_py.maquila.export`                 | ops    | nuevo                 | Despacho de exportación con trazabilidad a admisiones                                                             |
| `l10n_py.maquila.export.line`            | ops    | nuevo                 | Línea de exportación (FOB)                                                                                        |
| `l10n_py.maquila.guarantee`              | ops    | nuevo                 | Garantía aduanera: tipo, alcance, montos usados/disponibles                                                       |
| `account.move`                           | ops    | heredado              | Programa en asientos + flag `l10n_py_is_maquila_export`                                                           |
| `account.payment`                        | ops    | heredado              | Programa, tipo de remesa y flag de exención                                                                       |
| `purchase.order` / `purchase.order.line` | ops    | heredado              | Programa en OC + posición fiscal; origen del insumo en líneas                                                     |
| `sale.order`                             | ops    | heredado              | Programa en SO, flag export y cupo doméstico Art. 18 + override                                                   |
| `stock.picking`                          | ops    | heredado              | Vínculos a admisión y exportación                                                                                 |
| `l10n_py.maquila.tum.wizard`             | ops    | nuevo (transient)     | Cálculo y asiento del TUM 1%                                                                                      |
| `l10n_py.maquila.tax.credit.wizard`      | ops    | nuevo (transient)     | Asiento de crédito fiscal IVA (compensar/transferir)                                                              |
| `l10n_py.maquila.program`                | report | heredado              | Contador y acción de reportes CNIME                                                                               |
| `l10n_py.maquila.cnime.report`           | report | nuevo                 | Reporte periódico CNIME con snapshots JSON y VAN                                                                  |
| `account.move`                           | report | heredado              | Extiende `_prepare_edi_document_data` con leyenda SIFEN de maquila                                                |

## 5 · Configuración

| Parámetro                                                                                  | Módulo | Uso / default                                                                                                 |
| ------------------------------------------------------------------------------------------ | ------ | ------------------------------------------------------------------------------------------------------------- |
| `res.company.l10n_py_is_maquiladora`                                                       | base   | Flag "Is Maquiladora"; default False; informativo (sin lógica asociada)                                       |
| `benefit_duration_years`                                                                   | base   | Plazo del beneficio en años; default 20 (Art. 13)                                                             |
| `internal_sale_pct`                                                                        | base   | % permitido de venta doméstica (capacidad ociosa); sin default en el campo; ops usa 10.0 si no está informado |
| `legal_regime`                                                                             | base   | default `ley_7547` (legacy `ley_1064` mantiene condiciones previas 12 meses según help)                       |
| `fiscal_position_maquila_admission`                                                        | ops    | Posición fiscal "Maquila - Admision Temporaria"; `noupdate=1`, sin mapeo de impuestos                         |
| `fiscal_position_maquila_export`                                                           | ops    | Posición fiscal "Maquila - Exportacion Exenta"; `noupdate=1`, sin mapeo de impuestos                          |
| `stock_location_maquila` (+ 4 hijas: Admision Temporaria, Produccion, Terminado, Residuos) | ops    | Ubicaciones internas bajo WH/Stock; `noupdate=1`                                                              |
| `tum_rate`                                                                                 | ops    | Tasa TUM del wizard; default 1.0 (1%)                                                                         |
| Grupos `group_maquila_user` / `group_maquila_manager`                                      | base   | ACLs de lectura (user) y total (manager) sobre los modelos nuevos; manager implica user                       |
| `ir.config_parameter`                                                                      | —      | No aplica: no existe ningún registro de parámetros de sistema en los 4 módulos (verificado)                   |

## 6 · Integraciones

- [base] **`l10n_py_base`** → localización paraguaya base (depends directo); demo
  referencia `base.py` y `base.main_company`.
- [base] **`agreement`** (OCA) → contratos CNIME vía `agreement_id`; el cron de
  vencimientos lee `agreement_id.end_date` (contratos a 120 días).
- [base] **`analytic`** → `analytic_account_id` para segregación contable del programa;
  es la base del cálculo de VAN.
- [base] **`mail`** → chatter en el programa y actividades de aviso de vencimiento
  (idempotentes).
- [mrp] **`mrp` / `mrp_account` / `stock`** → BoMs, producciones y valoración de
  movimientos de materia prima (`move.value`) para el split de origen del VAN;
  `stock.scrap` para residuos por destrucción.
- [ops] **`purchase`** → programa en la OC, posición fiscal de admisión por onchange y
  origen del insumo en líneas.
- [ops] **`sale_stock` / `stock`** → programa y cupo Art. 18 en la SO; pickings
  vinculados a admisiones/exportaciones; ubicaciones físicas del régimen.
- [ops] **`account`** → asientos TUM y crédito IVA en diario "general", campos de
  programa en `account.move` y `account.payment`.
- [report] **`l10n_py_edi_base`** → hook `_prepare_edi_document_data` (SIFEN) para la
  leyenda "Producto Maquila" (depends declarado).
- Acoplamientos implícitos: [report → mrp] el reporte CNIME llama
  `program._maquila_van_for_period` definido en l10n_py_maquila_mrp (dependencia
  declarada en manifest); [ops ↔ mrp] el TUM espera el VAN manual, calculable aparte
  con el wizard de mrp (sin vínculo de código); [report → ops] el stock balance usa la
  ubicación `stock_location_maquila` de ops (dependencia declarada).

## 7 · Notas técnicas / gotchas

- [base] El menú "Configuration" (`menu_maquila_config`) está vacío: no hay vista de
  settings ni `ir.config_parameter`. Los grupos se crean vía `res.groups.privilege`
  (constructo de Odoo 19). El estado del programa nunca se vence automáticamente: el
  cron solo agenda actividades.
- [base] Typos/estilo: help "Resolucion biministerial" (sin tilde); el tipo `abrigo` se
  mantiene por razones históricas del rubro textil.
- [mrp] `_onchange_product_qty` resetea la cantidad neta a la bruta (pierde el
  coeficiente neto calculado hasta usar los botones). `temporary_admission` se
  contabiliza dentro de `imported_cost` (la rama `else` del split), por lo que el campo
  "imported" mezcla importados comunes con mercadería en admisión temporaria.
- [mrp] El VAN depende de la valoración de `stock.move.value` y mezcla dos fuentes de
  período (líneas analíticas por `date` vs producciones por `date_start`): el total
  analítico y el split de origen pueden no corresponder exactamente al mismo universo.
- [mrp] El wizard VAN muestra montos con `currency_id` default USD sin conversión: los
  valores provienen crudos de las líneas analíticas (moneda de la compañía) y no se
  convierten.
- [mrp] Sugerencia de desacoplamiento: `_maquila_van_for_period` vive en mrp pero lo
  consumen ops (implícitamente, vía TUM manual) y report (explícitamente); si no se
  instala mrp, el TUM queda solo con entrada manual (diseño aceptado por el código).
- [ops] El estado `expired` de la admisión **nunca se asigna**: no hay transición ni
  cron que lo setee (queda muerto; el filtro y las decoraciones de la vista lo
  referencian). `action_extend` guarda la nueva fecha en `date_extended` sin actualizar
  `date_deadline` (coexisten dos fechas de vencimiento). El consumo FIFO ignora líneas
  en `draft`.
- [ops] `action_admit` no exige proveedor ni `amount_cif` (solo los valida contra
  garantía si hay garantía). La extensión no valida que el programa siga activo.
- [ops] El `onchange` de venta aplica la posición fiscal "Maquila - Exportacion Exenta"
  también a ventas a clientes paraguayos (solo evita sobrescribir posiciones
  auto-aplicadas de clientes extranjeros); como la FP no tiene mapeo de impuestos, no
  altera el IVA pero etiqueta mal la operación. El `onchange` de compra no limpia la FP
  al quitar el programa.
- [ops] `l10n_py_is_maquila_export` tiene semánticas distintas según el modelo (ver
  Alertas de coherencia). Los flags de exención en pagos son informativos (no
  intervienen en ningún cálculo de impuestos).
- [ops] Los wizards TUM y crédito IVA no validan que `period_start ≤ period_end` ni que
  el VAN sea coherente con el período; el asiento TUM se fecha en `period_end`.
- [report] Los snapshots se guardan como JSON en campos `Text` (sin estructura ni
  validación); `employment_count` es manual; el payload SIMEX es un stub explícito ("not
  validated against the official SIMEX format") y solo se loguea en el chatter.
- [report] `action_generate` permite regenerar un reporte en estado `validated` (solo
  bloquea `submitted`); `action_submit` no valida que los datos hayan sido generados ni
  genera protocolo (el protocolo es manual).
- [report] El dashboard kanban es de solo lectura (`create="false"`) y filtra programas
  `state = active`.
- [report] Sugerencia de desacoplamiento: `_generate_report_data` asume que existen
  `mrp.production`, `l10n_py.maquila.waste` y las ubicaciones de ops (todas cubiertas
  por depends declarados; los `ref(... raise_if_not_found=False)` evitan errores duros
  si faltaran, degradando el dato en silencio).

### Ambigüedades

- ⚠️ validar negocio — [ops] Art. 18: la ley habla de "volumen exportado" y el módulo
  mide valor FOB (el propio docstring lo declara como pregunta legal abierta ante
  Secretaría Ejecutiva/DNIT).
- ⚠️ validar negocio — [ops] "último año" se interpreta como año calendario anterior
  (alternativa: ventana móvil de 12 meses; declarado en docstring).
- ⚠️ validar negocio — [mrp] Si los bienes en admisión temporaria deben contar como
  costo extranjero en el VAN (hoy caen en `imported_cost` por la rama `else`).
- ⚠️ validar negocio — [base] La renovación del beneficio (Art. 13 "renovable") no está
  implementada: `benefit_duration_years` es un dato fijo por programa.
- 🐞 bug — [ops] Estado `expired` de la admisión inalcanzable (sin transición ni cron).
- 🐞 bug probable — [ops] Posición fiscal de exportación aplicada a ventas domésticas
  (onchange de `sale.order`).
- 🐞 bug probable — [ops] La FP de admisión en la OC no se revierte al quitar el
  programa.
- 🔧 riesgo técnico — [mrp vs report] Moneda del VAN: wizard en USD default sin
  conversión vs reporte en moneda de compañía.
- 🔧 riesgo técnico — [mrp] VAN construido sobre `stock.move.value` con períodos no
  alineados (analítico vs `date_start`).
- 🔧 riesgo técnico — [ops] `date_extended` y `date_deadline` coexisten como dos fuentes
  de vencimiento.
- 🔧 riesgo técnico — [report] Payload SIMEX interno no validado contra el formato
  oficial (stub).
- 🔀 coherencia — [ops vs base] Default del cupo doméstico: 10.0 en ops (`or 10.0`) vs
  campo sin default en base.

### Alertas de coherencia

> (funcionalidad con 4 módulos) override del mismo método en módulos distintos,
> \_sql_constraints/\_check conflictivos, ir.config_parameter con distinto default, XML
> id reescrito con valores distintos, crons con estados opuestos.

- [ops vs base] `internal_sale_pct` no tiene default en el campo (base,
  `models/maquila_program.py`), pero ops asume 10.0 cuando falta
  (`models/sale_order.py`, `_check_maquila_domestic_cap`:
  `program.internal_sale_pct or 10.0`): el default real depende de qué módulos estén
  instalados.
- [mrp vs report] VAN: el wizard fija `currency_id` default USD sin conversión
  (`wizard/maquila_van_wizard.py`), mientras el reporte declara `currency_id` = moneda
  de la compañía ("the VAN is built from analytic amounts, which are always in the
  company currency", `models/maquila_cnime_report.py`): la misma cifra se muestra en
  monedas distintas según la pantalla.
- [mrp vs report] Manejo de error divergente: el wizard lanza `UserError` si falta
  cuenta analítica o producción terminada (`models/maquila_program.py`), el reporte
  captura ese `UserError` y escribe `van_total = 0` en silencio
  (`models/maquila_cnime_report.py`).
- [ops] `l10n_py_is_maquila_export` con semánticas distintas entre modelos: en
  `sale.order` es `bool(programa)` (`models/sale_order.py`), en `account.move` exige
  `move_type in (out_invoice, out_refund)` (`models/account_move.py`); en ambos, una
  venta doméstica con programa queda marcada como "export".
- [base vs ops/mrp/report] Reglas multi-compañía inconsistentes:
  `ir_rule_maquila_program_company` (base) no declara `global=True`, mientras que las de
  ops (`ir_rule_maquila_admission_company`, `…_export_company`, `…_guarantee_company`),
  mrp (`ir_rule_maquila_waste_company`) y report
  (`ir_rule_maquila_cnime_report_company`) sí.
- [base vs ops] Crones: base declara `<field name="active">True</field>` y su archivo
  `data/ir_cron_data.xml` no es `noupdate`; ops omite `active` (default True) y usa
  `noupdate=1`. No hay estados opuestos, pero la vida útil de los registros difiere ante
  actualizaciones de módulo.
- [ops ↔ mrp] El help de `van_amount` del TUM dice que "cuando l10n_py_maquila_mrp está
  instalado, su VAN wizard lo computa", pero no hay vínculo de código: el VAN del TUM es
  siempre una entrada manual copiada del wizard de mrp (`wizard/maquila_tum_wizard.py`).
- [global] Sin alertas de: override del mismo método entre módulos (ninguno detectado),
  `_sql_constraints`/`_check` conflictivos (única constraint SQL: `_code_company_uniq`
  en base), `ir.config_parameter` con distinto default (no existe ninguno), ni XML id
  reescrito con valores distintos.
