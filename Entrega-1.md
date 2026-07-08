# Entrega 1

Esta página reúne el estado de la primera entrega del proyecto. En ella se detallan las funcionalidades ya implementadas, las decisiones técnicas que las respaldan y el trabajo que queda pendiente de cara a la siguiente iteración.

---

## 1. Objetivo de la Entrega

El propósito de esta entrega es demostrar la viabilidad técnica del proyecto a través de un prototipo funcional. Para ello, se buscó cubrir los flujos más críticos del sistema: la autenticación de usuarios, la visualización de mascotas y una postulación básica para adopción. Estos tres pilares permiten validar que la arquitectura elegida sostiene el recorrido esencial de la plataforma.

---

## 2. Funcionalidades Implementadas

### Registro, login y seguridad de cuenta
Cualquier persona puede crear una cuenta completando un formulario sencillo con su nombre, correo electrónico y contraseña. A partir de ahí, se activa un recorrido de autenticación pensado para resguardar la seguridad de la cuenta desde el primer momento.

El flujo de autenticación contempla:
- Hash de contraseña en backend.
- Envío de correo de verificación.
- Bloqueo de login hasta verificar el email.
- Inicio de sesión manual con email y contraseña.
- Inicio de sesión mediante SSO con Keycloak/Google.
- Recuperación y restablecimiento de contraseña por email.

### Mascotas y reportes
El usuario puede explorar las publicaciones activas y acceder al detalle de cada mascota. Además, cuenta con la posibilidad de reportar una mascota mediante un proceso guiado que ordena la carga de información paso a paso.

El flujo de reporte comprende:
- Formulario tipo Wizard (paso a paso).
- Datos generales de la mascota.
- Fotos múltiples.
- Datos de contacto.
- Ubicación con mapa/autocomplete.
- Subida de imágenes a MinIO.
- Geocodificación con Nominatim para guardar coordenadas.

### Adopción
El usuario interesado puede iniciar y completar una solicitud de adopción, dejando registrada su intención de dar un hogar a una mascota concreta.

El flujo implementado permite:
- Completar datos personales y condiciones del hogar.
- Asociar la solicitud a una mascota mediante `petId` cuando se inicia desde una publicación.
- Marcar al usuario como adoptante al finalizar el formulario.

### Panel de administración
La sección de administración se encuentra implementada tanto en el frontend como en el backend, lo que habilita una gestión integral de la plataforma desde un mismo espacio.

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

- [] Lógica de aceptación/rechazo de solicitudes de adopción.
- [] Gestión completa de solicitudes de adopción desde administración/refugio.
- [] WebSockets.
- [] Notificaciones por email al aceptar/rechazar una solicitud.
- [] Mensajería interna entre usuario y refugio.
- [] Historias.

---


*← [Preparación del Entorno](Preparacion-de-Entorno) | [Home](Home)*
