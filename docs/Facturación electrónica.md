# FUNCIONAL — Facturación electrónica

## 0 · Módulos que componen

- l10n_py_edi_base
- l10n_py_edi_sifen

## 1 · Resumen

Facturación electrónica (E-Factura) para contribuyentes paraguayos: convierte facturas
de venta de Odoo en Documentos Electrónicos (DE) SIFEN v150 y los transmite directamente
a la SET (SOAP + mTLS), gestionando CDC, QR, KuDE, cancelación, inutilización de números
y logs de operación. El módulo base aporta modelos, validaciones y flujo genérico con
conectores intercambiables; `l10n_py_edi_sifen` implementa el conector de transmisión
directa al SIFEN vía `pysifen`.

## 2 · Reglas de negocio

### Ciclo de vida y estados del documento

- [l10n_py_edi_base] Solo facturas de venta (`out_invoice`) y notas de crédito
  (`out_refund`) entran al flujo EDI: al confirmar, `action_post()` pasa
  `l10n_py_edi_status` de `draft` a `to_send` (`account_move.py`, override de
  `action_post`). La pestaña "Facturación Electrónica" es invisible para otros
  `move_type`.
- [l10n_py_edi_base] Estados posibles:
  `draft → to_send → sent → accepted | rejected | cancelled | error`. `sent` se setea
  **antes** de transmitir (`action_send_edi`); `accepted` solo cuando el proveedor
  responde éxito; `rejected` si responde `success=False`; `error` ante excepción.
- [l10n_py_edi_base] El cron **solo autoenvía** documentos en contingencia
  (`l10n_py_emission_type == "2"` en `to_send`); los de emisión normal requieren el
  botón manual "Enviar a EDI".
- [l10n_py_edi_base] Plazo de transmisión: `l10n_py_transmission_deadline` = 72 horas
  desde el inicio del día de emisión (`_compute_transmission_deadline`). Se usa para
  **ordenar** la cola del cron, no para bloquear envíos.
- [l10n_py_edi_base] Reintento manual permitido solo desde estados `error` o `rejected`
  (`action_retry_edi`).

### Validaciones previas al envío (`_validate_edi_data`)

- [l10n_py_edi_base] Empresa: RUC (`company.l10n_py_ruc`) obligatorio.
- [l10n_py_edi_base] Receptor: si es contribuyente (`l10n_py_taxpayer_type == "1"`) debe
  tener RUC; si es no contribuyente (`"2"`) debe tener número de documento de identidad.
  Dirección (`partner.street`) obligatoria siempre.
- [l10n_py_edi_base] Diario: timbrado (`journal_id.l10n_py_authorization_id`)
  obligatorio y no vencido (`l10n_py_authorization_validity >= hoy`).
- [l10n_py_edi_base] Productos: cada línea de factura debe tener código NCM
  (`l10n_py_ncm_code`). Líneas sin impuesto se rechazan en `_prepare_invoice_lines`
  (cada ítem debe declarar afectación de IVA).
- [l10n_py_edi_base] Bloqueo explícito de afectación IVA "Gravado parcial" (iAfecIVA=4):
  no existe cálculo real de `dPropIVA`, se falla alto en vez de emitir un dato fiscal
  incorrecto.
- [l10n_py_edi_base] Nómina (innominada): facturas en PYG con
  `amount_total > Gs. 7.000.000` no pueden ser innominadas — el receptor no
  contribuyente debe tener documento de identidad. Solo se evalúa si la moneda es PYG.

### Requisitos por tipo de DTE (`_validate_edi_document_type`)

- [l10n_py_edi_base] AFE (código 4): exactamente 1 documento asociado, que debe ser
  constancia electrónica (`association_type == "3"`); además tipo/número/control de
  constancia, doc + nombre + dirección del vendedor obligatorios.
- [l10n_py_edi_base] NCE (5) y NDE (6): exactamente 1 documento asociado.
- [l10n_py_edi_base] NRE (7): motivo (`l10n_py_nre_motive`) obligatorio; motivo "1"
  (traslado por venta) sin documento asociado requiere fecha estimada de facturación; la
  fecha estimada no puede exceder el mes siguiente al de emisión; motivo "5" (entre
  locales) exige RUC receptor == RUC emisor.
- [l10n_py_edi_base] Exportación (posición fiscal `l10n_py_is_export` o receptor con
  país ≠ PY): si la moneda no es PYG, tipo de cambio > 0 obligatorio; dirección del
  receptor obligatoria.
- [l10n_py_edi_base] Tipo de transacción auto-detectado en onchange de líneas: solo
  mercadería → 1, solo servicios → 2, mixto → 3.

### Documento asociado (Grupo H)

- [l10n_py_edi_base] Electrónico (tipo 1): CDC obligatorio, exactamente 44 dígitos
  numéricos.
- [l10n_py_edi_base] Impreso (tipo 2): obligatorios timbrado, establecimiento, punto de
  expedición, número, tipo de documento y fecha; prohibidos para tipos 1 y 3 (excepto
  `doc_date` que el constraint no revisa).
- [l10n_py_edi_base] Constancia electrónica (tipo 3): tipo y número obligatorios;
  prohibidos CDC y campos de impreso.

### CDC y QR

- [l10n_py_edi_base] El CDC es de 44 dígitos (iTiDE + RUC emisor + DV +
  establecimiento + punto + número + tipo contribuyente + fecha AAAAMMDD + tipo
  emisión + código de seguridad de 9 dígitos + DV módulo 11 base 11). El código de
  seguridad se genera una sola vez por factura y se comparte entre CDC y XML
  (`gOpeDE/dCodSeg`), requisito del SET.
- [l10n_py_edi_base] El QR (dCarQR) requiere CSC + IdCSC (secretos SET, distintos por
  ambiente) y `DigestValue` de la firma; `cHashQR = SHA-256(querystring + CSC)` con
  concatenación cruda sin URL-encode. URLs: `ekuatia.set.gov.py/consultas-test/qr`
  (test) y `/consultas/qr` (producción).
- [l10n_py_edi_sifen] La previsualización de QR firma localmente sin transmitir y
  devuelve `{cdc, qr}`.

### Transmisión SIFEN

- [l10n_py_edi_sifen] Flujo real de transmisión: construir rDE → serializar con
  namespace SIFEN por defecto (sin prefijo `ns0:`) → quitar `Signature` placeholder y
  `gCamFuFD` → firmar el DE → construir dCarQR desde el XML firmado → inyectar
  `gCamFuFD/dCarQR` después de la firma → POST SOAP 1.2 + mTLS al endpoint `recep_de`
  con `timeout=90`. La aceptación exige `dEstRes == "Aprobado"`; los rechazos se extraen
  de `gResProc` (código + mensaje).
- [l10n_py_edi_sifen] Ambiente (`test`/`prod`) lo define el conector; test es el
  default. Certificado PKCS12 + contraseña se toman de la empresa; sin certificado se
  lanza `UserError`.
- [l10n_py_edi_sifen] El motivo de cancelación y el de inutilización viajan como eventos
  SIFEN (`TrGeVeCan` / `TrGeVeInu`) con firma de evento v150.
- [l10n_py_edi_sifen] Inutilización: el tipo de documento del evento se resuelve con el
  mapa `{1,4,5,6} → TiTiDeev`; cualquier otro código cae a `VALUE_1` (FE).

### Cancelación

- [l10n_py_edi_base] Cancelar requiere CDC previo. Plazos: FE (1) y AFE (4) = 48 horas;
  NCE (5), NDE (6), NRE (7) y resto = 168 horas desde la emisión
  (`_validate_cancel_deadline`, calculado desde `invoice_date` a las 00:00).
- [l10n_py_edi_base] El wizard de cancelación (`l10n_py.edi.cancel.wizard`) verifica
  adicionalmente con `write_date` como proxy de la fecha de aceptación, contra los
  mismos límites (`CANCEL_LIMITS`), y exige motivo — pero el motivo no se transmite (ver
  gotchas).
- [l10n_py_edi_sifen] Sin motivo recibido, el evento de cancelación usa el default
  "Cancelación solicitada por el emisor".

### Inutilización de números

- [l10n_py_edi_base] Rango > 0, `number_to >= number_from`, máximo 1000 números, dentro
  del rango del timbrado y sin números ya usados en facturas `posted` del mismo
  timbrado.
- [l10n_py_edi_base] Solo se envía desde estado `draft`; el payload fija
  `tipoDocumento: 1` (FE) sin importar el tipo de documento del timbrado; el
  establecimiento/punto caen a `"001"` si no están en el timbrado.

### KuDE y representación impresa

- [l10n_py_edi_base] Al aceptarse el DE se genera automáticamente el KuDE (PDF vía
  `pykude`); si falla, solo se loguea warning y la factura queda aceptada sin PDF.
- [l10n_py_edi_base] Existe además un reporte QWeb "KUDE (Representación Impresa)"
  (qweb-pdf) sobre `account.move` que imprime emisor, QR, timbrado, receptor, ítems,
  totales F003–F023 y CDC.

### Logs EDI

- [l10n_py_edi_base] `l10n_py.edi.log.log_operation()` registra operación, proveedor,
  request/response (JSON truncado a 10.000 caracteres), tiempo en ms, éxito/error.
  `error` se computa: con `status_code` presente, `status_code >= 400`; si no,
  `not success`.

## 3 · Funcionalidades / flujos

```mermaid
flowchart LR
  A[Confirmar factura out_invoice / out_refund] -->|action_post| B[to_send]
  B -->|contingencia tipo 2| C[Cron: _cron_check_edi_status]
  B -->|botón Enviar a EDI| D[action_send_edi]
  C --> D
  D --> E[_validate_edi_data + _validate_edi_document_type]
  E -->|errores| X[UserError / bloqueado]
  E --> F[_prepare_edi_document_data JSON]
  F --> G[connector.send_document]
  G -->|provider sifen| H[_sifen_build_rde → serializar → firmar → inyectar dCarQR → SOAP mTLS recep_de]
  H --> I{respuesta dEstRes}
  I -->|Aprobado| J[accepted: CDC + QR + XML firmado + KuDE auto]
  I -->|Rechazado| K[rejected con mensaje SET]
  H -->|excepción| L[error → botón Reintentar]
  J -->|action_cancel_edi + plazo vigente| M[evento TrGeVeCan → cancelled]
  N[Inutilización draft] -->|action_send| O[inutilize_range → evento TrGeVeInu]
  O -->|Aprobado| P[accepted]
  O -->|Rechazado/error| Q[rejected]
  B -.->|Cron también consulta sent/processing con lote| R[check_status → hoy no actualiza nada]
```

### Crones

| Cron                 | Módulo           | Código                                                | Frecuencia | Estado                 |
| -------------------- | ---------------- | ----------------------------------------------------- | ---------- | ---------------------- |
| Verificar Estado EDI | l10n_py_edi_base | `model._cron_check_edi_status()` sobre `account.move` | 1 hora     | Activo (`active=True`) |

Comportamiento real del cron (`account_move.py:_cron_check_edi_status`): 1) reenvía docs
`to_send` con emisión contingencia ordenados por plazo de transmisión; 2) consulta
estado de docs en `sent`/`processing` con `l10n_py_edi_batch_id` seteado, pero el bloque
`if response.get("success")` solo contiene `pass` — no actualiza ningún estado.

### Wizards / controllers / botones

- [l10n_py_edi_base] **Wizard** `account.move.send.edi.wizard` (Enviar factura a EDI):
  llama `action_send_edi()` y notifica éxito. Está definido (modelo, vista y ACL) pero
  **ningún botón/acción lo abre** — la UI usa el botón directo del header de la factura.
- [l10n_py_edi_base] **Wizard** `l10n_py.edi.cancel.wizard` (Cancelar documento EDI):
  captura motivo, verifica CDC y plazo (con `write_date` como proxy de aceptación) y
  llama `action_cancel_edi()`. También huérfano: ningún botón lo invoca (el header usa
  `action_cancel_edi` directo) y su `motive` no se transmite.
- [l10n_py_edi_base] **Botones header de factura**: Preview XML, Preview KuDE,
  Previsualizar QR, Enviar a EDI (highlight), Reintentar (visible en
  `error`/`rejected`), Cancelar EDI (visible con CDC), Descargar XML, Descargar KUDE.
- [l10n_py_edi_base] **Botón** "Enviar al SIFEN" en `l10n_py.number.inutilization` (solo
  en `draft`).
- [l10n_py_edi_sifen] **Botón** "Probar Conexión" en el conector: consulta el RUC de la
  empresa (`consultar_ruc`) y muestra notificación de éxito o `UserError`.
- Controllers: no hay controllers en ninguno de los dos módulos.

## 4 · Modelos principales

| Modelo                                   | Módulo            | Tipo (nuevo/heredado) | Qué representa                                                                                    |
| ---------------------------------------- | ----------------- | --------------------- | ------------------------------------------------------------------------------------------------- |
| account.move                             | l10n_py_edi_base  | Heredado              | Factura con datos y estado EDI (CDC, QR, XML, KuDE, plazos, contingencia, NRE/AFE/exportación)    |
| l10n_py.edi.connector                    | l10n_py_edi_base  | Nuevo                 | Conector EDI genérico por empresa (1 por empresa) con interfaz de proveedor                       |
| l10n_py.edi.connector                    | l10n_py_edi_sifen | Heredado              | Agrega proveedor "sifen", CSC/IdCSC e implementa envío/consulta/cancelación/inutilización/preview |
| l10n_py.edi.log                          | l10n_py_edi_base  | Nuevo                 | Log de operaciones EDI (request/response, tiempos, errores, reintento)                            |
| l10n_py.edi.document.type                | l10n_py_edi_base  | Nuevo                 | Catálogo de tipos de DTE (1, 4, 5, 6, 7) — solo datos, sin lógica que lo consuma                  |
| l10n_py.edi.logging.mixin                | l10n_py_edi_base  | Nuevo (abstracto)     | Mixin de logging automático — definido pero no heredado por ningún modelo                         |
| l10n_py.associated.document              | l10n_py_edi_base  | Nuevo                 | Documento asociado (Grupo H SIFEN v150): electrónico/impreso/constancia                           |
| l10n_py.number.inutilization             | l10n_py_edi_base  | Nuevo                 | Solicitud de inutilización de rango de números ante el SIFEN                                      |
| l10n_py.transport / .vehicle / .delivery | l10n_py_edi_base  | Nuevos                | Transporte de mercaderías (Grupo G): datos, vehículos y puntos de entrega                         |
| product.template                         | l10n_py_edi_base  | Heredado              | Agrega NCM y código de unidad de medida SET                                                       |
| res.company                              | l10n_py_edi_base  | Heredado              | Datos fiscales: RUC + DV calculado, nombre fantasía, actividad económica, códigos SET             |
| res.company                              | l10n_py_edi_sifen | Heredado              | Certificado PKCS12, contraseña y expiración para mTLS                                             |
| account.move.send.edi.wizard             | l10n_py_edi_base  | Nuevo (transient)     | Wizard de envío a EDI (sin lanzador)                                                              |
| l10n_py.edi.cancel.wizard                | l10n_py_edi_base  | Nuevo (transient)     | Wizard de cancelación con plazo y motivo (sin lanzador)                                           |

## 5 · Configuración

Verificado: **no existe ningún `ir.config_parameter` ni uso de `get_param`** en ninguno
de los dos módulos. La configuración vive en registros:

| Parámetro                                                           | Módulo                                              | Uso / default                                                                                          |
| ------------------------------------------------------------------- | --------------------------------------------------- | ------------------------------------------------------------------------------------------------------ |
| provider_type                                                       | l10n_py_edi_base / l10n_py_edi_sifen                | Proveedor del conector; selección vacía en base (`selection=[]`), sifen agrega `sifen` (SIFEN Directo) |
| environment                                                         | l10n_py_edi_base                                    | `test` / `prod`; default `test`                                                                        |
| timeout                                                             | l10n_py_edi_base                                    | Timeout del conector; default 30                                                                       |
| l10n_py_csc / l10n_py_idcsc                                         | l10n_py_edi_sifen                                   | CSC (secreto SET, por ambiente) e ID CSC; default `0001`                                               |
| res.company: l10n_py_ruc / l10n_py_dv                               | l10n_py_edi_base                                    | RUC sin DV; DV computado módulo 11 (base 11)                                                           |
| res.company: l10n_py_trade_name / l10n_py_economic_activity(\_code) | l10n_py_edi_base                                    | Datos fiscales del emisor en el DE                                                                     |
| res.company: l10n_py_certificate / \_password / \_expiry            | l10n_py_edi_sifen                                   | PKCS12 (.pfx) + contraseña para mTLS; expiración solo informativa (nunca calculada)                    |
| journal: timbrado, establecimiento, punto                           | l10n_py_edi_base (acoplamiento con l10n_py_account) | `journal_id.l10n_py_authorization_id` y `l10n_py_establishment`/`l10n_py_point` (defaults `"001"`)     |
| product: l10n_py_ncm_code / l10n_py_unit_code                       | l10n_py_edi_base                                    | NCM de 8 dígitos (obligatorio para enviar); unidad SET default 77 — no se usa en el payload            |

## 6 · Integraciones

- [l10n_py_edi_base] **`account`** (depends) → diarios, facturas, `ir.cron`, grupos de
  acceso, reportes QWeb.
- [l10n_py_edi_base] **`l10n_py_base`** → `res.partner` (tipo de contribuyente, RUC/DV,
  doc de identidad), `res.country` (ISO alpha-2), `res.company.partner_id`.
- [l10n_py_edi_base] **`l10n_py_account`** → `account.authorization` (timbrado),
  numeración `l10n_py_invoice_number`, campos de totales `l10n_py_amount_*` (F003–F023),
  `account.journal.l10n_py_*`. Acoplamiento implícito fuerte (sin estos campos
  `_validate_edi_data` / `_prepare_edi_document_data` no funcionan).
- [l10n_py_edi_base] **`l10n_latam_invoice_document`** (implícito) →
  `l10n_latam_document_type_id` como fuente del código de DTE (1/4/5/6/7).
- [l10n_py_edi_base] **`product`** (depends) → herencia de `product.template` para
  NCM/unidad.
- [l10n_py_edi_base] **`pykude`** (python) → generación del KuDE PDF (import diferido en
  `_generate_kude` / `action_preview_kude`).
- [l10n_py_edi_base] **`qrcode`** (python) → imagen PNG del dCarQR; **`cryptography`** y
  **`requests`** declaradas (usadas por el stack de firma/HTTP del conector).
- [l10n_py_edi_sifen] **`l10n_py_edi_base`** (depends) → extiende
  `l10n_py.edi.connector` y `res.company`; reutiliza `CDCGenerator` y `QRGenerator` de
  base.
- [l10n_py_edi_sifen] **`pysifen`** (python; el manifest declara **`sifen`**) → bindings
  v150 (`pysifen.de.bindings.*`), `TransmissaoDE`, `TransmissaoEvento`, `ConsultaSIFEN`,
  endpoints por ambiente. También usa **`xsdata`** (serialización) y **`lxml`** (parseo
  de respuestas) como dependencias transitivas implícitas.

## 7 · Notas técnicas / gotchas

### l10n_py_edi_base

- [l10n_py_edi_base] 🐞 `_validate_nre_data` está definido **dos veces**
  (`account_move.py` líneas ~1063 y ~1160): la segunda definición pisa a la primera;
  código duplicado muerto.
- [l10n_py_edi_base] 🐞 `_cron_check_edi_status`: la consulta de estado hace `pass` —
  nunca actualiza `l10n_py_edi_status`; la verificación automática de
  `sent`/`processing` es un no-op.
- [l10n_py_edi_base] 🐞 El `motive` que captura el wizard de cancelación nunca se
  transmite: `action_cancel_edi()` llama `connector.cancel_document(self.l10n_py_cdc)`
  sin `reason`.
- [l10n_py_edi_base] 🐞 Los dos wizards (`account.move.send.edi.wizard`,
  `l10n_py.edi.cancel.wizard`) son huérfanos: tienen modelo, vista y ACL, pero ningún
  botón, acción o menú los abre.
- [l10n_py_edi_base] 🔧 `l10n_py.edi.logging.mixin` está importado en
  `models/__init__.py` pero **ningún modelo lo hereda** — código muerto.
- [l10n_py_edi_base] 🔧 Catálogo `l10n_py.edi.document.type` (códigos 1, 4, 5, 6, 7)
  solo es data: ninguna lógica ni vista lo consume; el código de DTE real sale de
  `l10n_latam_document_type_id`.
- [l10n_py_edi_base] 🔧 Estado `processing` (selección y statusbar) nunca se asigna en
  código; el estado `sent` de `l10n_py.number.inutilization` tampoco se asigna nunca
  (solo `draft → accepted/rejected`).
- [l10n_py_edi_base] 🔧 `l10n_py_contingency_motive` se captura en la vista pero **no se
  incluye** en `_prepare_edi_document_data`.
- [l10n_py_edi_base] 🔧 `action_preview_xml` guarda el XML **sin firmar** (con
  `Signature` placeholder) en `l10n_py_edi_xml` y habilita "Descargar XML"; el botón
  queda oculto tras aceptación (`invisible` por estado), pero un preview en borrador
  deja disponible un XML no válido como DE.
- [l10n_py_edi_base] 🔧 `unidadMedida` está hardcodeada a 77 ("UNI") en
  `_prepare_invoice_lines`; `product.l10n_py_unit_code` nunca se lee — campo muerto.
- [l10n_py_edi_base] ⚠️ Umbral de nómina (Gs. 7.000.000) solo se aplica si
  `currency == PYG`; en moneda extranjera no se controla la identificación del receptor.
- [l10n_py_edi_base] ⚠️ `_check_printed_fields` excluye `doc_date` del chequeo "no
  permitido" para tipos 1/3: un documento electrónico puede llevar fecha de impreso sin
  error.
- [l10n_py_edi_base] ⚠️ El `_check_cancel_deadline` del wizard mide el plazo desde
  `write_date` (proxy de aceptación) mientras `_validate_cancel_deadline` lo mide desde
  `invoice_date` 00:00 — dos relojes distintos para la misma regla dentro del módulo.
- [l10n_py_edi_base] 🔧 Grupo `EDI Manager` definido en `l10n_py_edi_security.xml` pero
  no usado en las ACLs (las ACLs usan `account.group_account_manager`).
- [l10n_py_edi_base] ⚠️ Inutilización: `tipoDocumento` fijado a 1 (FE) en el payload,
  sin importar el tipo de documento del timbrado; si `_process_edi_response` recibe
  éxito sin `deList`, la factura queda en `sent` sin CDC ni error.

### l10n_py_edi_sifen

- [l10n_py_edi_sifen] 🐞 En `_build_gCamAE`, las descripciones
  `dDesDepVen`/`dDesCiuVen`/`dDesTipCons`/`dDesDepProv`/`dDesCiuProv` se completan con
  el **código numérico** (`str(...)`) en lugar de la descripción del catálogo SET (el
  emisor sí se normaliza con `_sifen_norm`). Como el SET valida `dDesDepEmi` contra
  enums, es probable rechazo en AFE.
- [l10n_py_edi_sifen] 🐞 `dDesTiDE` para AFE (4) y NRE (7) se emite como "FACTURA
  ELECTRÓNICA" (el mapa `_TI_DE_DESC` no tiene valores AFE/NRE), inconsistente con
  `iTiDE` declarado.
- [l10n_py_edi_sifen] 🐞 `_sifen_process_response` nunca se llama — código muerto (el
  flujo real usa `_sifen_build_recibe_response`).
- [l10n_py_edi_sifen] ⚠️ NCE/NDE: `motivoEmision` no se captura en ningún lado;
  `RDeBuilder` usa default 1 ("Devolución y ajuste de precios") también para NDE, donde
  el motivo no aplica.
- [l10n_py_edi_sifen] ⚠️ Del transporte capturado (transportista, chofer, vehículos,
  entregas, fechas, manifiesto, punto de salida) **solo se mapean** modalidad, tipo,
  responsable de flete e incoterm al rDE; el resto se descarta silenciosamente.
- [l10n_py_edi_sifen] ⚠️ Documentos asociados: solo se mapean CDC (electrónico) y
  `dNumTim` (impreso); establecimiento/punto/número/fecha/tipo de impreso y datos de
  constancia no llegan al XML.
- [l10n_py_edi_sifen] 🔧 Manifest declara `external_dependencies: ["sifen"]` pero el
  import real es `pysifen` — el chequeo de dependencias de Odoo (por import) puede
  fallar o no detectar la lib correcta.
- [l10n_py_edi_sifen] 🔧 Uso de privados de `pysifen` (`TransmissaoDE._sign_xml`,
  `._get_cert_files`) — acoplamiento a internals de la librería; el envío NO usa
  `pysifen.enviar_de`.
- [l10n_py_edi_sifen] 🔧 `l10n_py_csc` se guarda en un `Char` plano (el widget
  `password` es solo visual) — secreto en claro en BD.
- [l10n_py_edi_sifen] 🔧 `l10n_py_certificate_expiry` nunca se calcula/rellena — siempre
  vacío.
- [l10n_py_edi_sifen] 🔧 `_sifen_check_status(cdc)` consulta por **CDC**, pero quien lo
  invoca (cron de base) pasa `l10n_py_edi_batch_id` — parámetro incompatible además de
  no-op.
- [l10n_py_edi_sifen] 🔧 Sugerencia de desacoplamiento: el parser de respuesta (`lxml`
  sobre `rRetEnviDe`) y la construcción SOAP manual viven dentro del modelo del
  conector; podrían extraerse a `services/` como `rde_builder.py`, para testear el flujo
  sin red.

### Alertas de coherencia

> **Nota de lectura:** esta sección cubre las dos dimensiones de coherencia aplicables:
> (a) contradicciones entre los 2 módulos de la sección 0, y (b) duplicación de lógica
> dentro de `l10n_py_edi_base` relevante para el contrato entre ambos.

- [l10n_py_edi_base vs l10n_py_edi_sifen] **Cron vs flujo síncrono**:
  `_cron_check_edi_status` (`account_move.py`) filtra `l10n_py_edi_batch_id != False` y
  pasa ese lote a `check_status()`, pero el conector SIFEN es síncrono —
  `_sifen_build_recibe_response` responde Aprobado/Rechazado en el mismo envío, setea
  `accepted`/`rejected` y **nunca escribe `loteId`** (la respuesta no trae `loteId`;
  `_process_edi_response` lo toma de `result.get("loteId")`). Además
  `_sifen_check_status` espera un CDC para `consultar_de()`, no un lote. Resultado: la
  verificación de estado del cron nunca opera para SIFEN, y un documento que quede
  colgado en `sent` no se recupera ni siquiera con el cron.
- [l10n_py_edi_base vs l10n_py_edi_sifen] **Overrides de la interfaz de conector**:
  sifen sobreescribe los 7 métodos públicos (`send_document`, `check_status`,
  `cancel_document`, `inutilize_range`, `preview_document`, `preview_qr`,
  `test_connection`) pero con guarda
  `if self.provider_type != "sifen": return super()...` — patrón correcto, sin
  contradicción.
- [l10n_py_edi_base vs l10n_py_edi_sifen] **\_sql_constraints / \_check / XML ids /
  crons**: sifen no redefine `_company_unique` (1 conector por empresa se hereda), no
  redefine `_check_security_code` ni constraints de base, no reescribe XML ids (extiende
  vistas por xpath) y no declara crons (el único cron es el de base). Sin alertas en
  estos ejes.
- [l10n_py_edi_base vs l10n_py_edi_sifen] **provider_type de base con selección vacía**:
  base exige `provider_type` (`required=True`) pero con `selection=[]`; solo al instalar
  sifen existe una opción elegible — sin un módulo proveedor el conector no puede
  crearse. Diseño de extensión previsto, no contradicción.
- [l10n_py_edi_base (intra-módulo)] **Doble definición de `_validate_nre_data`**: las
  validaciones de NRE existen en dos versiones; la segunda (línea ~1160) es la que
  efectivamente se ejecuta desde `_validate_edi_document_type`.
