# Plan de Módulos - Identity Hub

## Visión General

El desarrollo se divide en 4 fases progresivas, considerando que incluye aprendizaje de .NET desde cero. Cada fase construye sobre la anterior.

| Fase   | Enfoque              | Duración  | Semanas |
| ------ | -------------------- | --------- | ------- |
| Fase 1 | Fundamentos .NET     | 2 semanas | 1-2     |
| Fase 2 | Core de Identidad    | 3 semanas | 3-5     |
| Fase 3 | Multi-tenant + MFA   | 2 semanas | 6-7     |
| Fase 4 | Admin UI + Demo Apps | 1 semana  | 8       |

**Tiempo total estimado:** 8 semanas (~2 meses)

---

## Fase 1: Fundamentos .NET

> Objetivo: Dominar las bases de .NET 8 y establecer la arquitectura del proyecto.

### Módulo 1.1: Setup del Entorno

- **Descripción:** Configurar el ambiente de desarrollo completo en Mac
- **Funcionalidades:**
  - Instalar .NET 8 SDK
  - Configurar VS Code + C# Dev Kit (o Rider)
  - Instalar Docker Desktop
  - Configurar PostgreSQL en Docker
  - Crear solution structure inicial
- **Dependencias:** Ninguna
- **Criterios de completitud:**
  - `dotnet --version` muestra 8.x
  - `docker ps` funciona correctamente
  - PostgreSQL accesible en localhost:5432
  - Solution compila sin errores

### Módulo 1.2: C# Moderno - Crash Course

- **Descripción:** Aprender las características de C# que usarás constantemente
- **Temas a cubrir:**
  - Sintaxis básica, tipos, nullability
  - Records e init-only properties
  - Pattern matching
  - Async/await
  - LINQ básico
  - Dependency Injection conceptos
- **Dependencias:** 1.1
- **Criterios de completitud:**
  - Completar ejercicios prácticos de cada tema
  - Poder leer código C# sin confusión
  - Entender la diferencia entre class, record, struct

### Módulo 1.3: ASP.NET Core Web API Basics

- **Descripción:** Crear una API REST básica para entender el framework
- **Entidades:** Ninguna del proyecto real (ejercicio aislado)
- **Funcionalidades:**
  - Crear proyecto Web API
  - Entender Program.cs y startup
  - Controllers vs Minimal APIs
  - Routing y model binding
  - Dependency Injection en práctica
  - Middleware pipeline
- **Dependencias:** 1.2
- **Criterios de completitud:**
  - API de prueba corriendo en localhost
  - Endpoints GET/POST/PUT/DELETE funcionando
  - Swagger UI accesible y documentando endpoints

### Módulo 1.4: Entity Framework Core + PostgreSQL

- **Descripción:** Dominar el ORM de .NET con PostgreSQL
- **Funcionalidades:**
  - Configurar DbContext
  - Definir entidades con Data Annotations y Fluent API
  - Migrations: crear, aplicar, revertir
  - Queries básicas y eager/lazy loading
  - Transactions
- **Dependencias:** 1.3
- **Criterios de completitud:**
  - CRUD completo funcionando contra PostgreSQL
  - Al menos 3 migrations aplicadas correctamente
  - Relaciones 1:N y N:N funcionando

### Módulo 1.5: Clean Architecture Setup

- **Descripción:** Estructurar el proyecto Identity Hub con Clean Architecture
- **Estructura de proyectos:**
  ```
  src/
    IdentityHub.Domain/           # Entidades, interfaces de repo
    IdentityHub.Application/      # CQRS, MediatR, DTOs, validators
    IdentityHub.Infrastructure/   # EF Core, repos, servicios externos
    IdentityHub.API/              # Controllers, middleware, config
    IdentityHub.Admin/            # Blazor Server (después)
  tests/
    IdentityHub.UnitTests/
    IdentityHub.IntegrationTests/
  ```
- **Funcionalidades:**
  - Crear estructura de proyectos
  - Configurar referencias entre proyectos
  - Instalar MediatR y configurar
  - Crear primer Command/Query de ejemplo
  - Configurar FluentValidation
- **Dependencias:** 1.4
- **Criterios de completitud:**
  - Solution con 4+ proyectos compilando
  - Un Command + Handler funcionando con MediatR
  - Validación con FluentValidation ejecutándose

---

## Fase 2: Core de Identidad

> Objetivo: Implementar OAuth 2.0, OIDC y JWT con Duende IdentityServer.

### Módulo 2.1: ASP.NET Core Identity Setup

- **Descripción:** Configurar el sistema de usuarios base de ASP.NET
- **Entidades:** User (extendiendo IdentityUser), Role
- **Funcionalidades:**
  - Extender IdentityUser con campos custom (first_name, last_name, tenant_id)
  - Configurar Identity con EF Core
  - Password hashing y validación
  - Crear usuario de prueba via seed
- **Dependencias:** 1.5
- **Criterios de completitud:**
  - Tabla AspNetUsers en PostgreSQL con campos custom
  - Crear usuario programáticamente funciona
  - Password hasheado correctamente en DB

### Módulo 2.2: Duende IdentityServer - Configuración Base

- **Descripción:** Integrar IdentityServer como motor OAuth2/OIDC
- **Funcionalidades:**
  - Instalar Duende IdentityServer
  - Configurar con ASP.NET Core Identity
  - Definir Resources (scopes): openid, profile, email, api
  - Configurar signing credentials (RS256)
  - Endpoints discovery: /.well-known/openid-configuration
- **Dependencias:** 2.1
- **Criterios de completitud:**
  - /.well-known/openid-configuration responde correctamente
  - JWKS endpoint expone public key
  - Scopes configurados visibles en discovery

### Módulo 2.3: Client Credentials Flow

- **Descripción:** Implementar el flujo más simple para autenticación API-to-API
- **Entidades:** Application (client)
- **Funcionalidades:**
  - CRUD de Applications en DB
  - Configurar client en IdentityServer (in-memory primero, luego DB)
  - POST /connect/token con grant_type=client_credentials
  - Emitir access_token JWT
  - Validar token en API protegida
- **Dependencias:** 2.2
- **Criterios de completitud:**
  - Obtener token con client_id + client_secret funciona
  - Token JWT válido con claims correctos
  - API protegida rechaza requests sin token
  - API protegida acepta requests con token válido

### Módulo 2.4: Authorization Code Flow + PKCE

- **Descripción:** Implementar el flujo principal para aplicaciones web
- **Funcionalidades:**
  - GET /connect/authorize endpoint
  - Página de login (razor page simple por ahora)
  - Consent screen (opcional, skip para same-tenant)
  - Generación de authorization code
  - Exchange code por tokens en /connect/token
  - Validación de PKCE (code_challenge, code_verifier)
  - Emitir access_token + id_token + refresh_token
- **Dependencias:** 2.3
- **Criterios de completitud:**
  - Flujo completo funciona end-to-end
  - PKCE validado correctamente
  - ID Token contiene claims de usuario
  - Refresh token emitido y almacenado

### Módulo 2.5: Refresh Token + Rotation

- **Descripción:** Implementar refresh tokens con rotación por seguridad
- **Entidades:** RefreshToken
- **Funcionalidades:**
  - Almacenar refresh tokens en DB (hasheados)
  - POST /connect/token con grant_type=refresh_token
  - Revocar token actual al usarlo (rotation)
  - Emitir nuevo par de tokens
  - Detectar reuso de token revocado (alarma)
  - Expiración configurable por client
- **Dependencias:** 2.4
- **Criterios de completitud:**
  - Refresh token intercambiable por nuevos tokens
  - Token anterior queda revocado en DB
  - Reuso de token revocado falla y genera log
  - Tokens expirados rechazados

### Módulo 2.6: Logout + Session Management

- **Descripción:** Implementar logout y gestión de sesiones
- **Funcionalidades:**
  - Endpoint /connect/endsession
  - Revocar todos los refresh tokens del usuario
  - Limpiar cookie de sesión
  - Post-logout redirect
  - Session timeout configurable
- **Dependencias:** 2.5
- **Criterios de completitud:**
  - Logout limpia sesión correctamente
  - Refresh tokens revocados tras logout
  - Redirect a post_logout_redirect_uri funciona
  - Sesión expira después del tiempo configurado

### Módulo 2.7: Testing del Core

- **Descripción:** Escribir tests para los flujos de autenticación
- **Funcionalidades:**
  - Unit tests para validadores y helpers
  - Integration tests para flujos OAuth completos
  - Configurar test fixtures con DB in-memory o container
- **Dependencias:** 2.6
- **Criterios de completitud:**
  - Mínimo 20 unit tests pasando
  - Mínimo 5 integration tests para flujos principales
  - Coverage de código crítico >70%

---

## Fase 3: Multi-tenant + MFA

> Objetivo: Agregar lo que diferencia este proyecto de un tutorial básico.

### Módulo 3.1: Multi-tenancy Foundation

- **Descripción:** Implementar aislamiento de datos por tenant
- **Entidades:** Tenant
- **Funcionalidades:**
  - CRUD de Tenants
  - Tenant resolution por subdomain o header
  - Global query filter en EF Core (tenant_id automático)
  - Middleware de tenant resolution
  - Seed de tenant default para desarrollo
- **Dependencias:** 2.6
- **Criterios de completitud:**
  - Queries automáticamente filtran por tenant
  - No es posible acceder a datos de otro tenant
  - Tenant se resuelve correctamente del request

### Módulo 3.2: Tenant-Scoped Identity

- **Descripción:** Adaptar usuarios, roles y aplicaciones para multi-tenancy
- **Entidades:** User, Role, Application (agregar tenant_id)
- **Funcionalidades:**
  - Usuarios únicos por email DENTRO del tenant (no globalmente)
  - Roles definidos por tenant
  - Aplicaciones pertenecen a un tenant
  - Claims incluyen tenant_id
- **Dependencias:** 3.1
- **Criterios de completitud:**
  - Mismo email puede existir en diferentes tenants
  - Login valida usuario dentro del tenant correcto
  - Tokens incluyen claim de tenant_id

### Módulo 3.3: Registro de Tenant

- **Descripción:** Flujo self-service para crear nuevas organizaciones
- **Funcionalidades:**
  - Página de registro público
  - Crear Tenant + Admin User en transacción
  - Generar slug único del nombre
  - Email de verificación (simulado: solo log + link)
  - Roles default creados automáticamente
- **Dependencias:** 3.2
- **Criterios de completitud:**
  - Formulario de registro funciona
  - Tenant creado con usuario admin
  - Roles tenant_admin, user_manager, user creados
  - "Email" de verificación en logs con link funcional

### Módulo 3.4: MFA - TOTP Setup

- **Descripción:** Implementar configuración de MFA con apps autenticadoras
- **Entidades:** User (campos mfa_enabled, mfa_secret)
- **Funcionalidades:**
  - Generar secret TOTP (base32)
  - Generar QR code para escanear
  - Endpoint para verificar código y activar MFA
  - Almacenar secret encriptado en DB
- **Dependencias:** 3.2
- **Criterios de completitud:**
  - QR code escaneable con Google Authenticator
  - Código generado por app valida correctamente
  - MFA queda habilitado tras verificación exitosa

### Módulo 3.5: MFA - Login Flow

- **Descripción:** Integrar MFA en el flujo de autenticación
- **Funcionalidades:**
  - Detectar si usuario tiene MFA habilitado post-login
  - Página intermedia para ingresar código TOTP
  - Validar código con tolerancia de tiempo (±30 segundos)
  - Completar sesión solo tras MFA exitoso
  - Rate limiting en intentos de código
- **Dependencias:** 3.4
- **Criterios de completitud:**
  - Login con MFA muestra página de código
  - Código correcto completa el login
  - Código incorrecto muestra error
  - 5 intentos fallidos bloquea temporalmente

### Módulo 3.6: MFA - Backup Codes

- **Descripción:** Códigos de respaldo para recuperación de MFA
- **Entidades:** BackupCode
- **Funcionalidades:**
  - Generar 10 códigos al activar MFA
  - Mostrar códigos UNA vez al usuario
  - Almacenar hasheados en DB
  - Aceptar backup code en lugar de TOTP
  - Marcar código como usado (single-use)
  - Regenerar códigos (invalida anteriores)
- **Dependencias:** 3.5
- **Criterios de completitud:**
  - 10 códigos generados y mostrados
  - Backup code válido permite login
  - Código usado no funciona segunda vez
  - Regenerar crea nuevos códigos

### Módulo 3.7: Tenant Configuration

- **Descripción:** Configuraciones de seguridad por tenant
- **Funcionalidades:**
  - MFA enforcement: none / optional / required
  - Session lifetime configurable
  - Password policy (min length, complexity) - básico
  - UI en admin para configurar
- **Dependencias:** 3.6
- **Criterios de completitud:**
  - MFA required fuerza setup antes de usar apps
  - Session expira según configuración del tenant
  - Password rechazado si no cumple policy

---

## Fase 4: Admin UI + Demo Apps

> Objetivo: Interfaces visuales para administración y demostración.

### Módulo 4.1: Blazor Server Setup

- **Descripción:** Configurar proyecto Blazor para el admin panel
- **Funcionalidades:**
  - Crear proyecto Blazor Server
  - Configurar autenticación con el propio Identity Hub
  - Layout base con navegación
  - Proteger rutas por rol
- **Dependencias:** 3.7
- **Criterios de completitud:**
  - Admin accesible en /admin
  - Requiere login para acceder
  - Solo tenant_admin puede ver todo

### Módulo 4.2: Dashboard

- **Descripción:** Vista principal con métricas del tenant
- **Funcionalidades:**
  - Total usuarios activos
  - Logins últimas 24h / 7 días
  - Aplicaciones registradas
  - Gráfica simple de logins por día
- **Dependencias:** 4.1
- **Criterios de completitud:**
  - Dashboard muestra métricas reales
  - Datos se actualizan correctamente

### Módulo 4.3: Gestión de Usuarios

- **Descripción:** CRUD completo de usuarios en UI
- **Funcionalidades:**
  - Listado con búsqueda y paginación
  - Crear usuario (envía "email" de invitación)
  - Editar datos y roles
  - Activar/desactivar cuenta
  - Reset password (genera link)
  - Ver estado de MFA
- **Dependencias:** 4.2
- **Criterios de completitud:**
  - Todas las operaciones funcionan desde UI
  - Validaciones muestran errores claros
  - Cambios reflejados inmediatamente

### Módulo 4.4: Gestión de Aplicaciones

- **Descripción:** CRUD de applications/clients OAuth
- **Funcionalidades:**
  - Listado de apps registradas
  - Crear app: nombre, tipo, redirect URIs
  - Mostrar client_id y client_secret (una vez)
  - Rotar client_secret
  - Configurar scopes y grant types permitidos
  - Activar/desactivar app
- **Dependencias:** 4.2
- **Criterios de completitud:**
  - Crear app genera credenciales
  - Secret solo visible al crear/rotar
  - Apps editables y desactivables

### Módulo 4.5: Logs de Auditoría

- **Descripción:** Visualización de eventos de seguridad
- **Entidades:** AuditLog
- **Funcionalidades:**
  - Logging de eventos: login, logout, failed_login, mfa_enabled, password_changed, etc.
  - UI con listado filtrable por tipo, usuario, fecha
  - Detalle de cada evento (IP, user agent, timestamp)
- **Dependencias:** 4.2
- **Criterios de completitud:**
  - Eventos críticos se registran automáticamente
  - UI muestra logs con filtros funcionales
  - Información de IP y user agent capturada

### Módulo 4.6: Demo Web App (Blazor Client)

- **Descripción:** Aplicación de ejemplo que consume Identity Hub
- **Funcionalidades:**
  - Blazor WebAssembly standalone
  - Login via Authorization Code + PKCE
  - Mostrar claims del usuario logueado
  - Refresh token automático
  - Logout
- **Dependencias:** 4.4
- **Criterios de completitud:**
  - Login funciona end-to-end
  - Claims visibles tras login
  - Refresh transparente al usuario
  - Logout limpia sesión

### Módulo 4.7: Demo API Protegida

- **Descripción:** API que valida tokens de Identity Hub
- **Funcionalidades:**
  - API minimalista (2-3 endpoints)
  - Validación de JWT Bearer tokens
  - Endpoints protegidos por scope
  - Un endpoint público, uno protegido
- **Dependencias:** 4.4
- **Criterios de completitud:**
  - Endpoint público accesible sin token
  - Endpoint protegido rechaza sin token
  - Endpoint protegido acepta token válido
  - Scopes validados correctamente

### Módulo 4.8: Docker + Polish

- **Descripción:** Containerización y preparación para demo
- **Funcionalidades:**
  - Dockerfile para Identity Hub API
  - Dockerfile para Admin UI
  - docker-compose con todos los servicios
  - README con instrucciones de setup
  - Seed data para demo
- **Dependencias:** 4.6, 4.7
- **Criterios de completitud:**
  - `docker-compose up` levanta todo el sistema
  - Demo funcional sin configuración adicional
  - README claro y completo

---

## Resumen de Dependencias

```mermaid
flowchart TD
    subgraph Fase1[Fase 1: Fundamentos]
        M1.1[1.1 Setup] --> M1.2[1.2 C# Crash Course]
        M1.2 --> M1.3[1.3 ASP.NET Core]
        M1.3 --> M1.4[1.4 EF Core]
        M1.4 --> M1.5[1.5 Clean Architecture]
    end

    subgraph Fase2[Fase 2: Core Identity]
        M1.5 --> M2.1[2.1 ASP.NET Identity]
        M2.1 --> M2.2[2.2 IdentityServer]
        M2.2 --> M2.3[2.3 Client Credentials]
        M2.3 --> M2.4[2.4 Auth Code + PKCE]
        M2.4 --> M2.5[2.5 Refresh Tokens]
        M2.5 --> M2.6[2.6 Logout + Sessions]
        M2.6 --> M2.7[2.7 Testing]
    end

    subgraph Fase3[Fase 3: Multi-tenant + MFA]
        M2.6 --> M3.1[3.1 Multi-tenancy Base]
        M3.1 --> M3.2[3.2 Tenant-Scoped Identity]
        M3.2 --> M3.3[3.3 Registro Tenant]
        M3.2 --> M3.4[3.4 MFA TOTP Setup]
        M3.4 --> M3.5[3.5 MFA Login Flow]
        M3.5 --> M3.6[3.6 Backup Codes]
        M3.6 --> M3.7[3.7 Tenant Config]
    end

    subgraph Fase4[Fase 4: Admin + Demo]
        M3.7 --> M4.1[4.1 Blazor Setup]
        M4.1 --> M4.2[4.2 Dashboard]
        M4.2 --> M4.3[4.3 Gestión Usuarios]
        M4.2 --> M4.4[4.4 Gestión Apps]
        M4.2 --> M4.5[4.5 Audit Logs]
        M4.4 --> M4.6[4.6 Demo Web App]
        M4.4 --> M4.7[4.7 Demo API]
        M4.6 --> M4.8[4.8 Docker + Polish]
        M4.7 --> M4.8
    end
```

---

## Cronograma Sugerido

| Semana | Días  | Módulos       | Foco Principal                 |
| ------ | ----- | ------------- | ------------------------------ |
| 1      | 1-3   | 1.1, 1.2      | Setup + C# fundamentals        |
| 1      | 4-7   | 1.3, 1.4      | ASP.NET Core + EF Core         |
| 2      | 8-10  | 1.5           | Clean Architecture setup       |
| 2      | 11-14 | 2.1, 2.2      | Identity + IdentityServer base |
| 3      | 15-17 | 2.3           | Client Credentials flow        |
| 3      | 18-21 | 2.4           | Authorization Code + PKCE      |
| 4      | 22-24 | 2.5, 2.6      | Refresh tokens + Logout        |
| 4      | 25-28 | 2.7           | Testing del core               |
| 5      | 29-31 | 3.1, 3.2      | Multi-tenancy base             |
| 5      | 32-35 | 3.3           | Registro de tenant             |
| 6      | 36-38 | 3.4, 3.5      | MFA TOTP                       |
| 6      | 39-42 | 3.6, 3.7      | Backup codes + Config          |
| 7      | 43-45 | 4.1, 4.2      | Blazor setup + Dashboard       |
| 7      | 46-49 | 4.3, 4.4      | CRUD Usuarios + Apps           |
| 8      | 50-52 | 4.5           | Audit logs                     |
| 8      | 53-56 | 4.6, 4.7, 4.8 | Demo apps + Docker             |

---

## Recursos de Aprendizaje por Fase

### Fase 1

- Microsoft Learn: "C# Fundamentals"
- Microsoft Learn: "Build web APIs with ASP.NET Core"
- Microsoft Learn: "Entity Framework Core"

### Fase 2

- Duende IdentityServer Documentation
- OAuth 2.0 RFC 6749 (skim)
- OpenID Connect specs (skim)

### Fase 3

- "Multi-tenant SaaS patterns" - Microsoft Architecture docs
- RFC 6238 (TOTP)

### Fase 4

- Microsoft Learn: "Build Blazor apps"
