# Server setup

The site is plain files. GitHub Actions (`.github/workflows/main.yml`) builds it and rsyncs `build/`
to the server, where Caddy serves it and handles HTTPS. The server needs no Node or bun.

## Once, on the server (Debian/Ubuntu)

1. Install Caddy: <https://caddyserver.com/docs/install#debian-ubuntu-raspbian>.
2. Point the A/AAAA records of `letsmoe.com`, `moritz-utcke.com` and their `www.` subdomains at the server, and open ports 80 and 443.
   Caddy requests the certificates on its first start.
3. Create a deploy user that owns the site folders:

   ```sh
   sudo adduser --disabled-password --gecos "" deploy
   sudo mkdir -p /var/www/letsmoe.com /var/www/letsmoe.com-journey/journey
   sudo chown -R deploy:deploy /var/www/letsmoe.com /var/www/letsmoe.com-journey
   ```

4. Give CI a key of its own: run `ssh-keygen -t ed25519 -f letsmoe-deploy -N ""` locally and append
   `letsmoe-deploy.pub` to `/home/deploy/.ssh/authorized_keys` on the server.
5. Make `/etc/caddy/Caddyfile` contain only `import sites/*.caddy`, copy `deploy/Caddyfile` to
   `/etc/caddy/sites/letsmoe.com.caddy` and run `sudo systemctl reload caddy`.
6. Upload the journey photos from your machine: `make upload-journey`.

## Behind a Cloudflare tunnel, in Docker

`deploy/docker` serves the same files without an open port: `cloudflared` connects out to Cloudflare and passes the requests to a
Caddy container. The upload by GitHub Actions stays the same.

1. On the server: `sudo apt install docker.io docker-compose-v2` and `sudo docker network create edge`.
2. Copy `compose.yaml` and `Caddyfile` from `deploy/docker` to `/srv/edge`, and `set-tunnel-token` to `/usr/local/sbin`
   (`sudo install -o root -g root -m 755`).
3. Let CI set the token, and nothing else, as root. In `/etc/sudoers.d/tunnel-token`:

   ```
   deploy ALL=(root) NOPASSWD: /usr/local/sbin/set-tunnel-token ""
   ```

4. Start the sites: `cd /srv/edge && sudo TUNNEL_TOKEN=unset docker compose up -d --build sites`.
5. Create the tunnel in the Cloudflare dashboard, save its token as the GitHub secret `TUNNEL_TOKEN` and run the workflow "Tunnel".
6. In the tunnel's settings, send each host name to `http://sites:80`.

## GitHub secrets

Under Settings, then Secrets and variables, then Actions:

| Secret               | Value                                                       |
| -------------------- | ----------------------------------------------------------- |
| `DEPLOY_HOST`        | The server's hostname or IP                                 |
| `DEPLOY_USER`        | `deploy`                                                    |
| `DEPLOY_PORT`        | The SSH port; leave it unset for 22                         |
| `DEPLOY_SSH_KEY`     | The contents of the private key `letsmoe-deploy`            |
| `DEPLOY_KNOWN_HOSTS` | The output of `ssh-keyscan -p <port> <host>`                |
| `TUNNEL_TOKEN`       | The token of the Cloudflare tunnel                          |

The old `SERVER_HOST`, `SERVER_USER` and `SERVER_PASSWORD` secrets are no longer used.
