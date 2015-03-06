cat /usr/local/directadmin/data/users/rivnefish/httpd.conf
...
WSGIPythonPath /usr/home/rivnefish/domains/api.rivnefish.com/rivnefish-env/lib/python2.7/site-packages

<VirtualHost api.rivnefish.com:80>
    ServerAdmin webmaster@localhost
    ServerName api.rivnefish.com
    WSGIScriptAlias / /usr/home/rivnefish/domains/api.rivnefish.com/rivnefish/RivneFish/wsgi.py
    CustomLog /var/log/httpd/domains/api.rivnefish.com.log homedir
    ErrorLog /var/log/httpd/domains/api.rivnefish.com.error.log
    WSGIPassAuthorization On
</VirtualHost>
...