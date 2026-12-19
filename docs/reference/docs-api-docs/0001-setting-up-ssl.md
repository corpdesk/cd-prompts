Nice — I pulled everything you gave together and wrote a developer-ready **SSL setup reference** for the cd-api project covering:

* self-signed (development) setup, and
* Let's Encrypt (production) setup using **standalone mode** (and webroot notes because your repo already has `src/.well-known/acme-challenge`),
* automation scripts & systemd integration,
* .env toggles (what to comment/uncomment),
* testing and troubleshooting checklist.

I included the answers you provided at the top so the doc is self-contained:

* **Q1:** Use **1A**.
* **Q2:** Use **standalone mode**.
* **Q3:** Documentation includes automation scripts (examples included).

Below is the full developer reference document you can copy into your repo (README or `docs/ssl-setup.md`). If you want, I can convert it to markdown file in the canvas or produce a more condensed checklist.

---

# SSL Setup — cd-api (developer reference)

## Goal

Provide clear steps for two modes:

1. **Development** — self-signed certificates (local/dev).
2. **Production** — Let's Encrypt certificates (automated), using **standalone** verification (primary) and **webroot** notes because `src/.well-known/acme-challenge` exists.

> Summary of choices from republished answers:
>
> * Use **1A**.
> * Use **standalone** verification mode for Let's Encrypt (primary).
> * Include automation scripts (init/start/systemd examples included).

---

## Project-specific notes & relevant files

These are the files and settings you already have in the repo and must be considered:

* `src/.well-known/acme-challenge/` — contains `index.html`, `test-file`, `test-file.html`. This is your **webroot** directory for LetsEncrypt webroot verification if needed.

* `src/index.html` — simple index page used for verifying HTTP reachability: `you have hit cd-api`.

* `.env` — contains templates for both self-signed and letsencrypt. Example keys:

  * HTTP port & webroot:

    ```
    HTTP_PORT=8080
    HTTP_ENABLED=true
    HTTP_WEBROOT="/.well-known/acme-challenge"
    ```
  * SSL toggle:

    ```
    SECURE="true"
    ```
  * Paths for certs:

    ```
    KEY_PATH="/home/emp-12/.ssl/key.pem"
    CERT_PATH="/home/emp-12/.ssl/cert.pem"
    # For letsencrypt (example - comment/uncomment as needed)
    # KEY_PATH="/etc/letsencrypt/live/cd-api.co.ke/privkey.pem"
    # CERT_PATH="/etc/letsencrypt/live/cd-api.co.ke/cert.pem"
    # CA_PATH="/etc/letsencrypt/live/cd-api.co.ke/chain.pem"
    ```

* `src/config.ts` and `src/main.ts` — code already reads `config.http.webroot` and `config.keyPath` / `config.certPath` and serves `app.use(config.http.webroot, express.static(...))`. That means:

  * If `HTTP_ENABLED=true` and `HTTP_PORT` set, the server will serve `.well-known` over plain HTTP for webroot verification.
  * `main.ts` constructs HTTPS server using the paths in `.env` (so ensure correct files and permissions).

* Systemd & scripts in `sdk/cd-daemon-config/`:

  * `init.sh`, `start_cd_api.sh`, `start_cd_sio.sh`, `cd-api.service`, `cd-sio.service` — automation hooks to start processes as `devops` user.

---

## A — Development: Self-signed certificate (quick local dev)

### Purpose

Local testing of HTTPS endpoints and push server with TLS without involving Let's Encrypt.

### Steps

1. **Create a local certificate directory** (example):

   ```sh
   mkdir -p ~/.ssl
   cd ~/.ssl
   ```

2. **Generate private key and self-signed certificate**:

   ```sh
   # 4096-bit key, certificate valid 365 days
   openssl req -x509 -nodes -days 365 -newkey rsa:4096 \
     -keyout key.pem -out cert.pem \
     -subj "/C=KE/ST=Nairobi/L=Nairobi/O=EMP Services Ltd/CN=localhost"
   ```

   * This produces `key.pem` and `cert.pem`.

3. **Update .env for development** (comment out letsencrypt paths — keep templates):

   ```env
   SECURE="true"
   KEY_PATH="/home/devops/.ssl/key.pem"     # update path as appropriate
   CERT_PATH="/home/devops/.ssl/cert.pem"
   CSR_PATH=""
   HTTP_ENABLED=true
   HTTP_PORT=8080
   HTTP_WEBROOT="/.well-known/acme-challenge"
   API_HOST_NAME="localhost"
   API_HOST_IP="127.0.0.1"
   API_PORT=3001
   API_URL="https://localhost"
   ```

   * Keep `HTTP_ENABLED=true` if you want to also serve `.well-known` locally for testing.

4. **Permissions**

   ```sh
   sudo chown devops:devops /home/devops/.ssl/key.pem /home/devops/.ssl/cert.pem
   chmod 600 /home/devops/.ssl/key.pem
   chmod 644 /home/devops/.ssl/cert.pem
   ```

5. **Run project in dev**

   * Use `npm start` for debug or `ts-node-dev` if you want auto-reload:

     ```sh
     npm start
     # or
     npm run dev
     ```
   * The code reads `config.keyPath` & `config.certPath` — ensure `.env` is loaded.

6. **Trust certificate locally** (optional)

   * To avoid browser warnings, add the cert to local trusted store (varies by OS). For quick tests, ignore warnings or import cert into browser.

---

## B — Production: Let's Encrypt (recommended automation)

### Overview & choices

* Use **standalone** mode as requested (Q2). Standalone runs its own temporary HTTP server to respond to ACME challenges (port 80 required).
* **Alternative**: webroot mode can use the repo `src/.well-known/acme-challenge` if you prefer the project to serve the verification file. Your code already has `app.use(config.http.webroot, express.static(path.join(__dirname, config.http.webroot)));` which allows webroot approach. But since you asked for standalone, the primary recipe below uses standalone.
* **Important**: standalone requires that nothing else is listening on port 80 while certbot runs. Your `Main` app can still listen on HTTP_PORT (8080) for webroot; standalone uses port 80 by default.

### Pre-reqs

* Ports 80 (HTTP) and 443 (HTTPS) reachable from internet for the domain(s).
* The machine user running certbot needs permissions to write into `/etc/letsencrypt`.
* Install certbot (OS package or snap). E.g. on Ubuntu:

  ```sh
  sudo apt update
  sudo apt install certbot
  # or using snap recommended by certbot docs
  sudo snap install core; sudo snap refresh core
  sudo snap install --classic certbot
  sudo ln -s /snap/bin/certbot /usr/bin/certbot
  ```

### Steps — Standalone mode (recommended)

1. **Stop any process binding port 80** (or make sure certbot can bind it). If your app listens on port 80, stop it before running certbot.

2. **Run certbot in standalone mode**:

   ```sh
   sudo certbot certonly --standalone \
     -d asdap.africa -d www.asdap.africa \
     --preferred-challenges http
   ```

   * Replace domains as required (use your `API_HOST_NAME` value).
   * This will create certs under `/etc/letsencrypt/live/<domain>/`.

3. **Verify paths in `.env`** (comment self-signed lines, uncomment letsencrypt):

   ```env
   # Self-signed (commented)
   # KEY_PATH="/home/devops/.ssl/key.pem"
   # CERT_PATH="/home/devops/.ssl/cert.pem"

   # LetsEncrypt (uncomment)
   KEY_PATH="/etc/letsencrypt/live/asdap.africa/privkey.pem"
   CERT_PATH="/etc/letsencrypt/live/asdap.africa/cert.pem"
   CSR_PATH="/etc/letsencrypt/live/asdap.africa/chain.pem"
   SECURE="true"
   HTTP_ENABLED=false   # optional; standalone used only for renewal/cert generation
   ```

   * `CSR_PATH` used in config as `caPath` if required.

4. **Set permissions** (letsencrypt default owner is root; your app runs as `devops`):

   * **Do not** change permissions of `/etc/letsencrypt/live` files to world-readable. Instead add the `devops` user to a group which can read the certs, or make a copy of the certs to a path owned by `devops` and have renew hooks copy them (recommended).
   * Example approach: create `ssl` group and set group-read access:

     ```sh
     sudo groupadd sslcerts || true
     sudo usermod -aG sslcerts devops
     sudo chgrp -R sslcerts /etc/letsencrypt/live /etc/letsencrypt/archive /etc/letsencrypt/renewal
     sudo chmod -R 750 /etc/letsencrypt/archive /etc/letsencrypt/live
     sudo chmod 640 /etc/letsencrypt/archive/*/privkey*.pem
     # careful with permissions change — test
     ```
   * Safer: use certbot deploy/renew hooks to copy files to `/home/devops/.ssl/` with proper owner/mode.

5. **Automate copying certificates on renew**:

   * Create a deploy hook file `/etc/letsencrypt/renewal-hooks/deploy/copy_to_devops.sh`:

     ```sh
     #!/bin/bash
     DEST_DIR=/home/devops/.ssl
     DOMAIN="asdap.africa"
     sudo mkdir -p $DEST_DIR
     sudo cp /etc/letsencrypt/live/$DOMAIN/privkey.pem $DEST_DIR/key.pem
     sudo cp /etc/letsencrypt/live/$DOMAIN/cert.pem $DEST_DIR/cert.pem
     sudo cp /etc/letsencrypt/live/$DOMAIN/chain.pem $DEST_DIR/chain.pem
     sudo chown devops:devops $DEST_DIR/*.pem
     sudo chmod 600 $DEST_DIR/key.pem
     sudo chmod 644 $DEST_DIR/cert.pem $DEST_DIR/chain.pem
     # restart cd-api service so it reloads certs
     sudo systemctl restart cd-api
     ```

     * Make executable:

       ```sh
       sudo chmod +x /etc/letsencrypt/renewal-hooks/deploy/copy_to_devops.sh
       ```
   * This ensures renewals copy certs into `devops`-owned location and restart the service.

6. **Renewal cron**:

   * certbot installs `systemd` timers or cron for renewals. You can test with:

     ```sh
     sudo certbot renew --dry-run
     ```

7. **Run the server**:

   * Ensure `.env` points to the copied certs (e.g. `/home/devops/.ssl/key.pem`) and run systemd `cd-api` service (`systemctl start cd-api`).

### Steps — Webroot mode (optional)

If you prefer to have the application serve `.well-known` (useful when you can’t stop processes on port 80 or prefer controlling challenge files):

1. Ensure in `.env`:

   ```env
   HTTP_ENABLED=true
   HTTP_PORT=8080
   HTTP_WEBROOT="/.well-known/acme-challenge"
   ```
2. Use certbot with webroot path pointing to `dist` or `src` built path. If the app serves `__dirname + config.http.webroot` (that is inside compiled `dist` folder), point certbot to the static folder on the server, e.g.:

   ```sh
   sudo certbot certonly --webroot -w /home/devops/cd-api/dist/.well-known/acme-challenge \
     -d asdap.africa -d www.asdap.africa
   ```
3. If your express server is already serving `/.well-known/acme-challenge` on port 80, certbot will place challenge files in the webroot and validation succeeds.

**Note:** Because your `.env` shows `HTTP_PORT=8080`, if you want webroot validation via normal port 80 you must ensure proxy or firewall maps port 80 to 8080 or run the app on 80 while certbot runs. This is why standalone (port 80 during certbot run) is simpler.

---

## C — Automation scripts & integration (provided/extended)

You have these scripts already in `sdk/cd-daemon-config/` — I recommend adding a small certbot helper that runs the standalone certbot + copies certs and restarts services. Example script:

`/home/devops/cd-api/sdk/cd-daemon-config/renew_and_deploy_cert.sh`

```sh
#!/bin/bash
DOMAIN="asdap.africa"
SERVICE_NAME="cd-api"

# Stop any service that may use port 80 (if needed)
sudo systemctl stop $SERVICE_NAME

# Request / renew using standalone
sudo certbot certonly --standalone -d $DOMAIN --non-interactive --agree-tos -m admin@$DOMAIN

# Copy to devops-owned ssl dir
DEST_DIR=/home/devops/.ssl
sudo mkdir -p $DEST_DIR
sudo cp /etc/letsencrypt/live/$DOMAIN/privkey.pem $DEST_DIR/key.pem
sudo cp /etc/letsencrypt/live/$DOMAIN/cert.pem $DEST_DIR/cert.pem
sudo cp /etc/letsencrypt/live/$DOMAIN/chain.pem $DEST_DIR/chain.pem
sudo chown devops:devops $DEST_DIR/*.pem
sudo chmod 600 $DEST_DIR/key.pem
sudo chmod 644 $DEST_DIR/cert.pem $DEST_DIR/chain.pem

# Start service to pick up certs
sudo systemctl start $SERVICE_NAME
```

* Add to `crontab` (as root) or schedule via systemd timer to run automatically (though certbot itself has renew timers). If using this script, run every 60 days and ensure `certbot renew --dry-run` is also working.

**Integrate with `init.sh`**: add steps to install certbot and create group memberships, or leave as manual admin step.

---

## D — Systemd notes

Your `cd-api.service` uses `ExecStart` that runs `start_cd_api.sh`. Make sure this script reads the nvm environment and starts the app using `npm start`. When using certbot deploy hooks to copy certs, you restart the systemd service:

```sh
sudo systemctl restart cd-api
```

If you prefer the app to dynamically reload certs without restart, it’s more complex (hot reload TLS in Node requires re-creating HTTPS server with new credentials). The restart approach is simpler and used above.

---

## E — Permissions & safety

* Avoid giving `devops` world-readable access to `/etc/letsencrypt` files. Use a controlled copy into `/home/devops/.ssl` with safe perms and copy via root-owned certbot hooks.
* Keep secrets out of VCS. `.env` should be in `.gitignore`. Keep templates like `.env.example` that include commented-out letsencrypt lines.

---

## F — Troubleshooting & checks

1. **Port 80 in use**: Standalone mode needs port 80. To find what's using it:

   ```sh
   sudo ss -ltnp | grep ":80"
   sudo lsof -i :80
   ```
2. **Dry-run certbot**:

   ```sh
   sudo certbot renew --dry-run
   ```
3. **Check cert paths**:

   ```sh
   ls -l /etc/letsencrypt/live/asdap.africa/
   openssl x509 -in /home/devops/.ssl/cert.pem -noout -text | grep -i "Not After"
   ```
4. **Express static for webroot test**:

   ```sh
   # From another machine or same host:
   curl -v http://your.public.ip:8080/.well-known/acme-challenge/test-file
   ```
5. **Logs**:

   * Systemd: `sudo journalctl -u cd-api -f`
   * Certbot: `sudo cat /var/log/letsencrypt/letsencrypt.log`

---

## G — Checklist before going live

* [ ] Domain DNS A/AAAA record points to server public IP.
* [ ] Ports 80 (HTTP) and 443 (HTTPS) open on firewall and cloud security groups.
* [ ] `certbot` installed; `certbot renew --dry-run` passes.
* [ ] `/.well-known/acme-challenge` reachable over HTTP if using webroot; else port 80 free for standalone.
* [ ] `.env` updated to point to cert location used by the app (`KEY_PATH`, `CERT_PATH`).
* [ ] Deploy hook or automated script copies certs to `devops`-owned folder and restarts `cd-api`.
* [ ] Check `systemctl status cd-api` and app logs for TLS loading errors.

---

## H — Minimal example: Quick commands for production (assumes you can stop cd-api temporarily)

```sh
# stop cd-api so certbot can bind port 80 (standalone)
sudo systemctl stop cd-api

# request certs (standalone)
sudo certbot certonly --standalone -d asdap.africa -m admin@asdap.africa --agree-tos --non-interactive

# copy to devops dir (deploy hook normally does this)
sudo mkdir -p /home/devops/.ssl
sudo cp /etc/letsencrypt/live/asdap.africa/privkey.pem /home/devops/.ssl/key.pem
sudo cp /etc/letsencrypt/live/asdap.africa/cert.pem /home/devops/.ssl/cert.pem
sudo cp /etc/letsencrypt/live/asdap.africa/chain.pem /home/devops/.ssl/chain.pem
sudo chown devops:devops /home/devops/.ssl/*.pem
sudo chmod 600 /home/devops/.ssl/key.pem

# start cd-api
sudo systemctl start cd-api

# test
curl -v https://asdap.africa:3001/    # or whichever endpoint
```

---

## I — Recap of decisions and recommendations

* **Primary approach** for production: **certbot standalone** (Q2), because it’s reliable and avoids dependency on the running express server configuration for the challenge.
* If you want zero-downtime verification, use webroot and ensure `HTTP_ENABLED=true` and your app serves `/.well-known/acme-challenge` on port 80 (or proxy port 80 to your app).
* Use `renewal-hooks/deploy` to copy certs safely into a `devops`-owned folder and restart the service.
* Keep `.env` templates for both self-signed and Let's Encrypt (comment the unused lines as you suggested).

---

If you'd like, next steps I can do immediately in this chat (pick one):

* produce a ready-to-drop `docs/ssl-setup.md` file (I can paste it as markdown ready for your repo),
* generate the `renew_and_deploy_cert.sh` script with variable substitution for domain and service name,
* or produce systemd timer + unit examples for running the renewal script.

Which of the above would you like me to produce right now?

---

Date: December 8, 2025, Time: 13:00:00
