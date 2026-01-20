# 🔐 Authentication & Login Architecture

The application uses **Django authentication** together with **`django-tenants`** to provide a **single global login** while enforcing **tenant-specific access control**.

- Users exist **only in the public schema**
- Authentication is global
- Authorization is **tenant-aware**
- Sessions are stored in **Redis (cache-based sessions)**

## User Model & Schemas

- The **`User` model lives in the public schema**
- Tenant schemas **do not store users**
- Each user is associated with a tenant via a OneToOne Field.

This avoids:

- User duplication
- Cross-tenant authentication issues
- Schema coupling

## Why the Tenant ID Is Stored in the Session

This is a **core design decision**.

Django authentication alone only answers:

> “Is the user logged in?”

It does **not** answer:

> “Is the user allowed to access _this_ tenant?”

Because:

- The same session cookie is shared across subdomains
- `request.user.is_authenticated` stays `True` on **any tenant**
- `LoginRequiredMixin` alone cannot prevent cross-tenant access

### Solution

When the user logs in, the **active tenant ID** is explicitly stored in the session:

```
auth_tenant_id = <tenant.id>
```

This creates a **trusted reference** that can be checked on every request, independent of schema.

## Login Flow

1. User logs in via Django’s auth system (public schema)
2. Django creates a **session**
3. The user’s active tenant ID is stored in the session:
    `auth_tenant_id = <tenant.id>`
4. User is redirected to their **tenant domain**

The user remains logged in globally, but tenant access is validated separately.


## Sessions & Cache

- Session backend: `django.contrib.sessions.backends.cache`
- Cache: **Redis (`django-redis`)**
- Session key and auth data are stored in cache
- Session is accessible across schemas

This ensures fast lookups and consistent authentication state.


## Tenant Authentication Enforcement

A custom **tenant authentication middleware** runs on every request:

- Checks if the user is authenticated
- Compares:
    `request.session["auth_tenant_id"] == request.tenant.id`
    
- Sets request-level flags:
    - `tenant_is_authenticated`
    - `tenant_auth_mismatch`

If the tenant does not match:

- The user is **masked as anonymous** for protected tenant areas
- The global login session remains active

## Protecting Tenant Views

Tenant-restricted views use a custom mixin:

- User must be globally authenticated
- Tenant must match the session’s tenant ID
- Access is denied if there is a tenant mismatch

This guarantees strict tenant isolation.