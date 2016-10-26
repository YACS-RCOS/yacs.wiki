## Installing Dependencies
Docker and docker-compose make the app very easy to run locally.
Docker handles installing dependencies and ensures a correct environment.
The process is as follows:

1. Clone the repo:
    ```
    $ git clone https://github.com/YACS-RCOS/yacs.git
    ```

2. Install docker and docker-compose

    See the installation instructions at https://docs.docker.com/compose/install/.

    As the page says, on Windows or Mac OS, installing Docker Toolbox should give you everything you need.
    On Linux there are a few more steps.

    On Arch Linux, the Arch User Repositories contains convenient docker packages.
    To install docker, docker-compose, and docker-machine on Arch Linux using pacaur:
    ```
    $ pacaur -S docker docker-compose docker-machine
    ```
    Once installed, start the docker systemd service from a superuser account.
    ```
    $ sudo systemctl start docker
    ```

3. Setup docker
    If a default machine was not created, create one with:
    ```
    $ docker-machine create --driver virtualbox default
    ```

## Running the Application
1. Navigate to the yacs directory you cloned earlier

    ```
    $ cd <path-to-yacs>
    ```
2. In every new shell, run the command

    ```
    $ eval "$(docker-machine env default)"
    ```
3. Build the app. You will need to re-run this command when making changes that affect the build

    ```
    $ docker-compose build
    ```
4. Create the database, load the schema (if necessary), and load the catalog

    ```
    $ docker-compose run web rake db:create db:migrate catalog:load
    ```

    On Arch Linux, run the following as a superuser.
    By default, RAILS_ENV is not set.

    ```
    $ sudo docker-compose run web rake db:create db:migrate catalog:load RAILS_ENV=development
    ```

4. Start the containers

    ```
    $ docker-compose up
    ```

    On Arch Linux, run the following as a superuser.
    By default, the following environment variables are empty: RAILS_ENV and WEB_CONCURRENCY.

    ```
    $ sudo RAILS_ENV=development WEB_CONCURRENCY=1 docker-compose up
    ```
And you're up and running at [home](http://127.0.0.1/)!

## Interacting with the Application

Accessing the rails console or running other rails commands should typically be done from within the `web` container.

You will first probably want to populate the database:
```
$ docker-compose rake db:catalog:load
```

Here are some examples for some other common tasks.


Obtaining a shell:
```
$ docker-compose run web bash
```

Enter the Rails console directly:
```
$ docker-compose run web rails c
```

Run the test suite:
```
$ docker-compose run web RAILS_ENV=test rake test
```