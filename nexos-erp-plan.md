# 📘 Plan de Proyecto — Nexos ERP

> **Plataforma SaaS multi-tenant** para gestión de catálogo, inventario, ventas y clientes en empresas de distintos sectores (invernaderos, procesadoras de carne, distribuidoras).
>
> **Equipo:** 4 personas (nivel intermedio) · **Plazo MVP:** 8 semanas · **Versión del plan:** 1.0

---

## 🎯 Resumen Ejecutivo

Nexos ERP se construirá como un **monolito modular** desplegado en contenedores, usando una estrategia de multi-tenancy de **shared-schema con `tenant_id` + Row-Level Security (RLS)** sobre PostgreSQL para garantizar aislamiento absoluto sin disparar costos de infraestructura. El stack será **Next.js 14 (App Router) + NestJS 10 + Prisma + PostgreSQL 16**, contenerizado con Docker y desplegado en Railway/Render para el MVP, con identificación de tenant por **subdominio wildcard** (`empresa1.nexoserp.com`). El trabajo se paraleliza desde el día 1 dividiendo al equipo en 4 tracks (DevOps/Infra, Core Multi-tenancy, Módulos de Negocio, Frontend) que comparten contratos OpenAPI y un monorepo (Turborepo). Se prioriza seguridad (JWT con claim de tenant, RLS, auditoría) sobre features avanzadas, con CI/CD desde la semana 1 y test coverage objetivo ≥70% en lógica de negocio. El MVP cubrirá: registro de tenants, autenticación con roles, CRUD de productos/categorías/clientes, control de stock con movimientos, registro de ventas con descuento de inventario y dashboard básico.

---

## 1️⃣ Arquitectura del Sistema

### 1.1 Patrón Arquitectónico: Monolito Modular

**Decisión:** Monolito modular en NestJS organizado por *bounded contexts*, NO microservicios.

**Justificación para 4 personas / 8 semanas:**

| Criterio | Microservicios | Monolito Modular ✅ |
|---|---|---|
| Complejidad operacional | Alta (k8s, service mesh, observabilidad distribuida) | Baja (un solo deploy) |
| Tiempo de bootstrap | 3-4 semanas solo en infra | 2-3 días |
| Debugging | Distribuido, traces obligatorios | Stack trace local |
| Coste infraestructura | $200-500/mes mínimo | $20-80/mes |
| Riesgo para MVP | Alto (sobrediseño) | Bajo |
| Refactor a microservicios | Posible si los módulos están bien aislados | Sí, esa es la idea |

Cada módulo (`auth`, `tenants`, `products`, `inventory`, `sales`, `customers`) vive en su propia carpeta con sus controllers, services, DTOs y tests, comunicándose por interfaces (no por imports directos a internals). Cuando el negocio lo justifique, cualquier módulo puede extraerse a un servicio independiente.

### 1.2 Estrategia Multi-Tenancy

| Estrategia | Aislamiento | Coste | Operación | Escalabilidad | Veredicto |
|---|---|---|---|---|---|
| **Database-per-tenant** | Máximo | Muy alto ($25+/tenant/mes) | Migraciones N veces, backups N veces | Pésima a >50 tenants | ❌ |
| **Schema-per-tenant** | Alto | Medio (1 BD, N schemas) | Migraciones N veces, search_path frágil | Buena hasta ~500 tenants | ⚠️ |
| **Shared-schema + `tenant_id` + RLS** | Alto (a nivel BD) | Bajo (1 BD, 1 schema) | Una migración para todos | Excelente (>10k tenants) | ✅ |

**Decisión: Shared-schema con `tenant_id` y PostgreSQL Row-Level Security.**

**Justificación:**
- **Seguridad por capas:** El aislamiento NO depende del código aplicativo. PostgreSQL RLS aplica el filtro `tenant_id = current_setting('app.tenant_id')` a cada query, incluso si un desarrollador olvida el `WHERE`. Si el `SET app.tenant_id` no se ejecuta, las queries devuelven 0 filas.
- **Coste:** Una sola instancia de PostgreSQL gestiona miles de tenants sin overhead.
- **Migraciones:** Una única ejecución de Prisma migra a todos los tenants simultáneamente.
- **Riesgo mitigado:** El típico problema del shared-schema (olvidar el filtro) se elimina con RLS forzado.

### 1.3 Diagrama de Capas/Componentes

```mermaid
flowchart TB
    subgraph Cliente["🌐 Cliente (Browser)"]
        SUB["empresa1.nexoserp.com<br/>empresa2.nexoserp.com"]
    end

    subgraph Edge["☁️ Edge / CDN"]
        CF["Cloudflare<br/>(DNS wildcard + WAF)"]
    end

    subgraph Frontend["🎨 Frontend - Next.js 14"]
        APP["App Router<br/>+ Server Components"]
        MW["middleware.ts<br/>(extrae tenant del subdominio)"]
        UI["shadcn/ui + Tailwind"]
        STATE["Zustand + TanStack Query"]
    end

    subgraph Backend["⚙️ Backend - NestJS 10"]
        GATEWAY["API Gateway<br/>(global guards + interceptors)"]
        AUTH_M["Módulo Auth<br/>JWT + Refresh"]
        TENANT_M["Módulo Tenants"]
        PROD_M["Módulo Products"]
        INV_M["Módulo Inventory"]
        SALES_M["Módulo Sales"]
        CUST_M["Módulo Customers"]
        TENANT_CTX["TenantContext<br/>(AsyncLocalStorage)"]
    end

    subgraph Datos["🗄️ Capa de Datos"]
        PRISMA["Prisma ORM<br/>(con extensión RLS)"]
        PG[("PostgreSQL 16<br/>+ Row-Level Security")]
        REDIS[("Redis<br/>cache + sessions")]
    end

    subgraph Externos["🔌 Servicios Externos"]
        S3["S3 / R2<br/>(archivos)"]
        SMTP["Resend<br/>(emails)"]
        SENTRY["Sentry<br/>(errors)"]
        LOGS["Better Stack<br/>(logs)"]
    end

    SUB --> CF --> APP
    APP --> MW --> GATEWAY
    UI --> APP
    STATE --> APP
    GATEWAY --> AUTH_M & TENANT_M & PROD_M & INV_M & SALES_M & CUST_M
    AUTH_M & TENANT_M & PROD_M & INV_M & SALES_M & CUST_M --> TENANT_CTX
    TENANT_CTX --> PRISMA --> PG
    GATEWAY --> REDIS
    PROD_M --> S3
    AUTH_M --> SMTP
    Backend -.-> SENTRY & LOGS
```

### 1.4 Autenticación y Autorización

**Flujo de autenticación:**

1. Usuario accede a `empresa1.nexoserp.com/login`.
2. `middleware.ts` (Next.js) extrae `tenantSlug = "empresa1"` del subdominio y lo añade al header `X-Tenant-Slug`.
3. POST `/auth/login` con `{ email, password }` + header `X-Tenant-Slug`.
4. Backend valida: (a) el tenant existe y está activo, (b) el usuario pertenece a ese tenant, (c) la contraseña hash coincide (argon2id).
5. Backend emite **JWT de acceso (15 min)** + **Refresh token (7 días, httpOnly cookie)**.

**Estructura del JWT:**

```json
{
  "sub": "user_uuid",
  "tenantId": "tenant_uuid",
  "tenantSlug": "empresa1",
  "roles": ["admin"],
  "permissions": ["products:write", "sales:read"],
  "iat": 1735000000,
  "exp": 1735000900
}
```

**Autorización (RBAC):**

- Roles del sistema: `OWNER`, `ADMIN`, `MANAGER`, `OPERATOR`, `VIEWER`.
- Permisos granulares: `<recurso>:<acción>` (ej: `products:write`, `inventory:adjust`, `sales:create`, `reports:view`).
- Decoradores en NestJS: `@Roles('ADMIN')`, `@Permissions('sales:create')`.
- Guard global: `JwtAuthGuard` → `TenantGuard` (verifica que `req.user.tenantId === resolved tenant`) → `RolesGuard`.

### 1.5 Identificación de Tenant por Subdominio

**DNS:** Registro wildcard `*.nexoserp.com` apuntando al edge.

**Resolución:**

```typescript
// middleware.ts (Next.js)
export function middleware(request: NextRequest) {
  const host = request.headers.get('host') ?? '';
  const subdomain = host.split('.')[0]; // "empresa1"

  if (['www', 'app', 'api', ''].includes(subdomain)) {
    // Landing pública o consola de admin global
    return NextResponse.next();
  }

  const response = NextResponse.next();
  response.headers.set('x-tenant-slug', subdomain);
  return response;
}
```

```typescript
// tenant.middleware.ts (NestJS)
@Injectable()
export class TenantMiddleware implements NestMiddleware {
  constructor(private readonly tenants: TenantsService) {}

  async use(req: Request, _res: Response, next: NextFunction) {
    const slug = req.headers['x-tenant-slug'] as string;
    if (!slug) throw new BadRequestException('Tenant header missing');

    const tenant = await this.tenants.findActiveBySlug(slug);
    if (!tenant) throw new NotFoundException('Tenant not found or inactive');

    // AsyncLocalStorage propaga el tenant a Prisma sin pasarlo manualmente
    TenantContext.run({ tenantId: tenant.id, slug }, () => next());
  }
}
```

---

## 2️⃣ Diseño de Base de Datos

### 2.1 Modelo Entidad-Relación (Mermaid)

```mermaid
erDiagram
    TENANTS ||--o{ USERS : "tiene"
    TENANTS ||--o{ PRODUCTS : "tiene"
    TENANTS ||--o{ CATEGORIES : "tiene"
    TENANTS ||--o{ CUSTOMERS : "tiene"
    TENANTS ||--o{ SALES : "tiene"
    TENANTS ||--o{ WAREHOUSES : "tiene"
    USERS }o--|| ROLES : "tiene"
    ROLES ||--o{ ROLE_PERMISSIONS : "agrupa"
    PERMISSIONS ||--o{ ROLE_PERMISSIONS : "se asigna a"
    CATEGORIES ||--o{ PRODUCTS : "clasifica"
    PRODUCTS ||--o{ INVENTORY : "tiene stock en"
    WAREHOUSES ||--o{ INVENTORY : "almacena"
    INVENTORY ||--o{ STOCK_MOVEMENTS : "registra"
    USERS ||--o{ STOCK_MOVEMENTS : "ejecuta"
    CUSTOMERS ||--o{ SALES : "compra"
    USERS ||--o{ SALES : "registra"
    SALES ||--o{ SALE_ITEMS : "contiene"
    PRODUCTS ||--o{ SALE_ITEMS : "se vende como"
    SALES ||--o| INVOICES : "genera"
    USERS ||--o{ AUDIT_LOGS : "produce"
```

### 2.2 Catálogo de Tablas

> **Nota:** Toda tabla de negocio incluye `tenant_id UUID NOT NULL` y queda protegida por RLS. Los timestamps `created_at`, `updated_at` y `deleted_at` (soft delete) están presentes en todas salvo donde se indique.

#### `tenants` (raíz, sin `tenant_id`)

| Columna | Tipo | Constraints | Notas |
|---|---|---|---|
| id | UUID | PK, default gen_random_uuid() | |
| slug | VARCHAR(63) | UNIQUE, NOT NULL | Subdominio (`empresa1`) |
| name | VARCHAR(200) | NOT NULL | Razón social |
| business_type | ENUM | NOT NULL | `GREENHOUSE`, `MEAT_PROCESSING`, `DISTRIBUTOR`, `OTHER` |
| status | ENUM | NOT NULL, default 'TRIAL' | `TRIAL`, `ACTIVE`, `SUSPENDED`, `CANCELLED` |
| settings | JSONB | default '{}' | Configuración por tenant (moneda, zona horaria, etc.) |
| trial_ends_at | TIMESTAMPTZ | NULL | |
| created_at | TIMESTAMPTZ | NOT NULL, default now() | |
| updated_at | TIMESTAMPTZ | NOT NULL | |

**Índices:** `UNIQUE(slug)`, `INDEX(status)`.

#### `users`

| Columna | Tipo | Constraints | Notas |
|---|---|---|---|
| id | UUID | PK | |
| tenant_id | UUID | FK → tenants(id), NOT NULL | RLS |
| email | VARCHAR(255) | NOT NULL | |
| password_hash | TEXT | NOT NULL | argon2id |
| full_name | VARCHAR(200) | NOT NULL | |
| role_id | UUID | FK → roles(id), NOT NULL | |
| is_active | BOOLEAN | NOT NULL, default true | |
| last_login_at | TIMESTAMPTZ | NULL | |
| created_at, updated_at, deleted_at | TIMESTAMPTZ | | |

**Índices:** `UNIQUE(tenant_id, email)`, `INDEX(tenant_id, is_active)`.

#### `roles`

| Columna | Tipo | Constraints |
|---|---|---|
| id | UUID | PK |
| tenant_id | UUID | FK → tenants(id), NOT NULL |
| name | VARCHAR(50) | NOT NULL |
| description | TEXT | NULL |
| is_system | BOOLEAN | default false (roles base no editables) |

**Índices:** `UNIQUE(tenant_id, name)`.

#### `permissions` (catálogo global, sin `tenant_id`)

| Columna | Tipo | Constraints |
|---|---|---|
| id | UUID | PK |
| code | VARCHAR(100) | UNIQUE, NOT NULL (ej: `products:write`) |
| description | TEXT | |

#### `role_permissions`

| Columna | Tipo | Constraints |
|---|---|---|
| role_id | UUID | FK → roles(id), ON DELETE CASCADE |
| permission_id | UUID | FK → permissions(id) |

**PK compuesta:** `(role_id, permission_id)`.

#### `categories`

| Columna | Tipo | Constraints |
|---|---|---|
| id | UUID | PK |
| tenant_id | UUID | FK, NOT NULL |
| name | VARCHAR(150) | NOT NULL |
| parent_id | UUID | FK → categories(id), NULL (jerarquía) |
| description | TEXT | |

**Índices:** `UNIQUE(tenant_id, name, parent_id)`, `INDEX(tenant_id, parent_id)`.

#### `products`

| Columna | Tipo | Constraints |
|---|---|---|
| id | UUID | PK |
| tenant_id | UUID | FK, NOT NULL |
| sku | VARCHAR(50) | NOT NULL |
| name | VARCHAR(200) | NOT NULL |
| description | TEXT | |
| category_id | UUID | FK → categories(id), NULL |
| unit | VARCHAR(20) | NOT NULL (ej: `kg`, `unit`, `box`) |
| price | NUMERIC(12,2) | NOT NULL, CHECK ≥ 0 |
| cost | NUMERIC(12,2) | default 0 |
| min_stock | NUMERIC(12,3) | default 0 |
| is_active | BOOLEAN | default true |
| metadata | JSONB | default '{}' (campos custom por sector) |

**Índices:** `UNIQUE(tenant_id, sku)`, `INDEX(tenant_id, category_id)`, `INDEX(tenant_id, name) USING gin (name gin_trgm_ops)` (búsqueda fuzzy).

#### `warehouses`

| Columna | Tipo | Constraints |
|---|---|---|
| id | UUID | PK |
| tenant_id | UUID | FK, NOT NULL |
| name | VARCHAR(150) | NOT NULL |
| address | TEXT | |
| is_default | BOOLEAN | default false |

#### `inventory` (stock por producto/almacén)

| Columna | Tipo | Constraints |
|---|---|---|
| id | UUID | PK |
| tenant_id | UUID | FK, NOT NULL |
| product_id | UUID | FK → products(id), NOT NULL |
| warehouse_id | UUID | FK → warehouses(id), NOT NULL |
| quantity | NUMERIC(12,3) | NOT NULL, CHECK ≥ 0, default 0 |
| reserved | NUMERIC(12,3) | default 0 |

**Índices:** `UNIQUE(tenant_id, product_id, warehouse_id)`.

#### `stock_movements`

| Columna | Tipo | Constraints |
|---|---|---|
| id | UUID | PK |
| tenant_id | UUID | FK, NOT NULL |
| inventory_id | UUID | FK → inventory(id), NOT NULL |
| type | ENUM | `IN`, `OUT`, `ADJUSTMENT`, `TRANSFER` |
| quantity | NUMERIC(12,3) | NOT NULL |
| reference_type | VARCHAR(30) | NULL (`SALE`, `PURCHASE`, `MANUAL`) |
| reference_id | UUID | NULL |
| user_id | UUID | FK → users(id) |
| notes | TEXT | |
| created_at | TIMESTAMPTZ | NOT NULL |

**Índices:** `INDEX(tenant_id, inventory_id, created_at DESC)`, `INDEX(tenant_id, reference_type, reference_id)`.

#### `customers`

| Columna | Tipo | Constraints |
|---|---|---|
| id | UUID | PK |
| tenant_id | UUID | FK, NOT NULL |
| name | VARCHAR(200) | NOT NULL |
| tax_id | VARCHAR(30) | (RFC, NIT, RUT…) |
| email | VARCHAR(255) | |
| phone | VARCHAR(30) | |
| address | TEXT | |
| credit_limit | NUMERIC(12,2) | default 0 |

**Índices:** `UNIQUE(tenant_id, tax_id) WHERE tax_id IS NOT NULL`, `INDEX(tenant_id, name)`.

#### `sales`

| Columna | Tipo | Constraints |
|---|---|---|
| id | UUID | PK |
| tenant_id | UUID | FK, NOT NULL |
| number | VARCHAR(20) | NOT NULL (folio, ej: `V-000123`) |
| customer_id | UUID | FK → customers(id), NULL (venta mostrador) |
| user_id | UUID | FK → users(id), NOT NULL |
| status | ENUM | `DRAFT`, `CONFIRMED`, `CANCELLED` |
| subtotal | NUMERIC(12,2) | NOT NULL |
| tax | NUMERIC(12,2) | default 0 |
| total | NUMERIC(12,2) | NOT NULL |
| paid_at | TIMESTAMPTZ | NULL |
| notes | TEXT | |

**Índices:** `UNIQUE(tenant_id, number)`, `INDEX(tenant_id, status, created_at DESC)`, `INDEX(tenant_id, customer_id)`.

#### `sale_items`

| Columna | Tipo | Constraints |
|---|---|---|
| id | UUID | PK |
| tenant_id | UUID | FK, NOT NULL |
| sale_id | UUID | FK → sales(id) ON DELETE CASCADE |
| product_id | UUID | FK → products(id) |
| quantity | NUMERIC(12,3) | NOT NULL, CHECK > 0 |
| unit_price | NUMERIC(12,2) | NOT NULL |
| discount | NUMERIC(12,2) | default 0 |
| subtotal | NUMERIC(12,2) | NOT NULL |

#### `invoices`

| Columna | Tipo | Constraints |
|---|---|---|
| id | UUID | PK |
| tenant_id | UUID | FK, NOT NULL |
| sale_id | UUID | FK → sales(id), UNIQUE |
| number | VARCHAR(30) | NOT NULL |
| issued_at | TIMESTAMPTZ | NOT NULL |
| pdf_url | TEXT | (S3 key) |

#### `audit_logs`

| Columna | Tipo | Constraints |
|---|---|---|
| id | BIGSERIAL | PK |
| tenant_id | UUID | NOT NULL |
| user_id | UUID | NULL |
| action | VARCHAR(50) | (`CREATE`, `UPDATE`, `DELETE`, `LOGIN`) |
| entity | VARCHAR(50) | (`Product`, `Sale`, …) |
| entity_id | UUID | |
| diff | JSONB | (cambios) |
| ip | INET | |
| user_agent | TEXT | |
| created_at | TIMESTAMPTZ | NOT NULL |

**Índices:** `INDEX(tenant_id, entity, entity_id)`, `INDEX(tenant_id, created_at DESC)`.

### 2.3 Aislamiento Multi-Tenant a Nivel de BD

**Activación de RLS (ejemplo `products`):**

```sql
ALTER TABLE products ENABLE ROW LEVEL SECURITY;
ALTER TABLE products FORCE ROW LEVEL SECURITY; -- también aplica al owner

CREATE POLICY tenant_isolation_products ON products
  USING (tenant_id = current_setting('app.tenant_id')::uuid)
  WITH CHECK (tenant_id = current_setting('app.tenant_id')::uuid);
```

**Inyección del contexto en cada request (Prisma):**

```typescript
// prisma-tenant.extension.ts
export const tenantExtension = Prisma.defineExtension((client) =>
  client.$extends({
    query: {
      $allModels: {
        async $allOperations({ args, query }) {
          const ctx = TenantContext.getStore();
          if (!ctx) throw new Error('Tenant context missing');
          await client.$executeRawUnsafe(
            `SET LOCAL app.tenant_id = '${ctx.tenantId}'`,
          );
          return query(args);
        },
      },
    },
  }),
);
```

> **Defensa en profundidad:** además del RLS, Prisma incluye `tenant_id` en todos los `where` automáticamente vía un middleware. Si el RLS fallara, el filtro aplicativo sigue activo. Si el filtro aplicativo fallara, el RLS bloquea.

### 2.4 Estrategia de Migraciones y Seeds

- **Migraciones:** Prisma Migrate. Convención: `YYYYMMDDHHMM_descripcion`. Ejecutadas en CI antes del deploy. Reversibles documentando el SQL `down` manualmente cuando aplique.
- **Seeds:**
  - `seed:permissions` → catálogo global de permisos (idempotente).
  - `seed:dev` → 2 tenants ficticios + usuarios de prueba (solo en `NODE_ENV !== 'production'`).
  - `seed:tenant <slug>` → al crear un tenant: roles base (`OWNER`, `ADMIN`, …), almacén default, categorías template según `business_type`.

```bash
npx prisma migrate dev --name add_inventory_table
npx prisma migrate deploy   # producción
pnpm seed:permissions
```

---

## 3️⃣ Stack Tecnológico

### 3.1 Frontend

| Componente | Elección | Justificación |
|---|---|---|
| Framework | **Next.js 14.x (App Router)** | SSR/RSC para SEO de la landing y rapidez en dashboard, middleware nativo para resolver subdominios, gran comunidad. |
| Lenguaje | TypeScript 5.x | Tipado obligatorio del contrato OpenAPI. |
| UI | **shadcn/ui + Tailwind CSS 3.x + Radix UI** | Componentes copy-paste (sin lock-in), accesibles, fáciles de personalizar. |
| Iconos | lucide-react | |
| Estado servidor | **TanStack Query v5** | Cache, invalidación, retry automáticos. |
| Estado cliente | **Zustand** | Simple, sin boilerplate (vs Redux). |
| Formularios | **React Hook Form + Zod** | Validación compartida con backend. |
| Tablas | TanStack Table v8 | Headless, virtualización. |
| Gráficas | Recharts | Suficiente para dashboards MVP. |
| Routing | App Router (Next.js) | Nativo. |

### 3.2 Backend

| Componente | Elección | Justificación |
|---|---|---|
| Lenguaje | TypeScript 5.x | Compartir DTOs/Zod schemas con frontend. |
| Runtime | Node.js 20 LTS | LTS hasta abril 2026, soporte nativo `fetch`. |
| Framework | **NestJS 10.x** | Modular, DI, decoradores, ecosistema maduro de guards/interceptors ideales para multi-tenancy. |
| ORM | **Prisma 5.x** | Tipado fuerte, migraciones, soporte para extensiones (RLS). |
| Validación | **Zod 3.x + nestjs-zod** | Mismo schema en front y back. |
| Auth | `@nestjs/jwt` + `passport-jwt` + `argon2` | Estándar, seguro. |
| Docs API | `@nestjs/swagger` (OpenAPI 3.1) | Generado automáticamente. |
| Jobs | BullMQ + Redis | Para reportes, emails, generación de PDFs. |
| Logs | Pino | Performante, JSON estructurado. |

### 3.3 Base de Datos

| Componente | Elección | Justificación |
|---|---|---|
| Motor | **PostgreSQL 16** | RLS robusto, JSONB, extensiones (`pg_trgm`, `uuid-ossp`), licencia libre, gestionado en cualquier cloud. |
| Cache | Redis 7 | Sesiones, rate limit, queue de BullMQ. |
| Backups | Snapshots diarios del provider + PITR ≥ 7 días | |

### 3.4 Infraestructura

| Componente | Elección | Justificación |
|---|---|---|
| Hosting | **Railway** (MVP) → AWS ECS Fargate (post-MVP) | Railway despliega Docker en minutos, BD gestionada incluida; migración a AWS factible cuando justifique. |
| DNS / Edge | **Cloudflare** | Wildcard `*.nexoserp.com` + WAF + cache estático gratis. |
| Contenedores | **Docker + Docker Compose** (dev), Dockerfile multi-stage (prod) | |
| CI/CD | **GitHub Actions** | Gratis para repos privados pequeños, integra con Railway. |
| Almacenamiento archivos | **Cloudflare R2** (S3-compatible) | Sin egress fees vs AWS S3. |
| Email transaccional | **Resend** | DX moderna, free tier 3k emails/mes. |
| Monorepo | **Turborepo + pnpm workspaces** | Cache de builds, paralelización. |

### 3.5 Herramientas Auxiliares

| Componente | Elección |
|---|---|
| Testing unitario | Vitest |
| Testing E2E backend | Supertest + Vitest |
| Testing E2E frontend | Playwright |
| Lint | ESLint 9 (flat config) + Prettier 3 |
| Pre-commit | Husky + lint-staged + commitlint |
| Type check | `tsc --noEmit` en CI |
| Errores | Sentry |
| Logs centralizados | Better Stack (Logtail) |
| Métricas | Railway built-in + Sentry Performance |
| Documentación interna | Markdown en `/docs` + Mermaid |

---

## 4️⃣ Requisitos Previos

### 4.1 Software (versiones específicas)

```bash
node       v20.11.x  (recomendado: nvm)
pnpm       v9.x
docker     >= 24.x
docker compose plugin
git        >= 2.40
postgres   16   (vía Docker)
redis      7    (vía Docker)
```

### 4.2 Cuentas y Servicios Externos

| Servicio | Uso | Plan |
|---|---|---|
| GitHub (org) | Repo + Actions | Free |
| Railway | Hosting + BD MVP | Hobby ($5/dev) |
| Cloudflare | DNS + R2 + WAF | Free + R2 ~$1/mes |
| Resend | Emails | Free (3k/mes) |
| Sentry | Errores | Developer (free) |
| Better Stack | Logs | Free |
| 1Password / Doppler | Gestión de secretos | Team |

### 4.3 Conocimientos Mínimos por Rol

| Rol | Debe saber |
|---|---|
| P1 — DevOps | Docker, GitHub Actions, DNS, IaC básico, PostgreSQL admin |
| P2 — Backend Core | NestJS, Prisma, JWT, RLS de Postgres, testing |
| P3 — Backend Negocio | NestJS, transacciones SQL, modelado de dominio, testing |
| P4 — Frontend | React, Next.js App Router, Tailwind, TanStack Query, formularios |

### 4.4 Configuración de Entornos

| Entorno | Branch | URL | Datos |
|---|---|---|---|
| Local (dev) | feature/* | `localhost:3000` / `*.lvh.me:3000` | Docker Compose |
| Staging | develop | `*.staging.nexoserp.com` | BD efímera, datos sintéticos |
| Producción | main | `*.nexoserp.com` | BD real con backups |

> `lvh.me` resuelve a `127.0.0.1`, útil para subdominios en local: `empresa1.lvh.me:3000`.

### 4.5 Variables de Entorno

```bash
# .env.example
# --- App ---
NODE_ENV=development
APP_URL=http://lvh.me:3000
API_URL=http://api.lvh.me:4000
ROOT_DOMAIN=lvh.me

# --- Database ---
DATABASE_URL=postgresql://nexos:nexos@localhost:5432/nexos?schema=public
SHADOW_DATABASE_URL=postgresql://nexos:nexos@localhost:5432/nexos_shadow

# --- Redis ---
REDIS_URL=redis://localhost:6379

# --- Auth ---
JWT_ACCESS_SECRET=<openssl rand -base64 32>
JWT_REFRESH_SECRET=<openssl rand -base64 32>
JWT_ACCESS_TTL=15m
JWT_REFRESH_TTL=7d
ARGON2_MEMORY_COST=19456
ARGON2_TIME_COST=2

# --- Storage ---
R2_ACCOUNT_ID=...
R2_ACCESS_KEY_ID=...
R2_SECRET_ACCESS_KEY=...
R2_BUCKET=nexos-files

# --- Email ---
RESEND_API_KEY=...
EMAIL_FROM=no-reply@nexoserp.com

# --- Observability ---
SENTRY_DSN=...
LOG_LEVEL=info
```

---

## 5️⃣ Estrategia de Ramas (Git Flow Adaptado)

### 5.1 Estructura de Ramas

```
main              ← producción (protegida, solo merge desde release/* o hotfix/*)
└── develop       ← integración (protegida, solo merge desde feature/* o release/*)
    ├── feature/NX-P1-001-monorepo-setup
    ├── feature/NX-P2-014-jwt-auth
    └── feature/NX-P4-022-login-page
release/v1.0.0    ← estabilización pre-producción
hotfix/NX-H-001-fix-rls-policy   ← fixes urgentes (rama desde main)
```

### 5.2 Convención de Nombres

```
feature/NX-<P{n}>-<###>-<slug-corto>
fix/NX-<P{n}>-<###>-<slug-corto>
hotfix/NX-H-<###>-<slug-corto>
release/v<MAJOR>.<MINOR>.<PATCH>
chore/<slug>
docs/<slug>
```

Ejemplos válidos:
- `feature/NX-P2-014-jwt-auth`
- `fix/NX-P3-031-stock-negative-bug`
- `hotfix/NX-H-002-tenant-leak`

### 5.3 Política de Pull Requests

1. PR siempre apunta a `develop` (excepto `hotfix/*` → `main` + cherry-pick a `develop`).
2. Título del PR: `NX-P2-014: feat(auth): implement JWT login flow`.
3. Descripción obligatoria: contexto, cambios, criterios de aceptación cumplidos, capturas si aplica, checklist.
4. **Mínimo 1 reviewer aprobando** (2 si toca seguridad/auth/multi-tenancy).
5. CI verde obligatorio: lint + typecheck + tests + build.
6. **No self-merge.** El que aprueba hace squash-merge.
7. Borrar la rama tras el merge.
8. Revisión cruzada: P1↔P2, P3↔P4 como pares por defecto, rotando cada 2 semanas.

### 5.4 Conventional Commits

```
<type>(<scope>): <subject>

[body opcional]

[footer opcional: BREAKING CHANGE, refs]
```

**Types permitidos:** `feat`, `fix`, `docs`, `style`, `refactor`, `perf`, `test`, `build`, `ci`, `chore`, `revert`.

**Ejemplos:**
```
feat(auth): add refresh token rotation
fix(inventory): prevent negative stock on concurrent sales
chore(deps): bump prisma to 5.20
test(sales): cover discount calculation edge cases
```

Validado por `commitlint` + Husky en `commit-msg`.

---

## 6️⃣ Distribución de Tareas (4 Personas en Paralelo)

> **Nota de paralelización:** las semanas 1-2 son las más críticas para minimizar dependencias. Se publica el contrato OpenAPI desde el día 3 (mocks con MSW para front), y los módulos de negocio se construyen contra fixtures en BD.
>
> Estimación: **SP** = story points (Fibonacci). 1 SP ≈ 2-3 horas.

### 👤 Persona 1 — Arquitecto / DevOps & Infraestructura

| ID | Tarea | Criterios de Aceptación | SP | Rama | Dep. | Orden |
|---|---|---|---|---|---|---|
| NX-P1-001 | Bootstrap monorepo Turborepo + pnpm | Estructura `apps/{web,api}` y `packages/{config,types,ui}` creada; `pnpm dev` levanta ambos; `turbo build` funciona | 3 | `feature/NX-P1-001-monorepo-setup` | — | 1 |
| NX-P1-002 | Docker Compose para dev (Postgres 16, Redis, Mailhog) | `docker compose up` levanta todo; healthchecks OK; volúmenes persistentes | 2 | `feature/NX-P1-002-docker-compose` | 001 | 2 |
| NX-P1-003 | Configuración ESLint flat config + Prettier + Husky + commitlint | `pnpm lint` y `pnpm format` funcionan; pre-commit bloquea código sucio; commits inválidos rechazados | 3 | `feature/NX-P1-003-lint-husky` | 001 | 3 |
| NX-P1-004 | Workflow CI en GitHub Actions (lint + typecheck + test + build) | PR en `develop` ejecuta el job; cache de pnpm activado; <5 min en promedio | 3 | `feature/NX-P1-004-ci-pipeline` | 001-003 | 4 |
| NX-P1-005 | Dockerfile multi-stage para `api` y `web` | Imágenes <300 MB; build en CI; `docker run` levanta ambos | 3 | `feature/NX-P1-005-dockerfiles` | 001 | 5 |
| NX-P1-006 | Setup Railway (BD, Redis, deploys de develop→staging) | URL staging accesible; deploy automático en push a `develop`; logs visibles | 5 | `feature/NX-P1-006-railway-staging` | 005 | 6 |
| NX-P1-007 | Cloudflare DNS wildcard + cert | `*.staging.nexoserp.com` resuelve y sirve HTTPS | 2 | `feature/NX-P1-007-cloudflare-dns` | 006 | 7 |
| NX-P1-008 | Integración Sentry en api y web | Errores aparecen en Sentry; source maps subidos en CI | 3 | `feature/NX-P1-008-sentry` | 004 | 8 |
| NX-P1-009 | Logging con Pino + envío a Better Stack | Logs estructurados JSON; correlation id por request | 3 | `feature/NX-P1-009-logging` | 005 | 9 |
| NX-P1-010 | Branch protection rules + plantilla de PR + CODEOWNERS | `main` y `develop` requieren PR + CI verde + 1 review; plantilla aplicada | 1 | `chore/NX-P1-010-branch-protection` | 004 | 10 |
| NX-P1-011 | Gestión de secretos (Doppler o GH Encrypted Secrets) | Secretos no en git; staging y prod separados; rotación documentada | 2 | `feature/NX-P1-011-secrets` | 006 | 11 |
| NX-P1-012 | Setup R2 + lib de upload firmado | `getPresignedUrl()` retorna URL válida; bucket creado con CORS | 3 | `feature/NX-P1-012-r2-storage` | 006 | 12 |
| NX-P1-013 | Backups automáticos + runbook de restore | PITR activado; documento `/docs/runbooks/restore.md` validado con drill | 3 | `feature/NX-P1-013-backups` | 006 | 13 |
| NX-P1-014 | Pipeline de deploy a producción (release/* → main) | Tag `v1.0.0` dispara deploy; rollback documentado | 5 | `feature/NX-P1-014-prod-deploy` | 006-013 | 14 |
| NX-P1-015 | Documentación de arquitectura `/docs/architecture.md` | Diagrama actualizado; ADRs (Architecture Decision Records) iniciados | 3 | `docs/NX-P1-015-architecture` | continuo | continuo |

**Total P1:** ~44 SP

### 👤 Persona 2 — Backend Core & Multi-Tenancy

| ID | Tarea | Criterios de Aceptación | SP | Rama | Dep. | Orden |
|---|---|---|---|---|---|---|
| NX-P2-001 | Bootstrap NestJS + Prisma + Zod | App levanta en `:4000`; `/health` retorna 200; Prisma conectado | 3 | `feature/NX-P2-001-nest-bootstrap` | P1-001, P1-002 | 1 |
| NX-P2-002 | Schema Prisma inicial (tenants, users, roles, permissions) | Migración aplicada; tablas con tenant_id; índices presentes | 3 | `feature/NX-P2-002-base-schema` | 001 | 2 |
| NX-P2-003 | Implementar Row-Level Security en migración SQL | Policies activas; test verifica aislamiento (tenant A no ve datos de tenant B) | 5 | `feature/NX-P2-003-rls-policies` | 002 | 3 |
| NX-P2-004 | TenantContext con AsyncLocalStorage + extensión Prisma | Cada query setea `app.tenant_id`; sin contexto → query falla | 5 | `feature/NX-P2-004-tenant-context` | 003 | 4 |
| NX-P2-005 | Middleware de resolución de tenant por header `X-Tenant-Slug` | Tenant inactivo → 404; slug vacío → 400; tenant activo → req.tenant poblado | 3 | `feature/NX-P2-005-tenant-middleware` | 004 | 5 |
| NX-P2-006 | Módulo Auth: registro de tenant + admin (signup) | POST `/auth/signup` crea tenant + user owner + roles base + warehouse default; transaccional | 5 | `feature/NX-P2-006-tenant-signup` | 005 | 6 |
| NX-P2-007 | Login con JWT + refresh token (httpOnly cookie) | POST `/auth/login` retorna access + setea refresh cookie; argon2id | 5 | `feature/NX-P2-007-jwt-auth` | 006 | 7 |
| NX-P2-008 | Refresh token rotation + logout | POST `/auth/refresh` rota; logout invalida en Redis | 3 | `feature/NX-P2-008-refresh-rotation` | 007 | 8 |
| NX-P2-009 | Guards globales: JwtAuthGuard, TenantGuard, RolesGuard | Requests sin token → 401; token de otro tenant → 403; rol insuficiente → 403 | 5 | `feature/NX-P2-009-guards` | 007 | 9 |
| NX-P2-010 | RBAC: catálogo de permisos + asignación a roles | Seed de permisos idempotente; admin puede CRUD roles del tenant | 5 | `feature/NX-P2-010-rbac` | 009 | 10 |
| NX-P2-011 | CRUD usuarios dentro del tenant (invitación por email) | Owner invita usuario; email con link de activación expira en 24h | 5 | `feature/NX-P2-011-user-invites` | 010, P1-008 (email) | 11 |
| NX-P2-012 | OpenAPI/Swagger + tipos compartidos en `packages/types` | `/api/docs` accesible; tipos generados consumidos por front | 3 | `feature/NX-P2-012-openapi` | 002 | 4 |
| NX-P2-013 | Test suite de aislamiento multi-tenant | 10+ casos: tenant A no ve/edita/borra datos de B; cobertura 100% en TenantGuard | 5 | `feature/NX-P2-013-tenant-tests` | 005 | 12 |
| NX-P2-014 | Audit log middleware (interceptor global) | Toda mutación queda registrada con user, ip, diff | 3 | `feature/NX-P2-014-audit-logs` | 010 | 13 |
| NX-P2-015 | Rate limiting por tenant + por IP (Redis) | 100 req/min por usuario, 10/min en login | 2 | `feature/NX-P2-015-rate-limit` | P1-002 | 14 |
| NX-P2-016 | Endpoints de admin global (super-admin) | `/admin/tenants` CRUD; protegido por SUPERADMIN | 3 | `feature/NX-P2-016-superadmin` | 010 | 15 |

**Total P2:** ~63 SP

### 👤 Persona 3 — Backend Módulos de Negocio

> Trabaja en paralelo desde la semana 2 contra un mock del TenantContext mientras P2 termina NX-P2-004. Desde la semana 3 ya consume el contexto real.

| ID | Tarea | Criterios de Aceptación | SP | Rama | Dep. | Orden |
|---|---|---|---|---|---|---|
| NX-P3-001 | Schema Prisma: categories, products, warehouses | Migración aplicada con índices; constraint `UNIQUE(tenant_id, sku)` | 3 | `feature/NX-P3-001-products-schema` | P2-002 | 1 |
| NX-P3-002 | CRUD Categorías (con jerarquía) | Crear/editar/borrar (soft); evita ciclos en parent_id; lista con árbol | 3 | `feature/NX-P3-002-categories-crud` | 001, P2-009 | 2 |
| NX-P3-003 | CRUD Productos + búsqueda fuzzy + filtros | Paginación cursor; búsqueda por SKU/nombre con `pg_trgm`; filtro por categoría | 5 | `feature/NX-P3-003-products-crud` | 001, P2-009 | 3 |
| NX-P3-004 | Schema Prisma: inventory + stock_movements | Migración; constraint quantity ≥ 0 | 2 | `feature/NX-P3-004-inventory-schema` | 001 | 4 |
| NX-P3-005 | Servicio de Inventario (entrada/salida/ajuste) | Movimientos transaccionales; bloqueo optimista; auditados | 5 | `feature/NX-P3-005-inventory-service` | 004, P2-014 | 5 |
| NX-P3-006 | Endpoint de inventario por almacén + alertas de min_stock | Listado paginado; campo `is_low_stock` calculado | 3 | `feature/NX-P3-006-inventory-endpoints` | 005 | 6 |
| NX-P3-007 | Schema Prisma: customers | Migración + índices | 1 | `feature/NX-P3-007-customers-schema` | P2-002 | 7 |
| NX-P3-008 | CRUD Clientes | Validación tax_id por país; búsqueda por nombre/tax_id | 3 | `feature/NX-P3-008-customers-crud` | 007, P2-009 | 8 |
| NX-P3-009 | Schema Prisma: sales + sale_items + invoices | Migración; folio `number` generado por secuencia por tenant | 3 | `feature/NX-P3-009-sales-schema` | P2-002 | 9 |
| NX-P3-010 | Servicio de Ventas (creación atómica con descuento de stock) | Transacción única: crea sale + items + decrementa inventory + registra movements; rollback si stock insuficiente | 8 | `feature/NX-P3-010-sales-service` | 005, 008, 009 | 10 |
| NX-P3-011 | Confirmación / cancelación de venta + devolución de stock | Cancelar venta confirmada repone stock vía movement REVERSE | 5 | `feature/NX-P3-011-sales-lifecycle` | 010 | 11 |
| NX-P3-012 | Generación de factura PDF + upload a R2 | PDF con datos del tenant; URL firmada de descarga | 5 | `feature/NX-P3-012-invoice-pdf` | 010, P1-012 | 12 |
| NX-P3-013 | Endpoint de dashboard (KPIs: ventas del mes, top productos, stock bajo) | Respuesta cacheada 5 min en Redis; invalidada por ventas/movimientos | 5 | `feature/NX-P3-013-dashboard-api` | 010, 006 | 13 |
| NX-P3-014 | Tests de integración de venta (concurrencia + aislamiento) | Test verifica que 2 ventas concurrentes no producen stock negativo; tenant A no ve ventas de B | 5 | `feature/NX-P3-014-sales-tests` | 010 | 14 |
| NX-P3-015 | Endpoints de reportes (CSV export ventas, inventario) | Stream de CSV; respeta permisos `reports:export` | 3 | `feature/NX-P3-015-reports` | 010 | 15 |

**Total P3:** ~59 SP

### 👤 Persona 4 — Frontend & UX

| ID | Tarea | Criterios de Aceptación | SP | Rama | Dep. | Orden |
|---|---|---|---|---|---|---|
| NX-P4-001 | Bootstrap Next.js 14 + Tailwind + shadcn/ui | `pnpm dev` levanta web; layout base con sidebar; tema claro/oscuro | 3 | `feature/NX-P4-001-next-bootstrap` | P1-001 | 1 |
| NX-P4-002 | Cliente API (TanStack Query + axios + interceptor de tenant) | Header `X-Tenant-Slug` automático; refresh de token transparente | 3 | `feature/NX-P4-002-api-client` | 001, P2-012 | 2 |
| NX-P4-003 | Middleware Next.js: extracción de subdominio | `empresa1.lvh.me` setea cookie tenant; `app.lvh.me` muestra app de admin global | 3 | `feature/NX-P4-003-subdomain-mw` | 001 | 3 |
| NX-P4-004 | Mocks con MSW para desarrollo desacoplado | MSW intercepta `/auth/login` y `/products` con fixtures | 3 | `feature/NX-P4-004-msw-mocks` | 002 | 4 |
| NX-P4-005 | Pantalla de signup (registro de tenant) | Formulario validado con Zod; crea tenant y redirige a `<slug>.nexoserp.com` | 3 | `feature/NX-P4-005-signup-page` | 002, P2-006 | 5 |
| NX-P4-006 | Pantalla de login | RHF + Zod; manejo de errores; "remember me" | 2 | `feature/NX-P4-006-login-page` | 002, P2-007 | 6 |
| NX-P4-007 | Layout autenticado: sidebar + topbar + selector usuario | Roles ocultan items del menú; logout funcional | 3 | `feature/NX-P4-007-app-layout` | 006 | 7 |
| NX-P4-008 | Página Productos: lista con búsqueda, filtros, paginación | TanStack Table; debounce 300ms; URL refleja filtros | 5 | `feature/NX-P4-008-products-list` | 007, P3-003 | 8 |
| NX-P4-009 | Modal/drawer de creación y edición de producto | Validación Zod; optimistic update; toast de feedback | 3 | `feature/NX-P4-009-product-form` | 008 | 9 |
| NX-P4-010 | Página Categorías (árbol drag & drop) | Reordenar; crear subcategoría inline | 3 | `feature/NX-P4-010-categories-tree` | 007, P3-002 | 10 |
| NX-P4-011 | Página Inventario: stock por producto/almacén + ajustes | Acción "Ajustar stock" abre modal; histórico de movimientos visible | 5 | `feature/NX-P4-011-inventory-page` | 007, P3-006 | 11 |
| NX-P4-012 | Página Clientes: CRUD + búsqueda | Tabla + formulario; validación tax_id | 3 | `feature/NX-P4-012-customers-page` | 007, P3-008 | 12 |
| NX-P4-013 | Página Nueva Venta (POS-like) | Buscador de productos por SKU/nombre; carrito; selector cliente; descuentos; total reactivo | 8 | `feature/NX-P4-013-new-sale` | 007, P3-010 | 13 |
| NX-P4-014 | Página Ventas: listado + detalle + descarga de factura | Estados con badges; descarga del PDF | 5 | `feature/NX-P4-014-sales-list` | 013, P3-012 | 14 |
| NX-P4-015 | Dashboard: KPIs + gráficas (Recharts) | Ventas del mes, top productos, alertas de stock | 5 | `feature/NX-P4-015-dashboard` | 007, P3-013 | 15 |
| NX-P4-016 | Página de Configuración (perfil, usuarios del tenant, roles) | Owner gestiona usuarios; cambio de password con confirmación | 5 | `feature/NX-P4-016-settings` | 007, P2-011 | 16 |
| NX-P4-017 | Tests E2E con Playwright (flujo crítico: signup → producto → venta) | 5 escenarios pasan en CI; capturas en fallos | 5 | `feature/NX-P4-017-e2e-tests` | 014 | 17 |
| NX-P4-018 | Accesibilidad (a11y): teclado, ARIA, contraste | Lighthouse a11y ≥ 90; navegación con teclado completa | 3 | `feature/NX-P4-018-a11y` | continuo | continuo |

**Total P4:** ~70 SP

### 6.1 Mapa de Dependencias Críticas

```mermaid
gantt
    title Dependencias entre tracks (semanas)
    dateFormat X
    axisFormat S%w

    section P1 (Infra)
    Monorepo + Docker     :p101, 0, 5
    CI + Dockerfile       :p102, 3, 8
    Railway staging       :p103, 7, 12
    Sentry + Logs         :p104, 10, 14
    Prod pipeline         :p105, 30, 40

    section P2 (Core)
    NestJS bootstrap      :p201, 5, 10
    Schema base + RLS     :p202, 8, 14
    TenantContext         :p203, 13, 18
    Auth + JWT            :p204, 17, 25
    Guards + RBAC         :p205, 23, 32

    section P3 (Negocio)
    Productos             :p301, 14, 22
    Inventario            :p302, 22, 30
    Ventas                :p303, 28, 40
    Reportes              :p304, 38, 45

    section P4 (Frontend)
    Bootstrap + MSW       :p401, 5, 12
    Auth pages            :p402, 18, 24
    Productos UI          :p403, 22, 30
    Ventas UI             :p404, 32, 42
    Dashboard + E2E       :p405, 42, 48
```

---

## 7️⃣ Hitos y Fases

### Fase 1 — Cimientos (Semanas 1-2)

**Objetivo:** Cualquier persona del equipo puede `git clone && pnpm dev` y todo levanta.

**Entregables:**
- Monorepo Turborepo con apps y packages.
- Docker Compose para dev.
- CI/CD ejecutándose en cada PR.
- Esqueletos de NestJS y Next.js levantando.
- Staging desplegado con healthcheck.
- Documentación de arquitectura v1 publicada.
- Branch protection y convenciones aplicadas.

**Definition of Done:** PR con `develop` → deploy automático a `staging.nexoserp.com` exitoso.

### Fase 2 — Core Multi-Tenant (Semanas 3-4)

**Objetivo:** Un tenant puede registrarse, su admin puede entrar, y los datos están blindados por RLS.

**Entregables:**
- Schema base: tenants, users, roles, permissions.
- RLS activo y verificado por tests automatizados.
- Signup de tenant + login + refresh + RBAC.
- Middleware de resolución de tenant por subdominio (front + back).
- OpenAPI publicado y consumido por el frontend.
- Audit log operativo.

**Demo de fin de fase:** crear `acme.staging.nexoserp.com`, loguearse, ver dashboard vacío. Otro tenant `globex.staging.nexoserp.com` no ve nada de acme aunque se manipule el JWT.

### Fase 3 — Módulos de Negocio (Semanas 5-7)

**Objetivo:** El producto resuelve un caso real de negocio end-to-end.

**Entregables semana 5:** Productos + Categorías (CRUD completo + UI).
**Entregables semana 6:** Inventario + Almacenes + Ajustes + Clientes.
**Entregables semana 7:** Ventas (POS) + Factura PDF + Dashboard.

**Demo de fin de fase:** un usuario crea productos, ajusta stock, registra una venta a un cliente nuevo, descarga la factura PDF y el dashboard refleja la transacción.

### Fase 4 — Integración y Pulido (Semana 8)

**Objetivo:** MVP listo para clientes piloto.

**Entregables:**
- Tests E2E críticos pasando.
- Accesibilidad ≥ 90 en Lighthouse.
- Pipeline de producción operativo + dominio `nexoserp.com` apuntado.
- Backups + runbook de restore probados con drill.
- Documentación de usuario (onboarding) y de operación (runbooks).
- Hardening de seguridad: review de OWASP Top 10, headers CSP, rate limits ajustados, secretos rotados.
- Bug bash colectivo (1 día completo).
- Release `v1.0.0` con tag y changelog.

**Definition of MVP Done:**
1. ✅ 2+ tenants productivos con datos reales sin cruce.
2. ✅ Cobertura de tests ≥ 70% en módulos de negocio y 100% en lógica de aislamiento.
3. ✅ p95 de respuesta API < 300 ms en endpoints críticos.
4. ✅ Cero alertas de Sentry en últimas 24 h de uso.
5. ✅ Documentación completa de onboarding de un nuevo desarrollador (≤ 1 día para primer PR).

---

## 📋 Anexos

### A. Comandos Frecuentes

```bash
# Desarrollo
pnpm install
pnpm dev                 # levanta web + api en paralelo
pnpm --filter api dev    # solo backend
pnpm --filter web dev    # solo frontend

# Base de datos
pnpm --filter api db:migrate     # aplicar migración
pnpm --filter api db:reset       # resetear (solo dev)
pnpm --filter api db:seed        # seeds

# Testing
pnpm test                # todos los tests
pnpm test:watch
pnpm test:e2e            # Playwright
pnpm test:coverage

# Calidad
pnpm lint
pnpm typecheck
pnpm format

# Build
pnpm build
docker compose -f docker-compose.prod.yml up
```

### B. Política de Seguridad (resumen)

- **Secretos:** nunca en git. Usar Doppler o GH Secrets. Rotar JWT secrets cada 90 días.
- **Contraseñas:** argon2id, mínimo 12 caracteres, validación con `zxcvbn` (score ≥ 3).
- **Headers:** CSP estricta, HSTS 1 año, X-Frame-Options DENY.
- **CORS:** whitelist explícita de subdominios `*.nexoserp.com`.
- **Validación:** todo input pasa por Zod tanto en cliente como servidor.
- **SQL Injection:** imposible con Prisma; consultas raw deben usar `Prisma.sql` con parámetros.
- **RLS:** revisar policies en cada PR que toque schema (CODEOWNERS lo asigna a P2).

### C. Riesgos Conocidos y Mitigación

| Riesgo | Probabilidad | Impacto | Mitigación |
|---|---|---|---|
| Olvido de `tenant_id` en query | Media | Crítico | RLS forzado + tests automatizados |
| JWT comprometido | Baja | Alto | TTL corto + rotación de refresh + revocación en Redis |
| Concurrencia en venta provoca stock negativo | Media | Alto | Transacciones con `SELECT … FOR UPDATE` o constraint CHECK |
| Subdominio mal configurado expone tenant | Baja | Crítico | Test automatizado en CI verifica resolución |
| Equipo sub-estima módulo de ventas | Media | Medio | Buffer de 1 semana en Fase 4; spike previo de prototipo |
| Dependencia bloqueante entre P2 y P3 | Alta | Medio | P3 trabaja con mock de TenantContext hasta semana 3 |

---

**Documento mantenido por el equipo.** Cambios significativos requieren PR con `docs:` y review de al menos 2 personas.
