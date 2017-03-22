The documentation is pretty good: https://devcenter.heroku.com/articles/getting-started-with-rails5

Things we need to consider:

* Installing the PDF tool

    `heroku run apt-get install pdftk`

* Set SECRET_KEY_BASE in the environment
    * Heroku provides the environment variable
    * You need to include the `secrets.yml` file in the repository
* Database login
    * Set up the `config/database.yml` file
    * Set up environment variables for user name and password:
    ```
    heroku config:set DATABASE_USERNAME=name
    heroku config:set DATABASE_PASSWORD=password
    ```
* Migration

    `heroku run rails db:migrate`

* Seeding

    `heroku run rails db:seed`

* Configuring Puma
* Asset pipeline seems to be automatic -- yep.
* URL

## As Built
Machine: agile-lowlands-26020   
