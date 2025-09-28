# Nginx Proxy Manager

```bash
docker compose up -d
```

Navigate to `https://localhost:81/`.

Default username/password:

```props
username: admin@example.com
password: changeme
```

Setup for various apps:

| App                 | Scheme | IP                             | Forward Port | Settings                                  | SSL       | Custom Nginx Configuration |
| ------------------- | ------ | ------------------------------ | ------------ | ----------------------------------------- | --------- | -------------------------- |
| Portainer           | HTTPS  | `portainer`                    | `9443`       | Block common exploits, Websockets Support | HTTP Only | `proxy_ssl_verify off;`    |
| PgAdmin             | HTTP   | `pgadmin`                      | `80`         | Block common exploits, Websockets Support | HTTP Only | -                          |
| React App (example) | HTTP   | `172.19.0.1` (check docker ip) | `3000`       | Block common exploits                     | HTTP Only | -                          |

Cloudflare Tunnel setup:

Under `Published application routes`, add an entry as below:

```properties
Subdomain: *
Domain: your-domain.tld
Service: HTTP
URL: app://80
```

Not necessary to set up SSL in Nginx Proxy Manager because cloudfalre tunnel already handles HTTPS connections by default.
