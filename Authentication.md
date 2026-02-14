# Authentication

Auto-ZAP supports scanning authenticated areas of your application using three methods, plus a fully automatic mode.

---

## Form-Based Authentication

Submits credentials via HTML form to the detected login page.

```bash
./auto-zap.sh --auth-user admin --auth-password secret123
```

```powershell
.\auto-zap.ps1 -AuthUser admin -AuthPassword secret123
```

Auto-ZAP detects the login form automatically by probing common endpoints: `/login`, `/auth/login`, `/admin/login`, `/users/sign_in`, etc.

---

## JSON API Authentication

Posts credentials as JSON to the login endpoint.

```bash
./auto-zap.sh --auth-user admin --auth-password secret123 --auth-type json
```

```powershell
.\auto-zap.ps1 -AuthUser admin -AuthPassword secret123 -AuthType json
```

Sends: `{"username": "admin", "password": "secret123"}` to the detected login endpoint.

---

## Bearer Token Authentication

Adds an `Authorization: Bearer <token>` header to all ZAP requests.

```bash
./auto-zap.sh --auth-token "eyJhbGciOiJIUzI1NiIs..."
```

```powershell
.\auto-zap.ps1 -AuthToken "eyJhbGciOiJIUzI1NiIs..."
```

Use this when you already have a valid token (e.g., from a CI secret).

---

## Auth Type Auto-Detection

When you provide credentials without specifying `--auth-type`, Auto-ZAP determines the type automatically:

1. Checks `.env` files for `ADMIN_USER`, `TEST_USER`, `AUTH_USER` variables
2. Analyzes dependencies for auth libraries (Passport, NextAuth, Lucia, Laravel Sanctum, etc.)
3. Probes common login endpoints
4. Inspects the response to determine form vs JSON

**Default auth type by framework:**

| Framework | Default Auth Type |
|-----------|------------------|
| Node.js, Python, Java, Go | JSON |
| PHP (Laravel, WordPress), Rails | Form |

---

## Auto-Auth (Zero-Config Authenticated Scanning)

Auto-Auth creates a temporary test user, scans with those credentials, then cleans up.

```bash
./auto-zap.sh --auto-auth
```

```powershell
.\auto-zap.ps1 -AutoAuth
```

```yaml
# GitHub Actions
- uses: anubissbe/auto-zap@v1
  with:
    auto-auth: true
```

### How Auto-Auth Works

1. **Detect** whether the app requires authentication
2. **Create** a temporary test user via framework-specific strategy
3. **Configure** ZAP with the temp credentials
4. **Scan** authenticated areas
5. **Clean up** the temp user after the scan

### Temporary User Format

| Field | Format |
|-------|--------|
| Username | `zapuser-<16-char-hex>` |
| Email | `zapuser-<16-char-hex>@test.local` |
| Password | `ZapTest-<16-char-hex>!1` |

The password meets complexity requirements (uppercase, lowercase, digit, special character).

### Framework-Specific Strategies

| Framework | Method | User Type |
|-----------|--------|-----------|
| **Django** | `manage.py createsuperuser --noinput` | Superuser |
| **Laravel** | `php artisan tinker` (User model) | Standard user |
| **WordPress** | `wp user create` (WP-CLI) | Administrator |
| **Rails (Devise)** | `rails runner "User.create!(...)"` | Standard user |
| **Generic** | POST to `/register`, `/signup`, `/api/auth/register` | Standard user |

For frameworks without a CLI user creation method (Express, FastAPI, NestJS, Spring Boot, Go, etc.), Auto-ZAP probes common registration endpoints with multiple field combinations.

### Cleanup

After the scan, Auto-ZAP removes the temporary user:

| Framework | Cleanup Method |
|-----------|---------------|
| Django | `manage.py shell` with deletion script |
| Laravel | `php artisan tinker` with `User::where()->delete()` |
| WordPress | `wp user delete <username> --yes` |
| Rails | `rails runner 'User.find_by(email: ...)&.destroy!'` |
| Generic | DELETE to `/api/users/<id>` or `/api/user` |

---

## Specifying the Login URL

If Auto-ZAP can't find your login endpoint, provide it explicitly:

```bash
./auto-zap.sh --auth-user admin --auth-password pass --auth-url /api/v2/auth/login
```

```powershell
.\auto-zap.ps1 -AuthUser admin -AuthPassword pass -AuthUrl /api/v2/auth/login
```

---

## Configuration File

All auth settings can be set in `.auto-zap.json`:

```json
{
  "authUser": "testuser",
  "authPassword": "testpass",
  "authUrl": "/api/auth/login",
  "authType": "json"
}
```

Or for auto-auth:

```json
{
  "autoAuth": true
}
```
