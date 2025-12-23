# Setting Up Django Multitenancy on Localhost

## Why This is Needed
By default, browsers block cookies for **localhost** when using subdomains (e.g., `dev.localhost.com`). This issue does not happen in production, but for local development, you need to configure your system to recognize a custom domain.

## Steps to Set Up Localhost with a Custom Domain

### 1. Update Your Hosts File

We use a **custom local domain** instead of `localhost` so cookies can be shared across subdomains (just like in production).

To make `dev.bloggies.com` (or any other subdomain) work on your local machine, you need to update your **hosts file**:

#### On macOS/Linux:
```sh
sudo nano /etc/hosts
```
#### On Windows:
Open Notepad as Administrator and edit:
```
C:\Windows\System32\drivers\etc\hosts
```

Add this line at the end of the file (**Note:** If you want to sign up to create a new subdomain (e.g., `dev.bloggies.test`), you must also add it to your hosts file before accessing it):
```
127.0.0.1    bloggies.test
127.0.0.1    dev.bloggies.test
```
Save and exit.

#### Save the file, then flush DNS (Windows):
```
ipconfig /flushdns
```

Note: Windows does not support wildcards in the hosts file.


### 2. Run Django Development Server

Run Django normally:
```sh
python manage.py runserver
```

#### Access the app using HTTP (not HTTPS):

- Public schema:
`http://bloggies.test:8000`
- Tenant schema example:
`http://cars.bloggies.test:8000`

⚠️ Important: Django’s development server does not support HTTPS by default.
Always use http:// locally, otherwise you may see ERR_SSL_PROTOCOL_ERROR.


#### Why we use a custom domain (instead of localhost)

We run Django under a custom domain (e.g. dev.localhost.com) because this project uses subdomains (tenants) and authentication stored in cookies.
Browsers treat localhost as a special case, and cookie behavior on localhost (and especially across *.localhost subdomains) can be inconsistent. In practice, this causes issues such as:

- Cookies set on localhost not being sent to subdomains like cars.localhost
- Inability to reliably share cookies across tenant subdomains (domain-scoped cookies)
- Auth/session cookies not persisting when redirecting between subdomains

By using a custom domain like dev.localhost.com and tenant subdomains like cars.dev.localhost.com, cookies behave like they do in production, and we can safely set them for the parent domain (e.g. .dev.localhost.com) so they work across all tenant subdomains.

### 3. Configure Django Settings

Update settings.py to allow the custom domain and subdomains:

```python
ALLOWED_HOSTS = [
    "bloggies.test",
    ".bloggies.test",
]

SESSION_COOKIE_DOMAIN = ".bloggies.test" # Allows subdomains to share cookies
CSRF_COOKIE_DOMAIN = ".bloggies.test"

SESSION_COOKIE_SAMESITE = "Lax"
CSRF_COOKIE_SAMESITE = "Lax"
```


### 4. Clear Cookies if Necessary
If you previously had issues with sessions or cookies, clearing your browser cookies for `localhost` can help.

## Additional Notes
- In production, subdomains will work fine, so this setup is **only for local development**.
- You can define multiple subdomains in the hosts file if needed (e.g., `blog1.localhost.com`, `blog2.localhost.com`).
- If using **HTTPS locally**, tools like mkcert or Caddy can help generate local SSL certificates.

Now you should be able to work with Django multitenancy locally without session or cookie issues! 🚀

