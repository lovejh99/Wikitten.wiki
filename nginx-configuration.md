server {
    listen      *:80;
    server_name ewiki.localhost;
    root        /path/to/your/Wikitten;
    index       index.php;
    resolver    8.8.8.8;

    error_log   /path/to/nginx_error.log;
    access_log  /path/to/nginx_access.log;

    location ~* ^/static/(css|js|img|fonts)/.+.(jpg|jpeg|gif|css|png|js|ico|html|xml|txt|swf|pdf|txt|bmp|eot|svg|ttf|woff|woff2)$ {
	    access_log        off;
	    expires           max;

    }   

    location / { 
	    rewrite ^(.*)$ /index.php last; 
#index index.php;
#autoindex on; 
    }   

    location ~ ^/assets/.*\.php$ {
        deny all;
    }

    location ~ \.php$ {
        include 	    fastcgi_params;
        fastcgi_param 	SCRIPT_FILENAME $document_root$fastcgi_script_name;
        fastcgi_pass 	127.0.0.1:9000;
        try_files 	    $uri =404;
    }

    location ~* /\. {
        deny all;
    }
}