## Whick backend technologies does _Scheduler_ use ?
* [Nginx](https://github.com/NaskoVasilev/Scheduler/wiki/Set-up-Schedular-server#nginx)
* [Gunicorn](https://github.com/NaskoVasilev/Scheduler/wiki/Set-up-Schedular-server#gunicorn)
* [Django](https://www.djangoproject.com/)
* [PostgreSQL](https://www.postgresql.org/)

## Nginx 
The web server that we at Scheduler team trust is Nginx. Let's dig in the configuration.

> `/etc/nginx/site-enabled`

```
server {
    listen 443 ssl;
    listen [::]:443 ssl;

    include snippets/self-signed.conf;
    include snippets/ssl-params.conf;

    server_name schedular.com;

    location = /favicon.ico { access_log off; log_not_found off; }
    location /static/ {
        root /home/scheduler/scheduler;
    }

    location / {
        include proxy_params;
        proxy_pass http://unix:/run/gunicorn.sock;
    }
}
```

This is the server block that listens on port 443 (HTTPS). The most important settings from this configuration block:
1. Self-Signed SSL protocol - the keys and additional parameters are located in the snippets directory and later included. in the configuration
2. Server Name - used to determine which server block to use. In this case for the traffic to _schedular.com_ the above configuration is used
3. `location = /favicon.ico` - this location is responsible for all URI that end with **favicon.ico**
4. `location /static/` - servers the static content of the website
5. `location /` - Proxy Passes all other content to gunicorn socket

The following server block listens on port 80 (HTTP) for traffic to _schedular.com_ and redirects it to HTTPS port 443.
```
server {
    listen 80;
    listen [::]:80;

    server_name schedular.com;

    return 301 https://$server_name$request_uri;
}
```

## Gunicorn
