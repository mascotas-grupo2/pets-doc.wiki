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

### ✅ Registro de usuarios
El usuario puede registrarse en la aplicación completando un formulario con sus datos básicos:
- Nombre y apellido
- Nombre de usuario
- Edad
- Email
- Contraseña

El backend gestiona el hash de la contraseña y el envío de un correo de verificación.

### ✅ Inicio de sesión (Login)
El usuario puede autenticarse ingresando su email/usuario y contraseña.

La autenticación está integrada con **Keycloak** mediante SSO. El flujo completo incluye:
1. Redirección al proveedor de identidad (`auth.localdev.me`).
2. Intercambio de código por tokens (Server-to-Server).
3. Sincronización JIT del usuario en la base de datos local.

### ✅ Pantalla principal – Listado de mascotas
Al ingresar, el usuario ve un listado de las publicaciones activas en la plataforma. Cada publicación muestra:
- Foto de la mascota
- Nombre y especie
- Descripción breve
- Usuario/refugio que la publicó

### ✅ Detalle de publicación
Al hacer clic en una mascota, el usuario accede a la información completa:
- Todos los datos de la mascota
- Quién la publicó
- Botón para **postularse como adoptante**

### ✅ Reportar mascota (Nueva Mascota)
Flujo completo implementado (Frontend + Backend + MinIO):
- Formulario tipo Wizard (paso a paso).
- Nombre de la mascota
- Especie
- Descripción
- Edad (en años o meses)
- Estado de visibilidad (pública / privada)
- **Subida de múltiples imágenes:** Procesadas mediante `FileReader` en el cliente y persistidas en MinIO.
- **Geocodificación:** Integración con Nominatim para obtener coordenadas de la ubicación.

### 🔧 Panel de administración (solo frontend)
La sección de administración muestra:
- **Solicitudes de adopción** recibidas sobre las publicaciones propias.
- **Mis publicaciones**, con opciones de filtrado y acciones básicas.

> ⚠️ La lógica de gestión de solicitudes en el backend está pendiente para la Entrega 2.

---

## 4. Decisiones Técnicas Tomadas en Esta Entrega

| Decisión | Detalle |
| :--- | :--- |
| SSO con Keycloak desde el inicio | Se priorizó montar la autenticación correctamente para no tener que migrarla después. |
| HTTPS local con mkcert + Nginx | Necesario para que Keycloak funcione en desarrollo sin excepciones de seguridad. |
| MinIO como almacenamiento | Se configuró el servicio aunque la integración completa queda para la Entrega 2. |
| TypeORM con PostgreSQL | Modelo relacional, mejor adaptado al dominio de usuarios, mascotas y solicitudes. |

---

## 5. Pendiente para la Entrega 2

- [ ] Integración del formulario de nueva mascota con el backend y MinIO.
- [ ] Lógica de aceptación/rechazo de solicitudes de adopción.
- [ ] Panel de refugio completo con filtros y acciones sobre publicaciones.
- [ ] Diferenciación completa de roles (adoptante vs. refugio) en la UI.
- [ ] Notificaciones por email al aceptar/rechazar una solicitud.

---

## 6. Capturas de Pantalla

> _(Agregar capturas de la aplicación funcionando)_
>
> Ejemplo:
> ```
> ![Login](./assets/screenshot-login.png)
> ![Home](./assets/screenshot-home.png)
> ![Detalle mascota](./assets/screenshot-detalle.png)
> ```

---

*← [Preparación del Entorno](Preparacion-de-Entorno) | [Home](Home)*
