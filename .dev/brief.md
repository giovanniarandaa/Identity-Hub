# Identity Hub - Brief del Producto

## 1. Resumen Ejecutivo

### Qué es
Identity Hub es un Identity Provider (IdP) multi-tenant que permite a organizaciones centralizar la autenticación y autorización de sus aplicaciones. Implementa OAuth 2.0 y OpenID Connect, ofreciendo SSO entre aplicaciones del mismo tenant, MFA configurable, y un panel de administración completo.

### Propuesta de Valor
Una solución de identidad self-hosted que equipos de desarrollo pueden desplegar para gestionar usuarios y accesos de múltiples aplicaciones, sin depender de servicios externos como Auth0 o Okta. Ideal para empresas que requieren control total sobre sus datos de identidad.

### Público Objetivo
- **Primario:** Arquitectos y equipos de desarrollo que necesitan implementar autenticación centralizada
- **Secundario:** CTOs y líderes técnicos evaluando soluciones de identidad para sus organizaciones

### Contexto del Proyecto
Proyecto de portafolio diseñado para demostrar competencia en:
- .NET 8 con ASP.NET Core Web API
- OAuth 2.0, OpenID Connect, JWT
- Duende IdentityServer
- Clean Architecture + CQRS
- Blazor para frontend
- Multi-tenancy y seguridad enterprise

---

## 2. Objetivos V1.0

### Funcionalidades a Entregar

**Gestión de Tenants**
- Registro de nuevas organizaciones (tenants)
- Configuración de branding básico por tenant (nombre, logo)
- Aislamiento completo de datos entre tenants

**Gestión de Usuarios**
- CRUD de usuarios dentro de un tenant
- Asignación de roles y claims personalizados
- Activación/desactivación de cuentas
- Reset de contraseña

**Gestión de Aplicaciones (Clients)**
- Registro de aplicaciones que usarán el IdP
- Configuración de redirect URIs, scopes permitidos, grant types
- Generación y rotación de client secrets
- Soporte para apps web (authorization code) y APIs (client credentials)

**Autenticación**
- Login con email/password
- OAuth 2.0 Authorization Code Flow con PKCE
- OAuth 2.0 Client Credentials Flow
- Emisión de JWT Access Tokens e ID Tokens
- Refresh Token con rotación automática
- Logout con revocación de tokens

**Single Sign-On (SSO)**
- SSO entre aplicaciones del mismo tenant
- Sesión centralizada con timeout configurable

**Multi-Factor Authentication (MFA)**
- TOTP (Google Authenticator, Authy, etc.)
- Códigos de respaldo (one-time use)
- Habilitación opcional por usuario
- Enforcement configurable por tenant

**Panel de Administración (Blazor)**
- Dashboard con métricas básicas (usuarios activos, logins recientes)
- Gestión de usuarios, roles, aplicaciones
- Configuración de tenant
- Logs de auditoría de eventos de seguridad

**Demo Apps**
- Web App (Blazor) que consume el IdP via Authorization Code
- API protegida que valida tokens via Client Credentials

---

## 3. Entidades del Sistema

### Tenant
Representa una organización que usa Identity Hub. Todo está scoped a un tenant.

- Campos: id, name, slug, logo_url, is_active, mfa_enforcement (none/optional/required), session_lifetime_minutes, created_at, updated_at
- Relaciones: tiene muchos Users, Applications, Roles

### User
Usuario dentro de un tenant.

- Campos: id, tenant_id, email, password_hash, first_name, last_name, is_active, is_email_verified, mfa_enabled, mfa_secret, last_login_at, created_at, updated_at
- Relaciones: pertenece a Tenant, tiene muchos UserRoles, RefreshTokens, BackupCodes, AuditLogs

### Role
Rol asignable a usuarios dentro de un tenant.

- Campos: id, tenant_id, name, description, is_system (para roles built-in), created_at
- Relaciones: pertenece a Tenant, tiene muchos UserRoles, RoleClaims

### Claim
Claims personalizados que pueden asignarse a roles.

- Campos: id, role_id, type, value
- Relaciones: pertenece a Role

### UserRole
Asignación de roles a usuarios.

- Campos: id, user_id, role_id, assigned_at
- Relaciones: pertenece a User y Role

### Application (Client)
Aplicación registrada que puede autenticarse contra el IdP.

- Campos: id, tenant_id, name, client_id, client_secret_hash, application_type (web/api/spa), redirect_uris (JSON array), post_logout_redirect_uris, allowed_scopes, allowed_grant_types, require_pkce, access_token_lifetime_seconds, refresh_token_lifetime_seconds, is_active, created_at, updated_at
- Relaciones: pertenece a Tenant

### RefreshToken
Tokens de refresco activos.

- Campos: id, user_id, application_id, token_hash, expires_at, created_at, revoked_at
- Relaciones: pertenece a User y Application

### BackupCode
Códigos de respaldo para MFA.

- Campos: id, user_id, code_hash, is_used, used_at, created_at
- Relaciones: pertenece a User

### AuditLog
Registro de eventos de seguridad.

- Campos: id, tenant_id, user_id (nullable), event_type, ip_address, user_agent, details (JSON), created_at
- Relaciones: pertenece a Tenant, opcionalmente a User

---

## 4. Roles y Permisos

### Roles del Sistema (por tenant)

| Rol | Descripción | Permisos |
|-----|-------------|----------|
| tenant_admin | Administrador del tenant | Todo dentro de su tenant: gestión de usuarios, apps, roles, configuración |
| user_manager | Gestor de usuarios | CRUD usuarios, asignar roles, ver logs de sus usuarios |
| user | Usuario estándar | Login, gestionar su propio perfil, configurar su MFA |

### Permisos Granulares

| Permiso | Descripción |
|---------|-------------|
| users:read | Ver listado de usuarios |
| users:write | Crear/editar usuarios |
| users:delete | Eliminar usuarios |
| roles:read | Ver roles disponibles |
| roles:write | Crear/editar roles |
| applications:read | Ver aplicaciones registradas |
| applications:write | Crear/editar aplicaciones |
| applications:secrets | Ver/rotar client secrets |
| tenant:settings | Modificar configuración del tenant |
| audit:read | Ver logs de auditoría |

---

## 5. Flujos Principales

### Flujo: Registro de Tenant

```
1. Usuario accede a /register
2. Ingresa: nombre organización, email admin, password
3. Sistema crea Tenant + User con rol tenant_admin
4. Sistema envía email de verificación (simulado en V1)
5. Usuario verifica email y accede al dashboard
```

**Reglas de Negocio:**
- Email debe ser único globalmente
- Slug del tenant se genera automáticamente del nombre
- Password mínimo 8 caracteres, 1 mayúscula, 1 número

### Flujo: Authorization Code con PKCE

```mermaid
sequenceDiagram
    participant U as Usuario
    participant App as Client App
    participant IH as Identity Hub
    
    U->>App: Accede a app protegida
    App->>App: Genera code_verifier + code_challenge
    App->>IH: GET /authorize?response_type=code&client_id=X&redirect_uri=Y&code_challenge=Z&scope=openid profile
    IH->>U: Muestra login (si no hay sesión SSO)
    U->>IH: Ingresa credenciales
    IH->>IH: Valida credenciales + MFA si aplica
    IH->>App: Redirect a redirect_uri?code=ABC
    App->>IH: POST /token {code, code_verifier, client_id, client_secret}
    IH->>IH: Valida code + PKCE
    IH->>App: {access_token, id_token, refresh_token}
    App->>U: Acceso concedido
```

**Reglas de Negocio:**
- Authorization code expira en 5 minutos
- PKCE obligatorio para apps tipo SPA, opcional para web
- Si hay sesión SSO válida, skip login

### Flujo: Client Credentials (API to API)

```mermaid
sequenceDiagram
    participant API1 as API Cliente
    participant IH as Identity Hub
    participant API2 as API Protegida
    
    API1->>IH: POST /token {grant_type=client_credentials, client_id, client_secret, scope}
    IH->>IH: Valida client credentials
    IH->>API1: {access_token}
    API1->>API2: Request + Bearer access_token
    API2->>API2: Valida JWT (signature, expiry, issuer, audience)
    API2->>API1: Response
```

### Flujo: Refresh Token

```mermaid
sequenceDiagram
    participant App as Client App
    participant IH as Identity Hub
    
    App->>IH: POST /token {grant_type=refresh_token, refresh_token, client_id}
    IH->>IH: Valida refresh_token (no expirado, no revocado)
    IH->>IH: Revoca refresh_token actual (rotation)
    IH->>IH: Emite nuevo access_token + nuevo refresh_token
    IH->>App: {access_token, refresh_token}
```

**Reglas de Negocio:**
- Refresh token rotation: cada uso genera nuevo token
- Refresh token se revoca al detectar reuso (posible robo)

### Flujo: Login con MFA

```mermaid
sequenceDiagram
    participant U as Usuario
    participant IH as Identity Hub
    
    U->>IH: POST /login {email, password}
    IH->>IH: Valida credenciales
    alt MFA no habilitado
        IH->>U: Sesión creada, redirect
    else MFA habilitado
        IH->>U: Requiere código MFA
        U->>IH: POST /mfa/verify {code}
        alt Código TOTP válido
            IH->>U: Sesión creada, redirect
        else Código de backup
            IH->>IH: Marca backup code como usado
            IH->>U: Sesión creada, redirect
        else Código inválido
            IH->>U: Error, reintentar
        end
    end
```

### Flujo: Configuración de MFA

```
1. Usuario accede a Perfil > Seguridad > Configurar MFA
2. Sistema genera secret TOTP + QR code
3. Usuario escanea QR con app autenticadora
4. Usuario ingresa código actual para confirmar
5. Sistema guarda secret y genera 10 backup codes
6. Usuario guarda backup codes
7. MFA queda activo
```

**Reglas de Negocio:**
- Backup codes son hash, nunca plaintext
- 10 códigos de 8 caracteres cada uno
- Códigos single-use

### Estados de User

```mermaid
stateDiagram-v2
    [*] --> pending_verification: Registro
    pending_verification --> active: Email verificado
    pending_verification --> [*]: Expiración (24h)
    active --> inactive: Admin desactiva
    inactive --> active: Admin reactiva
    active --> locked: 5 intentos fallidos
    locked --> active: Admin desbloquea / Timeout 30min
```

### Estados de RefreshToken

```mermaid
stateDiagram-v2
    [*] --> active: Emitido
    active --> revoked: Usado (rotation)
    active --> revoked: Logout
    active --> revoked: Admin revoca
    active --> expired: Tiempo expirado
    revoked --> [*]
    expired --> [*]
```

---

## 6. Integraciones

### Duende IdentityServer
- **Propósito:** Motor de OAuth 2.0 / OpenID Connect
- **Uso:** Maneja endpoints /authorize, /token, /userinfo, /.well-known/openid-configuration
- **Nota:** Licencia Community es gratuita para proyectos pequeños/educativos

### PostgreSQL
- **Propósito:** Base de datos principal
- **Uso:** Almacenamiento de todas las entidades via Entity Framework Core

### TOTP (RFC 6238)
- **Propósito:** Generación y validación de códigos MFA
- **Uso:** Librería OtpNet o similar para generar secrets y validar códigos

### JWT
- **Propósito:** Formato de tokens
- **Uso:** Access tokens e ID tokens firmados con RS256

---

## 7. Roadmap Futuro

### V1.1 - Seguridad Avanzada
- MFA via email/SMS
- Device fingerprinting y "remember this device"
- Detección de login sospechoso (nueva ubicación/dispositivo)
- Password policies configurables por tenant

### V1.2 - Enterprise Features
- SAML 2.0 support
- LDAP/Active Directory sync
- SCIM provisioning
- Custom claims mapping

### V1.3 - Developer Experience
- SDKs para .NET, JavaScript, Python
- Webhooks para eventos (user.created, login.failed, etc.)
- API keys como alternativa a OAuth para APIs internas

### Ideas Postponadas
- Social login (Google, Microsoft, GitHub)
- Passwordless (magic links, WebAuthn)
- Self-service password reset via email
- Customización completa de UI de login por tenant
- Rate limiting configurable
- Brute force protection avanzado
