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
    To install docker and docker-compose on Arch Linux using the "pacaur" package manager:
    ```
    $ pacaur -S docker docker-compose
    ```
    Once installed, enable and start the docker systemd service from a superuser account.
    ```
    $ sudo systemctl enable docker
    $ sudo systemctl start docker
    ```

3. Setup docker (Windows, Mac)
    If a default machine was not created, create one with:
    ```
    $ docker-machine create --driver virtualbox default
    ```

## Running the Application
1. Navigate to the yacs directory you cloned earlier

    ```
    $ cd <path-to-yacs>
    ```
2. If you are running docker in a VM, the following command should be run in every shell

    ```
    $ eval "$(docker-machine env default)"
    ```
3. Generate SSL certificates for local use
    ```
    $ bin/yacs-generate-cert
    ```

4. Build the app. You will need to re-run this command when making changes that affect the build

    ```
    $ bin/yacs-build
    ```
5. Create the database, load the schema (if necessary), and load the catalog

    ```
    $ bin/yacs-dbsetup
    ```

    If you get the following error message "/usr/src/app/Gemfile not found," run the build command above as a superuser. **Note** that this will require you to run all docker steps as a superuser from this point on.

6. Start the containers

    ```
    $ bin/yacs-start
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
$ docker-compose run web rake catalog:load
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

## Cleaning Up After Docker

By default, Docker does not clean up after itself. This can be a problem on machines with smaller hard drives.

Depending on your system, there may be a package available that can clean up after docker automatically. There are many such tools available, and a few are listed below by OS:
- Arch (AUR) - [docker-gc](https://aur.archlinux.org/packages/docker-gc-git/)
- Mac OS (brew) - [docker-clean](https://github.com/ZZROTDesign/docker-clean)
