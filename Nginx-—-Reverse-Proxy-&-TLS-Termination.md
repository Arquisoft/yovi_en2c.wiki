
 
Nginx is the outermost component of the stack. It is the only service that listens on public ports (80 and 443) and handles all TLS termination. Every other service is internal and unreachable from the internet.
 
---
 
## Overview
 
| Property | Value |
| --- | --- |
| Image | `nginx:stable-alpine` |
| Public ports | `80` (HTTP redirect), `443` (HTTPS) |
| TLS | TLS 1.2 and 1.3, certificate at `/etc/nginx/certs/` |
| Config file | `nginx/conf.d/default.conf` (mounted read-only) |
| Certs | `nginx/certs/` (mounted read-only) |
 
---
 
## Request flow
 
```
Browser
  │
  ├──── HTTP :80  ──────────────────────► 301 redirect to HTTPS
  │
  └──── HTTPS :443
           │
           ├── /api/*   ──► gateway:8080   (strips /api prefix)
           ├── /         ──► webapp:80
           └── /interop/ ──► botapi:4001   (interoperability endpoint)
```
 
---
 
## Configuration
 
### HTTP → HTTPS redirect
 
All plain HTTP traffic on port 80 is redirected with a permanent `301` to the HTTPS equivalent URL, regardless of the requested host:
 
```nginx
server {
    listen 80;
    server_name _;
 
    location / {
        return 301 https://$host$request_uri;
    }
}
```
 
### HTTPS server
 
The HTTPS block handles three location blocks:
 
#### `/api/` — gateway proxy
 
```nginx
location /api/ {
    proxy_pass http://gateway:8080/;
}
```
 
The trailing slash on both `location /api/` and `proxy_pass http://gateway:8080/` means nginx strips the `/api` prefix before forwarding. A request to `/api/login` becomes `POST http://gateway:8080/login`.
 
This is why the webapp is configured with `VITE_API_URL=/api` at build time — the frontend never knows about the internal gateway address.
 
#### `/` — webapp
 
```nginx
location / {
    proxy_pass http://webapp:80/;
}
```
 
All requests that do not match `/api/` or `/interop/` are served by the React SPA.
 
#### `/interop/` — bot interoperability API
 
```nginx
location /interop/ {
    proxy_pass http://botapi:4001/;
}
```
 
Publicly exposes the interoperability bot endpoint for communication with other teams' implementations during the course.
 
### Forwarded headers
 
All three proxy blocks set the same headers so that backend services can see the real client IP and know the connection was HTTPS:
 
```nginx
proxy_set_header Host              $host;
proxy_set_header X-Real-IP         $remote_addr;
proxy_set_header X-Forwarded-For   $proxy_add_x_forwarded_for;
proxy_set_header X-Forwarded-Proto https;
```
 
### TLS
 
```nginx
ssl_certificate     /etc/nginx/certs/fullchain.pem;
ssl_certificate_key /etc/nginx/certs/privkey.pem;
 
ssl_protocols       TLSv1.2 TLSv1.3;
ssl_prefer_server_ciphers on;
```
 
TLS 1.0 and 1.1 are explicitly disabled. The certificate files are mounted read-only from the host into the container and are **not committed to the repository** (only a `.gitkeep` is tracked in `nginx/certs/`).
 
---
 
## Certificate management
 
Certificates must be placed manually on the server before running `docker-compose up`:
 
```
nginx/certs/fullchain.pem   ← full certificate chain
nginx/certs/privkey.pem     ← private key
```
 
The `nginx/certs/` directory is git-ignored except for the `.gitkeep` file. Never commit certificate files or private keys to the repository.
 
---
 
## Docker Compose
 
```yaml
nginx:
  image: nginx:stable-alpine
  ports:
    - "80:80"
    - "443:443"
  volumes:
    - ./nginx/conf.d:/etc/nginx/conf.d:ro
    - ./nginx/certs:/etc/nginx/certs:ro
  depends_on:
    - webapp
    - gateway
  networks:
    - monitor-net
```
 
Both volumes are mounted **read-only** (`:ro`). Nginx only reads its config and certs — it never writes to the host filesystem.