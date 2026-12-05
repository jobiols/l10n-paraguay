# FUNCIONAL — Libros DNIT

## 0 · Módulos que componen

- l10n_py_libros

## 1 · Resumen

`l10n_py_libros` genera los cuatro registros de comprobantes exigidos por la RG 90/2021
de la DNIT (Marangatu) para Paraguay — Ventas, Compras, Ingresos y Egresos — como
objetos persistentes (libro + líneas) por empresa y período (obligación 955 mensual o
956 anual), validando cada línea contra la matriz del anexo D4 y exportándolas a CSV/TXT
comprimido en ZIP. Está dirigido a contadores que deben presentar los libros ante la
DNIT: Ventas/Compras se generan automáticamente desde las facturas posteadas y las
líneas de Ingresos/Egresos se cargan a mano.

## 2 · Reglas de negocio

### Estructura del libro y períodos

- [l10n_py_libros] Un libro es único por combinación
  `(company_id, tipo_registro, obligacion, year, month)`: el modelo declara un
  `models.Constraint` con `unique(company_id, tipo_registro, obligacion, year, month)`
  (`_libro_period_unique`).
- [l10n_py_libros] `tipo_registro` es obligatorio y solo admite `ventas`, `compras`,
  `ingresos`, `egresos`; `obligacion` admite `955` (Mensual, default) y `956` (Anual,
  default en el campo `month` = mes actual).
- [l10n_py_libros] Para la obligación 955 el mes es obligatorio y debe estar en 1–12
  (`_check_month`); para la 956 el mes debe quedar en 0 o vacío (el wizard lo fuerza a
  0).
- [l10n_py_libros] `date_start`/`date_end` se computan y almacenan: para 955 son el
  primer y último día del mes/año indicados; para 956, 01/01–31/12 del año; si faltan
  datos quedan en `False`.
- [l10n_py_libros] El libro hereda `mail.thread` + `mail.activity.mixin` (chatter) y se
  ordena `year desc, month desc, tipo_registro`.

### Generación automática de Ventas/Compras

- [l10n_py_libros] `action_generate_lines` busca asientos (`account.move`) de la
  compañía con `state = posted`,
  `move_type in (out_invoice, out_refund, in_invoice, in_refund)` e `invoice_date`
  dentro de `date_start`/`date_end` del libro.
- [l10n_py_libros] Para cada movimiento se resuelve a qué libro pertenece: si el código
  del tipo de documento LATAM no es `5` ni `6`, `out_*` va a Ventas e `in_*` va a
  Compras; si es `5`/`6` (Nota de Crédito/Débito SIFEN → Tabla 4 110/111) se aplica la
  tabla `NC_ND_TABLE` según la dirección configurada en la compañía (`padrao` por
  defecto) y el lado del documento original: en `padrao` (110, own)→Compras, (110,
  third)→Ventas, (111, own)→Ventas, (111, third)→Compras; en `invertida` la asignación
  se invierte.
- [l10n_py_libros] Exclusiones explícitas: los comprobantes de **Ventas** con
  `l10n_py_edi_status == "accepted"` (ya aceptados/transmitidos por SIFEN/Marangatu) y
  los de **Compras** con `l10n_py_libro_electronic = True` (pre-cargados por el
  Marangatu) no generan línea.
- [l10n_py_libros] La re-generación solo toca líneas derivadas de un `account.move` sin
  `manual_override`: actualiza las existentes, crea las faltantes y elimina (`unlink`)
  las "stale" cuyo movimiento ya no aplica; las líneas sin `move_id` (manuales) nunca se
  tocan. Si el libro estaba en `draft` pasa a `generated`.
- [l10n_py_libros] Ingresos/Egresos son 100% manuales (D6): `action_generate_lines` no
  genera ni regenera nada para esos tipos.

### Timbrado, número de comprobante y documento asociado

- [l10n_py_libros] Comprobantes propios:
  `f_timbrado = move.l10n_py_authorization_id.name`,
  `f_numero_comprobante = move.l10n_py_full_invoice_number`.
- [l10n_py_libros] Comprobantes de terceros (compras en papel):
  `f_timbrado = move.l10n_py_libro_supplier_timbrado` (debe tener exactamente 8 dígitos
  numéricos, `_check_l10n_py_libro_supplier_timbrado`) y
  `f_numero_comprobante = move.l10n_py_libro_supplier_number` (regex
  `^\d{3}-\d{3}-\d{7}$`, formato EEE-PPP-NNNNNNN).
- [l10n_py_libros] Para el código Tabla 4 `107` (Despacho de Importación) el timbrado se
  fuerza a `"0"` en la generación y la validación exige `"0"`.
- [l10n_py_libros] Para NC/ND (110/111) los campos de comprobante asociado (número +
  timbrado) son obligatorios y se rellenan desde el documento original resuelto:
  `reversed_entry_id`, luego `debit_origin_id`, luego búsqueda por CDC en
  `l10n_py_associated_document_ids`.

### Montos y moneda

- [l10n_py_libros] Todo se convierte a PYG: si el comprobante tiene
  `l10n_py_exchange_rate > 0` se multiplica el importe; si no,
  `currency_id._convert(...)` con fecha de factura (`_convert_amount_to_pyg`).
- [l10n_py_libros] Los buckets se arman así: gravado 10% = `l10n_py_amount_subtotal_10`,
  gravado 5% = `l10n_py_amount_subtotal_5`, exento =
  `l10n_py_amount_exempt + l10n_py_amount_exonerado` (el exonerado se suma al exento en
  el campo 11 del layout); el total = `amount_total`. Cada bucket se convierte y
  redondea por separado; un residuo de hasta 3 Gs (`LIBRO_ROUNDING_TOLERANCE`) se
  absorbe en el bucket mayor no nulo.
- [l10n_py_libros] Compras con código Tabla 4 en `{101, 104, 105, 112}`
  (`ZERO_BREAKDOWN_CODES`): gravado 10, gravado 5 y exento se fuerzan a 0 y solo se
  informa el total; la validación exige esos buckets en cero y no compara suma vs. total
  en ese caso.
- [l10n_py_libros] Validación de montos: `f_monto_total` debe ser > 0; ningún monto
  puede ser negativo (`_check_montos_no_negativos`); con `move_id` la suma de buckets y
  `f_monto_total` deben coincidir con el total del comprobante origen convertido a PYG
  con tolerancia de 1 Gs; sin `move_id` (línea manual) la suma de buckets debe coincidir
  con `f_monto_total` (±1).

### Identificación y datos del tercero

- [l10n_py_libros] El tipo de identificación se traduce con el mapa Tabla 3
  (`l10n_py.libro.identification.type.map`); si el tipo no tiene mapeo se usa `"11"`
  (RUC). El número usa `partner.l10n_py_ruc` o, si falta, `partner.vat`.
- [l10n_py_libros] Ventas: identificación (tipo + número) obligatoria; nombre/razón
  social obligatorio salvo tipo de identificación 11/12/15; número de comprobante
  obligatorio salvo Tabla 4 112/106; fecha de emisión no anterior al 01/01/2021 salvo
  condición de venta "2" (Crédito).
- [l10n_py_libros] Compras: identificación obligatoria y el tipo debe ser `11` (RUC)
  excepto Tabla 4 101/107; nombre obligatorio salvo identificación 11/12; número
  obligatorio salvo 112/106/107; timbrado `"0"` para 107; misma regla de fecha mínima
  01/01/2021 con excepción de crédito.
- [l10n_py_libros] `_check_documento_origen_vivo` revalida contra el documento de origen
  en vivo: compras exige timbrado y número de proveedor presentes en el move, y ventas
  exige `l10n_py_authorization_id`; si el move pierde esos datos después de generar, la
  línea pasa a estado `erro`.

### Condición de venta e imputaciones

- [l10n_py_libros] `l10n_py_condicion_venta` (campo computado y almacenado en
  `account.move`) vale `1` (Contado) si el término de pago está vacío o todas sus líneas
  tienen `nb_days` (o `days` en versiones previas) = 0; en cualquier otro caso vale `2`
  (Crédito). `_build_line_vals` lo copia a `f_condicion`, con default `"1"`.
- [l10n_py_libros] `f_moneda_extranjera` = `S` si la moneda del comprobante difiere de
  la de la compañía, si no `N`.
- [l10n_py_libros] `f_imputa_iva/ire/irp_rsp` se generan desde los flags de
  `res.company` (`l10n_py_libro_iva_activo` default True; `ire` e `irp_rsp` default
  False); `f_no_imputa` se genera siempre `"N"` (ninguna lógica lo cambia ni lo valida).
- [l10n_py_libros] Toda línea debe tener al menos una obligación imputada en `S`:
  IVA/IRE/IRP-RSP para Ventas/Compras/Egresos; IRE/IRP-RSP para Ingresos (el IVA no
  participa en Ingresos). Sin ninguna `S`, la línea queda en estado `erro`.

### Validación Ingresos (líneas manuales)

- [l10n_py_libros] Total > 0 obligatorio. Para todo código salvo `203`,
  `f_monto_gravado + f_monto_no_gravado_exonerado` debe coincidir con `f_monto_total`
  (±1); 203 queda exento de esa comparación.
- [l10n_py_libros] `208` (Liquidación de Salario): período mm/aaaa obligatorio (7
  caracteres) en lugar de fecha; número de comprobante no requerido; tipo de
  identificación fijo `11`.
- [l10n_py_libros] `210` (Otros Comprobantes de Ingresos): tipo de identificación
  restringido a 11/12/13 y "Especificar Tipo de Documento" obligatorio.
- [l10n_py_libros] `203` (Ingreso por Ventas a Crédito): número y timbrado del
  comprobante asociado obligatorios.
- [l10n_py_libros] Nombre obligatorio salvo identificación 11/12; fecha no anterior al
  01/01/2021 (sin excepción de crédito).

### Validación Egresos (líneas manuales)

- [l10n_py_libros] Total > 0 obligatorio; "Imputa al IVA" solo puede ser `S` para el
  código `207` (Extracto de Cuenta TC/TD).
- [l10n_py_libros] `208` y `206` (Extracto IPS): período mm/aaaa obligatorio en lugar de
  fecha; número de comprobante no requerido para 205/206/207/208.
- [l10n_py_libros] Identificación: no requerida para 206/207/211; fija `11` para
  204/205; fija `17` para 202 (Comprobante del Exterior Legalizado); obligatoria para el
  resto.
- [l10n_py_libros] Nombre obligatorio salvo identificación 11/12 o código 206.
- [l10n_py_libros] Número de cuenta + banco obligatorios para 207/211; "Empleador IPS"
  obligatorio para 206; "Especificar Tipo de Documento" obligatorio para 209;
  comprobante asociado (número + timbrado) obligatorio para 201.

### Edición manual de líneas

- [l10n_py_libros] Cualquier escritura sobre un campo `f_*` de una línea con `move_id`
  (fuera del contexto `l10n_py_libro_regenerating`) marca `manual_override = True`, lo
  que la protege de ser sobrescrita por `action_generate_lines`.
- [l10n_py_libros] `action_restore_generated_values` quita `manual_override` y regenera
  la línea desde el origen; `action_fill_from_source` rellena total, fecha y nombre
  desde el `move_id` o el `account.move` del `payment_id`.

### Estados, confirmación y exportación

- [l10n_py_libros] Ciclo de estados: `draft` → `generated` (al generar líneas) →
  `confirmed`. `action_confirm` recalcula el estado de las líneas y bloquea con
  `UserError` si `error_line_count > 0`; un libro sin líneas puede confirmarse dejando
  un mensaje en el chatter.
- [l10n_py_libros] `action_reopen` solo baja `confirmed` → `generated` (nunca vuelve a
  `draft`) y permite regenerar.
- [l10n_py_libros] La descarga ZIP bloquea con `UserError` si hay líneas en error; si el
  libro no tiene líneas no genera nada.
- [l10n_py_libros] Exportación: las líneas se parten en sub-lotes de máximo 5.000
  (`MAX_LINES_PER_FILE`). Nombre de archivo `{RUC}_REG_{periodo}_{lote}.{ext}` donde
  periodo = `MMYYYY` (955) o `YYYY` (956), `ext` = `csv`/`txt`, y `lote` = letra
  (V/C/I/E) + `lote_generation_seq` (2 dígitos, se incrementa en cada descarga, se agota
  en 99) + índice de sub-lote (2 dígitos). Con `lote_manual_override` (hasta 5
  alfanuméricos) se usa ese valor fijo y se prohíbe más de un sub-lote. Cada sub-lote se
  empaqueta en un ZIP individual y se guarda como `ir.attachment` ligado al libro (M2M
  `l10n_py_libro_attachment_ids`).
- [l10n_py_libros] Formato del archivo: CSV con separador coma o punto y coma
  (`separador`) o TXT tabulado (`formato_archivo = txt`), sin cabecera, CRLF, UTF-8, con
  orden posicional fijo de 19/20/15/18 campos para Ventas/Compras/Ingresos/Egresos
  (`FIELD_ORDER` en `l10n_py_libro_serializer.py`) y código de registro 1/2/3/4. La
  fecha sale como `dd/mm/YYYY`, salvo tipos 208/206 que serializan el período `mm/aaaa`
  si está presente.
- [l10n_py_libros] Cambiar `l10n_py_libro_nc_nd_direction` en la compañía está bloqueado
  (`UserError`) si existen libros Ventas/Compras de esa compañía en estado `generated` o
  `confirmed`: primero hay que reabrirlos.

### Comprobantes electrónicos de compra

- [l10n_py_libros] El flag `l10n_py_libro_electronic` de la factura de compra se copia
  desde el proveedor (`res.partner.l10n_py_libro_electronic`, `company_dependent=True`)
  al crear facturas `in_invoice`/`in_refund`, al cambiar de partner en estado `draft` y
  en el onchange — solo si el valor de la factura no fue editado manualmente
  (comparación contra el valor actual/origen). El flag excluye el comprobante del
  Registro de Compras porque Marangatu ya lo pre-carga.

### Seguridad

- [l10n_py_libros] `base.group_user`: solo lectura sobre libros, líneas y ambos mapas;
  `account.group_account_invoice`: CRUD completo sobre libros, líneas y el wizard;
  `account.group_account_manager`: CRUD sobre los mapas Tabla 3/Tabla 4.
- [l10n_py_libros] Reglas multi-compañía estándar para `l10n_py.libro` y
  `l10n_py.libro.line` (dominio por `company_ids`).

### Ambigüedades de negocio (no 100% deducibles del código)

- [l10n_py_libros] ⚠️ **validar negocio**: la tabla `NC_ND_TABLE` en dirección `padrao`
  (etiquetada "RG 12/24") manda la NC propia (110, own) al libro de **Compras** y la NC
  de terceros a **Ventas** (y lo inverso para ND). El código la implementa literal, pero
  el porqué regulatorio de esa inversión no está documentado en el módulo; validar
  contra la RG 12/24 que `padrao` sea efectivamente la dirección correcta como default.
- [l10n_py_libros] ⚠️ **validar negocio**: la exclusión de Ventas con
  `l10n_py_edi_status == "accepted"` asume que "accepted" es el único estado SIFEN que
  Marangatu ya tiene registrado; validar si también deberían excluirse otros estados (p.
  ej. enviados pero no aceptados).
- [l10n_py_libros] ⚠️ **validar negocio**: los importes de moneda extranjera se exportan
  convertidos a PYG (con el tipo de cambio del comprobante), sin exportar el importe en
  moneda original; validar que es lo que la DNIT espera en esos campos.

## 3 · Funcionalidades / flujos

```mermaid
flowchart LR
  W["Wizard 'Generar Libros'<br/>empresa + obligación 955/956 + período"] --> S["Busca o crea l10n_py.libro<br/>por tipo de registro marcado"]
  S --> V{"Ventas o Compras?"}
  V -->|sí| G["action_generate_lines<br/>facturas posted del período"]
  V -->|no| M["Ingresos / Egresos<br/>líneas 100% manuales"]
  G --> R["Revisar líneas en error<br/>error_line_count / matriz D4"]
  M --> R
  R --> C["Confirmar<br/>bloqueado si hay líneas en error"]
  C --> Z["Descargar ZIP<br/>sub-lotes de 5.000 líneas"]
  Z --> A["ir.attachment ligado al libro"]
```

### Crones

| Cron      | Módulo         | Código | Frecuencia | Estado |
| --------- | -------------- | ------ | ---------- | ------ |
| No aplica | l10n_py_libros | —      | —          | —      |

No aplica: verificado — el módulo no define ningún `ir.cron` (los únicos XML de `data/`
son los mapas Tabla 3 y Tabla 4).

### Wizards / controllers / botones

- [l10n_py_libros] Wizard `l10n_py.libro.generate.wizard` (`action_generate`): para cada
  tipo de registro marcado (Ventas y Compras vienen marcados por defecto;
  Ingresos/Egresos no) busca el libro del período (`month` forzado a 0 si la obligación
  es 956) o lo crea, ejecuta `action_generate_lines` para Ventas/Compras y abre una
  ventana `list,form` con los libros generados.
- [l10n_py_libros] Botón "Generar líneas" (`action_generate_lines`, oculto en
  `confirmed` y para Ingresos/Egresos): genera/actualiza líneas desde facturas posteadas
  y elimina las obsoletas no manuales.
- [l10n_py_libros] Botón "Confirmar" (`action_confirm`): valida que no haya líneas en
  `erro` y pasa a `confirmed` (permite libro vacío con mensaje en chatter).
- [l10n_py_libros] Botón "Reabrir" (`action_reopen`, solo en `confirmed`): vuelve a
  `generated` y permite regenerar/editar.
- [l10n_py_libros] Botón "Descargar ZIP" (`action_download_zip`, oculto si
  `error_line_count > 0`): valida errores, divide en sub-lotes de 5.000 líneas,
  serializa y guarda un ZIP por sub-lote como adjunto.
- [l10n_py_libros] Línea: "Abrir documento de origen" (`action_view_source_document`,
  abre el `move_id` o el `payment_id`), "Restaurar valores generados"
  (`action_restore_generated_values`) y "Rellenar desde el origen"
  (`action_fill_from_source`).
- [l10n_py_libros] Acción de ventana "Líneas en error" (botón stat del libro, filtro
  `state = erro` del libro activo).
- [l10n_py_libros] Controllers: No aplica — no existe directorio `controllers/` en el
  módulo (verificado).

## 4 · Modelos principales

| Modelo                                  | Módulo         | Tipo (nuevo/heredado)  | Qué representa                                                                                                                                   |
| --------------------------------------- | -------------- | ---------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------ |
| `l10n_py.libro`                         | l10n_py_libros | Nuevo                  | Cabecera del libro DNIT: empresa, tipo de registro, obligación (955/956), período, formato de exportación, lote y estado.                        |
| `l10n_py.libro.line`                    | l10n_py_libros | Nuevo                  | Línea del libro: campos posicionales `f_*` del layout DNIT, origen (`account.move`/`account.payment`), `manual_override` y estado de validación. |
| `l10n_py.libro.document.type.map`       | l10n_py_libros | Nuevo                  | Mapeo Tabla 4 DNIT (`codigo_tabla4`) ↔ `l10n_latam.document.type`, con flags `aplica_*` por tipo de registro.                                   |
| `l10n_py.libro.identification.type.map` | l10n_py_libros | Nuevo                  | Mapeo Tabla 3 DNIT (`codigo_tabla3`) ↔ `l10n_latam.identification.type`.                                                                        |
| `l10n_py.libro.generate.wizard`         | l10n_py_libros | Nuevo (TransientModel) | Wizard de generación masiva de libros por empresa/obligación/período.                                                                            |
| `account.move`                          | l10n_py_libros | Heredado               | Agrega timbrado/número del proveedor, flag de comprobante electrónico de compra y condición de venta DNIT computada.                             |
| `res.company`                           | l10n_py_libros | Heredado               | Agrega flags de obligaciones activas (IVA/IRE/IRP-RSP) y dirección NC/ND, con guarda de cambio.                                                  |
| `res.partner`                           | l10n_py_libros | Heredado               | Agrega flag "Emite comprobante electrónico (DNIT)" por compañía.                                                                                 |

## 5 · Configuración

| Parámetro                                   | Módulo         | Uso / default                                                                                                                                                          |
| ------------------------------------------- | -------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `res.company.l10n_py_libro_iva_activo`      | l10n_py_libros | Sujeto a IVA para Libros DNIT; determina `f_imputa_iva` en las líneas generadas. Default: `True`.                                                                      |
| `res.company.l10n_py_libro_ire_activo`      | l10n_py_libros | Sujeto a IRE; determina `f_imputa_ire`. Default: `False`.                                                                                                              |
| `res.company.l10n_py_libro_irp_rsp_activo`  | l10n_py_libros | Sujeto a IRP-RSP; determina `f_imputa_irp_rsp`. Default: `False`.                                                                                                      |
| `res.company.l10n_py_libro_nc_nd_direction` | l10n_py_libros | Dirección NC/ND: `padrao` (RG 12/24, default) o `invertida`; requerido. Cambio bloqueado con libros Ventas/Compras generados/confirmados.                              |
| `res.partner.l10n_py_libro_electronic`      | l10n_py_libros | Proveedor emite comprobante electrónico ante la DNIT; se copia a las facturas de compra y excluye del Registro de Compras. Default: `False`, `company_dependent=True`. |
| `account.move.l10n_py_libro_electronic`     | l10n_py_libros | Flag por factura de compra (copiado del proveedor, editable). Default: `False`.                                                                                        |
| `l10n_py.libro.obligacion`                  | l10n_py_libros | `955` Mensual (default) / `956` Anual.                                                                                                                                 |
| `l10n_py.libro.separador`                   | l10n_py_libros | Separador CSV: `coma` (default) / `punto_y_coma`. Visible solo si el formato es CSV.                                                                                   |
| `l10n_py.libro.formato_archivo`             | l10n_py_libros | `csv` (default) / `txt` (tabulado).                                                                                                                                    |
| `l10n_py.libro.lote_letra`                  | l10n_py_libros | Letra del lote, automática por tipo de registro (V/C/I/E vía `LOTE_LETRA_MAP`, también desde el contexto `default_tipo_registro`).                                     |
| `l10n_py.libro.lote_manual_override`        | l10n_py_libros | Lote manual (hasta 5 alfanuméricos; `_check_lote_manual_override`). Vacío por defecto; deshabilita el multi sub-lote.                                                  |
| `l10n_py.libro.year` / `month`              | l10n_py_libros | Año y mes del libro; defaults al año/mes actuales.                                                                                                                     |

## 6 · Integraciones

- [l10n_py_libros] **`account`** → dependencia declarada; hereda `account.move` (campos
  de proveedor y condición de venta), usa `account.payment` como origen alternativo de
  líneas manuales, `ir.attachment` para los ZIP, `mail.thread`/`mail.activity.mixin` en
  el libro, `l10n_latam.document.type`/`l10n_latam.identification.type` como dominio de
  los mapas, y cuelga el menú raíz de `account.menu_finance`.
- [l10n_py_libros] **`l10n_py_base`** → dependencia declarada; aporta los tipos de
  identificación `it_ruc`/`it_ci`/`it_pasaporte`/`it_carnet_residencia` referenciados
  por el mapa Tabla 3 y el campo `l10n_py_ruc` usado en partner/company.
- [l10n_py_libros] **`l10n_py_account`** → dependencia declarada; aporta los tipos de
  documento `dc_py_af`/`dc_py_f`/`dc_py_nc`/`dc_py_nd` del mapa Tabla 4 y el monto
  exonerado (`l10n_py_amount_exonerado`) sumado al exento.
- [l10n_py_libros] **`l10n_py_edi_base`** → dependencia declarada; aporta los campos
  SIFEN usados en generación y validación: `l10n_py_cdc`,
  `l10n_py_associated_document_ids`, `l10n_py_edi_status`, `l10n_py_authorization_id`,
  `l10n_py_amount_subtotal_10`/`_5`, `l10n_py_amount_exempt`, `l10n_py_exchange_rate`,
  `l10n_py_full_invoice_number`.
- [l10n_py_libros] **`base`** (implícito) → usa el país Paraguay `ref="base.py"` en los
  tipos de identificación nuevos y `base.group_user` en los permisos.
- [l10n_py_libros] **`account` 19.0 (acoplamiento implícito)** → `debit_origin_id` del
  asiento para resolver el documento original de NC/ND, con fallback condicional a que
  el campo exista.

## 7 · Notas técnicas / gotchas

- [l10n_py_libros] 🐞 El mensaje de `action_download_zip` para lote manual muestra el
  placeholder literal sin interpolar: _"XXXXX manual não suporta múltiplos sub-lotes
  neste período..."_ — el usuario ve "XXXXX" en pantalla. Relacionado:
  `_get_file_basename(self, xxxxx)` usa `xxxxx` como nombre de parámetro.
- [l10n_py_libros] 🐞 En el formulario de línea, el grupo "Comprobante asociado (NC/ND)"
  solo es visible cuando `f_tipo_comprobante in ('110','111')`, pero la validación exige
  comprobante asociado también para `203` (Ingresos) y `201` (Egresos): para esos tipos
  los campos no se muestran y la línea no se puede corregir desde la UI, bloqueando la
  confirmación.
- [l10n_py_libros] 🔧 `ZERO_BREAKDOWN_CODES = {101, 104, 105, 112}` está duplicado en
  `l10n_py_libro.py` (generación) y `l10n_py_libro_line.py` (validación): cualquier
  cambio de la Tabla 4 exige sincronizar ambos archivos.
- [l10n_py_libros] 🔧 Mensajes con idiomas mezclados: "Libro reaberto para edição."
  (portugués), "Existem %(count)s línea(s) en estado erro. Corríjalas..."
  (portugués+español), comentarios de código en portugués. No hay traducciones `.po`
  (solo `i18n/l10n_py_libros.pot`).
- [l10n_py_libros] 🔧 `_l10n_py_libro_electronic_should_copy(new_value)` recibe
  `new_value` pero nunca lo usa (parámetro/código muerto; la lógica compara contra el
  valor actual y el de `_origin`).
- [l10n_py_libros] 🔧 `f_no_imputa` se genera (`"N"`), se muestra y se exporta en
  Compras/Egresos, pero ninguna validación lo controla.
- [l10n_py_libros] 🔧 Unicidad 956 frágil: si un libro anual se crea con `month = False`
  (NULL), el `unique` SQL no protege contra duplicados (Postgres trata los NULL como
  distintos). El wizard fuerza `month = 0`; el default del campo es el mes actual, que
  además haría fallar `_check_month` al crear un 956 directo desde el formulario.
- [l10n_py_libros] 🔧 Redondeo: si el residuo entre total y suma de buckets supera 3 Gs
  no se absorbe y `_check_monto_total_vs_move` (tolerancia 1 Gs) marca la línea en
  `erro`; probable con importes con centavos o moneda extranjera con tipo de cambio.
- [l10n_py_libros] 🔧 `_get_codigo_tabla4` y `_get_codigo` (Tabla 3) usan
  `search(..., limit=1)`: si existiera más de un mapeo para el mismo tipo de
  documento/identificación, gana el primero según `_order`
  (`codigo_tabla4`/`codigo_tabla3`) sin advertencia. Los `unique` de los modelos mitigan
  pero no impiden registros `active=False` duplicados.
- [l10n_py_libros] 🔧 `_get_associated_move` depende de que
  `l10n_py_associated_document_ids` tenga CDC para buscar el original; si no lo
  resuelve, la NC/ND se clasifica como `third` y los campos asociados quedan vacíos →
  línea en `erro` (asociado obligatorio).
- [l10n_py_libros] 🔧 Los mapas de datos usan `noupdate="1"`: correcciones de Tabla 3/4
  no se aplican al actualizar el módulo; requieren script de migración.
- [l10n_py_libros] 🔧 El nombre de archivo usa `company_id.l10n_py_ruc or ""`: si la
  empresa no tiene RUC cargado el archivo sale como `_REG_...`.
- [l10n_py_libros] 🔧 Hardcodes: códigos SIFEN `5`/`6` y Tabla 4 `110`/`111` fijos en
  `_get_move_target_tipo_registro`/`NC_ND_TABLE`; fecha mínima DNIT 01/01/2021 fija
  (`FECHA_MINIMA_DNIT`); límite de 5.000 líneas fijo; no hay parámetros de configuración
  para ellos.
- [l10n_py_libros] 🔧 Si una compañía deja los tres flags de obligación en `False`,
  todas las líneas generadas salen con imputación `N` y quedan en `erro` por la regla
  "al menos una obligación imputada" (no hay guarda de consistencia en la
  configuración).
- [l10n_py_libros] 🔀 Sugerencia de desacoplamiento: la generación y validación leen
  directamente campos SIFEN dispersos de `l10n_py_account`/`l10n_py_edi_base`
  (subtotales por tasa, exonerado, tipo de cambio, CDC, estado EDI, autorización).
  Extraer una interfaz propia (p. ej. métodos proveedores de montos/datos de
  comprobante) reduciría el acoplamiento a esa pila y facilitaría tests unitarios del
  generador sin EDI.
- [l10n_py_libros] No hay SQL crudo: toda la persistencia es ORM; lo más "SQL" es el
  `models.Constraint unique(...)` del libro.
