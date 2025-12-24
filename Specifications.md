# `blafast-fundation` Module specification's

## 1. Introduction

The `blafast-fundation` module is the technical and functional foundation of the BlaFast ERP. It provides all cross-cutting, non–business-specific features on which other modules (e.g. billing, inventory) will be built. It is developed in PHP 8.4 as a module for Laravel 12.

## 2. Technical Dependencies

The module will install and configure the following Laravel dependencies (versions aligned with Laravel 12 and PHP 8.4):

- `laravel/framework` 12.x.
- `laravel/sanctum`: Stateless API authentication via bearer tokens.
- `spatie/laravel-permission`: Role/permission management with the "teams" feature enabled to scope permissions per organization.
- `spatie/laravel-tags`: Polymorphic tagging for models.
- `spatie/laravel-query-builder`: Advanced API querying and filtering.
- `laravel-json-api/laravel`: JSON:API compliant serializers, pagination, and error envelopes.
- `spatie/laravel-medialibrary`: File/media management with named collections and conversion pipelines.
- `spatie/laravel-activitylog`: Audit trail storage.
- `knuckleswtf/scribe`: Automatic API documentation generation.

Optional (recommended) for production deployments:

- `predis/predis` or `ext-redis` for cache and queue acceleration.
- `laravel/octane` if higher throughput is needed later.

## 3. Authentication

Authentication is based on Laravel Sanctum using a single `api` guard configured for bearer tokens. SPA clients authenticate with personal access tokens to keep deployments stateless and horizontally scalable.

### 3.1. Roles and Permissions (`laravel-permission`)

- **Global roles (default)**:
  - `Superadmin`: Full control over the BlaFast instance (organization management, system settings).

- **Organization-level roles**:
  - `Admin`: Full control over an organization (user management, organization roles).
  - `User`: Standard user with permissions specific to one or more modules.
  - `Viewer`: Read-only access to organization data.
  - `Consumer`: Minimal role for external users/clients (e.g. portal access).

- **Permissions**: Fine-grained permissions will be created for each CRUD action on each model. Permissions are assigned to roles, and `spatie/laravel-permission` will run in "teams" mode so every assignment is scoped by `organization_id` while still supporting global roles such as `Superadmin`.

### 3.2. Organization Context Resolution

- Clients must send the active organization with each request through the `X-Organization-Id` header. When omitted, the backend falls back to the last organization stored in the encrypted SPA session, but APIs remain stateless by design.
- Middleware validates that the authenticated user belongs to the requested organization and then stores a per-request context (`OrganizationContext` singleton) that exposes `organization_id`, `organization_slug`, and derived cache tags.
- Superadmins can omit the header to operate in a global context; standard roles must always provide it.

## 4. Multi-Entity Architecture (Multi-tenancy)

### 4.1. `Organization` Model

- **Fields**: `id` (UUID), `name`, `slug` (unique), `address_id`, `vat_number`, `contact_details` (JSON), `settings` (JSON), `is_active`, `peppol_id` (string).
- **Purpose**: Represents a company or client entity of BlaFast.

### 4.2. Data Isolation

- **Strategy**: Single database with an `organization_id` column on all relevant tables.
- **Implementation**: Use of Laravel Global Scopes to automatically filter queries based on the authenticated user’s organization.
- **Membership**: A `User` may belong to multiple `Organization`s with different roles in each. We will use a pivot table `organization_user` with columns `user_id`, `organization_id`, `role`, `is_active`, `joined_at`, `left_at`, and JSON `metadata` to track preferences.
- Organization context is resolved via the `X-Organization-Id` header (see §3.2). For SPA convenience, the latest organization choice is mirrored in the session, but every API call must still include the header for deterministic scoping across stateless deployments.

## 5. Core Data Models

All models must use UUIDs as the primary key in the `id` field.

- **`Address`**: Polymorphic model for storing addresses (linked to `User`, `Organization`, etc.).
- **`Country` & `Currency`**: Localization models (country lists, currencies, and their configurations).
- **`Tag`**: Provided by `spatie/laravel-tags`, polymorphic model.

## 6. Integration by Other Modules

Any module wishing to integrate with BlaFast must document its API, including exposed policies, requests, and resources.

## 7. API Infrastructure

- **Standard**: Follow the JSON:API specification for request and response structures using `laravel-json-api`. We will use `knuckleswtf/scribe` to generate API documentation from request/response resources.
- **Versioning**: API routes will be prefixed by their version (e.g. `/api/v1/...`).
- **Error Handling**: All validation, authorization, and server errors return JSON:API error objects with codes, titles, and detail strings.
- **Pagination**: Cursor pagination using JSON:API `links`/`meta` objects. Default page size is 25, maximum is 100 unless a model overrides via `apiStructure()`.
- **Rate Limiting**: Named limiters in `RouteServiceProvider`: authentication routes → 60 req/min/IP, data routes → 300 req/min/IP. Superadmins are exempt to avoid operational lockouts.

## 8. Dynamic Discovery and Search API

Access to these automatic APIs will be governed by policies, roles, and permissions managed through `spatie/laravel-permission`.

### 8.1. General Principle

The goal is to provide the frontend with metadata for each model so it can dynamically build listing tables, search, and filtering interfaces without hardcoding logic for each data type.

### 8.2. `ExposesApiStructure` Trait

- **Purpose**: A Laravel trait that module developers add to their Eloquent models.
- **Contract**: Models implementing the trait must expose `public static function apiStructure(): array` which returns metadata keys:
  - `label`: translation key for the resource.
  - `fields`: array describing each attribute (`type`, `sortable`, `filterable`, `searchable`, `casts`).
  - `filters`, `sorts`, `allowed_includes`: forwarded to `spatie/laravel-query-builder`.
  - `search`: strategy descriptor (`full_text`, `like`, `none`).
  - `media_collections`: definitions consumed by Media Library.
- **Automation**: The module provides a route macro `Route::dynamicResource(Model::class)` that reads `apiStructure()` and registers list/show/meta endpoints pointing to a base controller.
- **Features**:
  1. Declare which model fields are exposed via the API.
  2. Define properties of each field (filterable, sortable, data type, etc.).
  3. Describe free-text search strategy.
  4. Automatically register the required API routes for the model.

### 8.3. Structure Endpoint: `GET /api/v1/meta/{model-slug}`

- **Purpose**: Return the “identity card” of a model.

**Example response**:
```json
{
  "model": "Product",
  "label": "products",
  "endpoints": {
    "list": "/api/v1/products",
    "view_entity": "/api/v1/products/{entity}",
    "files": "/api/v1/products/{entity}/files/{collection}",
    "view_file": "/api/v1/products/{entity}/files/{collection}/{file}",
    "meta": "/api/v1/meta/products"
  },
  "fields": [
    { "name": "id", "label": "id", "type": "uuid", "sortable": true, "filterable": true, "searchable": false },
    { "name": "name", "label": "name", "type": "string", "sortable": true, "filterable": true, "searchable": true },
    { "name": "price", "label": "price", "type": "decimal:2", "sortable": true, "filterable": true, "searchable": false },
    { "name": "category", "label": "category", "type": "relation", "relation_name": "category", "relation_field": "name", "sortable": false, "filterable": true }
  ]
}
```

### 8.4. Data Endpoint: `GET /api/v1/{model-slug}`

- **Purpose**: Return a paginated list of model records, applying filters, sorting, and search.
- **Implementation**: Uses `spatie/laravel-query-builder` to interpret URL parameters.

Allowed filters, sorts, and includes are derived directly from `apiStructure()` to prevent accidental over-exposure of data fields. Search queries fan out to every field flagged as `searchable` and use case-insensitive `ILIKE` by default; models may override to PostgreSQL full-text search when needed.

**Query parameters**:
- **Sorting**: `?sort=name` or `?sort=-price` (descending).
- **Filtering**: `?filter[name]=MyProduct&filter[price]=100`.
- **Search (free text)**: `?search=search_term`.
- **Pagination**: `?page=2&per_page=25`.
- **Relations**: `?include=category,tags`.

### 8.5. Data Endpoint: `GET /api/v1/{model-slug}/{model-id}`

- **Purpose**: Return a specific model entity.

### 8.6. Data Endpoint: `GET /api/v1/{model-slug}/{model-id}/files/{collection}`

- **Purpose**: Return the list of files for a collection.
- **Collections**: Module authors declare and configure collections inside `apiStructure()['media_collections']` (max files, accepted MIME types, queued conversions, responsive image flags). Definitions are enforced by `spatie/laravel-medialibrary` during upload.

### 8.7. Data Endpoint: `GET /api/v1/{model-slug}/{model-id}/files/{collection}/{file}`

- **Purpose**: Return a file from a collection. The route returns a JSON response listing file details and URLs.
- **Storage**: The default disk is `public` (local filesystem) for quick deployments; production instances can switch to S3-compatible drivers without code changes. Private disks return signed temporary URLs.
- **File management**: `spatie/laravel-medialibrary` manages uploads, conversions, and responsive images. API responses follow the structure below.

**Example**:
```json
{
  "name": "Brainstorm from meeting",
  "filename": "Brainstorm_V2-last.docx",
  "size": 282983,
  "urls": {
    "original": "http://cdn.blafast.com/3a1be5a5-c9f3-49bc-977f-4cb06580ee32.docx",
    "low": null,
    "1024x680": null
  }
}
```

### 8.8. Cache first-level metadata responses for performance.

- All metadata responses (model structure, menu) should be cached to reduce database load and improve response times.
- Implement cache invalidation strategies when models are updated or menus change using events/listeners.
- Use Laravel’s caching mechanisms (file cache by default for zero-dependency installs; Redis is recommended when available).
- Consider using tags for cache entries to facilitate selective invalidation.
- Monitor cache performance and hit/miss ratios to optimize caching strategies over time.
- Default TTL for metadata caches is 10 minutes with tags `{model-slug}` and `{organization_id}` so targeted invalidations are possible when models change.


## 9. Dynamic Menu Management

### 9.1. General Principle

Create a centralized system where modules can register their menu entries. `blafast-fundation` is responsible for building and returning the final user menu based on permissions.
There is a global menu, and each module has its own menu and submenus.

### 9.2. `MenuRegistry` Service

- **Purpose**: A singleton service where modules register menu items, typically in their `ServiceProvider`.
- **Contract**:
  - `MenuRegistry::add(array $item)` expects keys `label`, `icon`, `permission`, optional `route`, `url`, `order` (int), `tag` (string), and recursive `children`.
  - `label` and `children.*.label` are translation keys; clients translate them per locale.
  - `order` controls sibling sorting; defaults to 100.
  - Duplicate tags merge entries, enabling modules to extend existing menu trees.
- **Caching**: Menu payloads are cached for 10 minutes per `(user_id, organization_id)` pair with cache tags `menu`, `user-{id}`, `org-{id}`, and any custom `tag` passed by modules. Cache invalidates automatically when roles/permissions sync or when a module calls `MenuRegistry::flushTag($tag)`.

**Registration example**:
```php
use App\Services\MenuRegistry;

public function boot(MenuRegistry $menu)
{
    $menu->add([
        'label' => 'billing',
        'icon' => 'icon-invoice',
        'permission' => 'view_invoices_module',
        'children' => [
            [
                'label' => 'all-invoices',
                'route' => 'invoices.index',
                'permission' => 'list_invoices'
            ],
            [
                'label' => 'create-invoice',
                'route' => 'invoices.create',
                'permission' => 'create_invoices'
            ]
        ]
    ]);
}
```

### 9.3. Menu Endpoint: `GET /api/v1/user-menu`

- **Purpose**: Return the hierarchical menu structure authorized for the authenticated user.
- **Logic**:
  1. Retrieve all menus registered in `MenuRegistry`.
  2. Recursively traverse each item and sub-item.
  3. Check whether the user has the required permission (`$user->can(...)`).
  4. Build a new structure containing only authorized items.
  5. Return the filtered structure as a JSON:API resource collection (`menu-item`) so clients can rely on consistent envelopes.
  6. Cache the result as described above and invalidate caches when permissions or menu definitions change.

## 10. Audit Log (`laravel-activitylog`)

- **Purpose**: Record actions (create, update, delete) on critical models.
- **`ActivityLog` Model**: Extend `Spatie\\Activitylog\\Models\\Activity` to add `organization_id` and register a global scope so tenants only see their entries.
- **Configuration**: Module developers can configure which models and events to log by applying the `LogsActivity` trait or firing custom events.
- **Access**: Provide an API interface allowing organization Admins (and Superadmins) to review the activity history. Responses follow JSON:API pagination conventions.

## 11. Notification System

- **Channels**: Support email and database notifications (for in-app display). Database payloads always include `organization_id` so clients can filter per tenant.
- **Templates**: Customizable email templates for common actions (welcome, password reset, etc.). Default blade templates ship with the module; modules may publish overrides.
- **Triggers**: Notifications are triggered by Laravel events and dispatched to the queue (see §12) to prevent slow responses.

## 12. Job Queue

- **Default Driver**: Database queue driver (`jobs` table) to keep the MVP easy to deploy in single-container environments. Redis/SQS drivers can be enabled later without code changes.
- **Failed Jobs**: `failed_jobs` table is required; repeated failures raise notifications to Superadmins.
- **Dispatching**: All long-running tasks (emails, file conversions, report generation) must be dispatched to the queue.

## 13. Configuration Management

- **System Settings**: `system_settings` table (key, value JSON, type, description), managed by `Superadmins`.
- **Organization Settings**: `settings` JSON column on the `Organization` model, managed by organization `Admins` (e.g. date format, default currency).
- **Precedence**: `organization.settings` override `system_settings`. Resolution helpers return `(value, source)` for auditing.
- **Caching**: `settings:system` and `settings:organization-{id}` cache entries live for 10 minutes and are flushed whenever a setting is updated through the API or seeder.
- **Database first**: All settings are stored in the database, with caching for performance. Database is the source of truth. On cache clears, settings are reloaded from the database.

## 14. Module Management

 **Purpose**: Allow `blafast-fundation` to dynamically load other Laravel modules.

- **Packaging**: Modules are distributed as Composer packages that declare their Service Providers under `extra.laravel.providers`. This keeps deployments modular and lets integrators enable/disable modules via `composer.json` without editing core code.
- **Bootstrapping**: When a module boots it may register menu entries, expose models via `ExposesApiStructure`, and listen to foundation events.
- **Discovery Cache**: `php artisan blafast:modules:discover` warms a cache file similar to Laravel's package manifest to speed up production boots.

## 15. Scheduled Tasks (Cron Jobs)

- **Usage**: Laravel’s task scheduler will be used for recurring operations.
- **Examples**:
  - Daily cleanup of old activity logs.
  - Weekly email report delivery.
  - Data synchronization with external services.

## 16. Available APIs

The module will provide all APIs required to perform the operations described in this specification.

## 17. Tests

- **Framework**: Pest.
- **Coverage**: Aim for high test coverage across all core features.
- **CI/CD**: Set up a CI pipeline to automatically run tests.
- **Tools**: Use factories for test data generation and API tests to validate all endpoints.
