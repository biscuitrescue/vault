---
id: e36daf34-d954-4024-95c7-d5649ba85425
created: 2026-04-28T05:09:28
aliases:
  - "catching files HTTP/s"
---

# TOC
- [[#HTTP/S|HTTP/S]]
- [[#Nginx - PUT|Nginx -> PUT]]

# HTTP/S
- most common protocol allowed through firewall
- file enc in transit

# Nginx -> PUT
- apache -> php -> easy to exec anything ending in php

1. change owner to www-data
2. config file
```conf
server {
    listen 9001;
    
    location /SecretUploadDirectory/ {
        root    /var/www/uploads;
        dav_methods PUT;
    }
}
```

1. symlink config `/etc/nginx/sites-available/upload.conf` -> `/etc/nginx/sites-enabled/`
2. start nginx
3. verify err -> port 80
   1. `tail -2 /var/log/nginx/error.log` 
   2. `ss -lnpt | grep 80`
   3. `ps -ef | grep 2811`
4. remove default config `/etc/nginx/sites-enabled/default`
5. test to ensure directory listing is not enabled
   -> http://localhost/SecretUploadDirectory.
   - if we hit dir <u>c</u> index.html, it will list all files.
