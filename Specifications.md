# `blafast-fundation` Module specification's

## 1. Introduction

The `blafast-core` module is the technical and functional foundation of the BlaFast ERP. It provides all cross-cutting, non–business-specific features on which other modules (e.g. billing, inventory) will be built. It is developed in PHP 8.4 as a module for Laravel 12.

## 2. Technical Dependencies

The module will install and configure the following Laravel dependencies:

- `spatie/laravel-permission`: Robust role and permission management.
- `spatie/laravel-tags`: Polymorphic tagging for models.
- `laravel/sanctum`: API authentication (SPA, mobile).
- `spatie/laravel-activitylog`: Activity logging.
- `spatie/laravel-query-builder`: Advanced API querying and filtering.
- `laravel-boost`: Development productivity tools.
- `knuckleswtf/scribe`: Automatic API documentation generation.

## 3. Authentication

Authentication is based on Laravel Sanctum.

### 3.1. Roles and Permissions (`laravel-permission`)

- **Global roles (default)**:
  - `Superadmin`: Full control over the BlaFast instance (organization management, system settings).
  - `Consumer`: Minimal role for external users/clients (e.g. portal access).

- **Organization-level roles**:
  - `Admin`: Full control over an organization (user management, organization roles).
  - `User`: Standard user with permissions specific to one or more modules.

- **Permissions**: Fine-grained permissions will be created for each CRUD action on each model. Permissions are assigned to roles.

## 4. Multi-Entity Architecture (Multi-tenancy)

### 4.1. `Organization` Model

- **Fields**: `id` (UUID), `name`, `slug` (unique), `address_id`, `vat_number`, `contact_details` (JSON), `settings` (JSON), `is_active`.
- **Purpose**: Represents a company or client entity of BlaFast.

### 4.2. Data Isolation

- **Strategy**: Single database with an `organization_id` column on all relevant tables.
- **Implementation**: Use of Laravel Global Scopes to automatically filter queries based on the authenticated user’s organization.
- **Membership**: A `User` may belong to multiple `Organization`s with different roles in each.

## 5. Core Data Models

All models must use UUIDs as the primary key in the `id` field.

- **`Address`**: Polymorphic model for storing addresses (linked to `User`, `Organization`, etc.).
- **`Country` & `Currency`**: Localization models (country lists, currencies, and their configurations).
- **`Tag`**: Provided by `spatie/laravel-tags`, polymorphic model.

## 6. Integration by Other Modules

Any module wishing to integrate with BlaFast must document its API, including exposed policies, requests, and resources.

## 7. API Infrastructure

- **Standard**: Follow the JSON:API specification for request and response structures.
- **Versioning**: API routes will be prefixed by their version (e.g. `/api/v1/...`).
- **Error Handling**: Standardized and documented HTTP error responses (4xx, 5xx).
- **Rate Limiting**: Protect the API against abusive requests.

## 8. Dynamic Discovery and Search API

Access to these automatic APIs will be governed by policies, roles, and permissions managed through `spatie/laravel-permission`.

### 8.1. General Principle

The goal is to provide the frontend with metadata for each model so it can dynamically build listing tables, search, and filtering interfaces without hardcoding logic for each data type.

### 8.2. `ExposesApiStructure` Trait

- **Purpose**: A Laravel trait that module developers add to their Eloquent models.
- **Features**:
  1. Declare which model fields are exposed via the API.
  2. Define properties of each field (filterable, sortable, data type, etc.).
  3. Automatically register the required API routes for the model.

### 8.3. Structure Endpoint: `GET /api/v1/meta/{model-slug}`

- **Purpose**: Return the “identity card” of a model.

**Example response**:
```json
{
  "model": "Product",
  "label": "Products",
  "endpoints": {
    "list": "/api/v1/products",
    "view_entity": "/api/v1/products/{entity}",
    "files": "/api/v1/products/{entity}/files/{collection}",
    "view_file": "/api/v1/products/{entity}/files/{collection}/{file}",
    "meta": "/api/v1/meta/products"
  },
  "fields": [
    { "name": "id", "label": "ID", "type": "integer", "sortable": true, "filterable": true, "searchable": false },
    { "name": "name", "label": "Name", "type": "string", "sortable": true, "filterable": true, "searchable": true },
    { "name": "price", "label": "Price", "type": "decimal:2", "sortable": true, "filterable": true, "searchable": false },
    { "name": "category", "label": "Category", "type": "relation", "relation_name": "category", "relation_field": "name", "sortable": false, "filterable": true }
  ]
}
```

### 8.4. Data Endpoint: `GET /api/v1/{model-slug}`

- **Purpose**: Return a paginated list of model records, applying filters, sorting, and search.
- **Implementation**: Uses `spatie/laravel-query-builder` to interpret URL parameters.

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
- **Collections**: Module authors can declare and configure collections (max number of files, accepted file types, image resolutions to generate, etc.).

### 8.7. Data Endpoint: `GET /api/v1/{model-slug}/{model-id}/files/{collection}/{file}`

- **Purpose**: Return a file from a collection. The route returns a JSON response listing file details and URLs.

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

## 9. Dynamic Menu Management

### 9.1. General Principle

Create a centralized system where modules can register their menu entries. `blafast-core` is responsible for building and returning the final user menu based on permissions.
There is a global menu, and each module has its own menu and submenus.

### 9.2. `MenuRegistry` Service

- **Purpose**: A singleton service where modules register menu items, typically in their `ServiceProvider`.

**Registration example**:
```php
use App\\Services\\MenuRegistry;

public function boot(MenuRegistry $menu)
{
    $menu->add([
        'label' => 'Billing',
        'icon' => 'icon-invoice',
        'permission' => 'view_invoices_module',
        'children' => [
            [
                'label' => 'All invoices',
                'route' => 'invoices.index',
                'permission' => 'list_invoices'
            ],
            [
                'label' => 'Create invoice',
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
  5. Return the filtered structure as JSON.

## 10. Audit Log (`laravel-activitylog`)

- **Purpose**: Record actions (create, update, delete) on critical models.
- **`ActivityLog` Model**: Stores `user_id`, `organization_id`, `subject_type`, `subject_id`, `description`, and `properties` (change diffs).
- **Access**: Provide an API interface allowing organization Admins to review the activity history.

## 11. Notification System

- **Channels**: Support email and database notifications (for in-app display).
- **Templates**: Customizable email templates for common actions (welcome, password reset, etc.).
- **Triggers**: Notifications are triggered by Laravel events.

## 12. Job Queue

Laravel’s job queue system will be used.

## 13. Configuration Management

- **System Settings**: `system_settings` table (key/value), managed by `Superadmins`.
- **Organization Settings**: `settings` JSON column on the `Organization` model, managed by organization `Admins` (e.g. logo, date format, default currency).

## 14. Module Management

- **Purpose**: Allow `blafast-core` to dynamically load other Laravel modules.
- **Mechanism**: One Service Provider per module. A `modules` table lists installed modules and their status (`enabled` / `disabled`).
- **Interface**: The `Superadmin` can enable or disable modules for the entire instance.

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

