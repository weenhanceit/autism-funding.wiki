The documentation is pretty good: https://devcenter.heroku.com/articles/getting-started-with-rails5

Things we need to consider:

* We can't install the PDF tool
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

    ```
    heroku domains:add www.autism-funding.com --app agile-lowlands-26020
    heroku domains:add www.autism-funding.ca --app agile-lowlands-26020
    ```

    Then point a CNAME in your DNS to the URL that Heroku gives for each of the above.
    Note that you want to use `www.` in the domain name for Heroku. Your DNS should set up the CNAME
for `www...`, and should have a `@` entry to map the domain default to `www...`.

## As Built
Machine: agile-lowlands-26020   
