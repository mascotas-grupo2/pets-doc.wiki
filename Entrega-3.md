# Entrega 3

## 1. Novedades respecto a la Entrega 2

### Estado "Devuelta al dueño" — Implementado

Durante la Entrega 2 se detectó la necesidad de contar con este estado y se lo dejó planificado para una etapa posterior. En esta entrega, finalmente, se concreta su implementación y se integra al ciclo de vida de la mascota.

**Comportamiento al activar el estado:**
- Cierra la publicación.
- Cancela procesos de adopción abiertos.
- Cancela seguimientos pendientes relacionados con adopción.
- Conserva el historial completo.

**Casos de uso que cubre:**
- Mascota perdida recuperada por su propietario.
- Mascota rescatada por el refugio y reclamada por su propietario.
- Mascota alojada temporalmente en refugio que recupera propietario.

---

## 2. Roles

El sistema contempla tres tipos de usuario, con capacidades que se van acumulando: cada rol hereda lo que puede hacer el anterior y suma sus propias atribuciones.

```mermaid
%%{init: {'theme':'default'}}%%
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
    ADM --> M2[Gestionar publicaciones]
    ADM --> M3[Gestionar mascotas y estados]
    ADM --> M4[Aprobar / rechazar adopciones]
    ADM --> M5[Programar seguimientos]
    ADM --> M6[Moderar comentarios]
    ADM --> M7[Comunicarse con usuarios]
    ADM --> M8[Ver métricas y dashboard]
```

---

## 3. Funcionalidades implementadas

### Gestión de usuarios

- Registro.
- Inicio de sesión.
- Recuperación de contraseña.
- Gestión de perfil.
- Roles.

### Gestión de mascotas

- Publicación de mascotas perdidas.
- Avistamientos ("La vi") con mapa y recorrido del animal.
- Gestión de fotografías.
- Consulta de publicaciones.
- **Devuelta al dueño** — cierre de publicación cuando el propietario es identificado.

### Gestión de adopciones

- Solicitud de adopción.
- Evaluación administrativa.
- Cálculo de compatibilidad.
- Aprobación o rechazo.
- **Chat entre adoptante y refugio** durante el proceso de adopción.
- **Seguimiento post-adopción** con múltiples visitas programadas.

### Gestión de comentarios

- Publicación de comentarios.
- Moderación por parte del creador de la publicación.

### Gestión de seguimientos

- Programación de visitas.
- Programación de entrevistas.
- Programación de controles.
- **Seguimiento post-adopción** con visitas de control.

---

## 4. Modelo de datos

Entidades principales: `User`, `Pet`, `Adoption`, `Followup`, `Comment`, `Message`, `Notification`, `CatalogValue`.

```mermaid
%%{init: {'theme':'dark'}}%%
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
        int userId FK "responsable (admin)"
        int adopterUserId FK "adoptante (usuario, opcional)"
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

## 5. Arquitectura lógica

La aplicación se organiza en cuatro dominios principales que se encadenan de manera natural: la gestión de usuarios habilita la de mascotas, esta da lugar a las adopciones y, finalmente, cada adopción concretada abre la etapa de seguimientos.

```mermaid
%%{init: {'theme':'default'}}%%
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
        M2[Avistamientos 'La vi']
        M3[Mascotas en refugio]
        M4[Mascotas en adopción]
        M5[Devuelta al dueño]
        ME["Entidad: Pet"]
    end

    subgraph Adopciones["Gestión de Adopciones"]
        A1[Solicitudes]
        A2[Compatibilidad]
        A3[Evaluaciones]
        A4[Decisiones administrativas]
        A5[Chat adoptante-refugio]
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

## 6. Ciclo de vida de una mascota

```mermaid
%%{init: {'theme':'default'}}%%
stateDiagram-v2
    [*] --> Perdida : un usuario reporta su mascota perdida
    [*] --> EnRefugio : el refugio registra una mascota rescatada

    Perdida --> EnRefugio : el refugio la recupera / recibe
    Perdida --> DevueltaAlDueno : aparece y vuelve con su familia

    EnRefugio --> EnAdopcion : apta para adopción (se republica)
    EnRefugio --> DevueltaAlDueno : el dueño la reclama

    EnAdopcion --> Adoptada : adopción aprobada
    EnAdopcion --> DevueltaAlDueno : el dueño la reclama

    Adoptada --> [*] : seguimiento post-adopción

    DevueltaAlDueno : Devuelta al dueño
    EnRefugio : En refugio (publicación en pausa)
    EnAdopcion : En adopción

    note right of Perdida
        Los avistamientos ("La vi") aportan pistas
        y arman el recorrido del animal, pero NO
        cambian el estado de la publicación.
    end note
```

> **Nota sobre "Encontrada".** En la Entrega 3 se decidió eliminar el estado público **"Encontrada"**, ya que resultaba redundante. La información de que "alguien la vio" pasó a canalizarse mediante los **avistamientos** (botón **"La vi"**), que notifican al dueño y al refugio y, a la vez, van reconstruyendo el recorrido del animal. Recién cuando el refugio efectivamente recupera a la mascota, la publicación pasa a **"En refugio"** y queda **en pausa** (fuera del listado público) hasta que se la republica como **"En adopción"**.

### Tabla de estados

| Estado | Descripción |
| ----------------- | -------------------------------------------------------------------------------------------------------------------------------------- |
| Perdida | Reportada por su dueño como desaparecida. Recibe avistamientos ("La vi") de la comunidad. |
| En refugio | Recuperada y bajo cuidado del refugio (engloba _en tránsito_ y _en tratamiento médico_). **La publicación queda en pausa**, oculta del público, mientras se trata al animal. |
| En adopción | Apta y **republicada**: vuelve a ser pública para recibir solicitudes de adopción. |
| Adoptada | Asignada a un adoptante aprobado; inicia el seguimiento post-adopción. |
| Devuelta al dueño | Dueño identificado, publicación cerrada _Implementado en Entrega 3_ |

---

## 7. Flujo completo: desde la publicación hasta la adopción con seguimiento

El siguiente diagrama representa el caso de uso más complejo del sistema. Recorre el ciclo de vida completo de una mascota, desde el momento en que se la publica hasta que es adoptada e integra, además, la etapa de seguimiento post-adopción. Por su extensión, se lo organiza en cuatro fases sucesivas que se describen a continuación.

```mermaid
%%{init: {'theme':'neutral'}}%%
flowchart TD
    %% ═══════════════════════════════════════════════
    %% FASE 1: PUBLICACIÓN E INGRESO AL REFUGIO
    %% ═══════════════════════════════════════════════
    subgraph Fase1["Fase 1: Publicación, avistamientos e ingreso"]
        A[Usuario publica su mascota\ncomo Perdida] --> B[Visible en el listado público]
        B --> B2["La comunidad reporta avistamientos\ncon el botón 'La vi' (con mapa)\n→ notifica al dueño y al refugio\n→ arma el recorrido del animal"]
        B2 --> C{¿El refugio\nla recupera?}
        C -->|Sí| D[Ingresa al refugio\nEstado → En refugio\nPublicación EN PAUSA]
        C -->|Apareció y vuelve\ncon su familia| E[Devuelta al dueño\nFin del flujo]
        AA0[El refugio también puede\nregistrar una mascota rescatada\ndirectamente como En refugio] --> D
    end

    %% ═══════════════════════════════════════════════
    %% FASE 2: TRATAMIENTO MÉDICO
    %% ═══════════════════════════════════════════════
    subgraph Fase2["Fase 2: Tratamiento médico"]
        D --> F[Evaluación veterinaria inicial]
        F --> G[Tratamiento médico\nvacunación · desparasitación\ncastración · curación]
        G --> H{¿Está apta\npara adopción?}
        H -->|Sí| I[Estado → En adopción\nSe republica: vuelve al público]
        H -->|No| J[Continúa en refugio\ncon tratamiento]
        J --> G
    end

    %% ═══════════════════════════════════════════════
    %% FASE 3: SOLICITUD Y APROBACIÓN
    %% ═══════════════════════════════════════════════
    subgraph Fase3["Fase 3: Solicitud y aprobación"]
        I --> K[Usuario interesado ve la mascota]
        K --> L[Usuario completa formulario\nde solicitud de adopción]
        L --> M[Solicitud creada · Estado NUEVA]
        M --> N[Usuario pasa a estado Adoptante]
        N --> O[Inicia chat entre\nadoptante y refugio]
        O --> P[En evaluación\nel refugio revisa la solicitud\ny la compatibilidad]
        P --> PE[Entrevista pendiente\nchecklist mínimo: identidad + vivienda\n→ la publicación queda RESERVADA]
        PE --> Q{¿Avanza la adopción?}
    end

    %% ═══════════════════════════════════════════════
    %% FASE 4: SEGUIMIENTO POST-ADOPCIÓN
    %% ═══════════════════════════════════════════════
    subgraph Fase4["Fase 4: Aceptación y seguimiento post-adopción"]
        Q -->|Sí · checklist completo| R[Aceptada con seguimiento\nPublicación SUSPENDIDA\nSe agendan 3 seguimientos]
        Q -->|Descarta / no es para\neste adoptante| S[Descartada\nSe cancelan los seguimientos]
        S --> T[La mascota vuelve al público\nEstado → En adopción]
        T --> K

        R --> V[Seguimientos post-adopción\nvisitas de control a los 7, 30 y 90 días]
        V --> W{¿Cada seguimiento\nsale bien?}
        W -->|Se completan los 3| R2[Aceptada\nEstado mascota → Adoptada\nPublicación cerrada]
        R2 --> AD[✅ Proceso completado\nMascota adoptada exitosamente]
        W -->|Se rechaza un seguimiento| S
    end

    %% Estilos
    style A fill:#e1f5fe,stroke:#01579b
    style D fill:#fff3e0,stroke:#e65100
    style F fill:#fce4ec,stroke:#b71c1c
    style G fill:#fce4ec,stroke:#b71c1c
    style I fill:#e8f5e9,stroke:#1b5e20
    style L fill:#e1f5fe,stroke:#01579b
    style O fill:#f3e5f5,stroke:#4a148c
    style R fill:#e8f5e9,stroke:#1b5e20
    style AD fill:#e8f5e9,stroke:#1b5e20,color:#1b5e20
    style S fill:#ffebee,stroke:#b71c1c
    style E fill:#fff9c4,stroke:#f57f17
```

### Descripción del flujo

| Fase | Paso | Descripción |
| :--- | :--- | :--- |
| **1** | Publicación | Un usuario publica su mascota como **perdida**. La comunidad puede reportar **avistamientos** ("La vi", con mapa) que notifican al dueño y al refugio y arman el recorrido del animal, sin cambiar el estado. |
| **1** | Ingreso al refugio | Cuando el refugio recupera a la mascota, pasa a **"En refugio"** y la publicación **queda en pausa** (fuera del listado público). El refugio también puede registrar una mascota rescatada directamente como "En refugio". Si aparece el dueño, se cierra como **"Devuelta al dueño"**. |
| **2** | Tratamiento médico | En pausa, el refugio evalúa a la mascota y aplica los tratamientos necesarios (vacunación, castración, etc.). Los sub-estados _en tránsito_ y _en tratamiento médico_ también quedan fuera del público. |
| **2** | Apta para adopción | Una vez saludable, la mascota pasa a **"En adopción"** y **se republica** (vuelve a ser visible). |
| **3** | Solicitud | Un usuario interesado completa el formulario de solicitud de adopción y pasa a ser **adoptante**. |
| **3** | Chat | Se habilita un chat entre el adoptante y el refugio para coordinar detalles. |
| **3** | Evaluación (máquina de estados) | La solicitud avanza de forma **incremental**: _Nueva_ → _En evaluación_ → _Entrevista pendiente_ (con checklist mínimo, la publicación queda **reservada**) → _Aceptada con seguimiento_ (checklist completo) → _Aceptada_. En cualquier punto puede pasar a _Descartada_ y la mascota **vuelve a "En adopción"**. Detalle en la [sección 8](#8-flujo-de-solicitud-de-adopción-máquina-de-estados). |
| **4** | Seguimientos | Al pasar a **"Aceptada con seguimiento"** la **publicación queda suspendida** y se agendan automáticamente **3 seguimientos** post-adopción (a los **7, 30 y 90 días**), con el **admin como responsable** y el **usuario como adoptante**. |
| **4** | Finalización | **Al completar los 3 seguimientos**, la solicitud pasa automáticamente a **"Aceptada"**: la mascota queda **Adoptada** y la publicación se cierra. |
| **4** | Vuelta atrás | Si estando en **"Aceptada con seguimiento"** el admin considera que la mascota **no es para ese adoptante** —descartando la solicitud o **rechazando un seguimiento**—, la solicitud pasa a **Descartada**: se **cancelan los seguimientos** y la **publicación se re-activa** ("En adopción"), quedando disponible para otro adoptante. |

---

## 8. Flujo de solicitud de adopción (máquina de estados)

Cada solicitud avanza a través de una **máquina de estados incremental**: desde el panel de Solicitudes, el refugio la promueve **un paso a la vez**. El diseño impide saltear o retroceder estados —ante un intento de ese tipo, el backend responde `409`—, y algunas transiciones solo se habilitan una vez completado el **checklist de evaluación** del adoptante. Como salida excepcional, la solicitud puede pasar a **Descartada** en cualquier momento del proceso.

```mermaid
%%{init: {'theme':'default'}}%%
stateDiagram-v2
    [*] --> Nueva : el usuario envía la solicitud
    Nueva --> EnEvaluacion : el refugio toma la solicitud
    EnEvaluacion --> EntrevistaPendiente : checklist mínimo (identidad + vivienda)
    EntrevistaPendiente --> AceptadaConSeguimiento : checklist completo (5 ítems)
    AceptadaConSeguimiento --> Aceptada : al completar los 3 seguimientos
    Aceptada --> [*]

    Nueva --> Descartada
    EnEvaluacion --> Descartada
    EntrevistaPendiente --> Descartada
    AceptadaConSeguimiento --> Descartada : descartar o rechazar un seguimiento
    Descartada --> [*]

    Nueva : Nueva (el usuario pasa a Adoptante y se habilita el chat)
    EnEvaluacion : En evaluación
    EntrevistaPendiente : Entrevista pendiente — la publicación queda RESERVADA
    AceptadaConSeguimiento : Aceptada con seguimiento — publicación SUSPENDIDA · se agendan 3 seguimientos (7/30/90 días)
    Aceptada : Aceptada — al completar los 3 seguimientos · la mascota pasa a ADOPTADA
    Descartada : Descartada — si reservaba la mascota, vuelve a En adopción
```

### Estados de adopción

| Código | Estado | Descripción | Efecto al entrar |
| ------ | ------ | ----------- | ---------------- |
| 1201 | **Nueva** | Solicitud recién enviada. El usuario pasa a _Adoptante_ y se habilita el chat con el refugio. | — |
| 1202 | **En evaluación** | El refugio revisa la solicitud y la compatibilidad. | — |
| 1203 | **Entrevista pendiente** | Se coordina la entrevista. Requiere el **checklist mínimo** (identidad + vivienda). | La publicación queda **reservada** (oculta del público). |
| 1204 | **Aceptada con seguimiento** | Aprobada con plan de seguimiento. Requiere el **checklist completo** (5 ítems). | Se agendan automáticamente **3 seguimientos** (7, 30 y 90 días) y la **publicación queda suspendida** mientras corren. |
| 1205 | **Aceptada** | Adopción concretada: se alcanza **automáticamente al completar los 3 seguimientos**. | La mascota pasa a **Adoptada** y la publicación se cierra. |
| 1206 | **Descartada** | Rechazada o cancelada por el refugio (a mano o al **rechazar un seguimiento**). | Si tenía la mascota reservada, **vuelve a "En adopción"** y se cancelan los seguimientos pendientes. |

> **Checklist de evaluación del adoptante** (se completa en orden fijo): verificó identidad · consultó sobre vivienda · evaluó experiencia previa · revisó situación familiar · coordinó visita al hogar. Los dos primeros ítems habilitan la **entrevista**; recién con los cinco completos se habilita la **aceptación con seguimiento**.
>
> **Responsable vs. adoptante en los seguimientos.** Los 3 seguimientos post-adopción se crean con el **admin del refugio como responsable** y el **usuario como adoptante** (la persona interesada). Se trata de dos roles bien diferenciados, asignados a personas distintas, de modo que nunca se confunden entre sí.
>
> **Cierre y rechazo de los seguimientos.** Mientras los 3 seguimientos siguen en curso, la publicación permanece **suspendida** y no vuelve al listado público. Una vez que se **completan los 3**, la solicitud pasa **automáticamente** a **Aceptada** y la mascota queda **Adoptada**, con la publicación cerrada. Si, en cambio, el refugio **rechaza** alguno de los seguimientos, la solicitud pasa a **Descartada**: se cancelan los seguimientos restantes y la publicación se **re-activa** ("En adopción"), con lo que la mascota vuelve a estar disponible para otro adoptante (el seguimiento afectado queda registrado en estado **Rechazado**).

---

## 9. Flujo de comentarios

```mermaid
%%{init: {'theme':'dark'}}%%
flowchart TD
    A[Usuario comenta] --> B[Comentario pendiente]
    B --> C[Revisión del creador de la publicación]

    C -->|Aprueba| D[Comentario visible]
    C -->|Rechaza| E[Comentario oculto]
```

---

## 10. Estado actual del proyecto

| Módulo | Estado |
| -------------------------- | -------------------------- |
| Gestión de usuarios | Implementado |
| Gestión de mascotas | Implementado |
| Gestión de adopciones | Implementado |
| Gestión de comentarios | Implementado |
| Gestión de seguimientos | Implementado |
| Estado "Devuelta al dueño" | Implementado |
| Chat adoptante-refugio | Implementado |
| Seguimiento post-adopción | Implementado |

---

## 11. Conclusiones

Esta entrega permitió cerrar el ciclo de vida de las mascotas. La incorporación del estado "Devuelta al dueño" completó el conjunto de situaciones que el sistema debía contemplar y, en paralelo, se documentó el flujo integral que va desde la publicación inicial hasta la adopción con su correspondiente seguimiento post-adopción.

De este modo, el sistema abarca hoy todos los estados posibles de una mascota junto con los procesos asociados a cada uno: la publicación, el ingreso al refugio, el tratamiento médico, la adopción articulada con solicitud y chat, el seguimiento mediante visitas de control y, por último, la finalización exitosa del proceso o el reingreso en los casos excepcionales. Con estas piezas en su lugar, la plataforma queda en condiciones de acompañar el recorrido completo de un animal dentro del ámbito del refugio.

---

_← [Entrega 2](Entrega-2) | [Home](Home)_
