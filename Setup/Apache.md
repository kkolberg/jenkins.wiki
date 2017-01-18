## Install Apache

1. Run the below in terminal:

    ```sh
    sudo yum install -y httpd mod_ssl mod24_ssl
    ```

    There might be package conflicts. If there is, uninstall the packages causing problems and rerun the above command.

2. Config httpd:

    ```sh
    sudo vi /etc/httpd/conf.d/ssl.conf
    ```

    Add the following to the 443 virtual host section

    ```
    ProxyPass /jenkins http://localhost:8080/jenkins nocanon
    ProxyPassReverse /jenkins http://localhost:8080/jenkins
    ProxyRequests Off
    ProxyPreserveHost On
    AllowEncodedSlashes NoDecode

    <Proxy http://localhost:8080/jenkins*>
      Order deny,allow
      Allow from all
    </Proxy>

    ProxyPass /sonar http://localhost:9000/sonar nocanon
    ProxyPassReverse /sonar http://localhost:9000/sonar

    <Proxy http://localhost:9000/sonar*>
      Order deny,allow
      Allow from all
    </Proxy>
    ```

3. Setup http redirect to https:

    ```sh
    sudo mkdir /etc/httpd/sites-available
    sudo vi /etc/httpd/sites-available/000-default.conf
    ```

    Add the following:

    ```
    <VirtualHost *:80>
      RewriteEngine On
      RewriteCond %{HTTPS} off
      RewriteRule (.*) https://%{HTTP_HOST}%{REQUEST_URI}
    </VirtualHost>
    ```

4. Restart httpd:

    ```sh
    sudo service httpd restart
    sudo chkconfig httpd on
    ```