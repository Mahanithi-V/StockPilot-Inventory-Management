# StockPilot – Business Inventory Management System
Express + SQLite + vanilla JS. Session login with bcrypt, products, suppliers, dashboard and reports.

## Run locally (Node.js 22 or 24)
```bash
cd StockPilot
npm install
cp .env.example .env     # Windows: copy .env.example .env
npm start
```
Edit `.env` before the first start, then open http://localhost:3000 and log in with username `Maha` and password `Simba` (set by `ADMIN_EMAIL` / `ADMIN_PASSWORD`).
The database and sample data are created in `data/` on first start. Changing the password in `.env` later has no effect;
to reset (this erases all data), stop the app and delete `data/stockpilot.db*`.

## API
All routes except login need a session. `POST /api/login`, `POST /api/logout`, `GET /api/me`,
`GET|POST /api/products`, `PUT|DELETE /api/products/:id`, `GET|POST /api/suppliers`.

## Deploy on AWS EC2 (Ubuntu)
### 1. Launch the instance
EC2 console → Launch instance → Ubuntu Server 24.04 LTS, `t3.micro` (check Free Tier eligibility), create and download a key pair,
enable auto-assign public IP.

### 2. Security group (inbound rules)
| Type | Port | Source |
|---|---|---|
| SSH | 22 | My IP |
| Custom TCP | 3000 | My IP (or 0.0.0.0/0 to share it) |
| HTTP | 80 | 0.0.0.0/0 (only for the Nginx step) |

Leave outbound rules at the default.

### 3. Upload and connect (run on your computer)
```bash
chmod 400 mykey.pem
scp -i mykey.pem StockPilot.zip ubuntu@EC2_PUBLIC_IP:~
ssh -i mykey.pem ubuntu@EC2_PUBLIC_IP
```

### 4. Install (run on the server)
```bash
sudo apt update && sudo apt install -y unzip curl build-essential python3
curl -fsSL https://deb.nodesource.com/setup_24.x | sudo -E bash -
sudo apt install -y nodejs
unzip StockPilot.zip && cd StockPilot
npm install
cp .env.example .env
openssl rand -hex 32       # paste the output into SESSION_SECRET
nano .env                  # change ADMIN_PASSWORD if the site is public
chmod 600 .env
```

### 5. Keep it running
```bash
sudo npm install -g pm2
pm2 start src/server.js --name stockpilot
pm2 save
pm2 startup                # then run the sudo command it prints
```
Open **http://EC2_PUBLIC_IP:3000** (use `http`, not `https`).

### 6. Optional: serve on port 80 with Nginx
```bash
sudo apt install -y nginx
sudo tee /etc/nginx/sites-available/stockpilot >/dev/null <<'NGINX'
server {
    listen 80 default_server;
    location / {
        proxy_pass http://127.0.0.1:3000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }
}
NGINX
sudo ln -s /etc/nginx/sites-available/stockpilot /etc/nginx/sites-enabled/
sudo rm /etc/nginx/sites-enabled/default
sudo nginx -t && sudo systemctl reload nginx
```
Open http://EC2_PUBLIC_IP and remove the port 3000 rule. Behind Nginx, the failed-login limit is shared by all visitors.

## Troubleshooting
- Page times out: check the security group and the public IP.
- App not responding: `pm2 status`, `pm2 logs stockpilot`.
- Test on the server: `curl -I http://localhost:3000`.

## Notes
- Over plain HTTP, passwords travel unencrypted. Use a practice password. For real use, add a domain and HTTPS (Certbot),
  set `COOKIE_SECURE=true`, and add `app.set('trust proxy', 1)` in `server.js` plus `proxy_set_header X-Forwarded-Proto $scheme;` in Nginx.
- The public IP changes after stop/start unless you attach an Elastic IP.
- Public IPv4 addresses and instances can be billed. Terminate what you no longer need.
"# StockPilot-Inventory-Management" 
