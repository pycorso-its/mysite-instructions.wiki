Dalla propria home in una console bash su python anywhere dare i seguenti comandi:

## creiamo un virtual environment

```
mkvirtualenv --python=/usr/bin/python3.6 mysite
```

Dovreste vedere nella vostra console `(mysite)`. Per rientrare nel virtualenv dare il comando `workon mysite`.

## installiamoci dentro django

```
pip install django
```

## creiamo il nostro progetto django

```
mkdir mysite
cd mysite
django-admin startproject mysite
cd mysite
echo "STATIC_ROOT = os.path.join(BASE_DIR, 'static')" >> mysite/settings.py
```

## creiamo il database

```
python3 manage.py migrate
```

## collezioniamo i file statici

```
python3 manage.py collectstatic
```

## creiamo la configurazione web su python anywhere

**Ricordatevi di sostituire il mio username con il vostro vero username**

![manual configuration](https://raw.githubusercontent.com/pycorso-its/mysite-instructions/master/img/create-new-web-app-0.png)

![python 3.6](https://raw.githubusercontent.com/pycorso-its/mysite-instructions/master/img/create-new-web-app-1.png)

![code e venv](https://raw.githubusercontent.com/pycorso-its/mysite-instructions/master/img/code-venv.png)

![static](https://raw.githubusercontent.com/pycorso-its/mysite-instructions/master/img/static.png)

## mettiamo la nostra configurazione dell'applicazione web

**Ricordatevi di sostituire iltuousername con il vostro vero username**

In `/var/www/iltuousername_pythonanywhere_com_wsgi.py` togliere tutto e inserire il segutente codice:

```
import os
import sys

path = '/home/iltuousername/mysite/mysite'
if path not in sys.path:
    sys.path.append(path)
os.environ['DJANGO_SETTINGS_MODULE'] = 'mysite.settings'
from django.core.wsgi import get_wsgi_application
application = get_wsgi_application()
```

## Profit

Riavviate l'applicazione web, quando caricate l'url del tipo https://iltuousername.pythonanywhere.com dovreste vedere 

![static](https://raw.githubusercontent.com/pycorso-its/mysite-instructions/master/img/profit.png)