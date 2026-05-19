# 🚀 Entrega 1

Esta página documenta el estado de la primera entrega del proyecto: las funcionalidades implementadas, las decisiones tomadas y lo que queda pendiente para la siguiente iteración.

---

## 1. Objetivo de la Entrega

Demostrar la viabilidad técnica del proyecto con un prototipo funcional que cubra los flujos más críticos: autenticación, visualización de mascotas y postulación básica para adopción.

---

## 2. Diagrama de Casos de Uso

> _(Insertar imagen del diagrama aquí)_
>
> Podés subirla al repo con `git add` y referenciarla así:
> `![Diagrama de casos de uso](./assets/diagrama-cu-entrega1.png)`

---

## 3. Funcionalidades Implementadas

### ✅ Registro, login y seguridad de cuenta
El usuario puede registrarse completando un formulario con nombre, email y contraseña.

El flujo de autenticación incluye:
- Hash de contraseña en backend.
- Envío de correo de verificación.
- Bloqueo de login hasta verificar el email.
- Inicio de sesión manual con email y contraseña.
- Inicio de sesión mediante SSO con Keycloak/Google.
- Recuperación y restablecimiento de contraseña por email.

### ✅ Mascotas y reportes
El usuario puede consultar publicaciones activas y ver el detalle de cada mascota.

El flujo de reporte incluye:
- Formulario tipo Wizard (paso a paso).
- Datos generales de la mascota.
- Fotos múltiples.
- Datos de contacto.
- Ubicación con mapa/autocomplete.
- Subida de imágenes a MinIO.
- Geocodificación con Nominatim para guardar coordenadas.

### ✅ Adopción
El usuario puede completar una solicitud de adopción.

El flujo implementado permite:
- Completar datos personales y condiciones del hogar.
- Asociar la solicitud a una mascota mediante `petId` cuando se inicia desde una publicación.
- Marcar al usuario como adoptante al finalizar el formulario.

### ✅ Panel de administración
La sección de administración está implementada en frontend y backend.

Incluye:
- Panel de usuarios con búsqueda, filtros, paginación y cambio de rol.
- Panel de mascotas con búsqueda y filtro por estado.
- Edición de datos de la mascota.
- Cambio de estado de publicación y estado médico.
- Notas de seguimiento por mascota.

---

## 4. Decisiones Técnicas Tomadas en Esta Entrega

| Decisión | Detalle |
| :--- | :--- |
| SSO con Keycloak desde el inicio | Se priorizó montar la autenticación correctamente para no tener que migrarla después. |
| HTTPS local con mkcert + Nginx | Necesario para que Keycloak funcione en desarrollo sin excepciones de seguridad. |
| MinIO como almacenamiento | Se utiliza para almacenar las imágenes asociadas a las publicaciones de mascotas. |
| TypeORM con PostgreSQL | Modelo relacional, mejor adaptado al dominio de usuarios, mascotas y solicitudes. |

---

## 5. Pendiente para la Entrega 2

- [ ] Lógica de aceptación/rechazo de solicitudes de adopción.
- [ ] Gestión completa de solicitudes de adopción desde administración/refugio.
- [ ] WebSockets.
- [ ] Notificaciones por email al aceptar/rechazar una solicitud.
- [ ] Mensajería interna entre usuario y refugio.
- [ ] Historias.

---


*← [Preparación del Entorno](Preparacion-de-Entorno) | [Home](Home)*
