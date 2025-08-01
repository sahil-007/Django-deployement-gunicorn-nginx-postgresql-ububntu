# 🚀 Deploy Django with PostgreSQL, Gunicorn, and Nginx on Ubuntu

This guide walks you through deploying a production-ready Django application using PostgreSQL, Gunicorn, and Nginx on an Ubuntu server.

---

## 🧰 Prerequisites

- Ubuntu Server (tested on 20.04+)
- SSH access to the server
- Python 3 installed
- `sudo` privileges
- Optional: Domain name (e.g., https://talrop.sahil07.shop)

---

## 🛠️ Step 1: Update System and Install Dependencies

```bash
sudo apt update && sudo apt upgrade -y
sudo apt install python3-pip python3-venv python3-dev libpq-dev postgresql postgresql-contrib nginx curl ufw -y
```

Allow firewall access:

```bash
sudo ufw allow OpenSSH
sudo ufw allow 'Nginx Full'
sudo ufw enable
```

---

## 🗄️ Step 2: Create PostgreSQL Database and User

```bash
sudo -u postgres psql
```

Inside the PostgreSQL shell:

```sql
CREATE DATABASE django_project_db;
CREATE USER django_admin_user WITH PASSWORD 'your_strong_password';

ALTER ROLE django_admin_user SET client_encoding TO 'utf8';
ALTER ROLE django_admin_user SET default_transaction_isolation TO 'read committed';
ALTER ROLE django_admin_user SET timezone TO 'UTC';

GRANT ALL PRIVILEGES ON DATABASE django_project_db TO django_admin_user;

\c django_project_db
GRANT ALL PRIVILEGES ON SCHEMA public TO django_admin_user;
\q
```

---

## 🧱 Step 3: Set Up Django Project

```bash
mkdir ~/django_project && cd ~/django_project
python3 -m venv venv
source venv/bin/activate
pip install django gunicorn psycopg2-binary
django-admin startproject django_project .
```

Edit Django settings:

```bash
cd django_project
vi settings.py
```

Update:

```python
import os  # At the top of the file

ALLOWED_HOSTS = ['your-ip', 'your-domain']

DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.postgresql',
        'NAME': 'django_project_db',
        'USER': 'django_admin_user',
        'PASSWORD': 'your_strong_password',
        'HOST': 'localhost',
        'PORT': '',
    }
}

STATIC_ROOT = os.path.join(BASE_DIR, 'static/')
DEBUG = False
```

---

## 📦 Step 4: Migrate Database and Collect Static Files

Run from project root (where `manage.py` is):

```bash
python manage.py makemigrations
python manage.py migrate
python manage.py createsuperuser
python manage.py collectstatic
```

(Optional) Test Gunicorn manually:

```bash
gunicorn --bind 0.0.0.0:8000 django_project.wsgi
```

Visit: `http://your-server-ip:8000`

Stop it with `Ctrl+C`.

---

## 🔧 Step 5: Configure Gunicorn as a Systemd Service

```bash
sudo vi /etc/systemd/system/gunicorn.service
```

Paste:

```ini
[Unit]
Description=gunicorn daemon
After=network.target

[Service]
User=ubuntu
Group=www-data
WorkingDirectory=/home/ubuntu/django_project
ExecStart=/home/ubuntu/django_project/venv/bin/gunicorn \
          --access-logfile - \
          --workers 3 \
          --bind unix:/home/ubuntu/django_project/gunicorn.sock \
          django_project.wsgi:application

[Install]
WantedBy=multi-user.target
```

Then run:

```bash
sudo systemctl start gunicorn
sudo systemctl enable gunicorn
sudo systemctl status gunicorn
```

---

## 🌐 Step 6: Configure Nginx

```bash
sudo vi /etc/nginx/sites-available/django_project
```

Paste:

```nginx
server {
    listen 80;
    server_name your-server-ip;  # Or your domain

    location = /favicon.ico { access_log off; log_not_found off; }
    location /static/ {
        root /home/ubuntu/django_project;
    }

    location / {
        include proxy_params;
        proxy_pass http://unix:/home/ubuntu/django_project/gunicorn.sock;
    }
}
```

Enable site and restart Nginx:

```bash
sudo ln -s /etc/nginx/sites-available/django_project /etc/nginx/sites-enabled/
sudo nginx -t
sudo systemctl restart nginx
```

---

## 🔐 Step 7: Fix Permissions

```bash
sudo chown ubuntu:www-data /home/ubuntu/django_project/gunicorn.sock
sudo chmod 660 /home/ubuntu/django_project/gunicorn.sock
sudo chmod o+x /home/ubuntu
```

Restart:

```bash
sudo systemctl restart gunicorn
sudo systemctl restart nginx
```

Visit your app:  
**http://your-server-ip**

---

## 🔒 Step 8: Secure with SSL (Let’s Encrypt)

Install Certbot:

```bash
sudo apt install certbot python3-certbot-nginx -y
```

Update your Nginx `server_name`:

```nginx
server_name yourdomain.com;
```

Update `ALLOWED_HOSTS` in `settings.py`:

```python
ALLOWED_HOSTS = ['your-server-ip', 'yourdomain.com']
```

Run Certbot:

```bash
sudo certbot --nginx -d yourdomain.com
sudo systemctl restart gunicorn
sudo systemctl restart nginx
sudo systemctl enable certbot.timer
```

Access your site via:  
**https://yourdomain.com**

---

## 🛠️ Troubleshooting

- **502 Bad Gateway:**
  - Check Gunicorn: `sudo systemctl status gunicorn`
  - Verify socket path and permissions.

- **Static Files Not Loading:**
  - Run `python manage.py collectstatic`
  - Check Nginx `/static/` block.

- **Socket Permission Denied:**
  - Run permission commands in Step 7.
  - Ensure Gunicorn is recreating the socket.

---

## 📌 Notes

- Replace placeholders like `yourdomain.com`, `your_strong_password`, and `your-server-ip`.
- Always keep `DEBUG = False` in production.
- Use `.env` files or `django-environ` for secure config handling.

---

## 🙌 Author

Prepared by [Sahil TK](https://github.com/sahil-007)
