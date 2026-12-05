# AMBIGUEDADES

Registro consolidado de hallazgos de la documentación funcional de `l10n-paraguay` (no
100% deducibles del código, o que requieren validación/acción). Generado por la skill
`generar-doc-funcional` junto con `docs/funcionalidades.json` y los `.md` por
funcionalidad en `docs/`.

Categorías: 🐞 bug · ⚠️ validar negocio · 🔧 riesgo técnico · 🔀 coherencia entre
módulos.

## 🐞 Bug

- [l10n_py_base] `_compute_l10n_py_ruc_fields`: con guion en `vat`, el DV ingresado se
  persiste sin validar ni recalcular (inconsistente con create/write/onchange).
- [l10n_py_base] `_onchange_zip_l10n_py`: `limit=1` sin orden + 8.268 barrios con solo
  2.520 zipcodes únicos → autocompletado arbitrario.
- [l10n_py_base] `_onchange_l10n_py_identification_type`: al pasar a un tipo no mapeado
  no limpia `l10n_py_taxpayer_type`/`doc_type`/`doc_number` (valores residuales).
- [l10n_py_account] `_compute_l10n_py_iva` asume impuestos incluidos
  (`base = price_total/1.1`): incorrecto en compañías tax-excluded.
- [l10n_py_account] Línea con impuestos 10% y 5% simultáneos: el bucle pisa `tax_rate`,
  gana el último del recordset → desglose arbitrario.
- [l10n_py_account] `l10n_py_amount_total_words` usa `int(amount_total)`: trunca
  centavos.
- [l10n_py_account] `used_numbers` cuenta borradores (sin filtrar estado) mientras
  `next_number` solo ve posteados → estadísticas inconsistentes.
- [l10n_py_account] onchange setea número 0 al cambiar timbrado; dos borradores con
  mismo timbrado y número 0 chocan con `unique(authorization, number)`.
- [l10n_py_edi_base] `_validate_nre_data` definido 2 veces (`account_move.py` ~1063 y
  ~1160): el segundo pisa al primero.
- [l10n_py_edi_base] `_cron_check_edi_status`: tras `check_status()` hace `pass` — nunca
  actualiza estado.
- [l10n_py_edi_base] El `motive` del wizard de cancelación nunca se transmite
  (`action_cancel_edi` llama `cancel_document(cdc)` sin reason).
- [l10n_py_edi_base] Ambos wizards (send/cancel) no tienen botón/acción que los abra; la
  UI usa métodos directos.
- [l10n_py_edi_sifen] `_sifen_process_response` nunca llamado — código muerto.
- [l10n_py_edi_base] `_build_gCamAE`: `dDesDepVen`/`dDesCiuVen`/`dDesTipCons` con código
  numérico en vez de la descripción del catálogo SET → probable rechazo en AFE.
- [l10n_py_edi_base] `dDesTiDE` de AFE (4) y NRE (7) se emite como "FACTURA
  ELECTRÓNICA".
- [l10n_py_libros] Mensaje con placeholder literal "XXXXX" sin interpolar en
  `action_download_zip`; parámetro `xxxxx` en `_get_file_basename`.
- [l10n_py_libros] Form de línea: campos de comprobante asociado visibles solo para
  110/111, pero la validación los exige también para 203 (Ingresos) y 201 (Egresos) → no
  corregibles desde UI, bloquea confirmación.
- [l10n_py_maquila_ops] Estado `expired` de la admisión inalcanzable (sin transición ni
  cron).
- [l10n_py_maquila_ops] FP "Exportacion Exenta" aplicada a ventas domésticas (onchange
  `sale.order`).
- [l10n_py_maquila_ops] FP de OC no se revierte al quitar el programa.

## ⚠️ Validar negocio

- [l10n_py_base] `_default_country_id` usa `env.company` (compañía del usuario activo),
  no la compañía del contacto → dependiente de contexto en multi-compañía.
- [l10n_py_base] Prefijo de código de ciudad (00–17) sigue `code` del departamento y no
  `l10n_py_code` (1–18): ASUNCIÓN=`l10n_py_code 1` con ciudades "00xx". Verificar contra
  codificación SET oficial.
- [l10n_py_base] Huecos de códigos de ciudad (1501, 1601, 1603, 1703): ¿reservados por
  SET o faltantes?
- [l10n_py_base] ACL solo-lectura de barrios vs. help "Crear un nuevo barrio":
  ¿intencional que el usuario no pueda crearlos?
- [l10n_py_account] F023 = 0.0 si no se carga tipo de cambio (incluso en facturas PYG);
  `l10n_py_amount_exonerado` (dSubExo) se calcula pero no se muestra en la vista.
- [l10n_py_account] Estado stored del timbrado se congela sin cron de refresco: ¿debe
  `to_expire` recalcularse diariamente?
- [l10n_py_edi_base] NCE/NDE: `motivoEmision` no capturable → default 1 también para NDE
  (motivo no aplica).
- [l10n_py_edi_base] Inutilización: `tipoDocumento` fijado a 1 en base; sifen solo mapea
  {1,4,5,6}.
- [l10n_py_edi_base] Transporte: solo modalidad/tipo/flete/incoterm llegan al rDE;
  transportista, vehículos, entregas, fechas, manifiesto y salida se descartan.
- [l10n_py_edi_base] Documentos asociados: solo CDC y `dNumTim` se mapean al XML.
- [l10n_py_edi_base] Umbral nómina Gs 7.000.000 solo si moneda PYG.
- [l10n_py_edi_base] Cancelación con dos relojes: wizard usa `write_date`, action usa
  `invoice_date` 00:00.
- [l10n_py_libros] Dirección NC/ND `padrao` (etiquetada "RG 12/24"): NC propia (110,
  own) → Compras, NC terceros → Ventas (inverso para ND). El porqué regulatorio de esa
  inversión no está documentado.
- [l10n_py_libros] Exclusión de Ventas con `l10n_py_edi_status == "accepted"`: validar
  si "accepted" es el único estado SIFEN que Marangatu ya tiene registrado.
- [l10n_py_libros] Moneda extranjera: se exporta convertido a PYG (tipo de cambio del
  comprobante) sin importe en moneda original.
- [l10n_py_maquila_report] Art. 18 mide FOB en vez de "volumen exportado" (el docstring
  lo declara abierto); "último año" = año calendario anterior.
- [l10n_py_maquila_mrp] `temporary_admission` cuenta como `imported_cost` en el VAN
  (rama `else`); renovación del beneficio Art. 13 no implementada.

## 🔧 Riesgo técnico

- [l10n_py_base] `_calculate_check_digit`/`_inverse_l10n_py_ruc`/backcompat en `create`:
  input no numérico → `InvalidFormat` de stdnum sin capturar → traceback.
- [l10n_py_base] Datos geográficos sin `noupdate="1"` → cada upgrade reescribe ~8,5k
  registros.
- [l10n_py_base] Sin `.po` (solo `.pot`), UI en inglés, comentario en portugués en
  `_onchange_zip_l10n_py`.
- [l10n_py_account] SQL crudo `MAX()+1` en `action_post` sin lock → carrera de
  numeración entre usuarios concurrentes (la ataja el unique con error duro).
- [l10n_py_account] Afectación "4" (Gravado parcial) sin lógica de cálculo; secuencia
  `seq_account_authorization` definida pero no consumida.
- [l10n_py_edi_sifen] Manifest declara `"sifen"` pero el import real es `pysifen`.
- [l10n_py_edi_sifen] CSC guardado en `Char` plano (secreto en claro).
- [l10n_py_edi_sifen] Uso de privados de pysifen (`_sign_xml`, `_get_cert_files`).
- [l10n_py_edi_base] `l10n_py_certificate_expiry` nunca calculado; `l10n_py_unit_code`
  nunca usado (77 hardcodeado); estados `processing`/`sent` (inutilización) nunca
  asignados; mixin de logging y catálogo de tipos sin consumidor; `contingency_motive`
  no transmitido; preview XML sin firmar queda en `l10n_py_edi_xml`.
- [l10n_py_libros] `ZERO_BREAKDOWN_CODES = {101,104,105,112}` duplicado en
  `l10n_py_libro.py` (generación) y `l10n_py_libro_line.py` (validación).
- [l10n_py_libros] Mensajes mezclando portugués/español sin `.po`; comentarios de código
  en portugués.
- [l10n_py_libros] `f_no_imputa` se genera (`"N"`), se muestra y se exporta, pero
  ninguna validación lo controla.
- [l10n_py_libros] Unicidad 956 frágil: con `month = False` (NULL) el `unique` SQL no
  protege contra duplicados (Postgres trata NULL como distintos).
- [l10n_py_libros] Redondeo: residuo >3 Gs entre total y suma de buckets no se absorbe →
  línea en `erro` (probable con centavos o moneda extranjera).
- [l10n_py_libros] `_get_codigo_tabla4`/`_get_codigo` (Tabla 3) usan
  `search(..., limit=1)`; los `unique` no impiden duplicados `active=False`.
- [l10n_py_libros] Mapas con `noupdate="1"`: correcciones de Tabla 3/4 no se aplican al
  actualizar; requieren script de migración.
- [l10n_py_libros] Nombre de archivo usa `company_id.l10n_py_ruc or ""`: empresa sin RUC
  → archivo `_REG_...`.
- [l10n_py_libros] Hardcodes: códigos SIFEN 5/6 y Tabla 4 110/111 fijos, fecha mínima
  DNIT 01/01/2021 fija, límite 5.000 líneas fijo.
- [l10n_py_libros] Compañía con los tres flags de obligación en `False` → todas las
  líneas en `erro` (sin guarda de consistencia).
- [l10n_py_maquila_mrp] VAN: wizard en USD sin conversión vs reporte en moneda compañía;
  error divergente (wizard `UserError` vs reporte `van_total = 0` en silencio).
- [l10n_py_maquila_mrp] VAN sobre `stock.move.value` con períodos no alineados.
- [l10n_py_maquila_ops] `date_extended` vs `date_deadline` como doble vencimiento.
- [l10n_py_maquila_report] Payload SIMEX es stub no oficial.

## 🔀 Coherencia entre módulos

- [l10n_py_base] `_formatting_address_fields` agrega el barrio, pero el `address_format`
  de PY no lo usa → el barrio nunca sale en la dirección formateada.
- [l10n_py_base] `check_vat_py`/`format_vat_py` son hooks de `base_vat`, que no está en
  `depends` directos (llega transitivo vía `l10n_latam_base`).
- [l10n_py vs l10n_py_account] El CSV `l10n_py/data/template/account.tax-py.csv` usa la
  columna `l10n_py_iva_affectation`, campo definido recién en
  `l10n_py_account/models/account_tax.py`; `l10n_py` no depende de `l10n_py_account`.
- [l10n_py_edi_base vs l10n_py_edi_sifen] El cron de base filtra `l10n_py_edi_batch_id`
  y pasa el lote a `check_status()`, pero SIFEN responde síncrono (Aprobado/Rechazado),
  nunca escribe `loteId`, y `_sifen_check_status` espera un CDC (`consultar_de`) → la
  verificación de estado del cron jamás opera para SIFEN; un doc colgado en `sent` no se
  recupera.
- [l10n_py_libros] Acoplamiento directo y disperso a campos SIFEN de
  `l10n_py_account`/`l10n_py_edi_base` (subtotales por tasa, exonerado, tipo de cambio,
  CDC, estado EDI, autorización).
- [l10n_py_maquila_base vs l10n_py_maquila_ops] Default 10.0 del cupo interno solo en
  ops (`or 10.0` en `sale_order.py`); el campo no tiene default en base.
