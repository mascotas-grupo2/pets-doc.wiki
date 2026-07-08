# Documento de Visión

## 1. Descripción General

**Huellitas Unidas** es una aplicación web concebida con un doble propósito. Por un lado, busca facilitar el proceso de adopción de mascotas para los usuarios comunes, acercándolos a los animales que esperan un hogar. Por otro, funciona como una plataforma de gestión interna para los refugios y organizaciones que dan animales en adopción, ordenando y centralizando su trabajo diario.

---

## 2. Motivación

Al observar el funcionamiento de distintas instituciones y agrupaciones que dan animales en adopción, se identificó una problemática recurrente: la información se encuentra dispersa. En la mayoría de los casos, los datos viven en grupos de redes sociales o en archivos internos de difícil acceso, lo que dificulta tanto la tarea de los refugios como la búsqueda de los potenciales adoptantes.

Este proyecto surge, entonces, como una respuesta a esa necesidad. Su objetivo central es **mejorar la situación de los animales ayudando a quienes los ayudan**, brindándoles a los refugios una herramienta que ordene su gestión y, al mismo tiempo, dé mayor visibilidad a las mascotas disponibles.

---

## 3. Usuarios del Sistema

### Usuario Adoptante
Es el usuario regular de la aplicación: aquella persona que ingresa a la plataforma con la intención de encontrar una mascota para adoptar.

**Puede:**
- Registrarse e iniciar sesión en la plataforma.
- Ver el listado de mascotas disponibles y filtrarlas.
- Ver el detalle de una publicación y sus datos.
- Postularse como adoptante de una mascota publicada.

### Usuario Base
Persona que participa activamente en la comunidad, ya sea reportando mascotas perdidas o consultando las publicaciones existentes para colaborar en su búsqueda.

**Puede:**
- Consultar publicaciones de mascotas perdidas.
- Reportar una mascota perdida con fotos, ubicación y datos de contacto.
- Aportar información útil para facilitar el reencuentro con su familia.

### Usuario Refugio
Organización o institución que utiliza la plataforma como software de control para administrar sus animales y sus procesos de adopción.

**Puede además:**
- Publicar mascotas con nombre, descripción, especie, edad e imágenes.
- Gestionar sus publicaciones (editar, activar, desactivar).
- Ver y gestionar las solicitudes de adopción recibidas.
- Llevar el seguimiento del estado de cada mascota (disponible, en proceso, adoptada).

### Administrador
Rol interno con acceso completo al sistema, encargado de la supervisión general y del correcto funcionamiento de la plataforma.

**Puede además:**
- Supervisar usuarios y publicaciones.
- Gestionar el ciclo de vida de cada proceso de adopción.

---

## 4. Casos de Uso Principales

| Caso de uso | Actor | Descripción |
| :--- | :--- | :--- |
| Registro de usuario | Adoptante / Refugio | Completar formulario con datos básicos (nombre, email, contraseña). |
| Inicio de sesión | Todos | Autenticarse con email/usuario y contraseña, o mediante SSO. |
| Ver publicaciones | Adoptante | Explorar la lista de mascotas disponibles en la plataforma. |
| Ver detalle de mascota | Adoptante | Acceder a la información completa de una publicación. |
| Reportar mascota perdida | Usuario Base | Publicar un reporte con datos, fotos, ubicación y contacto. |
| Consultar mascotas perdidas | Usuario Base / Adoptante | Buscar publicaciones activas y filtrar por tipo, ubicación u otros datos. |
| Postularse para adoptar | Adoptante | Expresar interés en adoptar una mascota publicada. |
| Publicar mascota | Refugio | Dar de alta una mascota con sus datos e imágenes. |
| Gestionar publicaciones | Refugio | Ver, editar y filtrar las publicaciones propias. |
| Gestionar solicitudes | Refugio | Revisar las postulaciones recibidas y decidir sobre ellas. |
| Actualizar estado de mascota | Refugio / Administrador | Cambiar el estado de una mascota y registrar notas de seguimiento. |

---

## 5. Alcance del Proyecto

### Dentro del alcance
- Registro e inicio de sesión de usuarios (manual + SSO con Google/Keycloak).
- Publicación de mascotas con gestión de imágenes (MinIO) y geocodificación (Nominatim).
- Sistema de postulaciones para adopción.
- Panel de gestión para usuarios refugio.
- Autenticación segura con roles diferenciados.

### Fuera del alcance (por ahora)
- Aplicación móvil nativa.
- Sistema de pagos o donaciones.
- Integración directa con redes sociales.
- Notificaciones y mensajería básica entre adoptante y refugio.
---

## 6. Roadmap de Alto Nivel

| Entrega | Objetivo |
| :--- | :--- |
| **Entrega 1 (PoC)** | Registro, login, SSO, listado de mascotas, reporte con imágenes y geocodificación. |
| **Entrega 2** | Verificación de email, recuperación de contraseña, panel admin de usuarios/mascotas, roles y seguimiento con notas. |
| **Entrega 3** | Gestión completa de solicitudes de adopción, estados de solicitud, cierre formal de avisos y vista geográfica de reportes. |
| **Futuro** | Notificaciones en tiempo real, mensajería interna, app móvil, donaciones y mejoras de comunicación con refugios. |

---

*← [Home](Home) | [Documento de Arquitectura →](Documento-de-Arquitectura)*
