# 🚀 Entrega 2

## 1. Roles

El sistema contempla tres tipos de usuario.

```mermaid
flowchart LR
    U[Usuario]
    A[Adoptante]
    ADM[Administrador]

    U -->|solicita adopción| A

    U --> U1[Publicar mascotas]
    U --> U2[Comentar publicaciones]
    U --> U3[Comunicarse con administradores]

    A --> A1[Todo lo de Usuario]
    A --> A2[Completar solicitudes de adopción]
    A --> A3[Participar en evaluaciones]
    A --> A4[Recibir seguimientos]

    ADM --> M1[Gestionar usuarios]
    ADM --> M2[Gestionar mascotas]
    ADM --> M3[Aprobar adopciones]
    ADM --> M4[Programar seguimientos]
    ADM --> M5[Moderar comentarios]
```

---

## 2. Funcionalidades implementadas

### Gestión de usuarios

- Registro.
- Inicio de sesión.
- Recuperación de contraseña.
- Gestión de perfil.
- Roles.

### Gestión de mascotas

- Publicación de mascotas perdidas.
- Publicación de mascotas encontradas.
- Gestión de fotografías.
- Consulta de publicaciones.

### Gestión de adopciones

- Solicitud de adopción.
- Evaluación administrativa.
- Cálculo de compatibilidad.
- Aprobación o rechazo.

### Gestión de comentarios

- Publicación de comentarios.
- Moderación por parte del creador de la publicación.

### Gestión de seguimientos

- Programación de visitas.
- Programación de entrevistas.
- Programación de controles.

---

## 3. Modelo de datos

Entidades principales: `User`, `Pet`, `Adoption`, `Followup`, `Comment`, `Message`, `Notification`, `CatalogValue`.

```mermaid
erDiagram
    USER ||--o{ PET : publica
    USER ||--o{ ADOPTION : solicita
    USER ||--o{ COMMENT : escribe
    USER ||--o{ FOLLOWUP : participa
    USER ||--o{ MESSAGE : envía

    PET ||--o{ COMMENT : recibe
    PET ||--o{ FOLLOWUP : genera
    PET ||--o{ ADOPTION : recibe

    ADOPTION ||--o{ FOLLOWUP : genera

    USER {
        int id PK
        string name
        string email
        int roleId
        bool adopter
        int statusId
    }

    PET {
        uuid id PK
        int userId FK
        int statusId
        int animalTypeId
        int reportStatusId
    }

    ADOPTION {
        int id PK
        int userId FK
        uuid petId FK
        int statusId
        float compatibilityScore
    }

    FOLLOWUP {
        int id PK
        uuid petId FK
        int userId FK
        int typeId
        int statusId
    }

    COMMENT {
        uuid id PK
        uuid petId FK
        int userId FK
        bool approved
    }

    MESSAGE {
        int id PK
        int senderId FK
        int receiverId FK
        int statusId
    }
```

---

### 4.Arquitectura lógica

La aplicación está organizada en cuatro dominios principales.

```mermaid
flowchart TD
    subgraph Usuarios["Gestión de Usuarios"]
        U1[Registro]
        U2[Login]
        U3[Roles]
        U4[Perfil]
        U5[Recuperación de contraseña]
        UE["Entidad: User"]
    end

    subgraph Mascotas["Gestión de Mascotas"]
        M1[Mascotas perdidas]
        M2[Mascotas encontradas]
        M3[Mascotas en refugio]
        M4[Mascotas en adopción]
        ME["Entidad: Pet"]
    end

    subgraph Adopciones["Gestión de Adopciones"]
        A1[Solicitudes]
        A2[Compatibilidad]
        A3[Evaluaciones]
        A4[Decisiones administrativas]
        AE["Entidad: Adoption"]
    end

    subgraph Seguimientos["Gestión de Seguimientos"]
        S1[Visitas]
        S2[Entrevistas]
        S3[Llamados]
        S4[Controles post adopción]
        SE["Entidad: Followup"]
    end

    Usuarios --> Mascotas
    Mascotas --> Adopciones
    Adopciones --> Seguimientos
```

---

## 5. Ciclo de vida de una mascota

```mermaid
stateDiagram-v2
    [*] --> Perdida
    [*] --> Encontrada

    Perdida --> Encontrada : hallada
    Perdida --> EnRefugio : refugio la recibe
    Perdida --> DevueltaAlDueno : dueño identificado

    Encontrada --> EnRefugio : ingresa al refugio
    Encontrada --> EnAdopcion : disponible directamente
    Encontrada --> DevueltaAlDueno : dueño la reclama

    EnRefugio --> EnAdopcion : apta para adopción
    EnRefugio --> DevueltaAlDueno : dueño identificado

    EnAdopcion --> Adoptada : adopción aprobada
    EnAdopcion --> DevueltaAlDueno : dueño la reclama

    Adoptada --> Seguimiento : seguimiento post-adopción
    Adoptada --> EnRefugio : reingreso excepcional

    DevueltaAlDueno : Devuelta al dueño
    EnRefugio : En refugio
    EnAdopcion : En adopción
```

### Tabla de estados

| Estado            | Descripción                                                            |
| ----------------- | ---------------------------------------------------------------------- |
| Perdida           | Reportada por su dueño como desaparecida                               |
| Encontrada        | Hallada por un usuario, sin dueño identificado aún                     |
| En refugio        | Bajo cuidado del refugio                                               |
| En adopción       | Disponible para recibir solicitudes                                    |
| Adoptada          | Asignada a un adoptante aprobado                                       |
| Devuelta al dueño | Dueño identificado, publicación cerrada _(planificado para Entrega 3)_ |

---

## 6. Flujo de solicitud de adopción

```mermaid
flowchart TD
    A[Usuario completa formulario] --> B[Registro Adoption creado]
    B --> C[Usuario pasa a estado Adoptante]
    C --> D[Revisión administrativa]
    D --> E[Contacto inicial con adoptante]
    E --> F[Seguimientos programados\nvisitas · entrevistas · llamados]
    F --> G{Decisión del refugio}

    G -->|Aprobada| H[Adopción concretada]
    H --> I[Seguimientos post-adopción]

    G -->|Rechazada| J[Solicitud rechazada]
    J --> K[Mascota vuelve a En adopción]
```

### Estados de adopción

| Código | Estado    | Descripción                       |
| ------ | --------- | --------------------------------- |
| 1201   | ADOPCION  | Adopción completada               |
| 1202   | TRANSITO  | En evaluación o tránsito temporal |
| 1203   | CANCELADO | Cancelada por adoptante o refugio |
| 1204   | RECHAZADA | Rechazada por el refugio          |
| 1205   | PENDIENTE | En espera de validación           |

---

## 7. Flujo de comentarios

```mermaid
flowchart TD
    A[Usuario comenta] --> B[Comentario pendiente]
    B --> C[Revisión del creador de la publicación]

    C -->|Aprueba| D[Comentario visible]
    C -->|Rechaza| E[Comentario oculto]
```

---

## 8. Estado actual del proyecto

Actualmente se encuentran implementados:

| Módulo                     | Estado                     |
| -------------------------- | -------------------------- |
| Gestión de usuarios        | ✅ Implementado            |
| Gestión de mascotas        | ✅ Implementado            |
| Gestión de adopciones      | ✅ Implementado            |
| Gestión de comentarios     | ✅ Implementado            |
| Gestión de seguimientos    | ✅ Implementado            |
| Estado "Devuelta al dueño" | 🔜 Planificado — Entrega 3 |

---

## 9. Mejoras identificadas

Durante el análisis funcional se detectó la necesidad de incorporar un nuevo estado:

**Devuelta al dueño**

Permitirá registrar correctamente la finalización de casos de mascotas perdidas o encontradas cuando el propietario es identificado.

Casos de uso que cubre:

- Mascota perdida recuperada por su propietario.
- Mascota encontrada reclamada por su propietario.
- Mascota alojada temporalmente en refugio que recupera propietario.

Comportamiento esperado al activar este estado:

- Cierra la publicación.
- Cancela procesos de adopción abiertos.
- Cancela seguimientos pendientes relacionados con adopción.
- Conserva el historial.

La implementación queda planificada para la **Entrega 3**.

---

## 10. Conclusiones

La aplicación cuenta actualmente con los módulos principales necesarios para la gestión de mascotas perdidas, encontradas y adopciones.

La próxima iteración se enfocará en completar el ciclo de vida de las mascotas mediante la incorporación del estado "Devuelta al dueño" y mejoras asociadas al flujo de recuperación.

_← [Entrega 1](Entrega-1) | [Home](Home)_
