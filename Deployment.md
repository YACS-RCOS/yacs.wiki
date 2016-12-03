## Production Deployment

The process is as follows:

1. Set the RAILS_ENV variable to "production"
    
    Located in the .env file, previously set to "development" by default

2. Precompile assets and delete index.html to recreate it when rebuilt
    ```
    $ docker-compose run web rake assets:precompile
    $ docker-compose run web rm public/index.html
    ```
2. Rebuild YACS
    ```
    $ docker-compose run web rake assets:precompile
    ```

3. Create and populate new production database

4. Run setup-production.sh and answer prompts

5. Run YACS