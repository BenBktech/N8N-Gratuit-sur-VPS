# 🚀 Déploiement sécurisé de n8n sur VPS (Hetzner + Cloudflare Zero Trust)

## 🗺️ Architecture

```
Internet → Cloudflare (proxy/WAF/SSL) → Nginx (443) → n8n (127.0.0.1:5678) → Postgres
```

- **Cloudflare** : protège, termine TLS côté visiteur et relaie vers ton serveur.  
- **Nginx** : reverse proxy public (80/443), gère Let’s Encrypt, redirige vers n8n local.  
- **n8n** : tourne en Docker, non exposé directement (uniquement `127.0.0.1:5678`).  
- **Postgres** : base durable pour n8n.  

---

## 0) Cloudflare : DNS & SSL

### 0.1 Enregistrement DNS

👉 Où : `Cloudflare → Websites → ton domaine → DNS → Add record`

- **Type** : `A`  
- **Name** : `n8n` (FQDN = `n8n.tondomaine.com`)  
- **IPv4 address** : IP publique de ton VPS Hetzner  
- **Proxy status** : **Proxied** (nuage orange)  
- **TTL** : Auto  

Optionnel : ajouter un AAAA si tu veux IPv6.

📌 Vérifier depuis ton PC :

```bash
nslookup n8n.tondomaine.com 1.1.1.1
# Attendu : une IP Cloudflare (104.x / 172.x / 188.x), pas Hetzner.

curl -I http://n8n.tondomaine.com
# 403/502 tant que Nginx n’est pas prêt → normal
```

⚠️ Si Let’s Encrypt échoue → passe en **DNS only** (gris) le temps d’émettre le certificat, puis remets en Proxied (orange).

---

### 0.2 Mode SSL Cloudflare

👉 Où : `Cloudflare → SSL/TLS → Overview`

- Avant cert côté serveur → `Full`  
- Après Let’s Encrypt côté serveur → `Full (Strict)` ✅

---

## 1) Accès VPS & sécurité de base

### 1.1 Connexion SSH

```bash
ssh root@IP_DU_VPS
```

Si erreur après rebuild :

```bash
ssh-keygen -R IP_DU_VPS
```

---

### 1.2 Mises à jour & paquets utiles

```bash
apt update && apt -y upgrade
apt -y install ufw fail2ban ca-certificates curl gnupg
```

---

### 1.3 Créer un utilisateur admin

```bash
adduser n8nadmin
usermod -aG sudo n8nadmin
su - n8nadmin
sudo whoami   # → root
```

---

### 1.4 Authentification par clé SSH

Sur ton PC :

```bash
ssh-keygen -t ed25519 -C "ton@email"
cat ~/.ssh/id_ed25519.pub
```

Sur le VPS (en `n8nadmin`) :

```bash
mkdir -p ~/.ssh
nano ~/.ssh/authorized_keys
chmod 700 ~/.ssh
chmod 600 ~/.ssh/authorized_keys
```

Tester :

```bash
ssh n8nadmin@IP_DU_VPS
```

Durcir SSH :

```bash
sudo nano /etc/ssh/sshd_config
# PermitRootLogin no
# PasswordAuthentication no
sudo systemctl restart ssh
```

---

### 1.5 Pare-feu UFW

```bash
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow OpenSSH
sudo ufw allow 80
sudo ufw allow 443
sudo ufw enable
sudo ufw status
```

---

### 1.6 Fail2ban (anti-bruteforce)

```bash
sudo bash -c 'cat >/etc/fail2ban/jail.local <<EOF
[sshd]
enabled = true
port = ssh
logpath = /var/log/auth.log
maxretry = 5
findtime = 10m
bantime = 1h
EOF'

sudo systemctl enable --now fail2ban
sudo fail2ban-client status sshd
```

---

## 2) Docker & Compose

### 2.1 Installer Docker CE + Compose v2

```bash
sudo install -m 0755 -d /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg

echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/ubuntu $(. /etc/os-release && echo $VERSION_CODENAME) stable" | sudo tee /etc/apt/sources.list.d/docker.list >/dev/null

sudo apt update
sudo apt -y install docker-ce docker-compose-plugin
sudo usermod -aG docker $USER
```

Vérification :

```bash
docker --version
docker compose version
docker ps
```

---

## 3) n8n + Postgres (Docker)

### 3.1 Préparer dossiers & clé

```bash
sudo mkdir -p /opt/n8n/{n8n_data,pg_data,backups}
sudo chown -R $USER:$USER /opt/n8n
cd /opt/n8n

openssl rand -base64 48 | tr -d '\n' | tee N8N_ENCRYPTION_KEY.txt
```

---

### 3.2 Fichier `.env`

```ini
N8N_HOST=n8n.auronforge.com
N8N_PROTOCOL=https
N8N_PORT=5678
WEBHOOK_URL=https://n8n.auronforge.com/
N8N_PROXY_HOPS=1
TZ=Europe/Paris
GENERIC_TIMEZONE=Europe/Paris
N8N_ENCRYPTION_KEY=COLLE_LA_CLE_ALEATOIRE_ICI
N8N_BASIC_AUTH_ACTIVE=true
N8N_BASIC_AUTH_USER=admin
N8N_BASIC_AUTH_PASSWORD=MotDePasseTresFort!
N8N_BASIC_AUTH_EXCLUDE=/webhook/*,/rest/oauth2-credential/callback*
N8N_ENFORCE_SETTINGS_FILE_PERMISSIONS=true
N8N_RUNNERS_ENABLED=true
N8N_PERSONALIZATION_ENABLED=false
POSTGRES_DB=n8n
POSTGRES_USER=n8n
POSTGRES_PASSWORD=MotDePassePgTresFort!
```

---

### 3.3 `docker-compose.yml`

```yaml
services:
  postgres:
    image: postgres:15
    restart: unless-stopped
    environment:
      POSTGRES_USER: ${POSTGRES_USER}
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}
      POSTGRES_DB: ${POSTGRES_DB}
      TZ: ${TZ}
    volumes:
      - ./pg_data:/var/lib/postgresql/data

  n8n:
    image: docker.n8n.io/n8nio/n8n:latest
    restart: unless-stopped
    depends_on:
      - postgres
    ports:
      - "127.0.0.1:5678:5678"
    environment:
      TZ: ${TZ}
      GENERIC_TIMEZONE: ${GENERIC_TIMEZONE}
      N8N_HOST: ${N8N_HOST}
      N8N_PORT: ${N8N_PORT}
      N8N_PROTOCOL: ${N8N_PROTOCOL}
      WEBHOOK_URL: ${WEBHOOK_URL}
      N8N_PROXY_HOPS: ${N8N_PROXY_HOPS}
      N8N_ENCRYPTION_KEY: ${N8N_ENCRYPTION_KEY}
      N8N_ENFORCE_SETTINGS_FILE_PERMISSIONS: ${N8N_ENFORCE_SETTINGS_FILE_PERMISSIONS}
      N8N_RUNNERS_ENABLED: ${N8N_RUNNERS_ENABLED}
      N8N_BASIC_AUTH_ACTIVE: ${N8N_BASIC_AUTH_ACTIVE}
      N8N_BASIC_AUTH_USER: ${N8N_BASIC_AUTH_USER}
      N8N_BASIC_AUTH_PASSWORD: ${N8N_BASIC_AUTH_PASSWORD}
      N8N_BASIC_AUTH_EXCLUDE: ${N8N_BASIC_AUTH_EXCLUDE}
      DB_TYPE: postgresdb
      DB_POSTGRESDB_HOST: postgres
      DB_POSTGRESDB_PORT: 5432
      DB_POSTGRESDB_DATABASE: ${POSTGRES_DB}
      DB_POSTGRESDB_USER: ${POSTGRES_USER}
      DB_POSTGRESDB_PASSWORD: ${POSTGRES_PASSWORD}
    volumes:
      - ./n8n_data:/home/node/.n8n
```

---

### Lancer & tester

```bash
docker compose up -d
docker compose ps
ss -ltnp | grep 5678
docker compose logs -f n8n
```

---

## 4) Nginx + Let’s Encrypt

### 4.1 Installer

```bash
sudo apt -y install nginx certbot python3-certbot-nginx
```

---

### 4.2 Vhost HTTP temporaire

```nginx
server {
  listen 80;
  listen [::]:80;
  server_name n8n.auronforge.com;

  client_max_body_size 50m;
  proxy_read_timeout 600s;
  proxy_send_timeout 600s;
  proxy_buffering off;

  location / {
    proxy_http_version 1.1;
    proxy_set_header Upgrade $http_upgrade;
    proxy_set_header Connection $connection_upgrade;
    proxy_set_header Host $host;
    proxy_set_header X-Real-IP $remote_addr;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto $scheme;
    proxy_pass http://127.0.0.1:5678;
  }
}
```

Map WebSocket global :

```bash
echo "map \$http_upgrade \$connection_upgrade { default upgrade; '' close; }" | sudo tee /etc/nginx/conf.d/websocket.conf >/dev/null
```

Activer :

```bash
sudo ln -s /etc/nginx/sites-available/n8n /etc/nginx/sites-enabled/n8n
sudo nginx -t && sudo systemctl reload nginx
```

---

### 4.3 Certificat Let’s Encrypt

```bash
sudo certbot --nginx -d n8n.auronforge.com --redirect   -m ton@email.com --agree-tos -n
```

Tester renouvellement :

```bash
sudo certbot renew --dry-run
```

---

## 5) Cloudflare Zero Trust

### 5.1 Créer l’application

- **Type** : Self-hosted  
- **Name** : `n8n UI`  
- **Hostname** : `n8n.auronforge.com`  
- **Session duration** : 24h  

### 5.2 Policy

- **Action** : Allow  
- **Include** : Email(s) autorisés  
- **Exclude** : `/webhook/*` (et `/rest/oauth2-credential/callback*` si OAuth)  

---

## 6) Tests

```bash
# Local
curl -i http://127.0.0.1:5678/

# Internet
curl -I https://n8n.auronforge.com/
```

---

## 7) Mises à jour & backups

### 7.1 Update

```bash
cd /opt/n8n
docker compose pull
docker compose up -d
```

---

### 7.2 Sauvegardes manuelles

```bash
# Dump Postgres
docker exec -t $(docker ps -qf name=postgres)   pg_dump -U n8n n8n | gzip > /opt/n8n/backups/db_$(date +%F_%H%M%S).sql.gz

# Fichiers n8n
tar -czf /opt/n8n/backups/n8n_data_$(date +%F_%H%M%S).tar.gz   -C /opt/n8n n8n_data
```

---

### 7.3 Cron automatique (rétention 14j)

```bash
crontab -e
```

Ajouter :

```cron
0 2 * * * docker exec -t $(docker ps -qf name=postgres) pg_dump -U n8n n8n | gzip > /opt/n8n/backups/db_$(date +\%F_\%H%M%S).sql.gz && find /opt/n8n/backups -type f -name 'db_*.sql.gz' -mtime +14 -delete

15 2 * * * tar -czf /opt/n8n/backups/n8n_data_$(date +\%F_\%H%M%S).tar.gz -C /opt/n8n n8n_data && find /opt/n8n/backups -type f -name 'n8n_data_*.tar.gz' -mtime +14 -delete
```

---

## ✅ Résultat attendu

- `https://n8n.auronforge.com` → UI protégée par Cloudflare Zero Trust  
- `/webhook/*` → accessible publiquement (Stripe, GitHub, etc.)  
- Base + données sauvegardées automatiquement tous les jours  
- Certificats auto-renouvelés  
- VPS protégé (pare-feu, fail2ban, SSH clé uniquement)  
