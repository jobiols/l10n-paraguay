# FUNCIONAL — Contabilidad

## 0 · Módulos que componen

- l10n_py
- l10n_py_account

## 1 · Resumen

Localización contable de Paraguay para Odoo 19.0: `l10n_py` aporta el plan de cuentas
paraguayo (Resolución General N° 49/14) vía chart template, y `l10n_py_account` agrega
los timbrados/autorizaciones de la SET, la numeración de facturas por faja, el desglose
de IVA con códigos SIFEN y los tipos de documento electrónico LATAM. Orientado a
empresas paraguayas que facturan con timbrado y necesitan los importes del DE SIFEN en
el asiento contable.

## 2 · Reglas de negocio

### Plan de cuentas

- [l10n_py] El plan de cuentas "Plan de Cuentas - Paraguay (Resolución General N°
  49/14)" se define como chart template `py` con `code_digits = 6` y 222 cuentas en
  `data/template/account.account-py.csv`, agrupadas en ACTIVO / ACTIVO CORRIENTE, etc.
  (`account.group-py.csv`).
- [l10n_py] El plan NO se carga en el `data` del manifest (`"data": []`): los CSV viven
  bajo `data/template/*.csv` y se cargan bajo demanda con la arquitectura de chart
  template de Odoo 17+ (`account.chart.template.try_loading`). Si la empresa no
  selecciona el plan PY, no existen cuentas paraguayas.
- [l10n_py] Al instalar el plan en una compañía, se configuran cuentas por defecto:
  income/expense, prefijos de banco (`1.01.01.04`), caja (`1.01.01.02`) y transferencia
  (`1.01.01.03`), POS receivable (`account_py_301`), diferencias de cambio (ingreso
  `account_py_805_income`, gasto `account_py_1304_expense`), diferencia de caja, cuenta
  puente de diario (`account_py_103`), e impuestos por defecto de venta y compra
  (`py_tax_vat_10_ventas` / `py_tax_vat_10_compras`).
- [l10n_py_account] El `post_init_hook` instala el plan PY en `base.main_company`
  únicamente cuando el módulo se instala con datos de demostración
  (`ir.module.module.demo`); en instalación real lo elige el usuario.
- [l10n_py] El archivo `data/Plano_de_Contas_Classificado.csv` (303 filas, columnas
  `gitgCodigo;Nome;Tipo`) está en `oca_data_manual`: es un plano clasificado de carga
  manual, fuera de la instalación estándar.

### Posiciones fiscales y exportación

- [l10n_py] `account.fiscal.position` gana el campo booleano `l10n_py_is_export` para
  marcar la posición fiscal de ventas de exportación (IVA exonerado, Art. 100 Ley
  6380/2019) e identificarla sin depender del nombre traducible.
- [l10n_py] El CSV `account.fiscal.position-py.csv` define 9 posiciones de compra y 2 de
  venta; solo `py_fiscal_position_ventas_exportacion` tiene `l10n_py_is_export = 1` y
  queda sin `country_id` (aplica a todo socio extranjero).
- [l10n_py_account] Si la compañía es PY, la posición de exportación NUNCA aplica a un
  socio paraguayo (validación extra en `_get_fpos_validation_functions`).
- [l10n_py_account] En Odoo 19 (sin funciones de ranking), para un socio extranjero las
  posiciones marcadas como exportación se prueban primero, antes que cualquier posición
  auto-aplicable sin país (`_get_first_matching_fpos`).

### Timbrados (autorizaciones SET)

- [l10n_py_account] El timbrado (`account.authorization`) exige: número de 8 dígitos
  numéricos, establecimiento y punto de expedición de 3 dígitos, serie de exactamente 2
  letras mayúsculas (AA–ZZ, default `AA`), rango de numeración con
  `invoice_number_from > 0`, `invoice_number_to > invoice_number_from` y
  `invoice_number_to <= 9999999`, y `date_to >= date_from`.
- [l10n_py_account] La combinación (timbrado, establecimiento, punto de expedición,
  serie, tipo de documento, compañía) debe ser única (`_unique_timbrado`).
- [l10n_py_account] El estado del timbrado se computa contra la fecha actual del
  servidor: `expired` si `date_to < hoy`, `to_expire` si vence en ≤ 30 días, `valid` en
  caso contrario; sin fechas se asume `valid`.
- [l10n_py_account] Un timbrado inactivo (`active=False`) o fuera de su ventana de
  fechas bloquea su uso (`check_validity`); un número fuera del rango autorizado o ya
  usado en otra factura bloquea la validación (`check_number_available`).
- [l10n_py_account] El diario valida que su establecimiento y punto de expedición
  coincidan con los del timbrado asignado; el dominio del campo timbrado del diario solo
  ofrece timbrados activos de la misma compañía (sin filtrar por vencimiento).
- [l10n_py_account] El dominio del campo timbrado de la factura lo filtra por compañía,
  activo, no vencido y por el mismo tipo de documento LATAM de la factura (una NC usa un
  timbrado de NC, no el de la factura original).

### Numeración de facturas

- [l10n_py_account] Al confirmar (`action_post`) una `out_invoice`/`out_refund` de
  compañía PY con diario `l10n_latam_use_documents` y tipo de documento, es obligatorio
  un timbrado; sin timbrado se lanza `UserError` (excepción: reversiones sin timbrado,
  que lo toman automáticamente solo si existe EXACTAMENTE una faja vigente del tipo de
  documento; si hay varias, sigue siendo elección humana).
- [l10n_py_account] El número de factura se asigna automáticamente como
  `MAX(l10n_py_invoice_number) + 1` dentro del timbrado (SQL directo); si no hay números
  usados, arranca en `invoice_number_from`; si supera `invoice_number_to` se lanza "faja
  agotada".
- [l10n_py_account] El número de factura es único por timbrado
  (`_l10n_py_invoice_unique`), no se copia al reversar (`copy=False` en timbrado y
  número) y al cambiar el timbrado en pantalla el número se resetea a 0 (se asigna
  recién en `action_post`).
- [l10n_py_account] El número completo se arma como `establecimiento-punto-0000001` (7
  dígitos con relleno de ceros), p. ej. `001-001-0000001`, computado y almacenado en
  `l10n_py_full_invoice_number`.

### IVA y desglose SIFEN

- [l10n_py_account] `account.tax` gana la selección `l10n_py_iva_affectation`
  (iAfecIVA): `1` Gravado IVA, `2` Exonerado (Art. 100 Ley 6380/2019), `3` Exento, `4`
  Gravado parcial — sin default explícito para que el fallback de retrocompatibilidad
  (`amount == 0` → Exento) dispare en impuestos preexistentes; los impuestos del chart
  template traen el valor por CSV.
- [l10n_py_account] El desglose se calcula por línea con la fórmula SIFEN
  `base = price_total / (1 + tasa/100)` e `iva = price_total − base`: líneas con
  impuesto de 10% alimentan F005/F016/F019; 5% alimentan F004/F015/F018; impuestos de
  amount 0 van a Exento (F003) o Exonerado (dSubExo) según la afectación del impuesto 0%
  (sin impuesto 0% en la línea, se asume Exento `"3"`).
- [l10n_py_account] Totales consolidados: F014 = IVA 10% + IVA 5%, F020 = base 10% +
  base 5%, F008 = exento + exonerado + gravado 5% + gravado 10%.
- [l10n_py_account] La migración `19.0.1.1.0/post-migrate.py` corrige datos existentes:
  impuestos con afectación `1` (Gravado) y `amount = 0` pasan a `3` (Exento); no
  distingue Exento de Exonerado (un consultor debe reclasificar manualmente).

### Documentos fiscales LATAM

- [l10n_py_account] Se definen los tipos de documento LATAM de Paraguay: Factura (código
  1, prefijo FE), Autofactura (4, AF), Nota de Crédito (5, NC,
  `internal_type credit_note`), Nota de Débito (6, ND, `debit_note`) y Nota de Remisión
  (7, NR, `invoice`).
- [l10n_py_account] Para compañías PY, `res.company._localization_use_documents()`
  devuelve `True` (activa el uso de document types en diarios y facturas).
- [l10n_py_account] Durante la instalación de módulos (registry no listo), la validación
  LATAM de documentos en `account.move` se omite para que las facturas demo del core se
  posteen sin número de documento.

### Tipo de cambio y totales en letras

- [l10n_py_account] El total en guaraníes (F023) =
  `amount_total × l10n_py_exchange_rate` cuando hay tipo de cambio cargado y es mayor a
  0; sin tipo de cambio el campo queda en 0.0.
- [l10n_py_account] El total en letras se genera con `num2words` en español usando la
  parte entera del `amount_total` y un mapa de monedas: PYG → guaraníes, USD → dólares
  americanos, BRL → reales, EUR → euros, ARS → pesos argentinos (otras monedas usan
  `currency_unit_label` o "guaraníes").
- [l10n_py_account] Los impuestos del chart template: IVA 10% ventas/compras, IVA 5%
  ventas/compras, Exento ventas/compras (afectación 3) y Exonerado ventas (afectación
  2), con cuentas de IVA por pagar `account_py_220102` y por cobrar `account_py_30503`
  (grupos `tax_group_iva_10` / `tax_group_iva_5` en `account.tax.group-py.csv`).

## 3 · Funcionalidades / flujos

```mermaid
flowchart LR
    A[Instalación: l10n_py y l10n_py_account] --> B{Instalación con datos demo}
    B -- sí --> C[post_init_hook: try_loading del plan PY en base.main_company + facturas demo]
    B -- no --> D[Usuario selecciona el plan PY al configurar Contabilidad]
    C --> E[Configuración: timbrados SET + diarios con establecimiento y punto]
    D --> E
    E --> F[Factura de venta: tipo de documento LATAM + timbrado]
    F --> G[action_post: valida vigencia y rango, asigna número MAX + 1 por faja]
    G --> H[Cálculo SIFEN: desglose IVA 10/5, exento/exonerado, F023, total en letras]
```

### Crones

| Cron      | Módulo | Código | Frecuencia | Estado |
| --------- | ------ | ------ | ---------- | ------ |
| No aplica | —      | —      | —          | —      |

> Verificado: ningún `ir.cron` en los manifests, `data/` ni vistas de `l10n_py` y
> `l10n_py_account`. Consecuencia relevante: el estado `to_expire`/`expired` de los
> timbrados es un campo stored que solo se recalcula al escribir el registro (ver notas
> técnicas).

### Wizards / controllers / botones

- [l10n_py_account] Botón "Verificar Validez" en el formulario de
  `account.authorization` → método `check_validity()` (valida activo y ventana de
  fechas).
- [l10n_py_account] Botón "Confirmar" de `account.move` (`action_post`) → asigna
  numeración del timbrado, valida vigencia/rango/duplicados y dispara el cálculo del
  desglose SIFEN.
- [l10n_py] Sin wizards, controllers ni botones propios (solo datos de chart template).
- [l10n_py_account] Sin wizards ni controllers propios.

## 4 · Modelos principales

| Modelo                    | Módulo          | Tipo (nuevo/heredado)    | Qué representa                                                                                                                                |
| ------------------------- | --------------- | ------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------- |
| `account.chart.template`  | l10n_py         | heredado (AbstractModel) | Datos del plan de cuentas PY (template `py`): nombre, 6 dígitos de código, cuentas e impuestos por defecto de la compañía                     |
| `account.fiscal.position` | l10n_py         | heredado                 | Posición fiscal; agrega la marca booleana `l10n_py_is_export` para exportación                                                                |
| `account.authorization`   | l10n_py_account | nuevo                    | Timbrado/autorización de la SET: faja de numeración, fechas de vigencia, establecimiento/punto/serie, tipo de documento y estadísticas de uso |
| `account.fiscal.position` | l10n_py_account | heredado                 | Reglas de aplicación de posiciones fiscales PY (exportación nunca a socio PY; prioridad a exportación para socio extranjero)                  |
| `account.journal`         | l10n_py_account | heredado                 | Diario contable; agrega establecimiento, punto de expedición y timbrado asignado con validaciones                                             |
| `account.move`            | l10n_py_account | heredado                 | Factura/asiento: timbrado y número por faja, número completo, desglose IVA SIFEN (F003–F023, dSubExo), tipo de cambio a PYG y total en letras |
| `account.tax`             | l10n_py_account | heredado                 | Impuesto; agrega la afectación IVA SIFEN (iAfecIVA: Gravado/Exonerado/Exento/Gravado parcial)                                                 |
| `res.company`             | l10n_py_account | heredado                 | Compañía; activa el uso de document types LATAM cuando el país fiscal es PY                                                                   |

## 5 · Configuración

| Parámetro                                                 | Módulo                    | Uso / default                                                                                                                                                                                                |
| --------------------------------------------------------- | ------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `ir.config_parameter` / `res.config.settings`             | l10n_py / l10n_py_account | No aplica: ningún archivo de ambos módulos lee ni escribe parámetros de sistema ni define settings (verificado archivo por archivo)                                                                          |
| `account.authorization.establishment`                     | l10n_py_account           | Código de establecimiento; default `001`, 3 dígitos                                                                                                                                                          |
| `account.authorization.expedition_point`                  | l10n_py_account           | Punto de expedición; default `001`, 3 dígitos                                                                                                                                                                |
| `account.authorization.series`                            | l10n_py_account           | Serie de la faja; default `AA`, 2 letras mayúsculas                                                                                                                                                          |
| `account.authorization.active`                            | l10n_py_account           | Habilita/deshabilita el timbrado; default `True`                                                                                                                                                             |
| `account.journal.l10n_py_establishment` / `l10n_py_point` | l10n_py_account           | Identificación EDI del diario; default `001` cada uno                                                                                                                                                        |
| `account.tax.l10n_py_iva_affectation`                     | l10n_py_account           | Afectación IVA SIFEN; sin default en el campo (el valor llega por CSV del chart o por fallback de retrocompatibilidad)                                                                                       |
| `account.chart.template` (template `py`)                  | l10n_py                   | `code_digits = 6`, país fiscal `base.py`, cuentas por defecto de la compañía (ingresos/gastos, banco/caja/transferencia, POS, diferencias de cambio y caja, puente) e impuestos por defecto 10% venta/compra |

## 6 · Integraciones

- [l10n_py] **`account`** → dependencia directa; usa la infraestructura de chart
  templates (`odoo.addons.account.models.chart_template`, decorador `@template`) y
  hereda `account.fiscal.position`.
- [l10n_py_account] **`account`** → dependencia directa; hereda `account.journal`,
  `account.move`, `account.tax` y `res.company`; su vista agrega la pestaña "Información
  Fiscal Paraguay" al formulario de factura.
- [l10n_py_account] **`l10n_py`** → dependencia directa; carga el plan de cuentas PY
  (`try_loading("py", company)` en demo) y consume el campo `l10n_py_is_export` de la
  posición fiscal definido por l10n_py.
- [l10n_py_account] **`l10n_py_base`** → dependencia directa; aporta datos de
  país/geografía y RUC de socios (sin uso directo en el código de este módulo; garantiza
  la base de la localización).
- [l10n_py_account] **`l10n_latam_invoice_document`** → dependencia directa; usa
  `l10n_latam.document.type` (define 5 tipos PY), `l10n_latam_use_documents` en diarios
  y hace override de `_check_l10n_latam_documents` para la instalación.
- [l10n_py_account] **`num2words`** (dependencia python externa declarada) → conversión
  del total a letras en español.
- [l10n_py_account] **`l10n_py_edi_base`** → acoplamiento implícito (NO está en
  `depends`): el comentario de `account_tax.py` y la docstring de la migración
  referencian `AccountMove._l10n_py_infer_affectation` (fallback runtime
  `amount 0 → Exento`) que vive en ese módulo, y los códigos SIFEN (F003–F023, dSubExo)
  alimentan el DE. Si `l10n_py_edi_base` no está instalado, el fallback de afectación no
  existe en este módulo.
- [l10n_py_account] Secuencia `ir.sequence` `seq_account_authorization` (código
  `account.authorization`, prefijo `AUTH-`, padding 5): definida en
  `data/account_authorization_sequence.xml` pero no consumida por ningún código de estos
  dos módulos.

## 7 · Notas técnicas / gotchas

- [l10n_py] `"data": []` en el manifest es intencional: el plan vive en
  `data/template/*.csv` cargados on demand; `data/Plano_de_Contas_Classificado.csv`
  queda en `oca_data_manual` (carga manual, encabezados en portugués/mezclado
  `gitgCodigo;Nome;Tipo`).
- [l10n_py] El CSV de impuestos del chart (`account.tax-py.csv`) trae la columna
  `l10n_py_iva_affectation`, cuyo campo define `l10n_py_account` (ver alertas de
  coherencia).
- [l10n_py_account] `hooks.py` ejecuta SQL crudo
  (`UPDATE account_move SET posted_before = FALSE ... RETURNING id`) y silencia
  temporalmente el logger de `account.chart.template` para la carga demo; frágil si
  cambia el contenido demo del core (depende del flag `posted_before` de facturas demo
  posteadas).
- [l10n_py_account] `action_post` asigna el número con SQL crudo
  `MAX(l10n_py_invoice_number) + 1` sin lock explícito: dos usuarios confirmando a la
  vez sobre el mismo timbrado pueden calcular el mismo número (carrera); lo ataja el
  constraint unique, pero con error duro en lugar de asignar el siguiente.
- [l10n_py_account] El desglose IVA asume impuestos con precio incluido
  (`base = price_total / 1.1`): en compañías con impuestos excluidos,
  F005/F016/F019/F004/F015/F018 quedan incorrectos (bug probable).
- [l10n_py_account] En una línea con varios impuestos (p. ej. 10% y 5%), el bucle pisa
  `tax_rate` y gana el último impuesto del recordset: desglose arbitrario según el orden
  de los taxes (bug probable).
- [l10n_py_account] El total en letras usa `int(move.amount_total)`: trunca
  centavos/céntimos (bug probable).
- [l10n_py_account] F023 queda en 0.0 si no se carga `l10n_py_exchange_rate`, incluso en
  facturas en PYG (no hay fallback a rate 1).
- [l10n_py_account] `state` del timbrado es `store=True` calculado con `date.today()`:
  sin cron de refresco, un timbrado queda `valid` almacenado aunque la fecha pase (no
  hay crons en el módulo); solo se actualiza al reescribir el registro.
- [l10n_py_account] `_unique_timbrado` incluye `series` nullable: en PostgreSQL dos
  timbrados iguales con `series` vacía no colisionan (NULLs son distintos entre sí).
- [l10n_py_account] `l10n_py_amount_exonerado` (dSubExo) se computa pero NO se muestra
  en la pestaña "Información Fiscal Paraguay" (solo F003–F020 están en la vista).
- [l10n_py_account] Las estadísticas `used_numbers`/`remaining_numbers` cuentan TODAS
  las facturas del timbrado (sin filtrar estado), mientras `next_number` solo ve números
  ya asignados al postear: los borradores se descuentan como usados sin tener número
  (bug probable / ⚠️ validar negocio).
- [l10n_py_account] El onchange resetea `l10n_py_invoice_number = 0` al cambiar el
  timbrado; dos borradores con el mismo timbrado y número 0 pueden chocar contra el
  constraint unique `(authorization, number)` al guardar el segundo (bug probable de
  borde).
- [l10n_py_account] La afectación `4` (Gravado parcial) no tiene lógica en el cálculo
  del desglose: solo se mira `amount` del impuesto, y la afectación solo se usa en
  impuestos de amount 0.
- [l10n_py_account] `check_validity`/`_compute_state` usan `date.today()` (zona horaria
  del servidor, no de la compañía).
- [l10n_py_account] Comentarios y docstrings mezclados en portugués/inglés/español (p.
  ej. "Pular validação de documento LATAM..." en `account_move.py`): deuda de
  mantenimiento.
- [l10n_py_account] Sugerencia de desacoplamiento: el fallback de afectación IVA y la
  semántica SIFEN de los campos F-codes viven implícitamente acoplados a
  `l10n_py_edi_base` sin declararlo; mover `_l10n_py_infer_affectation` a este módulo (o
  a un mixin compartido) o declarar la dependencia.

### Alertas de coherencia

> (funcionalidad con 2 módulos) override del mismo método en módulos distintos,
> \_sql_constraints/\_check conflictivos, ir.config_parameter con distinto default, XML
> id reescrito con valores distintos, crons con estados opuestos.

- [l10n_py vs l10n_py_account] **Columna del chart sobre campo de otro módulo
  (acoplamiento invertido)**: `l10n_py/data/template/account.tax-py.csv` incluye la
  columna `l10n_py_iva_affectation`, cuyo campo define
  `l10n_py_account/models/account_tax.py`, pero `l10n_py` solo depende de `account` (no
  de `l10n_py_account`). Instalar `l10n_py` sin `l10n_py_account` y cargar el plan puede
  fallar o ignorar la columna según el comportamiento del loader de chart template.
- [l10n_py vs l10n_py_account] Ambos módulos heredan `account.fiscal.position`
  (`l10n_py/models/account_fiscal_position.py` define el campo `l10n_py_is_export`;
  `l10n_py_account/models/account_fiscal_position.py` define las reglas de aplicación).
  Complementario y coherente, sin contradicción.
- [l10n_py vs l10n_py_account] Sin `ir.config_parameter` en ninguno de los dos módulos
  (sin defaults contradictorios).
- [l10n_py vs l10n_py_account] Sin crons en ninguno de los dos módulos (sin estados
  opuestos).
- [l10n_py vs l10n_py_account] Sin XML id reescrito entre módulos: `l10n_py` no define
  XML; los ids de `l10n_py_account` (`dc_py_*`, `seq_account_authorization`, vistas) son
  propios y no colisionan.
- [l10n_py vs l10n_py_account] Sin `_sql_constraints`/\_check conflictivos entre
  módulos: `l10n_py` no define constraints; los constraints de `l10n_py_account` son
  exclusivos de sus modelos heredados/nuevos.
