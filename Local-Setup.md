Docker and docker-compose make the app very easy to run locally.
The process is as follows:

1. Clone the repo:
    ```
    git clone https://github.com/YACS-RCOS/yacs.git
    ```

2. Install docker and docker-compose

    See the installation instructions at https://docs.docker.com/compose/install/.

    As the page says, on Windows or Mac OS, installing Docker Toolbox should give you everything you need.
    On Linux there are a few more steps.

3. Start the app!
    ```
    cd <path-to-yacs>
    docker-compose build && docker-compose up
    ```

And you're up and running!