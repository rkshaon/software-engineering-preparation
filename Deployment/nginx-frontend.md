# NGINX Configuration for Frontend Applications

This guide covers the two common ways to serve a frontend application with NGINX:

1. Serve a static production build directly from the filesystem.
2. Reverse-proxy requests to a running Node.js frontend server (for example, Nuxt SSR).

Use a separate NGINX server block for each domain or application. The frontend and backend may run on the same VPS, but should have independent site configuration files and application ports.

For general NGINX installation and site management, see [nginx.md](./nginx.md).

## 1. Choose the deployment model

| Frontend type | NGINX configuration | Node.js process at runtime |
| --- | --- | --- |
| Static HTML/CSS/JS (Astro static, Vue/Vite SPA, etc.) | Serve files from a build directory using `root` and `try_files` | No |
| SSR or Node.js server (Nuxt SSR, etc.) | Reverse proxy to the local application port | Yes |

Do not use a static-file configuration for an SSR application. Likewise, do not run a Node.js server just to serve a static build unless the application specifically requires it.

## 2. Prerequisites

Before creating the site:

1. Point the domain's DNS A record to the VPS public IPv4 address. Add an AAAA record only when the server is correctly reachable over IPv6.
2. Allow inbound TCP ports 80 and 443 in both the VPS firewall and provider firewall.
3. Prepare the production build or start the frontend application.
4. Choose a unique local port for each Node.js application. The examples below use port `3002`; replace it with the port actually used by your application.

Check listening ports when using a Node.js server:

```bash
sudo ss -ltnp
curl -I http://127.0.0.1:3002
```

The application should normally bind to `127.0.0.1` or another private interface, not expose its application port publicly.

## 3. Option A — Serve a static frontend build

Assume the production build is available at:

```text
/var/www/example-frontend/dist/
```

The exact output directory depends on the framework and its build configuration. For example, Vite commonly outputs `dist/`; confirm the actual output before configuring NGINX.

Create a site configuration:

```bash
sudo nano /etc/nginx/sites-available/example.com
```

### Static website configuration

Use this for a traditional static website where each URL maps to a real file or directory:

```nginx
server {
    listen 80;
    listen [::]:80;

    server_name example.com www.example.com;

    root /var/www/example-frontend/dist;
    index index.html;

    access_log /var/log/nginx/example.com.access.log;
    error_log /var/log/nginx/example.com.error.log;

    location / {
        try_files $uri $uri/ =404;
    }
}
```

### Single-page application (SPA) fallback

For a client-side routed SPA, such as a Vue/Vite application using Vue Router history mode, replace the `location /` block above with:

```nginx
location / {
    try_files $uri $uri/ /index.html;
}
```

This fallback lets the frontend router handle application routes. Do not apply it automatically to every static site; use it when the application requires SPA history fallback.

## 4. Option B — Reverse proxy to a Node.js frontend server

Use this for SSR applications such as Nuxt running as a Node.js process.

Create a separate configuration file:

```bash
sudo nano /etc/nginx/sites-available/ssr.example.com
```

Example configuration (replace port `3002` with the actual application port):

```nginx
server {
    listen 80;
    listen [::]:80;

    server_name ssr.example.com;
    client_max_body_size 20M;

    access_log /var/log/nginx/ssr.example.com.access.log;
    error_log /var/log/nginx/ssr.example.com.error.log;

    location / {
        proxy_pass http://127.0.0.1:3002;
        proxy_http_version 1.1;

        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;

        # WebSocket/upgrade support, if the application uses it.
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";

        proxy_read_timeout 300;
        proxy_connect_timeout 60;
        proxy_send_timeout 300;
    }
}
```

The Node.js process should be managed by a process manager or service manager (for example, systemd or PM2) so it can restart after a failure or server reboot. NGINX does not start or supervise the frontend process.

## 5. Enable the site

Create the symbolic link:

```bash
sudo ln -s /etc/nginx/sites-available/example.com /etc/nginx/sites-enabled/
```

For the SSR example, use its actual configuration filename:

```bash
sudo ln -s /etc/nginx/sites-available/ssr.example.com /etc/nginx/sites-enabled/
```

Do not create a link if it already exists. Inspect enabled sites with:

```bash
ls -l /etc/nginx/sites-enabled/
```

If the default NGINX site is catching requests unexpectedly, inspect its configuration before disabling it. Do not remove it blindly on a server that may rely on it.

## 6. Validate, reload, and test

Always test the configuration before applying it:

```bash
sudo nginx -t
sudo systemctl reload nginx
```

Check the domain:

```bash
curl -I http://example.com
```

For the SSR example:

```bash
curl -I http://ssr.example.com
```

Inspect the relevant logs if a request fails:

```bash
sudo tail -f /var/log/nginx/example.com.error.log
sudo tail -f /var/log/nginx/example.com.access.log
```

For an SSR application, also inspect the Node.js service logs. A successful NGINX configuration test does not prove that the application process is healthy.

## 7. Enable HTTPS with Certbot

After DNS resolves to the VPS and the HTTP site is reachable from the internet, obtain a certificate for the relevant domain. Install Certbot and its NGINX plugin if they are not already installed.

For a domain with `www`:

```bash
sudo certbot --nginx -d example.com -d www.example.com
```

For a single SSR domain:

```bash
sudo certbot --nginx -d ssr.example.com
```

Follow the Certbot prompts. Certbot will update the NGINX configuration with the certificate and HTTPS settings. Then validate and test:

```bash
sudo nginx -t
sudo systemctl reload nginx
curl -I https://example.com
```

Check automated renewal:

```bash
sudo certbot renew --dry-run
```

## Notes

- Keep one site configuration per domain/application; do not combine unrelated applications into one large server block.
- Use distinct local ports for separate Node.js processes.
- Static frontends do not need an application port.
- Do not expose internal application ports publicly unless there is a specific reason.
- Configure API CORS rules in the backend application unless there is a deliberate reason to manage them at the proxy layer.
