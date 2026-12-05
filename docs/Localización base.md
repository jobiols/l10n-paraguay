# FUNCIONAL — Localización base

## 0 · Módulos que componen

- l10n_py_base

## 1 · Resumen

`l10n_py_base` (Paraguay – Base Localization, OCA) aporta los datos y comportamientos
fundacionales de la localización paraguaya: geografía fiscal SET (18 departamentos, 259
ciudades y 8.268 barrios con códigos y códigos postales), los tipos de identificación
del país, los campos fiscales del contacto (RUC, tipo de contribuyente, nombre de
fantasía, actividad económica, documento de identidad) y la validación/formateo del RUC
con el algoritmo módulo 11 de la SET (vía `python-stdnum`). Es la capa base sobre la que
se apoyan los módulos fiscales de la suite (`l10n_py`, `l10n_py_account`, SIFEN) en
implementaciones Odoo 19.0 de Paraguay.

## 2 · Reglas de negocio

### País por defecto

- [l10n_py_base] `country_id` de todo contacto nuevo toma como default Paraguay si y
  solo si la compañía actual del usuario (`env.company`) tiene código de país `PY`; en
  cualquier otro caso no hay default (`_default_country_id` de `res.partner`).
- [l10n_py_base] `country_id` de toda compañía nueva (`res.company`) toma como default
  Paraguay (xmlid `base.py`), sin condiciones.

### Identificación fiscal y RUC

- [l10n_py_base] El RUC se captura en el campo estándar `vat`; `l10n_py_ruc` (número sin
  dígito verificador) y `l10n_py_ruc_dv` son campos computados almacenados que se
  derivan de `vat` únicamente cuando el tipo de identificación del contacto es el tipo
  RUC (`l10n_py_base.it_ruc`); en caso contrario ambos quedan vacíos.
- [l10n_py_base] Si `vat` trae guion, el compute toma la parte previa como número y la
  posterior como DV **sin validarla ni recalcularla**; si no trae guion, extrae solo los
  dígitos y calcula el DV con el módulo 11 de la SET (`stdnum.py.ruc`).
- [l10n_py_base] Al escribir directamente `l10n_py_ruc` (inverse), se regenera `vat`
  como `número-DV` (DV recalculado) y se fuerza el tipo de identificación RUC.
- [l10n_py_base] En `create`, si llega `l10n_py_ruc` sin `vat` (compatibilidad hacia
  atrás), el valor se convierte a `vat` `número-DV` (DV recalculado) y se asigna el tipo
  RUC si no venía definido.
- [l10n_py_base] En `create`/`write`, si el tipo de identificación es RUC y `vat`
  contiene al menos 6 dígitos numéricos, se reformatea como `NNNNNN-D` con DV
  recalculado; si tiene menos de 6 dígitos se deja tal cual (`_format_vat_py`).
- [l10n_py_base] `check_vat_py` valida el RUC completo (con DV) mediante `stdnum.py.ruc`
  (módulo 11 de la SET) y devuelve `False` para RUC vacío o inválido. Solo llegan a esta
  validación los documentos cuyo tipo está marcado `is_vat` (únicamente RUC), porque
  `l10n_latam_base` filtra los demás tipos antes de llamar a `base_vat`.

### Tipos de identificación

- [l10n_py_base] El módulo carga (noupdate) 4 tipos de identificación para Paraguay: RUC
  (`is_vat=True`, secuencia 10), CI (20), Pasaporte (30) y Carnet de Residencia (40).
- [l10n_py_base] Al cambiar el tipo de identificación en la UI: con RUC se fija
  `l10n_py_taxpayer_type` en "1" (Contribuyente) y se limpian
  `l10n_py_doc_type`/`l10n_py_doc_number`; con CI, Pasaporte o Carnet de Residencia se
  fija "2" (No Contribuyente), se asigna el `l10n_py_doc_type` correspondiente (1/2/3) y
  se copia `vat` a `l10n_py_doc_number` si existe.
- [l10n_py_base] Al cambiar `vat` con un tipo mapeado distinto de RUC, `vat` se copia a
  `l10n_py_doc_number` (sincronización del número de documento).

### Geografía SET (departamentos, ciudades, barrios)

- [l10n_py_base] Carga 18 departamentos (`res.country.state`) con código SET propio
  (`l10n_py_code`, valores 1–18), 259 ciudades (`res.city`) con código SET de 4 dígitos
  y 8.268 barrios (`l10n_py.neighborhood`) con código y código postal de 6 dígitos.
- [l10n_py_base] El código SET de departamento es único por país (constraint
  `unique(l10n_py_code, country_id)`); idem para ciudades.
- [l10n_py_base] El registro del país Paraguay se actualiza con: `enforce_cities=1`,
  `name_position=before`, formato de dirección propio (`calle y número` /
  `zip - ciudad - departamento` / `país`), la vista de dirección del módulo y
  `vat_label="RUC"`.
- [l10n_py_base] Un barrio exige `name` y `city_id` (con `ondelete="cascade"`);
  `state_id` y `country_id` son related almacenados derivados de la ciudad.
- [l10n_py_base] Al elegir barrio en el contacto: completa `city_id` y `zip` solo si
  están vacíos.
- [l10n_py_base] Al cambiar la ciudad: se limpia el barrio si no pertenece a la nueva
  ciudad. Al cambiar el departamento: se limpian ciudad y barrio si no corresponden al
  nuevo departamento.
- [l10n_py_base] Al escribir el `zip` con país PY: busca barrio por zipcode exacto,
  luego por el zipcode rellenado con ceros a 6 posiciones (`zfill(6)`) y luego por
  sufijo (`=like %zip`); si encuentra, autocompleta barrio, ciudad y departamento. Si
  hay varios candidatos toma el primero (`limit=1`, sin orden).
- [l10n_py_base] Los barrios son de solo lectura para usuarios internos (ACL
  `base.group_user`: read=1, write/create/unlink=0): los datos se cargan únicamente por
  el XML de instalación.

### Direcciones

- [l10n_py_base] La vista de dirección PY (`l10n_py_base_res_partner_address`,
  priority 999) reemplaza la dirección estándar: usa `street_name`/`street_number` de
  `base_address_extended`, muestra `city_id` solo para PY y `city` libre solo para otros
  países; `state_id` se filtra por país y el barrio solo es visible para PY (con
  `no_open`/`no_create`).

## 3 · Funcionalidades / flujos

```mermaid
flowchart LR
  A["Alta / edición de contacto"] --> B{"¿Compañía actual es PY?"}
  B -- sí --> C["country_id = Paraguay"]
  B -- no --> C2["sin default de país"]
  C --> D["Tipo de identificación"]
  D --> E{"¿RUC?"}
  E -- sí --> F["taxpayer_type=1<br/>vat se reformatea NNNNNNNN-D<br/>(onchange + create/write)"]
  E -- CI / Pasaporte / Carnet --> G["taxpayer_type=2<br/>doc_type mapeado + doc_number=vat"]
  F --> H["compute: l10n_py_ruc (sin DV)<br/>y l10n_py_ruc_dv"]
  H --> I["base_vat → check_vat_py<br/>valida RUC con módulo 11 (stdnum)"]
  C --> J["zip (solo PY)"]
  J --> K["busca barrio: exacto →<br/>zfill(6) → sufijo %zip"]
  K --> M["autocompleta barrio, ciudad y departamento"]
  M --> N["dirección formateada con<br/>address_format PY"]
```

### Crones

No aplica — verificado: el módulo no define ningún `ir.cron` (no hay registros de cron
en `data/` ni vistas).

### Wizards / controllers / botones

- [l10n_py_base] No hay wizards (no existe `wizard/`), ni controllers, ni botones de
  vista. La funcionalidad se implementa con onchanges, override de `create`/`write`,
  campos computados y hooks de `base_vat`:
  - [l10n_py_base] Onchange de tipo de identificación → auto-set de tipo de
    contribuyente y de documento.
  - [l10n_py_base] Onchange de `vat` → reformateo RUC con DV o sincronización de
    `l10n_py_doc_number`.
  - [l10n_py_base] Onchanges de barrio / ciudad / departamento / zip → autocompletado y
    limpieza en cascada de la ubicación.
  - [l10n_py_base] `create`/`write` → compatibilidad de `l10n_py_ruc` y reformateo de
    `vat` con DV recalculado.
  - [l10n_py_base] `check_vat_py` / `format_vat_py` → validación y preservación de
    formato consumidas por `base_vat`.

## 4 · Modelos principales

| Modelo                 | Módulo       | Tipo (nuevo/heredado) | Qué representa                                                                                                                                                                                            |
| ---------------------- | ------------ | --------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `l10n_py.neighborhood` | l10n_py_base | nuevo                 | Barrios de Paraguay: nombre, código, código postal (6 dígitos) y ciudad (departamento y país derivados)                                                                                                   |
| `res.partner`          | l10n_py_base | heredado              | Contacto: default de país PY, campos fiscales (RUC + DV, tipo de contribuyente, nombre de fantasía, actividad económica, tipo/número de documento), barrio y códigos SET de departamento/ciudad (related) |
| `res.company`          | l10n_py_base | heredado              | Compañía: país por defecto Paraguay                                                                                                                                                                       |
| `res.country.state`    | l10n_py_base | heredado              | Departamentos de Paraguay con código SET (`l10n_py_code`, único por país)                                                                                                                                 |
| `res.city`             | l10n_py_base | heredado              | Ciudades de Paraguay con código SET de 4 dígitos (`l10n_py_code`, único por país)                                                                                                                         |

> Nota: `res.country` no se extiende en Python; se actualiza por datos XML
> (`enforce_cities`, formato de dirección, vista de dirección, `vat_label`).

## 5 · Configuración

No aplica — verificado línea por línea: el módulo no crea ni lee ningún
`ir.config_parameter`, no define `res.config.settings` ni vistas de settings. El único
"parámetro" de comportamiento es el dato del país Paraguay (`enforce_cities`,
`address_format`, `address_view_id`, `vat_label`) cargado por XML.

## 6 · Integraciones

- [l10n_py_base] **`base`** (en `depends`) → herencia de `res.partner`, `res.company`,
  `res.country.state` y `res.city`; actualización del registro del país Paraguay (xmlid
  `base.py`); menú "Barrios" bajo `contacts.menu_localisation`.
- [l10n_py_base] **`base_address_extended`** (en `depends`) → la vista de dirección usa
  los campos `street_name` y `street_number` y el m2o `city_id`/`res.city` aportados por
  ese módulo.
- [l10n_py_base] **`l10n_latam_base`** (en `depends`) → modelo
  `l10n_latam.identification.type` (los 4 tipos de identificación PY se cargan ahí) y
  campo `l10n_latam_identification_type_id` del contacto; el flag `is_vat` de cada tipo
  determina qué documentos llegan a la validación de `base_vat`.
- [l10n_py_base] **`python-stdnum`** (external dependency Python, no es módulo Odoo) →
  `stdnum.py.ruc` provee `compact`, `validate`, `calc_check_digit`, `is_valid` y
  `format` (algoritmo módulo 11 publicado por la SET).
- [l10n_py_base] **`base_vat`** (acoplamiento implícito: NO está en `depends` directos;
  llega de forma transitiva porque `l10n_latam_base` lo declara) → consume
  `check_vat_py` para validar el RUC y el hook `format_vat_py` (convención
  `format_vat_<cc>` de Odoo 19) para preservar el formato `NNNNNNNN-D` frente al
  `compact()` de `base_vat`.

## 7 · Notas técnicas / gotchas

- [l10n_py_base] El compute de `l10n_py_ruc_dv` **no recalcula** el DV cuando `vat` trae
  guion: acepta y persiste el DV ingresado aunque sea incorrecto. Es inconsistente con
  `create`/`write`/onchange, que sí recalculan (y solo para ≥6 dígitos).
- [l10n_py_base] El gate `len(ruc_num) >= 6` existe en `_format_vat_py` y en los
  onchanges, pero NO en el compute ni en el inverse: RUCs numéricos cortos se computan
  (DV calculado) por un camino y quedan sin reformatear por otro.
- [l10n_py_base] `RUCValidator._calculate_check_digit` (y por ende
  `_inverse_l10n_py_ruc` y la compatibilidad en `create`) llama a
  `stdnum.calc_check_digit` sin capturar excepciones: un `l10n_py_ruc` no numérico
  deriva en `InvalidFormat` sin manejar (traceback).
- [l10n_py_base] Los datos de país/departamentos/ciudades/barrios no llevan
  `noupdate="1"` (solo los tipos de identificación lo llevan): cada upgrade del módulo
  reescribe ~8.5k registros (18 departamentos + 259 ciudades + 8.268 barrios).
- [l10n_py_base] Códigos postales de barrio muy repetidos: 8.268 registros con solo
  2.520 zipcodes únicos; combinado con `limit=1` sin orden en el onchange de `zip`, el
  barrio autocompletado es arbitrario cuando hay varios candidatos.
- [l10n_py_base] El campo `code` del barrio no es único (se repite entre ciudades) y no
  tiene constraint.
- [l10n_py_base] `_formatting_address_fields` agrega `l10n_py_neighborhood_name` al
  formateo de direcciones, pero el `address_format` de PY no lo referencia: hoy el
  barrio se guarda y se muestra en el formulario pero nunca aparece en la dirección
  formateada.
- [l10n_py_base] La ACL de `l10n_py.neighborhood` es solo lectura (`base.group_user`,
  read=1), pero el help de la acción de ventana invita a "Crear un nuevo barrio": la UI
  no permite crearlos; la carga es exclusivamente por datos XML.
- [l10n_py_base] El onchange de tipo de identificación no limpia
  `l10n_py_taxpayer_type`/`l10n_py_doc_type`/`l10n_py_doc_number` al pasar a un tipo no
  mapeado (p.ej. un tipo extranjero de `l10n_latam_base`), dejando valores residuales.
- [l10n_py_base] `_default_country_id` usa `env.company` (compañía del usuario activo) y
  no la compañía del contacto: en entornos multi-compañía el default de país depende del
  contexto del usuario.
- [l10n_py_base] Los primeros 2 dígitos del código de ciudad siguen el campo `code` de 2
  dígitos del departamento (00–17) y no el `l10n_py_code` (1–18): ASUNCIÓN tiene
  `l10n_py_code=1` pero sus ciudades usan prefijo "00" (0010–0015).
- [l10n_py_base] Hay huecos en la codificación de ciudades (p.ej. 1501, 1601, 1603 y
  1703 no existen en los datos).
- [l10n_py_base] Código con docstrings/comentarios en inglés y un comentario en
  portugués (`_onchange_zip_l10n_py`: "Buscar match exato primeiro..."); solo existe el
  `.pot`, sin traducciones `.po`, y las etiquetas de UI están en inglés.
- [l10n_py_base] Sugerencia de desacoplamiento: extraer la geografía
  (departamentos/ciudades/barrios) a un módulo de datos puro permitiría actualizarla sin
  tocar la lógica fiscal; y declarar `base_vat` explícitamente (o mover
  `check_vat_py`/`format_vat_py` a un módulo propio) eliminaría el acoplamiento
  implícito con los hooks de validación.
