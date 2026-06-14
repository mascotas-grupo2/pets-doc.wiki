# 🏗️ Documento de Arquitectura

## 1. Visión General

El sistema utiliza una arquitectura de **tres capas desacopladas**, orquestadas con Docker y expuestas de forma segura mediante un proxy reverso Nginx con HTTPS.

```
Usuario
   │
   ▼
┌───────────────────────────────┐
│ Nginx Reverse Proxy + HTTPS   │
│ localdev.me (mkcert)          │
└──────────────┬────────────────┘
               │
    ┌──────────┼──────────┬───────────┐
    ▼          ▼          ▼           ▼

pets.       backend.    auth.      minio.
localdev.me localdev.me localdev.me localdev.me

    │          │          │           │
    ▼          ▼          ▼           ▼

 Next.js    Backend     Keycloak    MinIO
    │
    ▼
 PostgreSQL
```

---

## 2. Stack Tecnológico

| Capa | Tecnología | Rol |
| :--- | :--- | :--- |
| Frontend | Next.js | UI reactiva + Proxy interno |
| Backend | Node.js + Express + TypeORM | API REST + lógica de negocio |
| Base de datos | PostgreSQL | Persistencia principal |
| Autenticación | Keycloak 25 | SSO / Gestión de identidades y roles |
| Almacenamiento | MinIO | Fotos de mascotas (compatible S3) |
| Proxy reverso | Nginx | SSL termination + routing de dominios |
| Certificados locales | mkcert | HTTPS en desarrollo (auto-firmados de confianza) |
| Orquestación | Docker + Docker Compose | Gestión y aislamiento de servicios |

---

## 3. Componentes Detallados

### 3.1 Frontend – Next.js con Proxy Interno

El frontend no expone las URLs del backend al navegador. Implementa un **proxy interno** en `/api/proxy` que actúa como BFF (Backend For Frontend).

**Responsabilidades:**
- Ofuscar las URLs reales del backend ante el cliente.
- **Manejo de Sesión Proactivo:** Si el backend devuelve un `401`, el proxy intenta automáticamente refrescar el `access_token` usando el `refresh_token` (vía Keycloak o el endpoint manual del backend) y reintenta la petición original.
- Firmar digitalmente el objeto de usuario (`signUserData`) usando `APP_SIGNATURE_SECRET` para prevenir manipulaciones client-side.
- Inyectar el `auth_token` en las cabeceras de cada request al backend, de forma transparente.
- **Aislamiento de Cookies:** Las cookies sensibles como `refresh_token` se marcan como `HttpOnly`, impidiendo que el JavaScript del cliente acceda a ellas.

### 3.2 Backend – Node.js + TypeORM

API REST que concentra toda la lógica de negocio.

**Responsabilidades:**
- Validación y procesamiento de datos de publicaciones de mascotas.
- Integración con MinIO para subida y gestión de imágenes.
- Geocodificación de direcciones a coordenadas (lat/long) usando Nominatim.
- Sincronización de usuarios con Keycloak (`/auth/sso-sync`).
- Envío de correos transaccionales mediante SMTP:
  - verificación de cuenta;
  - recuperación/restablecimiento de contraseña.

### 3.3 Keycloak 25 – SSO

Gestiona toda la autenticación del sistema mediante el **Authorization Code Flow**.

**Flujo de login:**
1. El usuario es redirigido a `auth.localdev.me`.
2. Keycloak devuelve un `code` al callback de Next.js (`/api/auth`).
3. Next.js intercambia el código por tokens de forma privada (Server-to-Server).
4. **Sincronización:** los datos del usuario se sincronizan con PostgreSQL en el primer login.
5. El Proxy de Next.js gestiona la persistencia de tokens en cookies seguras.

### 3.4 Nginx – Proxy Reverso con SSL

Punto de entrada único al sistema.

**Responsabilidades:**
- Terminación SSL con certificados generados por `mkcert`.
- Routing de requests hacia Next.js y Keycloak según el subdominio.
- Optimización de Buffers: Configurado con `proxy_buffer_size 128k` para soportar cabeceras grandes producidas por JWTs extensos en cookies.
- Pasa cabeceras `X-Forwarded-*` críticas para la correcta generación de URLs en Keycloak.

### 3.5 MinIO – Almacenamiento de Imágenes

Almacenamiento de objetos compatible con S3.

- Convención de Nombres: Las imágenes se guardan con el formato `report-{timestamp}-{rand}.ext` para garantizar unicidad.
- Las imágenes tienen política pública de lectura, accesibles vía el proxy de Next.js.
- Las URLs de origen están protegidas; el acceso externo siempre pasa por el proxy.

### Servicios adicionales

El backend incorpora:

- Validación JWT propia.
- Integración OAuth2/OpenID Connect mediante Keycloak.
- WebSockets para mensajería en tiempo real.
- Integración SMTP para:
  - verificación de cuenta;
  - recuperación de contraseña;
  - notificaciones futuras.
- Gestión de imágenes mediante MinIO.

### Buckets

| Bucket | Uso |
|----------|----------|
| report-images | Fotos de mascotas |
| profile | Imágenes de perfil |
---

## 4. Modelo de Datos (Entidades Principales)

```
User
 ├── id
 ├── email
 ├── name
 ├── role: (user | admin)
 ├── adopter: boolean
 ├── emailVerified: boolean
 └── photo

 Pet
 ├── id
 ├── name
 ├── description
 ├── photo
 ├── photos[]
 ├── animalTypeId
 ├── sexId
 ├── breed
 ├── ageMonths
 ├── color
 ├── weightKg
 ├── heightCm
 ├── location
 ├── latitud
 ├── longitud
 ├── reward
 ├── hasCollar
 ├── hasTag
 ├── microchipped
 ├── vaccinated
 ├── neutered
 ├── friendlyWithKids
 ├── friendlyWithPets
 ├── activityLevelId
 ├── trained
 ├── statusId (perdido | encontrado | en tránsito | en tratamiento médico | en adopción | adoptado)
 ├── medicalStatusId (sano | en evaluación | en tratamiento | post-operatorio | recuperándose | crítico)
 ├── reportStatusId
 └── viewsCount

Adoption
 ├── id
 ├── userId
 ├── petId
 ├── datos del postulante
 ├── preferencias y condiciones del hogar
 └── createdAt

PetNote
 ├── id
 ├── petId
 ├── authorId / authorName
 ├── text
 ├── kind: (general | medica | adopcion)
 └── createdAt
```

---

## Roles del sistema

El sistema posee tres tipos de usuario:

### Usuario

Puede:

- Registrarse e iniciar sesión.
- Publicar mascotas perdidas.
- Publicar mascotas encontradas.
- Comentar publicaciones.
- Contactar administradores.
- Consultar publicaciones.

### Adoptante

Es un usuario que completó una solicitud de adopción.

Además de las funcionalidades de Usuario puede:

- Solicitar adopciones.
- Participar en evaluaciones.
- Recibir seguimientos.
- Mantener comunicación con el refugio durante el proceso de adopción.

### Administrador

Gestiona la operación del refugio.

Puede:

- Gestionar usuarios.
- Gestionar publicaciones.
- Aprobar o rechazar adopciones.
- Programar seguimientos.
- Moderar comentarios.
- Gestionar estados de mascotas.
- Comunicarse con usuarios y adoptantes.

## Arquitectura lógica

La aplicación está organizada en cuatro dominios principales:

### Gestión de Usuarios

Responsable de:

- Registro
- Login
- Roles
- Perfil
- Recuperación de contraseña

Entidad principal:

- User

### Gestión de Mascotas

Responsable de:

- Mascotas perdidas
- Mascotas encontradas
- Mascotas en refugio
- Mascotas en adopción

Entidad principal:

- Pet

### Gestión de Adopciones

Responsable de:

- Solicitudes
- Compatibilidad
- Evaluaciones
- Decisiones administrativas

Entidad principal:

- Adoption

### Gestión de Seguimientos

Responsable de:

- Visitas
- Entrevistas
- Llamados
- Controles posteriores a la adopción

Entidad principal:

- Followup

## 5. Variables de Entorno Críticas

| Variable | Propósito |
| :--- | :--- |
| `APP_SIGNATURE_SECRET` | Llave para firmar el objeto de usuario en el BFF Proxy. |
| `KC_PROXY_HEADERS` | `xforwarded` — permite que Keycloak acepte el proxy Nginx. |
| `NODE_TLS_REJECT_UNAUTHORIZED` | `0` en desarrollo (certificados auto-firmados de mkcert). |
| `DATABASE_URL` | Cadena de conexión a PostgreSQL. |
| `MINIO_ENDPOINT` | URL interna de MinIO. |
| `SMTP_HOST` / `SMTP_USER` / `SMTP_PASS` | Credenciales para el envío de correos (Gmail). |
| `DOMAIN_FRONTEND` | Dominio frontend |
| `DOMAIN_BACKEND` | Dominio backend |
| `DOMAIN_KEYCLOAK` | Dominio Keycloak |
| `DOMAIN_MINIO` | Dominio MinIO |
| `BACKEND_URL` | URL interna del backend |
| `MINIO_BUCKET` | Bucket mascotas |
| `MINIO_PROFILE_BUCKET` | Bucket perfiles |
| `WS_BACKEND_URL` | WebSockets |
| `SMTP_*` | Correo transaccional |
| `CORS_ORIGIN` | Orígenes permitidos |

---

## 6. Decisiones de Arquitectura

| Decisión | Alternativa considerada | Motivo |
| :--- | :--- | :--- |
| Keycloak como SSO | Auth.js / JWT propio | Gestión robusta de sesiones, roles y estándar OAuth2/OIDC |
| BFF Proxy en Next.js | Exponer backend directo | Seguridad: oculta URLs y gestiona tokens server-side |
| MinIO para imágenes | Disco local / Cloudinary | Auto-hosteable, compatible con S3, sin costos externos |
| Nominatim para geocoding | Google Maps API | Gratuito, sin necesidad de API key externa |
| Docker Compose | Kubernetes | Menor complejidad para desarrollo y entregas académicas |
| PostgreSQL | MongoDB | Modelo relacional más adecuado para los datos del dominio |

## Infraestructura Docker

La plataforma se ejecuta mediante Docker Compose.

Servicios desplegados:

- postgres
- backend
- frontend
- keycloak
- minio
- minio-init
- reverse_proxy

Redes:

- internal_network
- external_network

---

*← [Documento de Visión](Documento-de-Vision) | [Preparación del Entorno →](Preparacion-de-Entorno)*
