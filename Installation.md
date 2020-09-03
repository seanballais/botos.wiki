> NOTE: This will provide instructions for deployment only. If you want to know how to set-up the project for development purposes, please refer to the [README file](https://github.com/seanballais/botos/blob/master/README.md).

At the moment, only installation/deployment to Linux machines is currently supported. Installation may differ from distro to distro. You may run Botos on Windows and macOS, but there may be additional steps needed that are not provided here.

# Prerequisites
Botos depends on PostgreSQL 11, Python 3.5, and Pipenv. Additionally, Nginx (or Apache 2, if you prefer, but we'll use Nginx) and Gunicorn are required as well. As such, installing those is required. It is possible for Botos to run using a different version of PostgreSQL and Python 3, but results may vary and success is not guaranteed.

When installing Python 3.5, it is recommended that you use `pyenv`, so that we can use the specified version, and not cause any problems resulting from installing Python 3.5 via the system package manager if the Python version provided is not version 3.5. PostgreSQL 11 must also be set up, and a database and user must also be created for use by Botos.

# Installation
First, download a copy of Botos. You may download a zipped version from the [releases page](https://github.com/seanballais/botos/releases), or clone the repository. If you downloaded a zipped version of the system, unzip it to a directory of your choice.

Once you have a copy of Botos, open a terminal instance. Then, perform the following:

    $ cd /path/to/Botos/copy/
    $ pipenv shell
    $ pipenv install

The last two commands above will create and activate a virtual environment for Botos (which allows us to install Python packages without messing with the system-wide Python packages), and install all of its dependencies. To learn more about virtual environments, you may read [this article](https://realpython.com/python-virtual-environments-a-primer/).

The next step is to set-up the environment variables that Botos requires. The following environment variables must exist:

 * `BOTOS_DEBUG` - must have a value of `1`, since we're deploying Botos.
 * `BOTOS_DATABASE_HOST` - the PostgreSQL server host (e.g. `localhost`)
 * `BOTOS_DATABASE_PORT` - the port of the PostgreSQL server (e.g. `5432`)
 * `BOTOS_DATABASE_NAME` - the name of the database that Botos will use
 * `BOTOS_DATABASE_USERNAME` - the username of the user to be used for the Botos database
 * `BOTOS_DATABASE_PASSWORD` - the password of the user to be used for the Botos database
 * `BOTOS_TEST_DATABASE_NAME` - the name of the test database for Botos
 * `BOTOS_SECRET_KEY` - a random string that is used as a secret key by Botos for security purposes
 * `BOTOS_ALLOWED_HOSTS` - a comma-separated list of server addresses that can interact with Botos (e.g. `localhost`, `www.example.com`). Learn more about allowed hosts [here](https://docs.djangoproject.com/en/2.2/ref/settings/#allowed-hosts).
 * `BOTOS_STATIC_ROOT` - set the value of this to `/path/to/Botos/copy/botos/templates/default/static/`
 * `BOTOS_MEDIA_ROOT` - set the value of this to `/path/to/Botos/copy/botos/media`

It is recommended to set the environment variables in a file, and having the file sourced on start-up. This way, you no longer need to export the environment variables every time you start the machine where you installed Botos. The file can be sourced automatically on start-up by adding the line `source /path/to/environment/file` to the shell environment file (e.g. `.bashrc` in Bash, and `.zshenv` in ZSH). A sample environment file is provided in [`botos/env/botos.env.sample`](https://github.com/seanballais/botos/blob/master/botos/env/botos.env.sample).

Once you have set-up the environment files, you should create an admin user. Just run:

    $ python manage.py createsuperuser

and fill out the requested information.

At this point, start a Botos development server to check that we have the system running properly. You can do so by simply running:

    $ python manage.py runserver

You can access Botos via `http://localhost:8000` by default. Note that this development server must not be used during an actual election, as it is only designed for development purposes and cannot handle the load of many voters accessing Botos.

Once we have confirmed that Botos is running properly, we will now configure it so that it is ready for use in the real world.

<WIP>

# Troubleshooting