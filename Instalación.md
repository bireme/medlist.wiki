Los pasos abajo para la instalación del MEDLIST fueron probados bajo servidor Linux con Ubuntu 18.04 LTS.

### 1. Instalación de los paquetes necesarios como root del servidor (python2.7 y apache2)
```
# apt-get install build-essential python3-dev libmysqlclient-dev
# apt-get install python3-virtualenv
```
### 2. Creación del ambiente de ejecución del sistema (usuario normal del sistema)

a. Crear estructura de directorio para el sistema (ej.  /home/medlist/)
```
user@server:/home$ mkdir medlist
```
b. Hacer clone del repositorio de codigos MEDLIST del servicio GitHub:
```
user@server:/home/fi-admin$ git clone https://github.com/bireme/medlist.git  git
```
c. Instalación de los paquetes necesarios del MEDLIST bajo virtualenv
```
user@server:/home/medlist$ virtualenv env
user@server:/home/medlist$ source env/bin/activate
user@server:/home/medlist$ pip install --upgrade pip setuptools
user@server:/home/medlist$ pip install -r git/requirements.txt
user@server:/home/medlistn$ pip install mysqlclient
```
e. Creación de enlaces simbólicos
```
user@server:/home/medlist$ ln -s git/app app
user@server:/home/medlist$ cd git/app
user@server:/home/medlist/git/app$ cd static
user@server:/home/medlist/git/app/static$ ln -s /home/medlist/env/lib/python3.6/site-packages/bootstrap_admin/static/bootstrap_admin bootstrap_admin

user@server:/home/medlist/git/app$ mkdir admin
user@server:/home/medlist/git/app$ cd admin

user@server:/home/medlist/git/app/static$ ln -s /home/medlist/env/lib/python3.6/site-packages/bootstrap_admin/static/admin/css/ css

user@server:/home/medlist/git/app/static$ ln -s /home/medlist/env/lib/python3.6/site-packages/django/contrib/admin/static/admin/fonts/ fonts
user@server:/home/medlist/git/app/static$ ln -s /home/medlist/env/lib/python3.6/site-packages/django/contrib/admin/static/admin/img/ img
user@server:/home/medlist/git/app/static$ ln -s /home/medlist/env/lib/python3.6/site-packages/django/contrib/admin/static/admin/js/ js

```

### 3. Archivo de configuración WSGI

a. Crear arquivo application.wsgi bajo el directorio inicial (ej. /home/medlist/) con la configuración abajo:
```
import os, sys
from django.core.wsgi import get_wsgi_application

os.environ.setdefault('DJANGO_SETTINGS_MODULE', 'medlist.settings')

application = get_wsgi_application()

```

### 4. Configuración del VirtualHost APACHE2
```
<VirtualHost *:80>
    ServerName fi-admin.bvsalud.org

    Alias /robots.txt /home/fi-admin/bireme/static/robots.txt
    Alias /favicon.ico /home/fi-admin/bireme/static/favicon.ico
    Alias /static/ /home/fi-admin/bireme/static/
    Alias /media/ /home/fi-admin/bireme/media/

   <Directory /home/fi-admin/bireme/static>
        AllowOverride All
        Options Indexes FollowSymLinks MultiViews
        Require all granted
    </Directory>

    WSGIApplicationGroup %{GLOBAL}
    WSGIPassAuthorization On
    WSGIDaemonProcess fi-admin user=www-data group=www-data processes=10 threads=50 python-path=/home/fi-admin/env/lib/python2.7/site-packages
    WSGIScriptAlias / /home/fi-admin/application.wsgi

    <Directory /home/fi-admin/>
        WSGIProcessGroup fi-admin
        Require all granted
        AllowOverride All
    </Directory>
</VirtualHost>
```
### 5. Configuración del FI-ADMIN

La configuración del FI-ADMIN (base de datos, etc) están ubicados en el archivo **settings_local.py**

a. Crear archivo de configuración del sistema
```    
user@server:/home/fi-admin$ cd git/bireme/fi-admin/
user@server:/home/fi-admin/git/bireme/fi-admin$ cp settings_local.py-SAMPLE settings_local.py
```
b. Configurar datos de acceso para la base de datos MySQL y otros ajustes necesarios.
