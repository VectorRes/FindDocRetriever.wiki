# Roles, Fuentes y Clasificaciones

Esta página explica los tres mecanismos que deciden **quién ve qué** y **cuánto confiar en cada dato** dentro de FinDoc Retriever:

| Concepto | Pregunta que responde | Dónde vive en el código |
|---|---|---|
| **Roles** | ¿Qué puede ver y hacer este usuario? | `backend/app/retrieval/access.py`, `backend/app/auth/`, `backend/app/versioning.py` |
| **Clasificaciones** (etiquetas de confidencialidad) | ¿Quién puede leer este documento o fragmento? | `backend/app/retrieval/access.py`, `backend/app/sync/permissions.py` |
| **Fuentes** (niveles de autoridad / *source tiers*) | ¿Qué tan confiable es este documento como fuente de verdad? | `backend/app/source_tiers.py`, `backend/app/qa/source_hierarchy.py` |

```mermaid
flowchart LR
    U[Usuario] -->|tiene| R[Roles]
    R -->|otorgan| P[Permisos]
    D[Documento / chunk] -->|tiene| T[Etiqueta de confidencialidad]
    T -->|exige| P
    D -->|tiene| N[Nivel de fuente]
    P -->|filtra| RET[Recuperación]
    N -->|prioriza| ANS[Respuesta + avisos]
    RET --> ANS
```

---

## 1. Roles

### 1.1 Cómo se asignan

- Los usuarios viven en la tabla `users`; cada uno tiene una lista `roles` (JSON).
- Solo un **administrador** asigna roles, desde la pestaña **Users** (`/users`). El navegador nunca envía sus propios roles: el backend los lee de la sesión.
- Los roles se consultan en **cada petición** (`get_current_user`), así que un cambio de rol o una desactivación aplica de inmediato, sin volver a iniciar sesión.
- Cada usuario debe tener **al menos un rol**, y solo se aceptan los roles asignables (ver tabla siguiente). Un rol desconocido devuelve `400`.
- El primer administrador se crea a partir de `ADMIN_EMAIL` / `ADMIN_PASSWORD` cuando la tabla `users` está vacía.
- Salvaguardas:
  - Un administrador no puede quitarse su propio rol de admin ni desactivar su propia cuenta.
  - Siempre debe quedar **al menos un administrador activo**.
  - Todo cambio (creación, cambio de roles, desactivación, reseteo) queda en `user_audit_events`.

### 1.2 Roles asignables y permisos que otorgan

Un rol es un paquete de **permisos**. Los permisos son los que realmente abren las etiquetas de confidencialidad.

| Rol | Permisos | Para quién |
|---|---|---|
| `analyst` | `public-access`, `internal-access` | Analista financiero estándar |
| `reviewer` | `public-access`, `internal-access` | Revisor: clasifica, aprueba y gestiona repositorios, pero solo **lee** público e interno |
| `financial-controller` | `public-access`, `internal-access`, `compensation-access`, `related-parties-access`, `legal-access` | Contraloría financiera |
| `restricted-reviewer` | `public-access`, `internal-access`, `restricted-access` | Revisor con acceso a todo lo restringido **excepto** información *insider* |
| `pre-release-disclosure` | `public-access`, `internal-access`, `insider-access` | Grupo de divulgación pre-release (resultados no publicados) |
| `admin` | `public-access`, `internal-access`, `restricted-access`, `insider-access` | Administrador: ve todo |

> `controller` y `administrator` existen como **alias** internos de `financial-controller` y `admin`, pero no se pueden asignar desde el panel.
>
> `GET /users/roles` devuelve esta tabla calculada en vivo desde el backend.

### 1.3 Qué puede *hacer* cada rol

Además de qué puede leer, cada rol habilita ciertas acciones:

| Acción | analyst | reviewer | financial-controller | restricted-reviewer | pre-release-disclosure | admin |
|---|:-:|:-:|:-:|:-:|:-:|:-:|
| Chat, Compare, Ratios, Dashboard | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| Cambiar la **clasificación** (documento o chunk) | | ✅ | | ✅ | | ✅ |
| Ver en la lista **todos** los documentos (nombre y etiqueta, no contenido) | | ✅ | | ✅ | | ✅ |
| **Aprobar** versiones de documentos | | ✅ | ✅ | ✅ | | ✅ |
| Cambiar el **nivel de fuente** de un documento | | ✅ | ✅ | ✅ | | ✅ |
| **Eliminar** documentos | | ✅ | ✅ | ✅ | | ✅ |
| Pestaña **Repositories** (conectar SharePoint/Drive, sincronizar, reintentar) | | ✅ | ✅ | ✅ | | ✅ |
| Pestaña **Audit** (bitácora de accesos, exportar CSV) | | | | | | ✅ |
| Pestaña **Users** (crear, invitar, cambiar roles, desactivar) | | | | | | ✅ |

Grupos de roles en el código:

| Grupo | Roles | Definido en |
|---|---|---|
| `CLASSIFIER_ROLES` | reviewer, restricted-reviewer, admin | `app/retrieval/access.py` |
| `APPROVER_ROLES` | reviewer, restricted-reviewer, financial-controller, admin | `app/versioning.py` |
| `ADMIN_ROLES` | admin | `app/retrieval/access.py` |

El frontend replica estos grupos en `frontend/src/api/client.ts` solo para mostrar u ocultar pestañas y botones; **quien hace cumplir las reglas es siempre el backend** (responde `403` si el rol no alcanza).

---

## 2. Clasificaciones (etiquetas de confidencialidad)

### 2.1 Etiquetas disponibles

Cada documento **y** cada uno de sus chunks lleva una etiqueta `confidentiality_tag`:

| Etiqueta | Permiso requerido | Significado |
|---|---|---|
| `public` | ninguno (todos) | Información pública |
| `internal` | `internal-access` | Uso interno de la organización |
| `restricted` | `restricted-access` | Restringido sin categoría específica |
| `restricted:compensation` | `compensation-access` o `restricted-access` | Compensación / nómina |
| `restricted:related-parties` | `related-parties-access` o `restricted-access` | Partes relacionadas |
| `restricted:legal` | `legal-access` o `restricted-access` | Contingencias legales |
| `restricted:<categoría>` | `<categoría>-access` o `restricted-access` | Cualquier otra categoría (p. ej. `restricted:tax` → `tax-access`) |
| `restricted:insider` | **solo** `insider-access` | Información privilegiada pre-release (p. ej. resultados trimestrales no publicados) |

Reglas importantes:

- **`restricted:insider` es más estricta que las demás**: `restricted-access` **no** la cubre. Solo `pre-release-disclosure` y `admin` la ven.
- Las etiquetas se normalizan (minúsculas, sin espacios). Alias aceptados:
  - `insider`, `pre-release`, `prerelease`, `restricted:pre-release`… → `restricted:insider`
  - `restricted:legal-contingencies`, `restricted:related_parties`… → su categoría canónica
- Una etiqueta vacía equivale a `restricted`. Cualquier otro valor devuelve `400`.

### 2.2 Matriz de acceso (rol × etiqueta)

| Etiqueta | analyst | reviewer | financial-controller | restricted-reviewer | pre-release-disclosure | admin |
|---|:-:|:-:|:-:|:-:|:-:|:-:|
| `public` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `internal` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `restricted` | | | | ✅ | | ✅ |
| `restricted:compensation` | | | ✅ | ✅ | | ✅ |
| `restricted:related-parties` | | | ✅ | ✅ | | ✅ |
| `restricted:legal` | | | ✅ | ✅ | | ✅ |
| `restricted:<otra>` | | | | ✅ | | ✅ |
| `restricted:insider` | | | | | ✅ | ✅ |

### 2.3 De dónde sale la etiqueta de un documento

```mermaid
flowchart TD
    A[Nuevo documento] --> B{¿Cómo llegó?}
    B -->|Subida manual| C[restricted<br/>por defecto]
    B -->|Repositorio sincronizado| D{¿La fuente tiene<br/>reglas de acceso?}
    D -->|No| E[Etiqueta fija de la fuente<br/>internal por defecto]
    D -->|Sí| F[Se calcula a partir de<br/>con quién está compartido<br/>el archivo]
    C --> G[Un revisor la reclasifica]
    E --> G
    F --> G
```

1. **Subida manual** → `restricted`. Es *fail-closed*: nadie salvo `restricted-reviewer`/`admin` lo puede leer hasta que un revisor lo clasifique. Por eso los `CLASSIFIER_ROLES` ven todos los documentos en la lista (nombre y etiqueta, sin contenido).
2. **Repositorio sincronizado (SharePoint / Google Drive)** → ver [2.4](#24-propagación-de-permisos-desde-repositorios).
3. **Reclasificación manual** (`CLASSIFIER_ROLES`):
   - `PATCH /documents/{id}/confidentiality` cambia el documento **y todos sus chunks**.
   - `PATCH /documents/{id}/chunks/{chunk_id}/confidentiality` cambia **un solo chunk**, para marcar como restringida solo una parte de un documento (p. ej. una hoja con salarios dentro de un libro interno).

### 2.4 Propagación de permisos desde repositorios

Una carpeta conectada (`SyncSource`) puede tener **reglas de acceso** (`permission_rules`) que traducen "con quién está compartido el archivo" a una etiqueta de FinDoc:

```json
[
  {"principal": "Finance",         "tag": "internal"},
  {"principal": "Legal Corporate", "tag": "restricted:legal"},
  {"principal": "anyone",          "tag": "public"}
]
```

- **Principal**: un grupo o usuario (nombre, correo o nombre de grupo de SharePoint, sin distinguir mayúsculas), o los especiales:
  - `anyone` — enlace anónimo
  - `organization` — enlace para toda la organización
  - `domain:<dominio>` — compartido con un dominio en Google Drive
- **Resolución** cuando un archivo coincide con varias reglas:
  - Gana la etiqueta **menos restrictiva** (si Finance puede leerlo, es `internal`, aunque también esté compartido con Legal). Orden: `public` < `internal` < `restricted:<categoría>` < `restricted` < `restricted:insider`.
  - Si empatan **dos categorías restringidas distintas** (p. ej. legal y compensation), no se pueden expresar en una sola etiqueta → `restricted` (*fail-closed*).
  - Si **ninguna regla coincide** (p. ej. solo el dueño lo ve) → `restricted`.
- En cada sincronización se reevalúan los permisos **aunque el contenido no haya cambiado**: si en el repositorio se endurece o relaja el acceso, la etiqueta se actualiza (cuenta como `permissions_changed` en el resumen de la sincronización). La etiqueta se aplica a **todas las versiones** del documento y a sus chunks.
- Sin reglas, todos los archivos de la carpeta reciben la etiqueta fija de la fuente (`confidentiality_tag`, `internal` por defecto).

### 2.5 Cómo se aplica la clasificación

- **Recuperación (chat, ratios, comparación, dashboard):** antes de la búsqueda vectorial se calculan las etiquetas permitidas para los roles del usuario; los chunks con otras etiquetas **ni siquiera se consideran**. El modelo nunca recibe contenido que el usuario no pueda ver.
- **Abrir la fuente citada, ver una celda o descargar el archivo original:** se valida la etiqueta del documento; si no alcanza, `403` con el mensaje *"This content is restricted. The required permission is not assigned to this user."*
- **Bitácora de auditoría** (`retrieval_audit_logs`, visible en la pestaña **Audit**):
  - Cada chunk **entregado** se registra como acceso concedido (incluye accesos autorizados a contenido restringido).
  - Cada chunk **relevante** a la pregunta que el usuario no pudo ver se registra como denegado, con la razón (p. ej. *"Requires legal-access."*). Las denegaciones se guardan en su propia transacción, así que quedan registradas aunque la petición falle después.
  - Los accesos a `restricted:insider` se marcan con `is_insider = true` para poder filtrarlos.

---

## 3. Fuentes (jerarquía de fuente de verdad)

### 3.1 Niveles

Cada documento tiene un `source_tier`, de más a menos autoritativo:

| Rango | Nivel | Etiqueta en la UI | Ejemplos |
|:-:|---|---|---|
| 1 | `erp_epm` | ERP/EPM | Exportaciones de SAP, Oracle, Hyperion, OneStream, Anaplan, Siesa… — **la fuente de verdad** |
| 2 | `official_report` | Official report | 10-K / 10-Q / 20-F, informe anual, estados financieros auditados, earnings release, Supersociedades |
| 3 | `internal_report` | Internal report | Reportes gerenciales, extractos de BI, archivos de trabajo, forecasts, presupuestos |

### 3.2 Cómo se asigna

1. **Inferido del nombre del archivo** al ingerir (de forma conservadora):
   - Si alguna **palabra completa** del nombre es un sistema ERP/EPM (`sap`, `erp`, `epm`, `hyperion`, `oracle`, `netsuite`, `onestream`, `anaplan`, `dynamics`, `siesa`, `jde`, `tagetik`, `cpm`…) → `erp_epm`. `SAP_export_Q2.xlsx` sí; `Sapphire_budget.xlsx` no.
   - Si el nombre indica un reporte oficial (`10-Q`, `annual report`, `informe anual`, `audited`, `auditados`, `dictaminados`, `earnings release`, `as filed`, `oficial`, `press release`, `sec`…) → `official_report`.
   - Cualquier otra cosa → `internal_report`.
2. **Fijado por la carpeta sincronizada**: si la `SyncSource` tiene `source_tier`, todos sus archivos lo heredan en lugar de inferirlo.
3. **Cambiado manualmente** por un `APPROVER_ROLES` desde la lista de documentos (`PATCH /documents/{id}/source-tier`).

### 3.3 Cómo afecta a las respuestas

1. **Ordenar:** las fuentes recuperadas se anotan con su nivel y su estado de aprobación, y se ordenan ERP/EPM → reportes oficiales → reportes internos (dentro de un mismo nivel se mantiene el orden por relevancia). El prompt muestra el nivel de cada fuente y pide usar el más alto.
2. **Descartar en código:** si varias fuentes de distinto nivel dan **la misma cifra** (mismo periodo, y misma entidad salvo que una no la diga), las de nivel inferior se retiran **antes** de generar la respuesta. Así, aunque un reporte interno repita el dato del ERP, la respuesta se basa en el ERP.
3. **Avisar** al analista con *source notices* bajo la respuesta:

| Aviso | Cuándo aparece |
|---|---|
| `draft` | Algún documento citado aún no está **aprobado**: sus cifras son provisionales. |
| `lower_tier` | Alguna fuente citada no es ERP/EPM porque ninguna fuente superior cubría la cifra: no está conciliada contra la fuente de verdad. |
| `higher_tier_preferred` | Una fuente de nivel inferior también tenía la cifra pero se descartó en favor de una superior. |

Una respuesta basada solo en fuentes ERP/EPM aprobadas no muestra avisos.

> **Nivel de fuente ≠ aprobación.** El nivel dice *qué tipo* de fuente es; la aprobación (`draft` / `approved`, ver versionado) dice si *esa versión* fue validada. Un export de SAP en borrador se marca igual como `draft`.

---

## 4. Cómo encaja todo: una pregunta de principio a fin

1. El usuario pregunta en el chat. El backend lee sus **roles** de la sesión y los convierte en **permisos**.
2. Se calculan las **etiquetas** que esos permisos abren; la búsqueda solo mira chunks con esas etiquetas (y solo la versión vigente de cada documento).
3. Se registran en la auditoría los chunks entregados y los relevantes que se negaron.
4. Las fuentes se ordenan por **nivel**; las de nivel inferior con la misma cifra se descartan.
5. El modelo responde citando celdas/páginas, y se añaden los **avisos** de borrador o de nivel inferior.
6. Si el usuario abre una cita, se vuelve a validar la etiqueta del documento.

---

## 5. Referencia rápida de endpoints

| Endpoint | Quién | Qué hace |
|---|---|---|
| `GET /users/roles` | admin | Roles asignables y sus permisos |
| `POST /users`, `PATCH /users/{id}` | admin | Crear usuario / cambiar nombre, roles o estado |
| `PATCH /documents/{id}/confidentiality` | classifier | Etiqueta del documento y todos sus chunks |
| `PATCH /documents/{id}/chunks/{chunk_id}/confidentiality` | classifier | Etiqueta de un chunk |
| `PATCH /documents/{id}/source-tier` | approver | Nivel de fuente (`erp_epm`, `official_report`, `internal_report`) |
| `POST /documents/{id}/approve` | approver | Aprobar una versión |
| `POST /sync/sources`, `PATCH /sync/sources/{id}` | approver | Carpeta conectada: etiqueta fija, reglas de acceso, nivel, auto-aprobación |
| `GET /audit/...` | admin | Consultar / exportar la bitácora de accesos |