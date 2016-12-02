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

    On Arch Linux, the AUR (Arch User Repository) contains convenient docker packages.
    To install docker, docker-compose, and docker-machine on Arch Linux using the "pacaur" package manager:
    ```
    $ pacaur -S docker docker-compose docker-machine
    ```
    Once installed, enable and start the docker systemd service from a superuser account.
    ```
    $ sudo systemctl enable docker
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

    By default, RAILS_ENV is set to production.

    If you want to set up a development build instead, set RAILS_ENV to development in the .env file.

    Once satisfied, run the following command to get started.

    ```
    $ docker-compose run web rake db:create db:migrate catalog:load
    ```

    If you get the following error message "/usr/src/app/Gemfile not found," run the command above as a superuser.

4. Start the containers

    If you previously saw the error message, run the following command as a superuser.

    ```
    $ docker-compose up
    ```
    And you're up and running at [home](http://127.0.0.1/)!

## Troubleshooting

If you see a (Bundler::GemNotFound) error, run the following:

```
$ rm Gemfile.lock
$ docker-compose build
```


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

## Wiping After Docker

By default, Docker does not clean up after itself. This behavior caused my Chromebook Pixel (2015) to run out of SSD space (64GB) in less than 2 weeks because docker keeps old containers and images on storage forever.

I found a wonderful package on the AUR that resolved this issue for me. It's called "[docker-gc](https://aur.archlinux.org/packages/docker-gc-git/)" and it was created by Spotify.

I run it as a hourly cron job. Now I have over 15 GB of space to work with, thanks to docker-gc.