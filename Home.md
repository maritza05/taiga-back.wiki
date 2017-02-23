Welcome to the taiga-back wiki!

### These were the steps used to deploy this version of taiga-back in the server, the instructions assume that is running an older version of taiga-back:

* Enter has postgres user:

`sudo -u postgres psql`

* Delete the taiga database:

`drop database taiga;`
* Recreate the database:

`sudo -u postgres createdb taiga -O taiga`
* Reload postgres:

`sudo service postgresql reload`
* Send project to the server: 

`scp taiga-back user@ip:/home/taiga`
* If the version uses different versions of packages, (you can check this in the file requirements.txt) then the following steps are recommended:

* `rmvirtualenv taiga`

The previous command will remove the virtual environment and the next will create a new one.
* `mkvirtualenv -p /usr/bin/python3.5 taiga`

* cd into the taiga-back folder and use the command `pip install requirements.txt`

* Now edit the local.py file in setting/local.py, the following is an example of the settings that you can tweak:

`from .common import *`

`MEDIA_URL = "/media/"`

`STATIC_URL = "/static/"`

`# This should change if you want generate urls in emails`

`# for external dns.`

`SITES["front"]["domain"] = "localhost:8000"`

`DEBUG = True`

`PUBLIC_REGISTER_ENABLED = True`

`DEFAULT_FROM_EMAIL = "no-reply@example.com"`

`SERVER_EMAIL = DEFAULT_FROM_EMAIL`

`#EMAIL_BACKEND = "django.core.mail.backends.smtp.EmailBackend"`

`#EMAIL_USE_TLS = False`

`#EMAIL_HOST = "localhost"`

`#EMAIL_HOST_USER = ""`

`#EMAIL_HOST_PASSWORD = ""`

`#EMAIL_PORT = 25`

* Create an initial user (Optional) This will create the user admin with password 123123

`python manage.py migrate --noinput`

`python manage.py loaddata initial_user`

`python manage.py loaddata initial_project_templates`

`python manage.py loaddata initial_role`

`python manage.py compilemessages`
`python manage.py collectstatic --noinput`

* Make sure to restart circus, it's used to monitor and control processes and sockets.

`sudo service circus restart`
