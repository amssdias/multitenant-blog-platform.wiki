# 🔐 Custom Token-Based Authentication (Cookie + Redis Cache)

This page documents the custom login authentication flow for our multitenant blog application using **auth tokens**, **cookies**, and **Redis cache**.

## ✅ Overview
Instead of using Django's built-in session mechanism, we implement a lightweight token-based authentication system. Upon successful login:
- A UUID token is generated and stored in Redis (or any configured cache).
- A secure cookie is set on the client browser with the token.
- All subsequent views validate the token against Redis to verify authentication and tenant association.


## 🧠 Login Flow

### 🔐 `CustomLoginView`
- Subclasses `django.contrib.auth.views.LoginView`
- On `form_valid()`, it:
  1. Generates a secure `auth_token` using `uuid.uuid4()`
  2. Stores the user info in Redis:
     ```python
     cache.set(f"auth_token:{auth_token}", {
         "user_id": self.request.user.id,
         "username": self.request.user.username,
         "tenant": self.request.user.tenant.schema_name,
     }, timeout=3600)  # 1 hour
     ```
  3. Sets the token as a `httponly` cookie:
     ```python
     response.set_cookie(
         key=settings.COOKIE_NAME,
         value=auth_token,
         domain=f".{current_host}",
         httponly=True,
         secure=False,  # Change to True in production
     )
     ```
  4. Returns a `JsonResponse` with a `redirect_url`, used by JavaScript to redirect.

### 🧭 Redirect Handling
- The method `build_subdomain_url()` constructs the final subdomain-aware redirect URL, based on the user's tenant and current environment (localhost vs production).

## 🛂 Authenticated Views (Read & Write)

Each protected view checks the user like this:

```python
auth_token = request.COOKIES.get("auth_token")
user_data = cache.get(f"auth_token:{auth_token}")

if not user_data or user_data["tenant"] != request.tenant.schema_name:
    raise Http404("Page not available")
```

This logic is abstracted into mixins like:
- `TenantUserContextMixin` (adds `user_authenticated`, `username` to context)
- `TenantLoginRequiredMixin` (enforces token check + tenant match)


## 🚪 Logout

- Deletes the Redis entry:
  ```python
  cache.delete(f"auth_token:{auth_token}")
  ```
- Removes the cookie:
  ```python
  response.delete_cookie(settings.COOKIE_NAME)
  ```


## 🛡️ Security Notes
- Cookies should be `secure=True` and `samesite="None"` in production
- Token timeout in Redis should match expected session lifespan
- Use HTTPS to protect cookie transport

