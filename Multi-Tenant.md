# 🏢 Arquitectura Multi-Tenant (Refugios)

## 1. Qué resuelve

Originalmente la plataforma operaba como un único refugio. La arquitectura **multi-tenant** permite que **varios refugios convivan en una misma instancia** de la aplicación, cada uno viendo y gestionando **solo sus propios datos**, mientras que los **reportes públicos de la comunidad** (mascotas perdidas y encontradas) siguen siendo visibles de forma transversal.

Un "tenant" es un **refugio**. El aislamiento se aplica en dos capas independientes:

1. **Capa de aplicación** — helpers de scoping en los controladores (siempre activa).
2. **Row-Level Security (RLS) de PostgreSQL** — defensa en profundidad a nivel de base de datos (opcional, activable por variable de entorno).

---

## 2. Roles

El multi-tenant incorpora el rol **superadmin** por encima del administrador de refugio.

| Rol | Alcance | Puede |
| :--- | :--- | :--- |
| **Usuario** | — | Publicar mascotas, comentar, contactar refugios. |
| **Administrador (de refugio)** | Su refugio + reportes públicos | Gestionar las mascotas, adopciones, seguimientos y personas **de su refugio**. |
| **Superadmin** | Gestión de la plataforma | **Solo** las secciones **Personas** y **Refugios**: ABM de refugios y gestión de usuarios. No accede a las vistas operativas de los refugios (dashboard, mascotas, adopciones, etc.). |

```mermaid
%%{init: {'theme':'default'}}%%
flowchart LR
    SA[Superadmin]
    ADM[Administrador de refugio]
    U[Usuario]

    SA --> S1["ABM de refugios"]
    SA --> S2["Gestión de personas / usuarios"]

    ADM --> A1["Gestionar SOLO su refugio"]
    ADM --> A2["Ver reportes públicos (perdidos/encontrados)"]

    U --> U1[Publicar / comentar / consultar]
```

> El **adoptante** sigue siendo un estado del Usuario (completó una solicitud), no un rol aparte.

---

## 3. Modelo de datos

Se agrega la entidad **Refugio** y una columna `refugioId` (FK, *nullable*) a las entidades gestionadas por un refugio.

```
Refugio
 ├── id
 ├── slug         (identificador estable, ej. "refugio-moron")
 ├── name
 ├── email
 ├── phone
 ├── location
 └── active
```

| Entidad | `refugioId` | Semántica |
| :--- | :--- | :--- |
| **Pet** | *nullable* | `NULL` = reporte público (perdido/encontrado sin refugio). Con valor = mascota gestionada por ese refugio. |
| **Adoption** | *nullable* | Hereda el refugio de su mascota. |
| **Followup** (seguimientos) | *nullable* | Hereda el refugio de su mascota. |
| **Activity** | *nullable* | Actividad del panel, scopeada al refugio. |
| **User** | *nullable* | `refugioId` en un admin indica a qué refugio pertenece (su *staff*). |

```mermaid
%%{init: {'theme':'dark'}}%%
erDiagram
    REFUGIO ||--o{ PET : gestiona
    REFUGIO ||--o{ ADOPTION : gestiona
    REFUGIO ||--o{ FOLLOWUP : gestiona
    REFUGIO ||--o{ USER : "staff (admins)"

    REFUGIO {
        int id PK
        string slug
        string name
        bool active
    }
    PET {
        uuid id PK
        int refugioId FK "nullable = público"
        int statusId
    }
    USER {
        int id PK
        int refugioId FK "nullable"
        int roleId
    }
```

**Migraciones asociadas:** `AddRefugio` (entidad + FKs) y `AddRowLevelSecurity` (políticas RLS).

---

## 4. Modelo de aislamiento (scoping)

La regla central vive en `pets-backend/src/lib/tenant.ts`. Toda consulta de admin pasa por estos helpers en vez de leer la tabla completa.

| Helper | Qué hace |
| :--- | :--- |
| `isSuperadmin(user)` | `true` solo para el rol superadmin. |
| `tenantScope(user)` | Superadmin → sin scope; admin → scopeado a `user.refugioId`. |
| `tenantWhere(user)` | `FindOptionsWhere` con `{ refugioId }` (estricto). |
| `applyTenantScope(qb, alias, user)` | Agrega `alias.refugioId = :rid` a un QueryBuilder (adopciones, seguimientos, etc.). |
| `petVisibilityWhere` / `applyPetVisibility` | Para **mascotas**: su refugio **OR** `refugioId IS NULL` (reportes públicos). |
| `scopedUserIds(user)` | IDs de los usuarios "del refugio": *staff* + adoptantes que postularon a sus mascotas. |
| `stampRefugioIfManaged(pet, user)` | Al crear/gestionar una mascota en estado gestionado, le estampa el `refugioId` del admin. |

### Niveles de visibilidad

```mermaid
%%{init: {'theme':'default'}}%%
flowchart TD
    Q{¿Quién consulta?}
    Q -->|Superadmin| ALL["Sin scope (gestiona la plataforma:<br/>Personas y Refugios)"]
    Q -->|Admin de refugio| SCOPE["Su refugio + reportes públicos (refugioId NULL)"]
```

- **Mascotas** usan *visibilidad* (propio refugio **OR** público), porque los perdidos/encontrados son comunitarios.
- **Adopciones, seguimientos, actividad** usan *scope estricto* (solo el refugio propio).
- **Superadmin:** `tenantScope` lo deja sin scope. En la práctica solo consulta la sección Personas (usuarios de toda la plataforma); no accede a las vistas operativas de los refugios.
- Las **mutaciones** (aprobar, rechazar, etc.) mantienen la convención existente del proyecto: la aislación se aplica en la capa de lectura/listado.

---

## 5. Row-Level Security (defensa en profundidad)

Además del scoping de aplicación, existe una capa RLS en PostgreSQL (migración `AddRowLevelSecurity`).

- Crea el rol de aplicación **`pets_app`** con políticas de tenant sobre `pet`, `adoption`, `seguimientos` y `activity`, más una política `pet_public_read` para reportes activos.
- El middleware **`tenantContext`** (`src/middleware/rls-context.ts`) corre cada request dentro de una transacción que hace `SET LOCAL ROLE "pets_app"` y fija `app.current_refugio` / `app.is_superadmin` con `set_config(...)`. Así, aunque un query olvide el scope, Postgres filtra igual.
- Está **desactivada por defecto** y se enciende con la variable `RLS_ENABLED=true` (el usuario de `DATABASE_URL` debe poder hacer `SET ROLE pets_app`). En `docker-compose.yml` el backend ya la trae en `true`.

| Variable | Propósito |
| :--- | :--- |
| `RLS_ENABLED` | Activa/desactiva el backstop de RLS. |
| `RLS_APP_ROLE` | Rol de aplicación al que se hace `SET ROLE` (default `pets_app`). |

---

## 6. Autenticación y endpoints

- El **JWT** incluye el claim `refugio_id`, del que se deriva el `refugioId` del `AuthUser`.
- `requireRefugioAdmin` (vistas operativas: dashboard, mascotas, adopciones, etc.) → **solo admin de refugio**.
- `requireAdmin` (Personas / gestión de usuarios) → **admin y superadmin**.
- `requireSuperadmin` → ABM de refugios.

| Método | Ruta | Acceso |
| :--- | :--- | :--- |
| `GET` | `/refugios/public` | Público |
| `GET` | `/refugios/mine` | Autenticado (refugio del usuario) |
| `GET` | `/refugios` | Superadmin |
| `POST` | `/refugios` | Superadmin |
| `PUT` | `/refugios/:id` | Superadmin |

---

## 7. Frontend

- El tipo `User` incorpora `refugioId`; el rol `superadmin` se distingue de `admin`.
- El **superadmin solo ve las secciones Personas y Refugios**: el sidebar filtra el resto y el layout del panel lo redirige si intenta entrar por URL a otra sección.
- El **admin de refugio** ve el nombre de su refugio en el topbar (solo lectura) y todas sus secciones operativas (dashboard, mascotas, adopciones, etc.), acotadas a su refugio por el backend.

---

## 8. Datos de ejemplo (seed)

El seed crea dos refugios de demostración — **Refugio Morón** y **Refugio Hurlingham** — y, al final del proceso (una vez creadas todas las mascotas, incluidas las históricas), reparte entre ambos las mascotas en estados gestionados; adopciones y seguimientos heredan el refugio de su mascota. Los reportes públicos (perdidos/encontrados) quedan con `refugioId = NULL`.

---

*← [Documento de Arquitectura](Documento-de-Arquitectura) | [Home](Home)*
