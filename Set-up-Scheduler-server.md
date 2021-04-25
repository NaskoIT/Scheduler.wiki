## Whick backend technologies does _Scheduler_ use ?
* [Nginx](https://github.com/NaskoVasilev/Scheduler/wiki/Set-up-Schedular-server#nginx)
* [Gunicorn](https://github.com/NaskoVasilev/Scheduler/wiki/Set-up-Schedular-server#gunicorn)
* [PostgreSQL](https://github.com/NaskoVasilev/Scheduler/wiki/Set-up-Schedular-server#postgresql)
* [Django](https://github.com/NaskoVasilev/Scheduler/wiki/Set-up-Schedular-server#django)


## Nginx 
The web server that we at Scheduler team trust is [Nginx](https://www.nginx.com/). Let's dig in the configuration.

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
For Web Server Gateway Interface (WSGI) we choose [Gunicorn](https://gunicorn.org/), becasue of it is ease of use with the Django framework. Here the idea of WSGI is to achieve stable communication between the web server (Nginx) and the web framework (Django). In simple words we use Gunicron to boost the performance of the whole process.

```
[Unit]
Description=gunicorn daemon
Requires=gunicorn.socket
After=network.target

[Service]
User=schedular
Group=www-data
WorkingDirectory=/home/schedular/schedular
ExecStart=/home/schedular/schedular/schedular/bin/gunicorn \
          --access-logfile - \
          --workers 2 \
          --bind unix:/run/gunicorn.sock \
          schedular.wsgi:application

[Install]
WantedBy=multi-user.target
```
The above systemd service calls Gunicorn on each request coming from the socket.<br></br>
Systemd socket definition:
```
[Unit]
Description=gunicorn socket

[Socket]
ListenStream=/run/gunicorn.sock

[Install]
WantedBy=sockets.target
```

## PostgreSQL
For database we will use [PostgreSQL 11](https://www.postgresql.org/docs/11/index.html), it is well-known that PostgreSQL is one of the best relational databases for handling concurrency transactions with ease. Here we will show major configuration for PG:
```
CREATE DATABASE schedular;
CREATE USER schedular WITH PASSWORD '*********';


ALTER ROLE schedular SET client_encoding TO 'utf8';
ALTER ROLE schedular SET default_transaction_isolation TO 'read committed';

GRANT ALL PRIVILEGES ON DATABASE schedular TO schedular;
```
The most important configuration  is the transaction isolation which is `read committed` (default state). In simple words this configuration isolates the data before the BEGIN clause from that in current transactions.

## Django
The last component of the Scheular backend stack is the web framework [Django](https://www.djangoproject.com/). It provides high speed, good level of security and ability to scale up easy. Let's see the most important parts of our configuration.<br></br>
In `settings.py`
```
ALLOWED_HOSTS = ['schedular.com', 'localhost', '127.0.0.1']
...
DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.postgresql_psycopg2',
        'NAME': 'schedular',
        'USER': 'schedular',
        'PASSWORD': '************',
        'HOST': 'localhost',
        'PORT': '5432',
    }
}
```
The configuration above describes CORS and settings to connect to the database.