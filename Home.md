<html>
<body>
<!--StartFragment--><html><head></head><body><p>Here's your <strong>complete step-by-step deployment guide</strong> to host a <strong>Next.js app</strong> at <code inline="">https://gbchathub.gongobongo.org</code> on an <strong>Amazon EC2 instance</strong>, using <strong>NGINX</strong>, <strong>PM2</strong>, and <strong>Let's Encrypt SSL</strong> with <strong>auto-renewal</strong>.</p>
<hr>

## ✅ 1. Launch an EC2 Instance

### ✅ Recommended Config:

* **AMI**: Ubuntu 22.04 LTS
* **Instance Type**: `t3.micro` (free tier eligible)
* **Storage**: 8 GB or more
* **Security Group Rules**:

  | Type  | Protocol | Port | Source       |
  | ----- | -------- | ---- | ------------ |
  | SSH   | TCP      | 22   | Your IP only |
  | HTTP  | TCP      | 80   | 0.0.0.0/0    |
  | HTTPS | TCP      | 443  | 0.0.0.0/0    |

---

## ✅ 2. Connect to EC2 via SSH

```bash
ssh -i your-key.pem ubuntu@<your-ec2-ip>
```

---

## ✅ 3. Install Required Packages

```bash
sudo apt update && sudo apt upgrade -y
sudo apt install -y nginx nodejs npm curl git
```

Install PM2 globally:

```bash
sudo npm install -g pm2
```

(Optional: Use Node.js LTS)

```bash
curl -fsSL https://deb.nodesource.com/setup_18.x | sudo -E bash -
sudo apt install -y nodejs
```

---

## ✅ 4. Clone & Set Up Your Next.js App

```bash
git clone https://github.com/yourusername/your-nextjs-app.git
cd your-nextjs-app
```

Add your `.env.production` file here securely:

```bash
nano .env.production
```

Then:

```bash
npm install
npm run build
pm2 start npm --name "nextjs-app" -- start
```

Enable PM2 on reboot:

```bash
pm2 startup
sudo env PATH=$PATH:/usr/bin pm2 startup systemd -u ubuntu --hp /home/ubuntu
pm2 save
```

---

## ✅ 5. Set Up NGINX as a Reverse Proxy

```bash
sudo nano /etc/nginx/sites-available/gbchathub
```

Paste this:

```nginx
server {
    listen 80;
    server_name gbchathub.gongobongo.org;

    location / {
        proxy_pass http://localhost:3000;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_cache_bypass $http_upgrade;
    }
}
```

Then:

```bash
sudo ln -s /etc/nginx/sites-available/gbchathub /etc/nginx/sites-enabled/
sudo nginx -t
sudo systemctl restart nginx
```

---

## ✅ 6. Point Subdomain to EC2 (DNS)

Go to your DNS provider (where you manage `gongobongo.org`) and add:

| Type | Name      | Value (your EC2 IP) | TTL |
| ---- | --------- | ------------------- | --- |
| A    | gbchathub | `EC2_PUBLIC_IP`     | 600 |

Wait \~5 mins, test with:

```bash
ping gbchathub.gongobongo.org
```

---

## ✅ 7. Install SSL with Certbot (HTTPS)

```bash
sudo apt install certbot python3-certbot-nginx -y
sudo certbot --nginx -d gbchathub.gongobongo.org
```

Follow the prompts and choose option to redirect all traffic to HTTPS.

---

## ✅ 8. Auto-Renewal Check (Already Set)

Certbot sets a cron job automatically. You can verify:

```bash
sudo systemctl list-timers | grep certbot
```

You can also test it manually:

```bash
sudo certbot renew --dry-run
```

---

## ✅ 9. Done! Access Your App:

👉 [https://gbchathub.gongobongo.org/](https://gbchathub.gongobongo.org)

---

## 🛡️ Final Notes

* No need to expose port `3000` in Security Group
* You can manage the app with:

  ```bash
  pm2 list
  pm2 restart nextjs-app
  pm2 logs
  ```

---

Let me know if you'd like:

* A one-click shell script to automate this entire process
* A GitHub Actions CI/CD pipeline to auto-deploy on push