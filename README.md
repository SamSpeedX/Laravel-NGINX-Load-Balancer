# Laravel-NGINX-Load-Balancer

Setup is actually simpler and more common than multi-machine clusters.

So you have:

```text
VPS
 ├── backend1 (Laravel app)
 └── backend2 (Laravel app)
```

Now the correct design is:

👉 NGINX load balances **HTTP requests**, not PHP-FPM

---

# ✅ Correct Load Balancer Setup (your case)

You should run **2 NGINX + PHP-FPM apps on different ports**

Example:

* backend1 → `127.0.0.1:8001`
* backend2 → `127.0.0.1:8002`

(or different sockets, but ports are easier)

---

# 1. backend1 NGINX config

```nginx id="b1cfg"
server {
    listen 8001;
    server_name _;

    root /srv/backend1/public;

    index index.php;

    location / {
        try_files $uri $uri/ /index.php?$query_string;
    }

    location ~ \.php$ {
        include fastcgi_params;
        fastcgi_pass unix:/var/run/php/php8.2-fpm.sock;
        fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
    }
}
```

---

# 2. backend2 NGINX config

```nginx id="b2cfg"
server {
    listen 8002;
    server_name _;

    root /srv/backend2/public;

    index index.php;

    location / {
        try_files $uri $uri/ /index.php?$query_string;
    }

    location ~ \.php$ {
        include fastcgi_params;
        fastcgi_pass unix:/var/run/php/php8.2-fpm.sock;
        fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
    }
}
```

---

# 3. Main Load Balancer (port 80)

Now this is your real production entry point:

```nginx id="lbmain"
upstream laravel_backend {
    least_conn;

    server 127.0.0.1:8001;
    server 127.0.0.1:8002;
}

server {
    listen 80;
    server_name example.com;

    location / {
        proxy_pass http://laravel_backend;

        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

---

# ⚠️ Important Laravel rule (very important)

Because requests go to **2 different app instances**, you MUST share state:

## 1. Sessions

```env id="sess"
SESSION_DRIVER=redis
```

## 2. Cache

```env id="cache"
CACHE_STORE=redis
```

## 3. Queue

```env id="queue"
QUEUE_CONNECTION=redis
```

If you don’t do this:

❌ user will login on backend1
❌ then next request goes to backend2
❌ session will be missing → logout bug

---

# ⚡ Optional improvement (recommended)

Add health check behavior:

```nginx id="health"
server 127.0.0.1:8001 max_fails=3 fail_timeout=10s;
server 127.0.0.1:8002 max_fails=3 fail_timeout=10s;
```

---

# 🚀 Final architecture (your VPS)

```text id="arch"
Client
  ↓
NGINX (Load Balancer :80)
  ↓
 ├── backend1 (:8001)
 └── backend2 (:8002)
  ↓
PHP-FPM
  ↓
Redis + DB
```

---
