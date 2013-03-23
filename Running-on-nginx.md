The following configuration file is a sample for running the tsFramework on a nginx server. My .htaccess is based on boilerplate's one. So I found a more or less equvivalent to that on [[ChrisMcKee's github account|https://github.com/ChrisMcKee/html5-boilerplate-server-configs/blob/master/nginx/sites-available/default.conf]]. I combined it with the things tsFramework needs and that's the result of it:

```nginx
server {
       listen   80;
       server_name example.com;

       access_log /var/log/nginx/tsfw/access.log;
       error_log /var/log/nginx/tsfw/error.log;
       root /var/vhosts/example.com/httpdocs;

        gzip             on;
        gzip_min_length  1000;
        gzip_proxied     expired no-cache no-store private auth;
        gzip_types       text/plain application/xml text/html text/css application/javascript application/json;
        gzip_comp_level  5;

       location / {
           index  index.php;

           if (-f $request_filename) {
               break;
           }

           rewrite ^(.*) /tsfw_src/framework.php last;
       }

       location ~ \.php$ {
           include /etc/nginx/fastcgi_params;
           fastcgi_pass 127.0.0.1:9000;
           fastcgi_index index.php;
           fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
       }

        #Specify a charset
        charset utf-8;

        # cache.appcache, your document html and data
        location ~* \.(?:manifest|appcache|html|xml|json)$ {
                expires -1;
                access_log /var/log/nginx/tsfw/static.log;
        }

        # Feed
        location ~* \.(?:rss|atom)$ {
                expires 1h;
                add_header Cache-Control "public";
        }

        # Favicon
        location ~* \.ico$ {
                expires 1w;
                access_log off;
                add_header Cache-Control "public";
        }

        # Media: images, video, audio, HTC, WebFonts
        location ~* \.(?:jpg|jpeg|gif|png|ico|gz|svg|svgz|ttf|otf|woff|eot|mp4|ogg|ogv|webm)$ {
                expires 1M;
                access_log off;
                add_header Cache-Control "public";
        }

        # CSS and Javascript
        location ~* \.(?:css|js)$ {
                expires 1y;
                access_log off;
                add_header Cache-Control "public";
        }

        # opt-in to the future
        add_header "X-UA-Compatible" "IE=Edge,chrome=1";

        # Cross domain AJAX requests
        # add_header "Access-Control-Allow-Origin" "*";

        # Cross domain webfont access
        location ~* \.(ttf|ttc|otf|eot|woff|font.css)$ {
                add_header "Access-Control-Allow-Origin" "*";
        }

        # Prevent mobile network providers from modifying your site
        # add_header "Cache-Control" "no-transform";

        # Prevent clients from accessing hidden files (starting with a dot)
        location ~* (^|/)\. {
                return 403;
        }

        # Prevent clients from accessing to backup/config/source files
        location ~* (\.(bak|config|sql|fla|psd|ini|log|sh|inc|swp|dist)|~)$ {
                return 403;
        }
}
```

You can also include the nginx config file provided by the tsFramework into your server config like this:

```nginx
server {
        # general server information here

        # handle php files here (with pool or whatever)

        include /path/to/tsFramework/.nginx;
}
```