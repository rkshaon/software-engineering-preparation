# NGINX

## Overview

NGINX (pronounced “engine-x”) is an open-source web server known for its performance, flexibility, and reliability. It can serve static files, act as a reverse proxy, distribute traffic across upstream servers, cache responses, and terminate TLS connections.

## Main features

### Web server
NGINX serves static content efficiently using an event-driven architecture.

### Reverse proxy
NGINX forwards client requests to application servers, allowing public traffic to enter through standard HTTP/HTTPS ports while application processes listen on private ports.

### Load balancer
NGINX can distribute requests across multiple upstream application servers.

### HTTP caching
NGINX can cache eligible responses to reduce repeated work by upstream applications.

### SSL/TLS termination
NGINX can handle HTTPS connections and forward requests to an application over a private network.

## Install NGINX on Ubuntu

Update package information and install NGINX:

```bash
sudo apt update
sudo apt install -y nginx
```

Check the service:

```bash
sudo systemctl status nginx
```

Enable NGINX to start automatically at boot if it is not already enabled:

```bash
sudo systemctl enable --now nginx
```

## Configure the firewall

If UFW is enabled, allow HTTP and HTTPS traffic:

```bash
sudo ufw allow 'Nginx Full'
```

Check the firewall status and rules:

```bash
sudo ufw status
```

Also check any firewall provided by your VPS host or cloud provider.

## Understand NGINX site configuration

On a standard Ubuntu installation, NGINX commonly uses:

- `/etc/nginx/nginx.conf` — main NGINX configuration.
- `/etc/nginx/sites-available/` — site configuration files stored on the server.
- `/etc/nginx/sites-enabled/` — symbolic links to the sites that NGINX should load.
- `/var/log/nginx/` — default location for access and error logs.

Create one configuration file per domain or application in `sites-available`, then enable it with a symbolic link in `sites-enabled`.

Example:

```bash
sudo nano /etc/nginx/sites-available/example.com
sudo ln -s /etc/nginx/sites-available/example.com /etc/nginx/sites-enabled/
```

Do not create a second symbolic link if the site is already enabled. Inspect the current links first:

```bash
ls -l /etc/nginx/sites-enabled/
```

## Frontend and backend configurations

Keep frontend and backend site configurations separate. They have different deployment patterns:

- **Frontend:** NGINX can serve a static build from a directory, or reverse-proxy to a Node.js SSR process.
- **Backend:** NGINX generally reverse-proxies API requests to a private backend process such as Gunicorn or Uvicorn.

See the dedicated guides for complete examples:

- [NGINX configuration for frontend applications](./nginx-frontend.md)
- [NGINX configuration for backend APIs](./nginx-backend.md)

## Validate and reload NGINX

After creating or editing a site configuration, test the complete NGINX configuration:

```bash
sudo nginx -t
```

Only reload after the test succeeds:

```bash
sudo systemctl reload nginx
```

A reload applies configuration changes without unnecessarily stopping the service. If the test fails, fix the reported issue before reloading.

Useful service commands:

```bash
sudo systemctl status nginx
sudo systemctl restart nginx
sudo systemctl reload nginx
sudo journalctl -u nginx -n 100 --no-pager
```

Use restart only when needed; a reload is generally preferable for applying valid configuration changes.

## Inspect logs

The default log files are:

```text
/var/log/nginx/access.log
/var/log/nginx/error.log
```

Follow the error log while testing a site:

```bash
sudo tail -f /var/log/nginx/error.log
```

You can also configure separate access and error log files for each site, as shown in the frontend and backend guides.

## Enable HTTPS with Certbot

For a domain that already resolves to the VPS and is reachable over HTTP, Certbot can obtain a certificate and update the NGINX configuration.

Install Certbot and the NGINX plugin if they are not already installed. On Ubuntu packages:

```bash
sudo apt update
sudo apt install -y certbot python3-certbot-nginx
```

Request a certificate for the domain:

```bash
sudo certbot --nginx -d example.com
```

Add additional `-d` arguments for other hostnames that should be covered by the same certificate. Follow the prompts, then validate the configuration:

```bash
sudo nginx -t
sudo systemctl reload nginx
```

Verify HTTPS:

```bash
curl -I https://example.com
```

Test certificate renewal:

```bash
sudo certbot renew --dry-run
```

Certbot's NGINX plugin manages the certificate-related server directives. Avoid manually copying certificate paths or SSL directives from another server without checking the certificate and Certbot configuration on this host.

## Uninstall NGINX on Ubuntu

Remove the packages but retain configuration files:

```bash
sudo apt remove nginx nginx-common
```

Remove packages and configuration files:

```bash
sudo apt purge nginx nginx-common
```

Review the impact before uninstalling NGINX if other websites or applications on the server depend on it.

## References

- [NGINX documentation](https://nginx.org/en/docs/)
- [Ubuntu Server documentation](https://ubuntu.com/server/docs)
- [Certbot instructions](https://certbot.eff.org/instructions)
