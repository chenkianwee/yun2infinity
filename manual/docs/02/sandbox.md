3. change the yun2inf/shellscript/setup_yun2inf.sh file. Go to the "# CONFIGURE THE REVERSE PROXY OF NGINX" and change the **server name** to your domain name
    ```
    server {
    server_name  .your_domain_name.com;
    listen       80;
    access_log  /var/log/nginx/host.access.log;
    error_log  /var/log/nginx/host.access.log;
    }

    ```
    
8. change the yun2inf/shellscript/setup_yun2inf.sh file. Go to the "# CONFIGURE THE REVERSE PROXY OF NGINX" and change the **proxy_redirect** from "http://localhost" to your domain name. Based on this post https://github.com/FraunhoferIOSB/FROST-Server/issues/235
    ```
    location /frost/ {
	proxy_pass		    http://$CONTAINERNAME2:8080/FROST-Server/;
	proxy_redirect      http://$CONTAINERNAME2:8080 http://localhost;
    proxy_read_timeout  240;

    proxy_set_header   Host \$host;
    }
    ```
9. change the yun2inf/grafana/defaults.ini **domain** to your domain name
    ```
    [server]
    # Protocol (http, https, h2, socket)
    protocol = http

    # The ip address to bind to, empty will bind to all interfaces
    http_addr =

    # The http port to use
    http_port = 3000

    # The public facing domain name used to access grafana from a browser
    domain = your_domain_name.com

    # Redirect to correct domain if host header does not match domain
    # Prevents DNS rebinding attacks
    enforce_domain = false
    ```
10. change the yun2inf/django/yun2inf_project/yun2inf_project/settings.py and input your domain into the allowed host variable and turn off debg.
    ```
    DEBUG = False
    ALLOWED_HOSTS = [".your_domain_name.com"]
    ```

11. On your server install docker and build the new image. After you have build the new docker image for yun2inf. Make the appropriate changes in the 'setup_yun2inf.sh'.
    ```
    echo '------------------------------------------------------'
    echo 'Trying to start django container now ...'
    echo '------------------------------------------------------'
    docker run -d --name "$CONTAINERNAME4"\
        -h "$CONTAINERNAME4"\
    	--network "yun2inf"\
        -p $YPORT:8000\
        -v "y2i:/yun2inf_project/www/static/"\
        chenkianwee/yun2inf:0.0.1 !!! change this image name to the new image you have build !!! 
    ``` 
12. cd to the shellscript directory
    ```
    cd shellscript
    ```
13. execute the setup_yun2inf.sh and follow the instructions from the prompt.
    ```
    sudo sh setup_yun2inf.sh
    ```