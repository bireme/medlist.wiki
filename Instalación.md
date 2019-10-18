Los pasos abajo para la instalación del MEDLIST fueron probados bajo servidor Linux con Ubuntu 18.04 LTS.

### 1. Instalación de los paquetes necesarios como root del servidor (python3.6 y apache2)
```
# apt install apache2 libapache2-mod-wsgi-py3
# apt install build-essential python3-dev python3-venv libmysqlclient-dev

```
### 2. Creación del ambiente de ejecución del sistema (usuario normal del sistema)

a. Crear estructura de directorio para el sistema (ej.  /home/medlist/)
```
user@server:/home$ mkdir medlist
```
b. Hacer clone del repositorio de codigos MEDLIST del servicio GitHub:
```
user@server:/home/medlist$ git clone https://github.com/bireme/medlist.git  git
```
c. Instalación de los paquetes necesarios del MEDLIST bajo virtualenv
```
user@server:/home/medlist$ python3 -m venv env
user@server:/home/medlist$ source env/bin/activate
user@server:/home/medlist$ pip install --upgrade pip setuptools
user@server:/home/medlist$ pip install -r git/requirements.txt
user@server:/home/medlist$ pip install mysqlclient
```
e. Creación de enlaces simbólicos
```
user@server:/home/medlist$ ln -s git/app app
user@server:/home/medlist$ cd git/app
user@server:/home/medlist/git/app$ cd static
user@server:/home/medlist/git/app/static$ ln -s /home/medlist/env/lib/python3.6/site-packages/bootstrap_admin/static/bootstrap_admin bootstrap_admin

user@server:/home/medlist/git/app/static$ cd ..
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
    ServerName medlistapp.bvsalud.org

    Alias /robots.txt /home/medlist/app/static/robots.txt
    Alias /favicon.ico /home/medlist/app/static/favicon.ico
    Alias /static/ /home/medlist/app/static/
    Alias /media/ /home/medlist/app/media/

   <Directory /home/medlist/medlistapp/app/static>
        AllowOverride All
        Options Indexes FollowSymLinks MultiViews
        Require all granted
    </Directory>

    WSGIApplicationGroup %{GLOBAL}
    WSGIPassAuthorization On
    WSGIDaemonProcess medlist user=www-data group=www-data processes=1 threads=10 python-home=/home/medlist/env python-path=/home/medlist/app
    WSGIScriptAlias / /home/medlist/application.wsgi

    <Directory /home/apps/medlist/>
        WSGIProcessGroup medlist
        Require all granted
        AllowOverride All
    </Directory>
</VirtualHost>
```
### 5. Configuración del MEDLIST

La configuración del MEDLIST (base de datos, etc) están ubicados en el archivo **settings_local.py**

a. Crear archivo de configuración del sistema
```    
user@server:/home/medlist$ cd git/app/medlist/
user@server:/home/medlist/git/app/medlist$ cp settings_local.py.SAMPLE settings_local.py
```
b. Configurar datos de acceso para la base de datos MySQL y otros ajustes necesarios.
