```nginx
server {
       listen   80;
       server_name tsfw.darthvader.ch;

       access_log /var/log/nginx/tsfw/access.log;
       error_log /var/log/nginx/tsfw/error.log;
       root /var/vhosts/tsfw.darthvader.ch/httpdocs;

       location / {
           index  index.php;

           if (-f $request_filename) {
               break;
           }

           rewrite ^(.*) /tsfw_src/framework.php last;
       }

       ## Images and static content is treated different
       location ~* ^.+.(jpg|jpeg|gif|css|png|js|ico|xml)$ {
           access_log        off;
           expires           360d;
       }

       location ~ /\.ht {
           deny  all;
       }

       location ~ /(libraries|setup/frames|setup/libs) {
           deny all;
           return 404;
       }

       location ~ \.php$ {
           include /etc/nginx/fastcgi_params;
           fastcgi_pass 127.0.0.1:9000;
           fastcgi_index index.php;
           fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
       }
}
```