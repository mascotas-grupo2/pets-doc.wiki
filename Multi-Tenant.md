# Arquitectura Multi-Tenant (Refugios)

## 1. Qué resuelve

En sus orígenes, la plataforma operaba como un único refugio. La arquitectura **multi-tenant** cambia ese esquema y permite que **varios refugios convivan en una misma instancia** de la aplicación: cada uno ve y gestiona **solo sus propios datos**, mientras que los **reportes públicos de la comunidad** —las mascotas perdidas y encontradas— siguen siendo visibles de forma transversal para todos.

En este modelo, un "tenant" es un **refugio**, y el aislamiento entre ellos se apoya en dos capas independientes:

1. **Capa de aplicación** — helpers de scoping en los controladores (siempre activa).
2. **Row-Level Security (RLS) de PostgreSQL** — defensa en profundidad a nivel de base de datos (opcional, activable por variable de entorno).

---

## 2. Roles

El esquema multi-tenant suma un nuevo rol, el de **superadmin**, que se ubica por encima del administrador de refugio y se ocupa de la gestión de la plataforma en su conjunto.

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

> El **adoptante** no es un rol aparte, sino un estado del Usuario: el de quien completó una solicitud de adopción.

---

## 3. Modelo de datos

El modelo incorpora la entidad **Refugio** y, en cada una de las entidades que un refugio puede gestionar, una columna `refugioId` (FK, *nullable*) que las vincula con su refugio de origen.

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

La regla central del aislamiento vive en `pets-backend/src/lib/tenant.ts`. En lugar de leer la tabla completa, toda consulta que hace un administrador pasa primero por estos helpers, que se encargan de acotar los resultados a lo que ese usuario tiene permitido ver.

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

- Las **mascotas** se rigen por *visibilidad* (el propio refugio **OR** lo público), ya que los reportes de perdidos y encontrados son de alcance comunitario.
- Las **adopciones, los seguimientos y la actividad** aplican un *scope estricto*: se limitan al refugio propio, sin excepciones.
- El **superadmin** queda sin scope, porque `tenantScope` no le impone restricción alguna. En la práctica, sin embargo, solo consulta la sección Personas —los usuarios de toda la plataforma— y no accede a las vistas operativas de los refugios.
- Las **mutaciones** (aprobar, rechazar y demás) respetan la convención ya vigente en el proyecto: el aislamiento se aplica en la capa de lectura y listado.

---

## 5. Row-Level Security (defensa en profundidad)

Por encima del scoping de aplicación, el sistema suma una segunda barrera: una capa de RLS en PostgreSQL, introducida por la migración `AddRowLevelSecurity`.

- Crea el rol de aplicación **`pets_app`** con políticas de tenant sobre `pet`, `adoption`, `seguimientos` y `activity`, a las que se agrega una política `pet_public_read` para los reportes activos.
- El middleware **`tenantContext`** (`src/middleware/rls-context.ts`) envuelve cada request en una transacción que ejecuta `SET LOCAL ROLE "pets_app"` y fija `app.current_refugio` / `app.is_superadmin` mediante `set_config(...)`. De este modo, aun cuando un query olvide aplicar el scope, Postgres se encarga de filtrar por su cuenta.
- La capa viene **desactivada por defecto** y se enciende con la variable `RLS_ENABLED=true`; para ello, el usuario de `DATABASE_URL` debe poder ejecutar `SET ROLE pets_app`. En `docker-compose.yml`, el backend ya la trae activada en `true`.

| Variable | Propósito |
| :--- | :--- |
| `RLS_ENABLED` | Activa/desactiva el backstop de RLS. |
| `RLS_APP_ROLE` | Rol de aplicación al que se hace `SET ROLE` (default `pets_app`). |

---

## 6. Autenticación y endpoints

- El **JWT** incluye el claim `refugio_id`, a partir del cual se deriva el `refugioId` del `AuthUser`.
- `requireRefugioAdmin` protege las vistas operativas (dashboard, mascotas, adopciones, etc.) y habilita **solo al admin de refugio**.
- `requireAdmin` cubre la sección Personas y la gestión de usuarios, accesible tanto para el **admin como para el superadmin**.
- `requireSuperadmin` reserva el ABM de refugios exclusivamente para el superadmin.

| Método | Ruta | Acceso |
| :--- | :--- | :--- |
| `GET` | `/refugios/public` | Público |
| `GET` | `/refugios/mine` | Autenticado (refugio del usuario) |
| `GET` | `/refugios` | Superadmin |
| `POST` | `/refugios` | Superadmin |
| `PUT` | `/refugios/:id` | Superadmin |

---

## 7. Frontend

- El tipo `User` incorpora `refugioId` y distingue el rol `superadmin` del de `admin`.
- El **superadmin solo ve las secciones Personas y Refugios**: el sidebar oculta el resto y, si intenta entrar por URL a otra sección, el layout del panel lo redirige de vuelta.
- El **admin de refugio** ve el nombre de su refugio en el topbar —en modo de solo lectura— junto con todas sus secciones operativas (dashboard, mascotas, adopciones, etc.), que el backend ya se encarga de acotar a su refugio.

---

## 8. Datos de ejemplo (seed)

El seed genera dos refugios de demostración —**Refugio Morón** y **Refugio Hurlingham**— y, al cierre del proceso, una vez creadas todas las mascotas (incluidas las históricas), reparte entre ambos las que se encuentran en estados gestionados. Las adopciones y los seguimientos, por su parte, heredan el refugio de la mascota a la que pertenecen, mientras que los reportes públicos de perdidos y encontrados quedan con `refugioId = NULL`.

---

*← [Documento de Arquitectura](Documento-de-Arquitectura) | [Home](Home)*
