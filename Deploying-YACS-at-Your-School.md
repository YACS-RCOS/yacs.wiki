## Production Deployment

The process for deploying YACS is detailed here. This process has been tested on Ubuntu 16.04, but should theoretically work on any system that supports Docker and docker-compose. A number of scripts for common tasks are located in the <project root>/bin folder. If you find these scripts to be unsuitable or incomplete, please feel free to submit a pull request.

1. Install Docker and docker-compose. See [the Wiki page](https://github.com/YACS-RCOS/yacs/wiki/Installing-Docker-and-Compose).

2. Clone the repo

    ```
    $ git clone https://github.com/YACS-RCOS/yacs.git
    $ cd yacs
    ```

3. Configure git identity (if the global git identity is not set). Any values can be used, but this should be set for the update script to work properly.

    ```
    $ git config --global user.name <Your Name>
    $ git config --global user.email <Your eMail>
    ```

4. Set the RAILS_ENV environment variable to "production"
    
    This can be accomplished by adding the line:

    ```
    export RAILS_ENV=production
    ```

    to your `~/.bashrc` or equivalent, or by changing the line `RAILS_ENV=development` to ` RAILS_ENV=production` in the `.env` file.

5. Run the deployment script
    ```
    $ bin/yacs-update-deploy
    ```
    And the server should now be running as a daemon!

## Starting and Stopping the Server