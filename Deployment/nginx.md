# nginx

## nginx Overview
- NGINX (pronounced “engine-x”) is an open-source web server known for its speed, flexibility, and reliability.
- It was created in 2004 by Igor Sysoev to address the C10K problem (simultaneously managing 10,000 client connections).
- NGINX efficiently handles large numbers of simultaneous connections with low memory usage.

## Main Features of NGINX

### Web Server
- NGINX excels in performance and efficiency.
- Unlike other servers that use a thread or process per connection, NGINX uses an event-driven architecture.
- This allows it to serve more clients with fewer resources, making it advantageous for high-traffic sites.

### Reverse Proxy
- NGINX can act as a reverse proxy, forwarding client requests to appropriate backend servers.
- It efficiently distributes traffic, caches content, and provides protection against DDoS attacks.

### Load Balancer
- NGINX offers robust load balancing capabilities.
- It distributes network traffic across multiple servers to optimize resource usage and prevent server overload.

### HTTP Caching
- NGINX can cache HTTP responses locally, improving response times and reducing load on origin servers.

### SSL & TLS Support
- NGINX handles secure communication between clients and servers.
- It can terminate or initiate SSL/TLS connections, offloading processing from application servers.

## Installation Steps (on Ubuntu)

### Install NGINX
Run the following command to install NGINX.
```bash
sudo apt-get update
sudo apt-get install nginx
```

or
```bash
sudo apt-get install -y nginx
```

### Adjust Firewall Rules
If you have a firewall enabled, allow HTTP and HTTPS traffic.
```bash
sudo ufw allow 'Nginx HTTP'
sudo ufw allow 'Nginx HTTPS'
```

### Check Web Server Status
Confirm that NGINX is running.
```bash
sudo systemctl status nginx
```

### Set Up Server Blocks (Recommended)
- Configure NGINX to serve multiple websites (server blocks)
    - Create configuration files in `/etc/nginx/sites-available/`.
    - Enable the desired server blocks using symbolic links in `/etc/nginx/sites-enabled/`.

## Configure Multiple Node.js Applications with NGINX Reverse Proxy

NGINX can serve multiple Node.js applications from one VPS. Each application listens on its own local port, while NGINX listens on the public HTTP/HTTPS ports and routes requests to the correct application based on the requested domain name.

### Example application and port mapping

The following example uses three applications hosted on the same VPS:

| Domain | Application port |
| --- | ---: |
| `bikkhato.rkshaon.info` | `3000` |
| `best-computer.rkshaon.info` | `3001` |
| `aivt.rkshaon.info` | `3002` |

**Important:** A port can be used by only one process at a time on the same IP address. Do not assign AIVT to port `3000` or `3001` while those ports are already used by the other applications. Configure AIVT to listen on an unused port such as `3002`, and make the NGINX `proxy_pass` target match that port.

### Prerequisites

1. Point each domain's DNS A record to the VPS public IP address. Configure an AAAA record only if the VPS is correctly reachable over IPv6.
2. Make sure each application is running and listening on its assigned port.
3. Allow inbound HTTP and HTTPS traffic in the VPS firewall and any provider-level firewall.

Check which processes are listening on the application ports:

```bash
sudo ss -ltnp | grep -E ':3000|:3001|:3002'
```

Test each application locally. A response such as `200`, `301`, or an application-specific `404` confirms that an HTTP service answered; investigate connection errors before configuring the proxy.

```bash
curl -I http://127.0.0.1:3000
curl -I http://127.0.0.1:3001
curl -I http://127.0.0.1:3002
```

### Create an NGINX server block

Create a separate configuration file for each domain under `/etc/nginx/sites-available/`. For example, create the AIVT configuration:

```bash
sudo nano /etc/nginx/sites-available/aivt.rkshaon.info
```

Add the following HTTP-only reverse proxy configuration. It intentionally contains no SSL directives; SSL will be configured later with Certbot.

```nginx
server {
    listen 80;
    listen [::]:80;

    server_name aivt.rkshaon.info;
    client_max_body_size 20M;

    access_log /var/log/nginx/aivt.access.log;
    error_log /var/log/nginx/aivt.error.log;

    location / {
        proxy_pass http://127.0.0.1:3002;
        proxy_http_version 1.1;

        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;

        # WebSocket support (Nuxt/Nitro compatible)
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
        proxy_cache_bypass $http_upgrade;

        proxy_read_timeout 300;
        proxy_connect_timeout 300;
        proxy_send_timeout 300;
    }
}
```

For another application, use the same server-block structure but change all domain-specific values:
- `server_name`: the domain name.
- `proxy_pass`: the application's local address and unique port.
- `access_log` and `error_log`: separate log file names for that domain.

For example, the existing applications use `http://127.0.0.1:3000` for `bikkhato.rkshaon.info` and `http://127.0.0.1:3001` for `best-computer.rkshaon.info`. Do not create duplicate server blocks if those domains are already configured.

### Enable the NGINX site

Create a symbolic link from `sites-available` to `sites-enabled`:

```bash
sudo ln -s /etc/nginx/sites-available/aivt.rkshaon.info /etc/nginx/sites-enabled/
```

If the symbolic link already exists, do not create it again. Check the existing link instead:

```bash
ls -l /etc/nginx/sites-enabled/aivt.rkshaon.info
```

### Test and reload NGINX

Always validate the configuration before reloading NGINX:

```bash
sudo nginx -t
sudo systemctl reload nginx
```

If the configuration test fails, fix the reported error before reloading. A reload applies the new configuration without unnecessarily stopping NGINX.

### Verify the domain over HTTP

After DNS has propagated and the application is running, test the domain:

```bash
curl -I http://aivt.rkshaon.info
```

You can also open `http://aivt.rkshaon.info` in a browser. If the request fails, inspect the NGINX logs and application service logs:

```bash
sudo tail -f /var/log/nginx/aivt.error.log
sudo tail -f /var/log/nginx/aivt.access.log
```

### Enable HTTPS with Certbot

Only proceed after the domain resolves to the VPS and the HTTP site is reachable from the internet. Certbot's NGINX plugin obtains the certificate and updates the NGINX server block with the required SSL configuration.

For the AIVT domain, run:

```bash
sudo certbot --nginx -d aivt.rkshaon.info
```

Certbot-generated SSL directives are intentionally not included in the example configuration above because Certbot adds and maintains them. Follow the Certbot prompts, then validate and reload NGINX:

```bash
sudo nginx -t
sudo systemctl reload nginx
```

Verify HTTPS in a browser or with:

```bash
curl -I https://aivt.rkshaon.info
```

Check that certificate renewal is configured:

```bash
sudo certbot renew --dry-run
```

## Uninstall `nginx` (on Ubuntu)
To uninstall execute the command below:
```
sudo apt remove nginx
```

To removes all but config files execute the command below:
```
sudo apt-get remove nginx nginx-common
```
To removes everything execute the command below:
```
sudo apt-get purge nginx nginx-common
```

#### References
- [askubuntu.com](https://askubuntu.com/questions/235347/what-is-the-best-way-to-uninstall-nginx)
