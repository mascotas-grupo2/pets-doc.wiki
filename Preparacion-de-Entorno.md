# ⚙️ Preparación del Entorno de Desarrollo
# Preparación de Entorno

Esta guía explica cómo clonar y levantar el proyecto completo en local, incluyendo HTTPS con certificados auto-firmados necesarios para que el SSO con Keycloak funcione correctamente.
Este documento describe los pasos necesarios para configurar el entorno de desarrollo y producción. La arquitectura utiliza un proxy inverso (Nginx) que depende de variables de entorno para gestionar los dominios y certificados.

---
## Configuración de Variables de Entorno (.env)

## 1. Requisitos Previos
Cree o edite el archivo `.env` en la raíz del proyecto y asegúrese de definir las siguientes variables. Estas serán utilizadas por Docker y la plantilla de Nginx (`default.conf.template`).

Asegurate de tener instaladas las siguientes herramientas antes de comenzar:
### Dominios y SSL

| Herramienta | Versión mínima | Verificar con |
| :--- | :--- | :--- |
| Docker | 24+ | `docker --version` |
| Docker Compose | 2.x (plugin) | `docker compose version` |
| Node.js | 18+ | `node --version` |
| mkcert | Última | `mkcert --version` |
| Git | Cualquier versión reciente | `git --version` |
```properties
# Dominios de los servicios
DOMAIN_FRONTEND=pets.localdev.me
DOMAIN_BACKEND=backend.localdev.me
DOMAIN_KEYCLOAK=auth.localdev.me
DOMAIN_MINIO=minio.localdev.me

---

## 2. Clonar los Repositorios

El proyecto está dividido en repositorios separados. Clonalos dentro de una misma carpeta raíz:

```bash
mkdir huellitas-unidas && cd huellitas-unidas

git clone https://github.com/huellitas-unidas/pets-front
git clone https://github.com/huellitas-unidas/pets-backend
#El pets-deployment debe estar como padre de las carpetas back y front
git clone https://github.com/huellitas-unidas/pets-deployment
# Rutas internas de certificados (mapeadas en el volumen de Docker)
SSL_CERT_PATH=/etc/nginx/certs/localdev.me.crt
SSL_KEY_PATH=/etc/nginx/certs/localdev.me.key
```

> ⚠️ Actualizá los nombres de repositorio según la organización real del proyecto.
> [!IMPORTANT]
> **Paso a Producción:** Al hostear la aplicación, cambie los valores de `localdev.me` por su dominio real y actualice las rutas `SSL_CERT_PATH` y `SSL_KEY_PATH` para que apunten a certificados válidos (ej. Let's Encrypt).

La estructura esperada es:
### PostgreSQL

```
huellitas-unidas/
├── pets-front/
├── pets-backend/
└── docker-compose.yml        ← nginx, keycloak config
```
Configure las variables de conexión para la base de datos:

---

## 3. Configurar HTTPS con mkcert

Keycloak **requiere HTTPS** para el flujo SSO. Usamos `mkcert` para generar certificados locales de confianza que el navegador acepta sin advertencias.

### 3.1 Instalar mkcert

```bash
# macOS
brew install mkcert

# Linux (Debian/Ubuntu)
sudo apt install libnss3-tools
curl -JLO "https://dl.filippo.io/mkcert/latest?for=linux/amd64"
chmod +x mkcert-v*-linux-amd64
sudo mv mkcert-v*-linux-amd64 /usr/local/bin/mkcert

# Windows (con Chocolatey)
choco install mkcert
```

### 3.2 Generar los certificados

```bash
# Instalar la CA local en el sistema (solo la primera vez)
mkcert -install

# Generar los certificados para los dominios del proyecto
cd pets-infra/nginx/certs
mkcert localdev.me api.localdev.me auth.localdev.me pets.localdev.me
```

Esto genera dos archivos que Nginx utilizará:
- `localdev.me+1.pem` → certificado público → Renombrar a `localdev.me.pem`
- `localdev.me+1-key.pem` → clave privada → Renombrar a `localdev.me.key`

> 💡 Verificá que los nombres de archivo coincidan con los referenciados en `nginx.conf`.

---

## 4. Configurar Variables de Entorno

### General ( deploy completo)

```bash
cd ./
cp .env.example .env
```

Completá el archivo `.env` con los siguientes valores:

```env
# Dominios de los servicios
DOMAIN_FRONTEND=pets.localdev.me
DOMAIN_BACKEND=backend.localdev.me
DOMAIN_KEYCLOAK=auth.localdev.me
DOMAIN_MINIO=minio.localdev.me

# Rutas internas de certificados (mapeadas en el volumen de Docker)
SSL_CERT_PATH=/etc/nginx/certs/localdev.me.crt
SSL_KEY_PATH=/etc/nginx/certs/localdev.me.key


DATABASE_URL="postgresql://pets:pets@postgres:5432/pets_db"

PORT=3001

# Keycloak (OpenID Connect)
KEYCLOAK_ISSUER=https://auth.localdev.me/realms/pets
KEYCLOAK_AUDIENCE="pets-backend"

#MinIO
MINIO_ACCESS_KEY=admin
MINIO_SECRET_KEY=adminadmin
MINIO_BUCKET=report-images
MINIO_PROFILE_BUCKET=profile
MINIO_ROOT_USER=admin
MINIO_ROOT_PASSWORD=adminadmin
MINIO_ENDPOINT=http://minio:9000
MINIO_PUBLIC_ENDPOINT=http://localhost:9000

BACKEND_URL=http://backend:3001/api
NODE_ENV=production

FRONTEND_URL=https://pets.localdev.me
KEYCLOAK_CLIENT_ID=pets-backend
APP_SIGNATURE_SECRET="secretkey123"

CORS_ORIGIN="https://pets.localdev.me,http://localhost:3000"
JWT_SECRET="secretkey123"
JWT_ISSUER="pets-backend"
JWT_EXPIRES_IN="1h"
COOKIE_SECURE=true

# SMTP (Gmail)
SMTP_HOST=smtp.gmail.com
SMTP_PORT=587
SMTP_USER="tu-correo@gmail.com"
SMTP_PASS="tu-codigo-de-16-caracteres"
SMTP_FROM="Huellitas Unidas <tu-correo@gmail.com>"
SMTP_SECURE=false
```

## 5. Levantar el Stack con Docker

```bash
cd ./ (Raiz del proyecto)

docker compose up --build
```

Una vez levantado, los servicios estarán disponibles en:

| Servicio | URL |
| :--- | :--- |
| Frontend (Next.js) | https://pets.localdev.me |
| Backend (Node.js) | https://api.localdev.me |
| Keycloak Admin | https://auth.localdev.me |
| MinIO Console | https://minio.localdev.me:9001 |

---

## 6. Cargar Datos Iniciales (Seeds)

Con el stack corriendo, ejecutá las semillas para poblar la base de datos con usuarios y mascotas de prueba:

```bash
docker compose exec backend npm run seed
```

Esto crea:
- **Usuario Admin:** `admin@admin.com` / `admin1234!`
- **Usuario Refugio de prueba:** con mascotas precargadas
- **Mascotas de prueba:** con imágenes en MinIO

---
## 7. Configuración de SSO con Google (Identity Provider)

Para permitir que los usuarios inicien sesión con su cuenta de Google, debés configurar Google como un **Identity Provider (IdP)** en Keycloak.

### 6.1 En Google Cloud Console
1. Accedé a [Google Cloud Console](https://console.cloud.google.com/).
2. Creá un nuevo proyecto (ej: "Huellitas Unidas").
3. Configurá la **Pantalla de consentimiento de OAuth** (OAuth Consent Screen):
   - Tipo de usuario: Externo.
   - Completá los datos de soporte (nombre de la app, email).
   - Agregá los alcances (scopes): `.../auth/userinfo.email`, `.../auth/userinfo.profile` y `openid`.
4. Creá las **Credenciales**:
   - Hacé clic en "Crear credenciales" -> "ID de cliente de OAuth".
   - Tipo de aplicación: "Aplicación web".
   - **Orígenes de JavaScript autorizados:** `https://auth.localdev.me`
   - **URI de redireccionamiento autorizados:** `https://auth.localdev.me/realms/pets/broker/google/endpoint`
5. Guardá el **Client ID** y el **Client Secret** que te proporciona Google.

> 💡 Google otorga 300 dias de prueba gratis o dolares crédito limitados.

### 6.2 En Keycloak Admin Console
1. Entrá a `https://auth.localdev.me` e iniciá sesión como admin.
2. Asegurate de estar en el Realm **pets**.
3. En el menú lateral, seleccioná **Identity Providers**.
4. En la lista "Add provider", elegí **Google**.
5. Completá los campos:
   - **Client ID**: El ID que obtuviste en Google.
   - **Client Secret**: El secreto que obtuviste en Google.
6. Guardá los cambios. Ahora, en la pantalla de login de la aplicación, aparecerá la opción "Google".

---
## 8. Configuración de Correo (SMTP Gmail) 

Para que el sistema envíe correos (verificación de cuenta), seguí este instructivo: 

1. Verificación en 2 pasos: Activala en tu cuenta de Google (Seguridad > Acceso a Google). 
2. Contraseña de Aplicación:
   - Buscá "Contraseñas de aplicaciones" en el buscador de tu cuenta de Google.
   - Elegí un nombre (ej: "Huellitas Backend").
   - Copiá el código de 16 letras que te dará Google. 
3. Configuración .env: Pegá ese código en SMTP_PASS (sin espacios) y asegurate de que SMTP_USER sea tu dirección de Gmail.

## 9. Verificación Final

Checklist para confirmar que todo funciona:

- [ ] `https://localdev.me` carga sin advertencia de certificado.
- [ ] El login redirige correctamente a `https://auth.localdev.me`.
- [ ] Después del login, el usuario queda autenticado en la app.
- [ ] Las imágenes de las mascotas de prueba se visualizan correctamente.
- [ ] El panel de administración es accesible con el usuario admin.

---

## 10. Problemas Frecuentes

| Problema | Causa probable | Solución |
| :--- | :--- | :--- |
| Advertencia de certificado en el browser | mkcert no instalado correctamente | Ejecutar `mkcert -install` y reiniciar el browser |
| Keycloak no acepta el proxy | `KC_PROXY_HEADERS` mal configurado | Verificar que esté en `xforwarded` en el compose |
| Error de conexión a la DB | Contenedor de Postgres no listo | Esperar unos segundos y volver a intentar |
| Imágenes no cargan | MinIO sin bucket configurado | Ejecutar el seed o crear el bucket manualmente en la consola de MinIO |

---

*← [Documento de Arquitectura](Documento-de-Arquitectura) | [Entrega 1 →](Entrega-1)*
*Pendiente completar detalles de credenciales y host.*


