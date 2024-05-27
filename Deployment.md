> NOTE: This will provide instructions for deployment only. If you want to know how to set-up the project for development purposes, please refer to the [README file](https://github.com/seanballais/botos/blob/master/README.md).

At the moment, only deployment to Linux machines is supported. Installation may differ from distro to distro. You may run Botos on Windows and macOS, but there may be additional steps needed that are not provided here.

# Prerequisites
Botos depends on PostgreSQL 16, Python 3.12, and Pipenv. Additionally, Nginx (or Apache 2, if you prefer, but we'll use Nginx) is required as well. As such, installing those is required. Gunicorn is needed too, but installing the project dependencies (via `pipenv install`) will also install it. So, no need to download and install Gunicorn on your own (And you shouldn't! Problems may arise if you have a system-wide installation of Gunicorn while having a copy of it installed in the virtual environment you're using for Botos.). It is possible for Botos to run using a different version of PostgreSQL and Python 3, but results may vary and success is not guaranteed.

When installing Python 3.12, it is recommended that you use `pyenv`, so that we can use the specified version, and not cause any problems resulting from installing Python via the system package manager if the Python version provided in the package manager is not version 3.12. PostgreSQL 16 must also be set up, and a database and user must also be created for use by Botos.

# Installation
First, download a copy of Botos. You may download a zipped version from the [releases page](https://github.com/seanballais/botos/releases), or clone the repository. If you downloaded a zipped version of the system, unzip it to a directory of your choice.

Once you have a copy of Botos, open a terminal instance. Then, perform the following:

    $ cd /path/to/Botos/copy/
    $ pipenv shell
    $ pipenv install

The last two commands above will create and activate a virtual environment for Botos (which allows us to install Python packages without messing with the system-wide Python packages), and install all of its dependencies. To learn more about virtual environments, you may read [this article](https://realpython.com/python-virtual-environments-a-primer/).

The next step is to set-up the environment variables that Botos requires. The following environment variables must exist:

 * `BOTOS_DEBUG` - must have a value of `0`, since we're deploying Botos. Setting it to `0` disables debugging mode. This should only be set to `1` during development.
 * `BOTOS_DATABASE_HOST` - the PostgreSQL server host (e.g. `localhost`)
 * `BOTOS_DATABASE_PORT` - the port of the PostgreSQL server (e.g. `5432`)
 * `BOTOS_DATABASE_NAME` - the name of the database that Botos will use
 * `BOTOS_DATABASE_USERNAME` - the username of the user to be used for the Botos database
 * `BOTOS_DATABASE_PASSWORD` - the password of the user to be used for the Botos database
 * `BOTOS_TEST_DATABASE_NAME` - the name of the test database for Botos Tye vaoeue here can be 
 * `BOTOS_SECRET_KEY` - a random string that is used as a secret key by Botos for security purposes
 * `BOTOS_ALLOWED_HOSTS` - a comma-separated string of host names that can interact with Botos (e.g. `localhost`, `www.example.com`). You should set the value of this to a comma-separated string of `localhost`, `127.0.0.1`, the domain name of the server if available, and the public IP address of the server (you can use the local IP address of the server if you're just serving in a LAN). For example, the value of this environment variable may be `localhost, 127.0.0.1, <domain name if available>, <server IP address>`. Learn more about allowed hosts [here](https://docs.djangoproject.com/en/2.2/ref/settings/#allowed-hosts).
 * `BOTOS_STATIC_ROOT` - set the value of this to `/path/to/Botos/copy/botos/static/`
 * `BOTOS_MEDIA_ROOT` - set the value of this to `/path/to/Botos/copy/botos/media/`

We must set the environment variables in a file. Later, we will configure Gunicorn to obtain environment variables from this file. A sample environment file is provided in [`botos/env/botos.env.sample`](https://github.com/seanballais/botos/blob/master/botos/env/botos.env.sample). Copy the sample file to the same directory where it is stored, and name the copy, `botos.env`. Modify the file copy with the appropriate values. So that we can properly set-up Botos, we will have to export the variables in the environment file we by doing the following:

    $ set -o allexport
    $ source botos/env/botos.env
    $ set +o allexport

Once you have set-up the environment files, you should configure the PostgreSQL database. Run:

    $ python manage.py makemigrations
    $ python manage.py migrate

We now then collect our static files in a single folder. So, run the following:

    $ mkdir botos/static
    $ python manage.py collectstatic

At this point, all our static files will be placed in `/path/to/Botos/copy/botos/static`. After that, create an admin user. Just run:

    $ python manage.py createsuperuser

and fill out the requested information.

At this point, start a Botos development server to check that we have the system running properly. You can do so by simply running:

    $ python manage.py runserver

or, if you're deploying to another machine:

    $ python manage.py runserver 0.0.0.0:8000

You can access Botos via `http://localhost:8000` (or `http://<server IP address>:8000`, if you are deploying to another machine). If you accessed the page successfully, you can login to the admin page by entering your admin details in the login page. Note that this development server must not be used during an actual election, as it is only designed for development purposes and cannot handle the load of many voters accessing Botos. If you can't access Botos and you are deploying to another machine, make sure that port `8000` is open. You should close this after you have confirmed that you can access Botos successfully.

Once we have confirmed that Botos is running properly, we will now configure it so that it is ready for use in production. At this point, make sure that port `80` is open. If you are deploying to another machine and have opened up port `8000`, make sure to close the port (unless you will use port `8000`).

Next step is to create a systemd socket. A systemd socket simply listens for any connections to an IP address and port, or a UNIX domain socket. When there is a connection, the daemon the socket is for is started and the connection handed to it. We can create a socket for Botos by doing first creating a file for the systemd socket.

    $ sudo nano /etc/systemd/system/botos-gunicorn.socket

Inside the file, write the following:

    [Unit]
    Description=Gunicorn socket for Botos.

    [Socket]
    ListenStream=/run/botos-gunicorn.sock

    [Install]
    WantedBy=sockets.target

Save the file and close the editor afterwards.

We'll create the systemd service next. A systemd service executes and keeps tracks of programs, and daemons. We can create a service for Botos by creating a file for the systemd service.

    $ sudo nano /etc/systemd/system/botos-gunicorn.service

Inside the file, write the following:

    [Unit]
    Description=Gunicorn dameon for Botos.
    Requires=botos-gunicorn.socket
    After=network.target

    [Service]
    User=<username>
    Group=www-data
    WorkingDirectory=/path/to/Botos/copy/
    ExecStart=/path/to/Botos/virtual/environment/bin/gunicorn \
              --access-logfile /path/to/Botos/copy/botos/app-access.log \
              --error-logfile /path/to/Botos/copy/botos/app-error.log \
              --workers 3 \
              --bind unix:/run/botos-gunicorn.sock \
              botos.wsgi:application
    EnvironmentFile=/path/to/Botos/copy/botos/env/botos.env

    [Install]
    WantedBy=multi-user.target

You can learn more about systemd sockets and services [here](https://unix.stackexchange.com/a/159488).

Note that in the configuration above, we have specified that Gunicorn must have 3 workers (via `--workers 3`). The number of workers you specify will depend on your hardware. As per the [Gunicorn documentation on workers](https://docs.gunicorn.org/en/19.3/design.html#how-many-workers), the recommended number of workers is `2n + 1`, where `n` is the number of CPU cores you have. This is merely an approximation. The documentation also suggests adjusting the number of workers based on the TTIN and TTOU signals while Botos is under load.

You can find the path of the virtual environment used by Botos by running

    $ pipenv --venv

while the Botos virtual environment is active.

After configuring the service file, save it and close the editor. At this point, we should test our configured files so that we can be sure that we have configured them properly. We will first start and enable the socket by running:

    $ sudo systemctl start botos-gunicorn.socket
    $ sudo systemctl enable botos-gunicorn.socket

If a connection is made to the socket, the service will be started. We can confirm that the socket has started successfully by running:

    $ sudo systemctl status botos-gunicorn.socket

To test that the socket activates the service, we first run:

    $ curl --unix-socket /run/botos-gunicorn.sock localhost

If we have configured everything correctly, we should receive an HTML output. We can also verify if the service is active by running:

    $ sudo systemctl status botos-gunicorn

If you don't receive an HTML output, you can check for errors via:

    $ sudo systemctl status botos-gunicorn

or:

    $ cat botos/app-error.log

If you encountered an error and modified the service, don't forget to run:

    $ sudo systemctl daemon-reload
    $ sudo systemctl restart botos-gunicorn

so that changes in the service takes effect.

The remaining step we have to do is to configure Nginx. Nginx handles incoming requests, and performs web server-related tasks, including serving static files (e.g. images, CSS files). Gunicorn acts as a middleman between the web server and Botos, passing requests received by Nginx to Botos, and responses from Botos to Nginx, which then serves the responses to clients. Learn more about the interplay of Nginx and Gunicorn [here](https://vsupalov.com/gunicorn-and-nginx/).

We'll start configuring Nginx by creating a server block for Botos in Nginx's `sites-available` directory:

    $ sudo nano /etc/nginx/sites-available/botos

Inside the file, write the following:

    server {
        listen 80;
        server_name botos;

        access_log /path/to/Botos/copy/botos/http-access.log;
        error_log /path/to/Botos/copy/botos/http-error.log;

        location = /favicon.ico { access_log off; log_not_found off; }
        location /static/ {
            root /path/to/Botos/copy/botos/;
        }
        location /media/ {
            root /path/to/Botos/copy/botos/;
        }

        location / {
            include proxy_params;
            proxy_pass http://unix:/run/botos-gunicorn.sock;
        }
    }

Save the file, and close the editor afterwards. We should then delete the default server configuration.

    $ sudo rm /etc/nginx/sites-enabled/default

Next, we will enable the server configuration we have for Botos by running:

    $ sudo ln -s /etc/nginx/sites-available/botos /etc/nginx/sites-enabled

We should test for any configuration errors by running:

    $ sudo nginx -t

If any errors show up, you should fix them before proceeding. Once we are sure that there are no more errors, we should restart Nginx by running:

    $ sudo systemctl restart nginx

At this point, we are done, and should now be able to access Botos through the IP address or domain name (if available) of the server.

# Troubleshooting

* Running Gunicorn returns an exception: `ModuleNotFoundError: No module named 'django'`.

This is likely caused by having a system-wide installation of Gunicorn. To resolve this, simply uninstall the system-wide Gunicorn installation. Also make sure that you have Gunicorn installed in the virtual environment being used by Botos. This should be the case after running `pipenv install`.

* I've made a mistake writing the systemd service. I've ran `sudo systemctl start botos-gunicorn.socket` or `sudo systemctl start botos-gunicorn.service` again, after modifying the socket and/or service, but the service still does not run successfully.

Systemd is likely not aware of the changes you made to the service. Simply run `sudo systemctl daemon-reload`, and start the socket or service again.

* I've run `curl --unix-socket /run/botos-gunicorn.sock localhost` but I do not receive any output.

There must be a configuration problem. Check that the socket and service are properly configured. You can also check the status of the service by running `sudo systemctl status botos-gunicorn`. Messages may also appear when checking the status that will help us determine the cause of the problem.

* I've configured Nginx, and I can access Botos. However, I don't get any images, and the design looks basic.

Check your Nginx configuration to make sure that the `/static/` and `/media/` locations are pointing to the correct directories. You should also check the error logs to help diagnose the problem. You can do so by doing:

    $ tail botos/http-error.log

and

    $ tail botos/app-error.log

* During voting, the avatars of the candidates are not showing up.

Make sure that the environment variable, `BOTOS_MEDIA_ROOT`, contains the value, `/path/to/Botos/copy/botos/media/`. Also, make sure that the following section exists in the Nginx server block for Botos:

    location /media/ {
        root /path/to/Botos/copy/botos/;
    }
