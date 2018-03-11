# Configuration
So you have everything installed, which is great, but now you want to deploy everything. Currently in this wiki are supported Apache2 and nginx, but every web server that can **proxy traffic** is possible. If you want to add an web server - just ask or contribute by yourselves. This not only helps you, but many more to come.


## Nginx
The nginx config is pretty straight forward. The proxy pass is preinstalled and already enabled. An example configuration can be found here:
```nginx
upstream app_server {
  # change to you socket, it is the same? Did you use the installation tool? Then you are ready to go!
  server unix:/tmp/bellwether.sock fail_timeout=0;
}

server {
  # ONLY IF THIS IS YOUR ONLY DEFAULT! ELSE REMOVE default_server.(!)
  listen 80 default_server;
  client_max_body_size 4G;
  
  # This is optional, but encouraged. The domain or ip used only will be served. Leaving this out means serving every domain or ip. --> A wildcard.
  server_name example.com;

  keepalive_timeout 5;
  root /local/static/;

  # this is to serve static files, if your location differs change the alias and root accordingly.
  location /static {
    autoindex on;
    alias /local/static/;
  }

  location / {
    try_files $uri @proxy_to_app;
  }

  location @proxy_to_app {
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto $scheme;
    proxy_set_header Host $http_host;
    proxy_redirect off;
    proxy_pass app_server;
  }
}
```

If you are running the default installation configuration, described in the installation guide, you should be basically ready to go. Something you might consider is added SSH support using e.g. letsencrypt certificates and certbot.

To enable the config, place the file into `/etc/nginx/sites-enabled/<filename>` you need to replace `<filename>` with something you desire. I always like to choose the name of the application. In this case `hawthorne`

Then just run `nginx -t` to verify that the config is ok and if you do not get an error you are ready to go! Just `service nginx restart` then browse to your domain or ip and get started!

**Notice**: Are you using no wildcard and the default nginx page is still showing up? Try to remove `/etc/nginx/sites-enabled/default` and restart nginx (`service nginx restart`)

## Apache2
Let's be upfront: *I do not particularly like apache2*
This is just a personal opinion, I am not a daily heavy user, so I will gladly help you out, but it could be that I just cannot provide the support you are maybe used to at the nginx front.

Okay! So let's start - again configuring everything is pretty simple.

In `/etc/apache2/sites-available/<filename>.conf` copy the following (`<filename>` needs to be replaced, I suggest 'hawthorne'):

```apache2
<VirtualHost *:80>
    # Change this to the server name/ip you might use
    ServerName 185.113.141.105
    ProxyPreserveHost On

    ProxyPass /static/ !
    ProxyPass /panel/ unix:/tmp/hawthorne.sock
    DocumentRoot /local

    ErrorLog ${APACHE_LOG_DIR}/error.log
    CustomLog ${APACHE_LOG_DIR}/access.log combined
    
    <Directory "/local">
        Options FollowSymLinks
        AllowOverride All
        Require all granted
    </Directory>
</VirtualHost>
```
Sometimes there are problems with sockets. How do we solve them? Easy we do not use them. If you are using the installation tool and you are discovering a problem with unix sockets head into the `<dir>/gunicorn.conf.py` where `<dir>` is the installation dir of you and change `bind = "unix:/tmp/hawthorne.sock"` to `bind = "127.0.0.1:8000"`. Now in your apache2 configuration file you just created replace `ProxyPass /panel/ unix:/tmp/hawthorne.sock` with `ProxyPass /panel/ 127.0.0.1:8000`. After doing this execute `supervisorctl hawthorne` and `service apache2 restart`.