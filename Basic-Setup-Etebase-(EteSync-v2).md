This guide details an initial setup of an Etebase server.
It is specifically written for Ubuntu/Debian, but you should be able to use it as a guide for different systems as well.
 Etebase is EteSync v2. For more information, read [the blog post announcing it](https://blog.etesync.com/etesync-2-0-ready-for-testers/).

This guide assumes that you have basic knowledge of domains in order to set up your own domain.

### Download Etebase server
First we install the [Python virtual environment](https://docs.python.org/3/tutorial/venv.html) package, clone the repo, set up the virtual environment and install the Python dependencies.
We use a virtual environment as this avoids having to install the dependencies system-wide.

```
$ apt-get install python3-virtualenv

$ cd ~  # To set up the server in your home dir
$ git clone https://github.com/etesync/server etebase
$ cd etebase
$ git checkout etebase

$ virtualenv -p python3 .venv  # If doesn't work, try: virtualenv3 .venv
$ source .venv/bin/activate

$ pip3 install -r requirements.txt
```

### Configure Application

Since the Etebase server is a Django application, we will refer to it as "the application" from now on.

To configure the application, you need a Django `.ini` file.
Luckily, the repo already contains a basic ini called `etebase-server.ini.example` which we can copy.

```
$ cp etebase-server.ini.example etebase-server.ini
```

Open the file, and set allowed hosts to `*`. (Note: this is just for testing purposes. **Set this to your domain name later**.)

It should now look like this:

```
[global]
secret_file = secret.txt
debug = false
;Advanced options, only uncomment if you know what you're doing:
;static_root = /path/to/static
;static_url = /static/
;language_code = en-us
;time_zone = UTC

[allowed_hosts]
allowed_host1 = *

[database]
engine = django.db.backends.sqlite3
name = db.sqlite3
```

### Test the application

After initializing the server, we can test it by running it for the first time.
We will do this by running the server at port `8000`.

```
$ ./manage.py migrate
$ ./manage.py runserver 0.0.0.0:8000
```

On the machine, you can now surf to `localhost:8000` and it should show a page saying "It works!"
If you're on a different machine than the one running the server, surf to its local IP address followed by the port number, e.g. `192.168.x.x:8000`.

If this works, congratulations!
You now have a functioning Django application.
This is not yet a production setup however.

**Using this server in production is not recommended, so please continue to [this page](https://github.com/etesync/server/wiki/Production-setup-using-Daphne-and-Nginx) to set up a proper deployment.**