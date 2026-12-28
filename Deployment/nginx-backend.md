# NGINX Configuration for Backend APIs

This guide explains how to expose backend API services through NGINX while keeping application servers on private local ports.

The examples are framework-independent at the NGINX layer. Django REST Framework with Gunicorn and FastAPI with Uvicorn are included as examples of application processes; the NGINX reverse-proxy pattern is the same for other frameworks.

For general NGINX installation and site management, see [nginx.md](./nginx.md). For frontend hosting, see [nginx-frontend.md](./nginx-frontend.md).

## 1. Request flow and example mapping

A typical deployment looks like this:

```text
Client
  |
  | HTTPS :443
  v
NGINX
  |
  | HTTP over loopback/private interface
  v
Backend API process
```

Example mappings (illustrative only; choose ports that are actually available on your server):

| API domain | Backend process | Local address |
| --- | --- | --- |
| `api.example.com` | Django REST Framework + Gunicorn | `127.0.0.1:8000` |
| `api-fast.example.com` | FastAPI + Uvicorn | `127.0.0.1:8001` |

A frontend and its API may use separate subdomains, such as `example.com` and `api.example.com`. They can run on the same VPS while using separate NGINX site files and application processes.

## 2. Prerequisites

Before configuring NGINX:

1. Point the API domain's DNS A record to the VPS public IPv4 address. Add an AAAA record only if IPv6 connectivity is configured and tested.
2. Allow inbound TCP ports 80 and 443 in the VPS and provider firewalls.
3. Start the backend using a production application server (for example, Gunicorn or Uvicorn), not the framework's development server.
4. Bind the backend to loopback or a private interface where possible.
5. Confirm the chosen port is listening and the API responds locally.

For example:

```bash
sudo ss -ltnp | grep -E ':8000|:8001'
curl -i http://127.0.0.1:8000/
curl -i http://127.0.0.1:8001/
```

A `404` response can still confirm that an HTTP process answered. A connection-refused or timeout error usually means the process is not listening at the address/port you configured, or a local network rule is blocking it.

## 3. Configure an API reverse proxy

Create a separate NGINX configuration for the API domain:

```bash
sudo nano /etc/nginx/sites-available/api.example.com
```

Example for an API process listening on `127.0.0.1:8000`:

```nginx
server {
    listen 80;
    listen [::]:80;

    server_name api.example.com;
    client_max_body_size 20M;

    access_log /var/log/nginx/api.example.com.access.log;
    error_log /var/log/nginx/api.example.com.error.log;

    location / {
        proxy_pass http://127.0.0.1:8000;
        proxy_http_version 1.1;

        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;

        proxy_connect_timeout 60;
        proxy_read_timeout 300;
        proxy_send_timeout 300;
    }
}
```

Replace `api.example.com`, the local port, body-size limit, and timeouts to match the service. Do not copy a port from an example without checking that it is the port on which the backend actually listens.

### Optional: WebSocket endpoints

Most REST APIs do not need WebSocket proxy headers. If the backend exposes a WebSocket endpoint, add upgrade handling to the relevant location (or use a dedicated location for that endpoint):

```nginx
proxy_set_header Upgrade $http_upgrade;
proxy_set_header Connection "upgrade";
```

Only enable this where the application requires protocol upgrades.

## 4. Framework-specific upstream examples

The NGINX configuration above works with either example below. The difference is how the backend process is started and which local address/port it uses.

### Django REST Framework with Gunicorn

A common deployment runs Gunicorn bound to loopback, for example:

```bash
gunicorn project_name.wsgi:application --bind 127.0.0.1:8000
```

Replace `project_name` with the Python package that contains your `wsgi.py`. In production, manage Gunicorn with systemd or another process supervisor rather than running it in an interactive terminal.

Django must be configured for the public host and reverse-proxy HTTPS setup. Typical settings to review include:

- `ALLOWED_HOSTS`: include the API hostname.
- `CSRF_TRUSTED_ORIGINS`: include trusted HTTPS origins when using Django's CSRF protection across origins.
- `SECURE_PROXY_SSL_HEADER`: configure only when NGINX is the trusted proxy and it reliably sets the forwarded protocol header.
- `SECURE_SSL_REDIRECT`: enable only after HTTPS and proxy behavior are correctly configured.

Follow Django's deployment checklist for the application's complete production settings.

### FastAPI with Uvicorn

A common production process listens on loopback, for example:

```bash
uvicorn app.main:app --host 127.0.0.1 --port 8001
```

Replace `app.main:app` with the actual import path for the FastAPI application. Manage the process with systemd or another process supervisor.

If the application needs to trust forwarded client/protocol headers, configure Uvicorn's proxy-header handling and trusted proxy addresses deliberately. Do not trust forwarded headers from arbitrary public clients.

## 5. API paths and proxy_pass behavior

The example uses:

```nginx
location / {
    proxy_pass http://127.0.0.1:8000;
}
```

This forwards the request URI to the backend. If the API is served under a prefix such as `/api/`, decide whether NGINX should preserve or strip that prefix before changing `proxy_pass`. The presence or absence of a trailing slash in `proxy_pass` can change URI handling. Verify the intended path mapping with a real request before deploying.

Avoid adding rewrite rules unless the application requires them.

## 6. CORS

CORS is an application-level browser security policy. Configure allowed frontend origins in the backend whenever possible (for example, using the relevant Django or FastAPI CORS middleware).

Do not add permissive NGINX CORS headers such as `Access-Control-Allow-Origin: *` as a generic fix. If CORS is deliberately handled at NGINX, ensure the backend does not also emit conflicting CORS headers and restrict allowed origins, methods, and headers appropriately.

CORS does not replace authentication or authorization.

## 7. Enable the site

Create a symbolic link to enable the configuration:

```bash
sudo ln -s /etc/nginx/sites-available/api.example.com /etc/nginx/sites-enabled/
```

If it is already enabled, do not create a duplicate link. Inspect the enabled configuration:

```bash
ls -l /etc/nginx/sites-enabled/
```

## 8. Validate, reload, and verify

Test the NGINX configuration before reloading:

```bash
sudo nginx -t
sudo systemctl reload nginx
```

Test the public API domain and a known application endpoint:

```bash
curl -i http://api.example.com/
curl -i http://api.example.com/api/health/
```

Replace the health endpoint with one that actually exists in the application. A `404` from an unknown route is not proof that the expected API endpoint works.

Inspect NGINX logs:

```bash
sudo tail -f /var/log/nginx/api.example.com.error.log
sudo tail -f /var/log/nginx/api.example.com.access.log
```

Also inspect the backend's systemd/service logs. NGINX logs and application logs help distinguish proxy failures from application errors.

## 9. Enable HTTPS with Certbot

After DNS points to the VPS and the HTTP API domain is reachable from the internet, install Certbot and its NGINX plugin if needed. Then run:

```bash
sudo certbot --nginx -d api.example.com
```

Follow the prompts. Certbot will update the NGINX site configuration with the certificate and HTTPS settings. Validate and test:

```bash
sudo nginx -t
sudo systemctl reload nginx
curl -i https://api.example.com/
```

Check certificate renewal:

```bash
sudo certbot renew --dry-run
```

## Notes

- Use a separate NGINX site file and log files for each API domain.
- Keep backend application ports private; expose HTTP/HTTPS through NGINX.
- Set request body limits and timeouts according to the API's real upload and processing requirements.
- Trust forwarded headers only from known proxy infrastructure.
- NGINX is a reverse proxy, not a replacement for API authentication, authorization, validation, or application security.
- Follow the framework's official production deployment checklist in addition to this proxy guide.
